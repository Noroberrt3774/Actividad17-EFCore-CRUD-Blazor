# Actividad 17 — Entity Framework Core y CRUD en Blazor

Aplicación web desarrollada con **Blazor (.NET 10)** que implementa la gestión de estudiantes con **Entity Framework Core** y operaciones **CRUD** completas sobre una base de datos **SQLite**.

La actividad parte del proyecto de gestión de estudiantes de la Actividad 15 y le agrega persistencia real mediante EF Core, migraciones y un `DbContext`.

## Propósito

- Configurar Entity Framework Core en una aplicación Blazor.
- Definir una entidad y su mapeo a base de datos.
- Crear y aplicar migraciones automáticamente al iniciar la aplicación.
- Implementar las cuatro operaciones CRUD: crear, leer, actualizar y eliminar.
- Mantener las validaciones del formulario con Data Annotations.

## Funcionalidades

- Registrar estudiantes con nombre, correo y calificación.
- Listar los estudiantes almacenados en la base de datos.
- Editar un estudiante seleccionado.
- Eliminar estudiantes con confirmación visual mediante mensajes.
- Validar los datos antes de guardar.
- Mostrar mensajes de éxito o error después de cada operación.
- Aplicar las migraciones pendientes automáticamente al arrancar.

## Tecnologías

| Tecnología | Versión / uso |
|---|---|
| .NET / ASP.NET Core | 10 (`net10.0`) |
| Blazor Web App | Renderizado interactivo del lado del servidor (`InteractiveServer`) |
| Entity Framework Core | 10.0.14 |
| Proveedor de base de datos | SQLite (`Microsoft.EntityFrameworkCore.Sqlite`) |
| Migraciones | EF Core Migrations |
| Validaciones | Data Annotations |
| Estilos | Bootstrap 5 y CSS propio del componente |

> El proyecto incluye también el paquete `Microsoft.EntityFrameworkCore.SqlServer`, pero la aplicación está configurada para usar **SQLite** en `Program.cs` y `appsettings.json`.

## Funcionamiento

1. Al iniciar, `Program.cs` registra el `ApplicationDbContext` con el proveedor SQLite y ejecuta `db.Database.Migrate()` para crear o actualizar la base de datos.
2. La cadena de conexión `DefaultConnection` apunta al archivo `estudiantes.db`.
3. El componente `Components/Pages/Estudiantes.razor` se carga en la ruta `/estudiantes`.
4. En `OnInitializedAsync()` se ejecuta `CargarEstudiantes()`, que obtiene la lista con `Db.Estudiantes.OrderBy(...).ToListAsync()`.
5. El formulario usa `EditForm`, `DataAnnotationsValidator` y `ValidationMessage` para validar nombre, correo y calificación.
6. Al guardar:
   - Si no hay edición activa, se agrega la entidad con `Db.Estudiantes.Add(...)` (**Create**).
   - Si hay edición activa, se actualiza con `Db.Estudiantes.Update(...)` (**Update**).
   - En ambos casos se confirma con `SaveChangesAsync()` y se recarga la lista.
7. El botón de edición copia los datos a `estudianteActual` y activa el modo edición.
8. El botón de eliminar busca la entidad con `FindAsync(id)`, la quita con `Remove(...)` y guarda los cambios (**Delete**).
9. La tabla muestra el ID, nombre, correo, calificación y las acciones de editar/eliminar. La calificación se colorea según el rango: alta (≥ 9), media (≥ 7) o baja (< 7).

## Estructura del proyecto

```text
Actividad17-EFCore-CRUD-Blazor/
├── Act15.csproj                          Proyecto web de .NET 10 con EF Core
├── Program.cs                            Registro del DbContext, migraciones y pipeline HTTP
├── appsettings.json                      Cadena de conexión a SQLite
├── appsettings.Development.json          Configuración de desarrollo
├── estudiantes.db                        Base de datos SQLite
├── Components/
│   ├── App.razor                         Documento HTML raíz
│   ├── Routes.razor                      Enrutador de componentes
│   ├── _Imports.razor                    Importaciones comunes de Razor
│   ├── Layout/
│   │   ├── MainLayout.razor              Diseño principal
│   │   ├── NavMenu.razor                 Menú de navegación
│   │   └── ReconnectModal.razor          Aviso de reconexión de Blazor Server
│   └── Pages/
│       ├── Home.razor                    Página de inicio
│       ├── Estudiantes.razor             Componente CRUD principal
│       ├── Counter.razor                 Página de ejemplo de la plantilla
│       ├── Weather.razor                 Página de ejemplo de la plantilla
│       ├── Error.razor                   Página de error
│       └── NotFound.razor                Página 404
├── Data/
│   └── ApplicationDbContext.cs           DbContext y configuración de la entidad
├── Migrations/
│   ├── 20261105195605_InitialCreate.cs   Migración inicial
│   ├── ...Designer.cs                    Metadatos de la migración
│   └── ApplicationDbContextModelSnapshot.cs
├── Models/
│   └── Estudiante.cs                     Entidad con Data Annotations
├── Specs/
│   └── especificacion_tecnica.md         Especificación de la actividad
├── Properties/launchSettings.json        Perfiles de ejecución local
└── wwwroot/                              Archivos estáticos (Bootstrap, CSS, favicon)
```

## Base de datos

Archivo: `estudiantes.db` (SQLite).  
Tabla generada por la migración `InitialCreate`: `Estudiantes`.

| Columna | Tipo SQLite | Restricción |
|---|---|---|
| `Id` | INTEGER | Clave primaria, autoincremental |
| `Nombre` | TEXT(100) | Obligatorio |
| `Correo` | TEXT(150) | Obligatorio |
| `Calificacion` | REAL | Obligatorio, rango 0–10 en el modelo |

## Paquetes NuGet

```text
Microsoft.EntityFrameworkCore.Sqlite     10.0.14
Microsoft.EntityFrameworkCore.SqlServer  10.0.14
Microsoft.EntityFrameworkCore.Design     10.0.14
Microsoft.EntityFrameworkCore.Tools      10.0.14
```

## Cómo ejecutar

Requisitos:

- [.NET 10 SDK](https://dotnet.microsoft.com/download)

Pasos:

```bash
git clone https://github.com/Noroberrt3774/Actividad17-EFCore-CRUD-Blazor.git
cd Actividad17-EFCore-CRUD-Blazor
dotnet restore
dotnet run
```

Abre en el navegador la URL que muestra la consola y entra a `/estudiantes`. La base de datos `estudiantes.db` se crea automáticamente si no existe y las migraciones se aplican al iniciar.

## Operaciones CRUD

| Operación | Método en `Estudiantes.razor` | Descripción |
|---|---|---|
| **Create** | `GuardarEstudiante()` | Agrega una entidad nueva y guarda cambios |
| **Read** | `CargarEstudiantes()` | Carga todos los estudiantes con `ToListAsync()` |
| **Update** | `IniciarEdicion()` + `GuardarEstudiante()` | Copia la entidad, la edita y actualiza |
| **Delete** | `EliminarEstudiante(id)` | Busca por ID, elimina y guarda cambios |

## Validaciones

| Campo | Regla |
|---|---|
| `Nombre` | Obligatorio, máximo 100 caracteres |
| `Correo` | Obligatorio, formato de correo válido, máximo 150 caracteres |
| `Calificacion` | Obligatoria, entre 0 y 10 |

## Documentación

La especificación técnica de la actividad está en [`Specs/especificacion_tecnica.md`](Specs/especificacion_tecnica.md).

> Nota: el proyecto conserva el nombre interno `Act15.csproj` y el namespace `Act15` porque la Actividad 17 se construyó sobre la Actividad 15. El repositorio fue renombrado a `Actividad17-EFCore-CRUD-Blazor`.
