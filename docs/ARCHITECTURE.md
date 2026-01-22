# Arquitectura del Sistema de Registro Womo

## Visión General

El sistema opera bajo una arquitectura **Serverless** utilizando el ecosistema de Google Cloud a través de Google Apps Script. El núcleo del diseño se centra en la **consistencia de datos** y el **control de concurrencia** necesario para un entorno de alta demanda como el registro a talleres con cupos limitados.

## Componentes

### 1. Frontend (SPA / Vistas Dinámicas)
- **Responsabilidad**: Interfaz de usuario para registro, administración y autogestión.
- **Tecnología**: HTML5, CSS3, JavaScript.
- **Implementación**: Las vistas se sirven dinámicamente mediante la función `doGet(e)` que enruta la petición y devuelve la plantilla HTML compilada (`HtmlService.createTemplateFromFile`).
- **Vistas Clave**:
  - `index.html`: Formulario de registro público.
  - `admin-dashboard.html`: Panel de control protegido.
  - `personal-schedules.html`: Vista de agenda personalizada.

### 2. Backend Controller (Google Apps Script)
- **Responsabilidad**: Lógica de negocio, validaciones, orquestación de servicios y seguridad.
- **Tecnología**: JavaScript (Google Apps Script V8 Runtime).
- **Funciones Clave**:
  - **Gestión de Inscripciones**: Valida reglas de negocio (actividades mutuamente excluyentes, cupos).
  - **LockService**: Implementa exclusión mutua para secciones críticas de escritura en base de datos.
  - **API Layer**: Expone funciones públicas vía `google.script.run` para consumo del cliente.

### 3. Base de Datos (Google Spreadsheet)
- **Responsabilidad**: Persistencia estructurada de datos.
- **Tecnología**: Google Sheets API.
- **Modelo de Datos**:
  - `Registrations`: Tabla maestra de asistentes.
  - `WorkshopCapacity`: Control de inventario de cupos por taller.
  - `SystemLogs`: Auditoría de cambios y transacciones.

## Flujo de Datos (Registro de Usuario)

El siguiente diagrama ilustra el flujo crítico de una transacción de registro:

```
Usuario             Backend (GAS)           LockService          Spreadsheet         GmailApp
   │                      │                      │                    │                  │
   │──(1) Submit Form───▶│                      │                    │                  │
   │                      │──(2) Acquire Lock──▶│                    │                  │
   │                      │◀─────(Token)────────│                    │                  │
   │                      │                      │                    │                  │
   │                      │──(3) Read Capacity──────────────────────▶│                  │
   │                      │◀─────(Current Alloc)─────────────────────│                  │
   │                      │                      │                    │                  │
   │                      │──(4) Validate Logic  │                    │                  │
   │                      │                      │                    │                  │
   │                      │──(5) Write Record───────────────────────▶│                  │
   │                      │                      │                    │                  │
   │                      │──(6) Update Capacity────────────────────▶│                  │
   │                      │                      │                    │                  │
   │                      │──(7) Release Lock──▶│                    │                  │
   │                      │                      │                    │                  │
   │                      │──(8) Send Confirm──────────────────────────────────────────▶│
   │◀──(9) Success───────│                      │                    │                  │
   │                      │                      │                    │                  │
```

## Integraciones

| Sistema | Propósito |
|---------|-----------|
| **Google Sheets** | Base de datos relacional y configuración del sistema Backend. |
| **Gmail Service** | Envío transaccional de correos (confirmaciones, cancelaciones). |
| **GAS LockService** | Mecanismo de sincronización para prevenir "Race Conditions". |
| **GAS HTMLService** | Renderizado del Frontend y sanitización de salida. |

## Decisiones de Diseño

### ¿Por qué Google Apps Script y Sheets?
Para un evento de este tamaño (cientos de usuarios), la combinación ofrece un **Time-to-Market extremadamente rápido** y costo operativo cero. Sheets permite a los organizadores (no técnicos) ver y manipular datos en tiempo real sin necesidad de construir paneles de administración complejos para cada tarea CRUD.

### ¿Por qué LockService?
El mayor riesgo técnico era la **sobreventa de talleres**. Si dos usuarios intentan registrarse en el último cupo simultáneamente, una lectura/escritura estándar podría permitir ambos. `LockService` serializa las operaciones de escritura críticas, garantizando que el inventario de cupos sea siempre consistente (ACID-like properties).

### Patrón de Autogestión
Se implementó un sistema basado en **IDs únicos** (UUIDs) enviados por correo. Esto elimina la necesidad de sistemas de autenticación/login complejos (usuario/contraseña), reduciendo la fricción para el usuario final mientras mantiene un nivel de seguridad adecuado para la acción requerida.
