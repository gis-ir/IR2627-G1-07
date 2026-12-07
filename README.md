# PROYECTO-IR-G1-07

Proyecto del grupo IR-G1-07 de Ingeniería de Requisitos: **Chamorro Servicios Cofrades**.

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `Servicios Cofrades/` | Proyecto de Proteus con el ERS (especificación de requisitos) y el DAS (documento de arquitectura y diseño), incluidos los mockups y los diagramas. |
| `Prototipo/` | Prototipo funcional: portal web, app móvil y presentación. Se describe a continuación. |

## Prototipo funcional

Prototipo funcional del grupo IR-G1-07 (Ingeniería de Requisitos). Tiene un portal web y una app móvil a los que entran los tres perfiles del sistema: coordinador, hermandad y trabajador. Las pantallas web están hechas en HTML, CSS y JavaScript sin librerías, y la app móvil también está hecha en React Native con Expo. Todo trabaja con datos de ejemplo de la Semana Santa de 2027.

### Enlaces

| Qué | Enlace |
|---|---|
| Presentación | https://chamorro-cofrades.netlify.app |
| Portal web | https://chamorro-cofrades.netlify.app/portal.html |
| App móvil (versión web) | https://chamorro-cofrades.netlify.app/app.html |

La versión web de la app se puede abrir en el navegador del móvil. La app en React Native se prueba con Expo Go (ver `Prototipo/app-react-native/README.md`).

### Qué hay en la carpeta Prototipo

| Archivo o carpeta | Qué es |
|---|---|
| `Prototipo/index.html` | Presentación con todas las pantallas, interactivas, en marco de navegador o de móvil. Se pasa con las flechas del teclado. |
| `Prototipo/portal.html` | Portal web para todos los perfiles: coordinador, hermandades y trabajadores. |
| `Prototipo/app.html` | Versión HTML de la app móvil, también para todos los perfiles (para la presentación y para probarla en el navegador del móvil). |
| `Prototipo/app-trabajador.html` | Redirige a `app.html` (se mantiene para no romper enlaces antiguos). |
| `Prototipo/app-react-native/` | Código de la app móvil en React Native con Expo, con los tres perfiles. Ver `Prototipo/app-react-native/README.md`. |
| `Prototipo/css/` | Estilos: `base.css` (común), `portal.css` (portal) y `app.css` (app). |
| `Prototipo/js/` | Lógica: `datos.js` (datos de ejemplo y operaciones compartidas), `ui.js` (componentes), `portal.js` con `portal-coord.js`, `portal-admin-herm.js` y `portal-trab.js` (vistas del portal por perfil), y `app.js` con `app-gestion.js` (app del trabajador, de coordinación y de hermandades). |

### Cómo abrirlo en local

Basta con abrir `Prototipo/index.html`, `Prototipo/portal.html` o `Prototipo/app.html` en el navegador. Si el navegador bloquea algo al abrirlo como archivo, sirve la carpeta con un servidor local, por ejemplo `python -m http.server` dentro de `Prototipo/`, y entra en `http://localhost:8000`.

Cuentas de prueba (contraseña `demo` en todas):

- Coordinador: `luis@chamorrocofrades.es`
- Coordinador (segunda cuenta): `marta@chamorrocofrades.es`
- Hermandad: `secretaria@hdadestrella.es`
- Trabajador: `juan.perez@correo.es`

Las cuatro cuentas (dos de coordinador) sirven tanto en el portal como en la app. En las dos pantallas de inicio de sesión hay botones para entrar directamente con cada una.

### Cada perfil en cada canal

| Perfil | Portal web (ordenador) | App móvil (calle) |
|---|---|---|
| Coordinador | Todo: eventos, cuadrantes, presupuestos, personal, tablón, y la administración (usuarios y permisos, historial de actividad y estado del sistema) | Bajas urgentes (avisar y asignar), confirmaciones y recordatorios, tablón, habilidades, consulta de presupuestos y personal, y la administración (activar cuentas, historial y estado del sistema) |
| Hermandad | Solicitudes, presupuestos, personal del servicio, incidencias e historial | Lo mismo: solicitar, aceptar o rechazar presupuestos y seguir el servicio |
| Trabajador | Turnos, cuadrante completo en grande, disponibilidad, avisos y perfil | Turnos, confirmación, bajas, avisos de sustitución, disponibilidad, avisos y perfil |

Las tareas largas de edición (generar un cuadrante, elaborar un presupuesto, editar usuarios) solo están en el portal.

Los cambios se guardan en el navegador (localStorage) y se comparten entre el portal y la app HTML: si un trabajador comunica una baja en la app o en el portal, aparece en «Bajas urgentes» del coordinador en los dos canales. El botón «Restablecer datos de demostración» del inicio de sesión vuelve a los datos iniciales.

### Pantallas, mockups y casos de uso

37 pantallas y vistas cubren los 33 casos de uso del ERS. Cada una tiene su mockup en el DAS (MOCK-001 a MOCK-040).

| Pantalla | Perfil | Canal | Mockup | Casos de uso |
|---|---|---|---|---|
| Inicio de sesión | Todos los perfiles | Portal web | MOCK-006 | CU-026, CU-031 |
| Registrar una hermandad | Hermandad | Portal web | MOCK-026 | CU-026 |
| Panel principal | Coordinador | Portal web | MOCK-007 | CU-018, CU-019 |
| Añadir evento con trabajo | Coordinador | Portal web | MOCK-023 | CU-010 |
| Cuadrantes vigentes | Coordinador | Portal web | MOCK-001 | CU-006, CU-007 |
| Generar cuadrante | Coordinador | Portal web | MOCK-008 | CU-006, CU-007, CU-008 |
| Exportar cuadrante | Coordinador | Portal web | MOCK-027 | CU-009 |
| Sustitución de bajas urgentes | Coordinador | Portal web | MOCK-002 | CU-012, CU-013, CU-015 |
| Seguimiento de confirmaciones | Coordinador | Portal web | MOCK-011 | CU-017, CU-018 |
| Publicar aviso en el tablón | Coordinador | Portal web | MOCK-012 | CU-019 |
| Seguimiento de presupuestos | Coordinador | Portal web | MOCK-013 | CU-022, CU-025 |
| Elaborar presupuesto | Coordinador | Portal web | MOCK-003 | CU-021, CU-022 |
| Exportar a contabilidad | Coordinador | Portal web | MOCK-028 | CU-025 |
| Catálogo de personal | Coordinador | Portal web | MOCK-009 | CU-001, CU-003 |
| Cuadro de disponibilidad | Coordinador | Portal web | MOCK-029 | CU-003 |
| Ficha del trabajador | Coordinador | Portal web | MOCK-024 | CU-001, CU-003 |
| Validar habilidades | Coordinador | Portal web | MOCK-010 | CU-002 |
| Usuarios y permisos | Coordinador | Portal web | MOCK-022 | CU-030 |
| Historial de actividad | Coordinador | Portal web | MOCK-030 | CU-032 |
| Estado del sistema | Coordinador | Portal web | MOCK-031 | CU-033 |
| Panel de la hermandad | Hermandad | Portal web | MOCK-019 | CU-028 |
| Solicitar un servicio | Hermandad | Portal web | MOCK-005 | CU-027 |
| Revisar presupuesto | Hermandad | Portal web | MOCK-020 | CU-023 |
| Personal del servicio | Hermandad | Portal web | MOCK-021 | CU-024, CU-028 |
| Historial de servicios | Hermandad | Portal web | MOCK-032 | CU-029 |
| Mis turnos en el ordenador | Trabajador | Portal web | MOCK-033 | CU-016, CU-017, CU-011, CU-014 |
| Cuadrante del servicio en grande | Trabajador | Portal web | MOCK-034 | CU-016 |
| Disponibilidad, avisos y perfil | Trabajador | Portal web | MOCK-035 | CU-004, CU-020, CU-005 |
| Acceso y mis turnos | Trabajador | App móvil | MOCK-006, MOCK-004 | CU-031, CU-016 |
| Detalle del servicio y baja | Trabajador | App móvil | MOCK-014, MOCK-016 | CU-016, CU-017, CU-011 |
| Sustitución urgente y disponibilidad | Trabajador | App móvil | MOCK-017, MOCK-015 | CU-014, CU-004 |
| Tablón de avisos y perfil | Trabajador | App móvil | MOCK-025, MOCK-018 | CU-020, CU-005, CU-002 |
| Hoy y bajas urgentes | Coordinador | App móvil | MOCK-036 | CU-018, CU-012, CU-013, CU-015 |
| Cuadrantes y más | Coordinador | App móvil | MOCK-037 | CU-016, CU-018, CU-019, CU-002 |
| Administración en el móvil | Coordinador | App móvil | MOCK-038 | CU-032, CU-033, CU-030 |
| Solicitudes y personal | Hermandad | App móvil | MOCK-039 | CU-028, CU-024 |
| Presupuestos y nueva solicitud | Hermandad | App móvil | MOCK-040 | CU-023, CU-027 |
