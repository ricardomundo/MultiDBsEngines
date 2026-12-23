# Una app, tres bases de datos

Demo en .NET 10 (Blazor + EF Core 10): el mismo grid ordenable contra SQL Server, PostgreSQL y MySQL, con la base de ejemplo Chinook.

- [Parte 1: correr el demo](#parte-1-correr-el-demo)
- [Parte 2: cambiar servidores o contraseñas](#parte-2-cambiar-servidores-o-contraseñas)
- [Parte 3: aplicar el patrón en tu app](#parte-3-aplicar-el-patrón-en-tu-app)
- [Parte 4: agregar otro motor](#parte-4-agregar-otro-motor)
- [Parte 5: publicar](#parte-5-publicar)
- [Problemas comunes](#problemas-comunes)

## Parte 1: correr el demo

SQL Server corre en tu máquina; PostgreSQL y MySQL corren en Docker. Los comandos son para PowerShell en Windows y se ejecutan desde la carpeta del proyecto, la que contiene `docker-compose.yml`.

### 1. Revisa los requisitos

| Necesitas | Cómo comprobarlo |
|---|---|
| SDK de .NET 10 | `dotnet --version` debe empezar con `10.` |
| SQL Server local, iniciado | `Get-Service MSSQL*` debe decir `Running` |
| `sqlcmd` | `sqlcmd -?` (si no lo tienes, usa SSMS en el paso 2) |
| Docker Desktop abierto | `docker compose version` |
| Puertos 54320, 33070 y 5080 libres | Si alguno está ocupado, mira [Problemas comunes](#problemas-comunes) |

### 2. Carga Chinook en tu SQL Server

> **Cuidado:** el script borra la base `Chinook` si ya existe en ese servidor y la crea de nuevo.

Primero identifica tu instancia con el resultado de `Get-Service MSSQL*`:

| Servicio | Servidor que debes usar |
|---|---|
| `MSSQLSERVER` | `localhost` |
| `MSSQL$SQLEXPRESS` | `localhost\SQLEXPRESS` |
| `MSSQL$OTRO` | `localhost\OTRO` |

**Con sqlcmd** (cambia `localhost` por tu servidor):

```powershell
sqlcmd -S localhost -E -C -f 65001 -i db\Chinook_SqlServer.sql
```

`-E` entra con tu usuario de Windows, que necesita permiso para crear bases. `-f 65001` conserva los acentos.

**Con SSMS:** abre `db\Chinook_SqlServer.sql` con codificación UTF-8 (en el cuadro Abrir, flecha del botón Abrir > Abrir con) y ejecútalo con F5.

Comprueba la carga:

```powershell
sqlcmd -S localhost -E -C -d Chinook -Q "SELECT COUNT(*) FROM Track"
```

Debe responder `3503`.

### 3. Apunta la app a tu SQL Server

En `appsettings.json`, reemplaza solo la línea `SqlServer`. Las de PostgreSQL y MySQL ya apuntan a Docker.

Con tu usuario de Windows:

```json
"SqlServer": "Server=localhost;Database=Chinook;Trusted_Connection=True;TrustServerCertificate=True;Connect Timeout=5",
```

Con usuario y contraseña de SQL Server:

```json
"SqlServer": "Server=localhost;Database=Chinook;User Id=TU_USUARIO;Password=TU_CONTRASEÑA;TrustServerCertificate=True;Connect Timeout=5",
```

Si usas una instancia con nombre, en JSON la diagonal va doble: `Server=localhost\\SQLEXPRESS`.

### 4. Levanta PostgreSQL y MySQL, y corre la app

Escribe los nombres de los dos servicios; sin ellos, Docker también levantaría un SQL Server que no necesitas.

```powershell
docker compose up -d postgres mysql
```

La primera vez descarga las imágenes y puede tardar varios minutos. Los datos se cargan solos en el primer arranque. Compruébalo:

```powershell
docker compose exec postgres psql -U postgres -d chinook -c "SELECT COUNT(*) FROM track"
docker compose exec mysql mysql -uchinook "-pDemo_Passw0rd!" Chinook -e "SELECT COUNT(*) FROM Track"
```

Los dos deben responder `3503`. Si responden con error, espera unos segundos y repite. Después:

```powershell
dotnet run --urls http://localhost:5080
```

Abre http://localhost:5080.

### 5. Comprueba que todo funciona

- [ ] Las tres pestañas muestran **3,503 canciones**.
- [ ] Al ordenar por **Duración** de mayor a menor, la primera fila es *Occupation / Precipice* (1:28:06).
- [ ] Al cambiar de pestaña se conserva el orden.
- [ ] El SQL debajo del grid cambia con cada motor.

Abre las tres pestañas una vez antes de presentar: la primera consulta de cada motor es más lenta.

### 6. Al terminar

```powershell
docker compose stop       # detiene PostgreSQL y MySQL y conserva los datos
docker compose down -v    # borra los dos contenedores y sus datos
```

Nada de esto toca tu SQL Server. Para quitar Chinook de ahí:

```powershell
sqlcmd -S localhost -E -C -Q "DROP DATABASE Chinook"
```

## Parte 2: cambiar servidores o contraseñas

Esta parte es opcional.

**Contraseñas fuera de `appsettings.json`.** Usa variables de entorno, que tienen prioridad sobre el archivo. En la misma ventana donde corres la app:

```powershell
$env:ConnectionStrings__SqlServer = 'Server=localhost;Database=Chinook;User Id=...;Password=...;TrustServerCertificate=True'
```

Los otros nombres son `ConnectionStrings__PostgreSql` y `ConnectionStrings__MySql`.

**Otra versión de MySQL.** Si cambias la imagen `mysql:8.4`, cambia también `new Version(8, 4, 0)` en `Data/ChinookDb.cs`.

**SQL Server también en Docker.** Si presentas en una máquina sin SQL Server, deja `appsettings.json` como venía y ejecuta `docker compose up -d`. Espera a que `docker compose ps -a` muestre `sqlserver-init` en `Exited (0)`.

## Parte 3: aplicar el patrón en tu app

### 1. Agrega un paquete por motor

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.*" />
<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="10.0.*" />
<PackageReference Include="Microting.EntityFrameworkCore.MySql" Version="10.0.*" />
```

`10.0.*` toma el último parche. Fija versiones exactas en una app real.

`Microting.EntityFrameworkCore.MySql` es el fork que Pomelo recomienda para EF Core 10.

### 2. Define una cadena de conexión por motor

El nombre debe coincidir con el valor del enum del paso 3.

```json
"ConnectionStrings": {
  "SqlServer": "...",
  "PostgreSql": "...",
  "MySql": "..."
}
```

### 3. Elige el proveedor en un solo lugar

De `Data/ChinookDb.cs`:

```csharp
public enum Engine { SqlServer, PostgreSql, MySql }

var cs = config.GetConnectionString(engine.ToString());
_ = engine switch
{
    Engine.SqlServer  => options.UseSqlServer(cs),
    Engine.PostgreSql => options.UseNpgsql(cs),
    Engine.MySql      => options.UseMySql(cs, new MySqlServerVersion(new Version(8, 4, 0))),
    _ => throw new ArgumentOutOfRangeException(nameof(engine))
};
```

Registra la clase en `Program.cs`:

```csharp
builder.Services.AddSingleton<ChinookDb>();
```

### 4. Resuelve las diferencias de esquema en el modelo

El script de Chinook para PostgreSQL usa `unit_price` y los otros dos `UnitPrice`. `Data/ChinookContext.cs` convierte los nombres solo cuando `Database.IsNpgsql()` es verdadero. Si tus tablas se llaman igual en todos los motores, omite este paso.

### 5. Escribe las consultas en LINQ

Sigue el ejemplo de `Data/TrackGrid.cs`:

- Ordena y pagina antes de `ToListAsync()`, para que lo haga la base.
- Agrega un desempate por clave (`ThenBy(r => r.Id)`), para que las páginas no repitan ni salten filas.
- Usa `ToLower()` en ambos lados al buscar: PostgreSQL distingue mayúsculas.
- Evita el SQL escrito a mano, porque deja de ser portable.

### 6. Abre el contexto con el motor elegido

```csharp
await using var db = Db.Open(engine);
data = await TrackGrid.LoadAsync(db, sort, desc, Q, page, Http.RequestAborted);
```

En el demo, `engine` viene de la URL (`?db=MySql`). En una app real suele venir de la configuración o del cliente que inició sesión.

## Parte 4: agregar otro motor

1. Agrega el paquete de su proveedor de EF Core 10 en `MultiDbDemo.csproj`.
2. Agrega el valor en `Engine` y su línea en el `switch` de `Data/ChinookDb.cs`.
3. Agrega su cadena de conexión en `appsettings.json`, con el mismo nombre que el valor del enum.
4. Agrega su nombre visible en `Label`, al final de `Components/Pages/Home.razor`. La pestaña aparece sola.
5. Si sus tablas usan otros nombres, ajústalos en `Data/ChinookContext.cs`.
6. Prueba cada columna del grid. No todos los proveedores traducen las mismas operaciones.

## Parte 5: publicar

Este proyecto es un demo. Antes de publicarlo:

- [ ] Cambia todas las contraseñas y sácalas de `appsettings.json`.
- [ ] Usa un usuario con permisos mínimos, no `sa` ni `postgres`.
- [ ] Quita `TrustServerCertificate=True` y `AllowPublicKeyRetrieval=True`, y usa certificados válidos.
- [ ] Oculta el SQL y el detalle de los errores que muestra `Home.razor`.
- [ ] No dejes que el visitante elija el motor desde la URL.
- [ ] Fija las versiones de los paquetes.

Luego genera la publicación:

```bash
dotnet publish -c Release -o publish
```

En el servidor, define las cadenas de conexión como variables de entorno y ejecuta desde la carpeta `publish`:

```bash
dotnet MultiDbDemo.dll --urls http://localhost:5080
```

El servidor necesita el runtime de ASP.NET Core 10 y, delante de la app, un proxy con HTTPS como IIS o Nginx.

## Problemas comunes

| Síntoma | Qué hacer |
|---|---|
| `port is already allocated` | Cambia el puerto en `docker-compose.yml` (el número de en medio, como `54320`) y en `appsettings.json` |
| SQL Server: `error: 26` o «server was not found» | Revisa el nombre de la instancia. Si tiene nombre, inicia también el servicio SQL Server Browser |
| SQL Server: `Login failed for user` | Con `Trusted_Connection`, tu usuario de Windows necesita acceso a la base. Con contraseña, activa la autenticación mixta y reinicia SQL Server |
| SQL Server: `Cannot open database "Chinook"` | El script no se cargó en esa instancia; repite el paso 2 |
| Acentos raros solo en SQL Server | Repite el paso 2 con `-f 65001` o abriendo el archivo como UTF-8 |
| Una pestaña dice «No se pudo consultar» | El mensaje trae el error del motor. Su sugerencia de revisar el contenedor no aplica a SQL Server |
| PostgreSQL o MySQL quedaron sin datos | Solo se cargan en el primer arranque: ejecuta `docker compose down -v` y luego `docker compose up -d postgres mysql` |
| `dotnet restore` no encuentra paquetes | Comprueba que `nuget.org` aparezca en `dotnet nuget list source` |

## Diferencias entre motores que son normales

- **Orden de textos:** cada base ordena símbolos y acentos según su collation. Por artista o canción puede cambiar la primera página.
- **Acentos al buscar:** `antônio` da 33 resultados en MySQL y 31 en PostgreSQL, porque la collation predeterminada de MySQL 8 ignora acentos.

## Estado de las pruebas

La app se probó con PostgreSQL 16 y MySQL 8.0, en todas las columnas y en ambos sentidos. Falta probar SQL Server, `docker-compose.yml` y la restauración de paquetes desde NuGet. Borra esta sección cuando completes la lista de la Parte 1.

## Licencia de los datos

Chinook es de Luis Rocha. Su licencia está en `db/CHINOOK_LICENSE.md`.
