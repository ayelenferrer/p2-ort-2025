<h1 align="center">Aero</h1>

<p align="center">
  Aplicación web de venta de pasajes aéreos, con roles de cliente y administrador.
</p>

<p align="center">
  <img src="capturas/captura-vuelos.png" width="700" alt="Panel de vuelos">
</p>

## Funcionalidades

**Cliente**
- Registro e inicio de sesión
- Consulta y búsqueda de vuelos por aeropuerto
- Compra de pasajes según fecha y tipo de equipaje
- Historial de pasajes comprados y perfil personal

**Administrador**
- Visualización de todos los pasajes
- Consulta y edición de clientes (puntos y elegibilidad)

**Lógica de negocio**
- Cálculo del precio según el vuelo, el tipo de cliente y el equipaje
- Clientes premium y ocasionales

## Capturas

<p align="center">
  <img src="capturas/captura-pasajes.png" width="700" alt="Pasajes del cliente"><br>
  <sub>Pasajes del cliente</sub>
</p>

<p align="center">
  <img src="capturas/captura-clientes.png" width="700" alt="Gestión de clientes"><br>
  <sub>Gestión de clientes</sub>
</p>

## Tecnologías

<kbd>C#</kbd> <kbd>ASP.NET 8 MVC</kbd> <kbd>Bootstrap</kbd> <kbd>HTML</kbd> <kbd>CSS</kbd> <kbd>JavaScript</kbd>

## Ejecución local

Requiere el SDK de .NET 8.

```bash
cd AplicacionWeb
dotnet run
```

Usuarios de prueba:

| Rol | Email | Contraseña |
| --- | --- | --- |
| Cliente | `ana.garcia@mail.com` | `AnaSecurePass2023` |
| Administrador | `cvargas@mail.com` | `cvargas123` |

Los datos de ejemplo se cargan en memoria al iniciar, sin base de datos.

## Sobre el proyecto

Proyecto académico de la materia Programación 2, Universidad ORT Uruguay.