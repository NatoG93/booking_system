# Sistema de Registro de Eventos Womo 2025 🎯

> Sistema integral de gestión de registros para eventos masivos con control de aforo en tiempo real y autogestión de talleres.

## 🎯 Problema que Resuelve

La organización de eventos con múltiples talleres simultáneos (tracks) enfrenta el desafío crítico de controlar el aforo en tiempo real para evitar la sobreventa. Las soluciones manuales o formularios simples no pueden manejar la concurrencia, resultando en malas experiencias para los asistentes y caos logístico. Además, permitir cambios y cancelaciones sin intervención manual es complejo de implementar.

## 💡 Solución

Una aplicación web serverless construida sobre Google Apps Script que gestiona el ciclo completo del asistente: desde el registro inicial con selección de talleres validada en tiempo real, hasta la generación de credenciales y agenda personal. Incluye un sistema robusto de bloqueos (locks) para garantizar la integridad del inventario de cupos y un dashboard administrativo para monitoreo en vivo.

## 🛠️ Stack Tecnológico

| Capa              | Tecnología                                     |
| -------------------| ------------------------------------------------|
| **Frontend**      | HTML5, CSS3, Vanilla JavaScript (Bootstrap UI) |
| **Backend**       | Google Apps Script (V8 Runtime)                |
| **Base de Datos** | Google Sheets (como base de datos relacional)  |
| **Integración**   | Gmail App (Notificaciones transaccionales)     |
| **Concurrencia**  | Google Apps Script LockService                 |

## 🏗️ Arquitectura

La arquitectura sigue un patrón MVC simplificado, donde Google Sheets actúa como el modelo de datos y persistencia.

```
┌──────────────┐     ┌──────────────┐     ┌────────────────┐
│              │     │              │     │                │
│  Cliente Web │────▶│  GAS Backend │────▶│ Google Sheets  │
│  (HTML/JS)   │◀────│ (Validación) │◀────│      DB        │
│              │     │              │     │                │
└──────────────┘     └──────────────┘     └────────────────┐
       ▲                    │                      │
       │                    ▼                      ▼
┌──────────────┐     ┌──────────────┐     ┌────────────────┐
│   Usuario    │     │ Lock Service │     │   Gmail App    │
└──────────────┘     └──────────────┘     └────────────────┘
```

## ✨ Funcionalidades Principales

- **Registro con Control de Cupos**: Validación atómica de disponibilidad por taller en tiempo real.
- **Gestión de Concurrencia**: Uso de `LockService` para prevenir condiciones de carrera durante picos de tráfico.
- **Portal de Autogestión**: Permite a los usuarios consultar su agenda, cancelar o cambiar talleres automáticamente.
- **Generación de Agenda Personal**: Visualización de itinerario personalizado basado en selecciones.
- **Dashboard Administrativo**: Panel en tiempo real con métricas de ocupación, registros y cancelaciones.
- **Notificaciones Automáticas**: Envío de correos de confirmación, cambios y recordatorios con formato HTML.
- **Lista de Espera y Recuperación**: Liberación inmediata de cupos tras cancelaciones.

### 🎯 Casos de Uso

La arquitectura de "recursos limitados con slots paralelos" aplica a múltiples industrias:

| Industria | Recurso Global | Slots Paralelos |
|-----------|----------------|-----------------|
| **Eventos / Conferencias** | Capacidad del venue | Talleres simultáneos |
| **Spa / Wellness** | Horario del negocio | Terapeutas disponibles |
| **Salón de Belleza** | Horas de operación | Estilistas (María, Lucía, Cecilia) |
| **Clínica Médica** | Consultorio | Doctores especialistas |
| **Gimnasio / Fitness** | Aforo máximo | Clases grupales + entrenadores |
| **Restaurante** | Mesas disponibles | Turnos / Secciones |
| **Coworking** | Espacios totales | Salas de reunión + escritorios |
| **Taller Mecánico** | Bahías de servicio | Mecánicos especializados |
| **Estudio de Tatuajes** | Horario del local | Artistas disponibles |
| **Academia / Cursos** | Cupo del curso | Instructores / Materias |

### 💡 Ejemplo: Salón de Belleza "Glamour"

```
Capacidad Global: 4 servicios simultáneos (4 estaciones)
Personal: María (corte), Lucía (color), Cecilia (uñas), Pedro (barbería)

Cliente quiere: Corte + Color a las 3pm

Sistema verifica:
├── ¿Hay capacidad global? → 2/4 ocupados → ✅ Sí
├── ¿María disponible (corte)? → Ocupada → ❌
├── ¿Lucía disponible (color)? → Libre → ✅
└── Alternativa: "María no disponible. ¿Deseas con Lucía o ver otro horario?"
```

### ✨ Funcionalidades Adaptables

| Funcionalidad | Eventos | Servicios |
|---------------|---------|-----------|
| Registro con límite global | ✅ Aforo del venue | ✅ Capacidad del local |
| Slots paralelos | ✅ Talleres | ✅ Personal de servicio |
| Lista de espera | ✅ Talleres llenos | ✅ Profesional ocupado |
| Recordatorios | ✅ 24h antes del evento | ✅ 24h/1h antes de cita |
| Check-in | ✅ QR en entrada | ✅ Confirmación de llegada |
| Reagendamiento | ✅ Cambio de taller | ✅ Cambio de horario/profesional |
| Dashboard admin | ✅ Organizadores | ✅ Recepción/Gerencia |


## 📊 Resultados / Métricas

- **Capacidad probada**: Gestionó exitosamente 255 asistentes para el evento Womo 2025.
- **Eficiencia**: Eliminó la intervención manual en cambios de inscripción y cancelaciones.
- **Fiabilidad**: 0 casos de sobreventa reportados gracias al sistema de bloqueos.

## 📸 Screenshots

*(Ver carpeta `docs/screenshots/` para más detalles)*

## 🔒 Nota sobre el Código

Este repositorio es un showcase del proyecto. El código fuente es privado por contener lógica de negocio específica y datos sensibles.
Para consultas sobre licenciamiento o implementación, ver [CONTACT.md](CONTACT.md).

## 👤 Autor

**Renato** - [GitHub](https://github.com/NatoG93) 
