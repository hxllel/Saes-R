# SAES-R

Sistema de Administración Escolar inspirado en el SAES del IPN (ESCOM). Es una aplicación web *full stack* que gestiona el ciclo académico completo de una escuela: inscripciones, horarios, calificaciones, kárdex, Exámenes a Título de Suficiencia (ETS), evaluación docente, avisos y un asistente conversacional. Cuenta con tres perfiles de usuario: **Alumno**, **Profesor** y **Administrador**.

---

## Tabla de contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Arquitectura](#arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Módulos](#módulos)
  - [Autenticación y sesión](#autenticación-y-sesión)
  - [Módulo Alumno](#módulo-alumno)
  - [Módulo Profesor](#módulo-profesor)
  - [Módulo Administrador](#módulo-administrador)
  - [Módulos compartidos](#módulos-compartidos)
- [Base de datos](#base-de-datos)
- [API REST](#api-rest)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Variables de entorno](#variables-de-entorno)
- [Scripts disponibles](#scripts-disponibles)

---

## Características

- **Control de acceso por roles** (alumno, profesor, administrador) con sesiones del lado del servidor y rutas protegidas en el frontend.
- **Recuperación de contraseña por correo** mediante token enviado con Nodemailer.
- **Reinscripción en línea**: armado de horario en borrador, validación de créditos, cupo y traslapes, y cita de reinscripción asignada por el administrador.
- **Kárdex e historial académico**, consulta de calificaciones por periodo y materias reprobadas.
- **Gestión de ETS**: grupos de ETS, inscripción, carga de comprobante de pago, validación por el administrador y registro de calificaciones por el profesor.
- **Situaciones especiales**: alumnos desfasados o en dictamen, con autorización de periodos y créditos extra.
- **Registro de calificaciones** por parciales (1.er, 2.º y 3.er parcial) y extraordinario, con ventanas de captura controladas por fechas.
- **Pase de lista** y reportes de grupo exportables a **Excel** (ExcelJS) y a **HTML imprimible / PDF**.
- **Evaluación docente** y **reseñas de profesores** con calificación por estrellas.
- **Avisos / noticias** con imagen, dirigidos a alumnos, profesores o a todos, y con fecha de vencimiento.
- **Calendario académico**: el administrador define las fechas de parciales, evaluación, ETS, reinscripción y cierre de semestre.
- **Asistente conversacional (chatbot)** para alumnos y profesores, con historial guardado y modo de razonamiento.
- **Mapas curriculares y programas académicos** (PDF) de las carreras ISC, IIA y LCD (plan 2020).
- **Datos médicos** del alumno (tipo de sangre, enfermedades, etc.).
- **Diseño responsivo** con barra lateral adaptada a móvil.

---

## Tecnologías

### Frontend

| Tecnología | Uso |
|---|---|
| [React 19](https://react.dev/) | Biblioteca de UI |
| [Create React App](https://create-react-app.dev/) (`react-scripts` 5) | Entorno de desarrollo y build |
| [React Router DOM 7](https://reactrouter.com/) | Enrutamiento y rutas protegidas |
| [Bootstrap 5](https://getbootstrap.com/) | Estilos y componentes base |
| [React Icons](https://react-icons.github.io/react-icons/) | Iconografía |
| [Axios](https://axios-http.com/) / Fetch API | Peticiones HTTP al backend |
| Testing Library + Jest | Pruebas de componentes |

### Backend

| Tecnología | Uso |
|---|---|
| [Node.js](https://nodejs.org/) + [Express 5](https://expressjs.com/) | Servidor HTTP y API REST |
| [Sequelize 6](https://sequelize.org/) + [mysql2](https://github.com/sidorares/node-mysql2) | ORM y driver de MySQL |
| [Passport](https://www.passportjs.org/) + `passport-local` | Autenticación con usuario y contraseña |
| `express-session`, `cookie-parser`, `connect-flash` | Manejo de sesiones y cookies |
| [bcryptjs](https://github.com/dcodeIO/bcrypt.js) | Hash de contraseñas |
| [Nodemailer](https://nodemailer.com/) | Envío de correos (recuperación de contraseña, notificaciones) |
| [Multer](https://github.com/expressjs/multer) | Carga de imágenes para avisos |
| [ExcelJS](https://github.com/exceljs/exceljs) | Exportación de listas a Excel |
| `cors` | Comunicación entre cliente (puerto 3000) y servidor (puerto 4000) |
| `nodemon`, `concurrently` | Recarga en desarrollo y ejecución simultánea de cliente y servidor |

### Base de datos y servicios externos

- **MySQL**: base de datos relacional `SAES` (scripts en [`BD/`](BD)).
- **Servicio de chatbot**: el frontend consume un servicio externo en `http://localhost:8000/generate/` que **no forma parte de este repositorio**. Sin él, el resto del sistema funciona; solo el chat no responde.

---

## Arquitectura

```
┌──────────────────────┐   HTTP + cookie de sesión   ┌──────────────────────┐      ┌─────────┐
│  Cliente React       │ ──────────────────────────▶ │  API Express         │ ───▶ │  MySQL  │
│  localhost:3000      │ ◀────────────────────────── │  localhost:4000      │      │  SAES   │
└──────────┬───────────┘                             └──────────────────────┘      └─────────┘
           │  POST /generate/
           ▼
┌──────────────────────┐
│ Servicio de chatbot  │  (externo)
│ localhost:8000       │
└──────────────────────┘
```

- El cliente envía las peticiones con `credentials: "include"` para conservar la sesión de Passport.
- El servidor valida la sesión y el rol con los middlewares `requireAuth` / `requireRole` ([server/middleware/auth.js](server/middleware/auth.js)).
- El frontend envuelve las vistas en `ProtectedRoute` ([src/components/common/ProtectedRoute.jsx](src/components/common/ProtectedRoute.jsx)) y obtiene al usuario con el hook `useAuth`.

---

## Estructura del proyecto

```
Saes-R/
├── BD/                         # Scripts SQL (esquema + datos de prueba)
├── public/
│   └── docs/                   # Mapas curriculares y programas académicos (PDF/PNG)
├── server/
│   ├── app.js                  # Punto de entrada del backend
│   ├── config/passport.js      # Estrategia local de Passport
│   ├── middleware/auth.js      # requireAuth / requireRole
│   ├── model/modelo.js         # Conexión Sequelize y todos los modelos
│   ├── models/                 # Modelos auxiliares (Carrera, UnidadDeAprendizaje)
│   └── routes/
│       ├── rutaMain.js         # Login, logout, verificación de sesión
│       ├── rutaEmails.js       # Recuperación de contraseña
│       ├── rutasAlumno/        # Endpoints del alumno
│       ├── rutasProfesor/      # Endpoints del profesor
│       ├── rutasAdministrador/ # Endpoints del administrador
│       ├── carreraRoutes.js    # /api/carreras
│       ├── uaRoutes.js         # /api/unidades
│       ├── datosMedicosRoutes.js # /api/datos-medicos
│       ├── avisosRoutes.js     # /api/avisos
│       └── api/profesorEvaluaciones.js # /api/profesor
└── src/
    ├── App.js                  # Definición de rutas del frontend
    ├── hooks/                  # useAuth, useAlert
    ├── components/
    │   ├── formulario/         # Login y recuperación de contraseña
    │   ├── alumno/             # Vistas del alumno
    │   ├── profesor/           # Vistas del profesor
    │   ├── admin/              # Vistas del administrador
    │   ├── shared/             # AlertModal, VerAvisos
    │   └── common/             # ProtectedRoute
    └── pages/                  # Carreras, Unidades, Datos médicos, Reglamentos, Errores
```

---

## Módulos

### Autenticación y sesión

| Funcionalidad | Archivos |
|---|---|
| Inicio de sesión con boleta/ID y contraseña; redirección según el rol | `components/formulario/Formulario.jsx`, `server/routes/rutaMain.js`, `server/config/passport.js` |
| Verificación de sesión (`/session/check`) y cierre de sesión (`/logout`) | `server/routes/rutaMain.js`, `hooks/useAuth.js` |
| Recuperación de contraseña: envío, validación de token y cambio | `components/formulario/RecuperarContra.jsx`, `server/routes/rutaEmails.js` |

Las sesiones duran 1 hora y usan cookies `httpOnly`.

### Módulo Alumno

Rutas bajo `/alumno/*` · componentes en [`src/components/alumno`](src/components/alumno) · endpoints en [`server/routes/rutasAlumno/route.js`](server/routes/rutasAlumno/route.js)

| Submódulo | Descripción |
|---|---|
| **Inicio** (`Alumno`) | Panel principal con avisos vigentes y accesos rápidos. |
| **Datos personales** | Consulta y edición de datos personales y foto. |
| **Horarios** | Horario del semestre en curso. |
| **Inscripción / Reinscripción** | Selección de grupos en un horario borrador, validación de créditos disponibles y de la cita de reinscripción, e importación del borrador al horario definitivo. |
| **Kárdex / Historial académico** | Materias aprobadas por semestre, promedio y situación académica. |
| **Consultar calificaciones** | Calificaciones por parcial y finales del periodo. |
| **Materias reprobadas y ETS** | Materias reprobadas, inscripción a grupos de ETS, carga del comprobante de pago e historial de ETS. |
| **Evaluación de profesores** | Encuesta de evaluación docente dentro de la ventana de fechas habilitada. |
| **Reseñas de profesores** | Lista de profesores con su calificación promedio, detalle y reseñas de otros alumnos. |
| **Mapas curriculares** | Mapas y programas académicos de ISC, IIA y LCD 2020. |
| **Asistente (Chat)** | Chatbot con historial persistente. |
| **Conócenos** | Información institucional. |

### Módulo Profesor

Rutas bajo `/profesor/*` · componentes en [`src/components/profesor`](src/components/profesor) · endpoints en [`server/routes/rutasProfesor/ruta.js`](server/routes/rutasProfesor/ruta.js)

| Submódulo | Descripción |
|---|---|
| **Inicio** (`Profesor`) | Panel con avisos y accesos a sus grupos. |
| **Clases impartidas** | Grupos asignados, alumnos inscritos y horario. |
| **Pase de lista** | Registro de asistencias por sesión; exportación de la lista a Excel y a formato imprimible (PDF). |
| **Registrar calificaciones** | Captura por parcial y extraordinario, habilitada según el calendario académico. |
| **ETS** | Grupos de ETS asignados y registro de calificaciones de ETS. |
| **Evaluación docente** | Resultados de las evaluaciones que hicieron sus alumnos. |
| **Información personal** | Consulta y edición de datos y foto. |
| **Asistente (Chat)** | Chatbot para profesores. |

### Módulo Administrador

Rutas bajo `/administrador/*` · componentes en [`src/components/admin`](src/components/admin) · endpoints en [`server/routes/rutasAdministrador/route.js`](server/routes/rutasAdministrador/route.js)

| Submódulo | Descripción |
|---|---|
| **Panel** (`Administrador`) | Estadísticas generales del sistema. |
| **Gestionar alumnos** | Alta, edición y baja de alumnos; consulta de su inscripción; inscripción manual a grupos; datos médicos. |
| **Gestionar profesores** | Alta, edición y baja de profesores. |
| **Gestionar cursos (grupos)** | Alta, edición y baja de grupos y distribución de horarios (día, hora y salón). |
| **Carreras y unidades de aprendizaje** | Catálogos de carreras y de UA (`/api/carreras`, `/api/unidades`). |
| **ETS** | Creación de grupos de ETS, asignación de profesores y validación o rechazo de comprobantes de pago. |
| **Fechas / Generar citas** | Generación de citas de reinscripción por estado académico dentro de un rango de fechas. |
| **Calendario y cierre de semestre** | Definición de las fechas de parciales, extraordinario, evaluación y ETS; cierre del periodo, que pasa las calificaciones al kárdex y a materias reprobadas. |
| **Situaciones especiales** | Alumnos desfasados o en dictamen: autorización de periodos extra, créditos extra y recursamiento. |
| **Publicar noticia** | Avisos con imagen, destinatario (alumno / profesor / todos) y vencimiento. |

### Módulos compartidos

- **Avisos** (`shared/VerAvisos.jsx`, `/api/avisos`): muestra los avisos según el tipo de usuario.
- **AlertModal** y `useAlert`: modales de alerta y confirmación reutilizables.
- **Reglamentos** (`pages/Reglamentos.jsx`): página pública con la normativa escolar.
- **Errores** (`pages/Errores.jsx`): vista para rutas no encontradas o sin permiso.

---

## Base de datos

El esquema y los datos de prueba están en [`BD/`](BD). Los scripts se ejecutan en orden:

| Script | Contenido |
|---|---|
| `01_init.sql` | Crea la base `SAES` y todas sus tablas. |
| `02_usuarios_carreras.sql` | Usuarios (administradores y profesores) y carreras. |
| `03_unidades_aprendizaje.sql` | Unidades de aprendizaje obligatorias y optativas. |
| `04_grupos_horarios.sql` | Grupos y distribución de horarios. |
| `05_alumnos.sql` | Alumnos con datos personales, kárdex y estado académico. |
| `06_ins_semestrea.sql` | Grupos de ETS y datos del semestre. |

`bd.sql` contiene el esquema completo en un solo archivo.

**Tablas principales:** `datos_personales`, `datos_medicos`, `enfermedades`, `estudiante`, `carrera`, `unidad_de_aprendizaje`, `grupo`, `distribucion`, `horario`, `borrador_horario`, `mat_inscritos`, `inscripcion`, `kardex`, `ua_aprobada`, `materia_reprobada`, `ets`, `ets_grupo`, `lista`, `resena`, `contador`, `mensaje_chat`, `avisos`, `fechas_relevantes`.

Los modelos de Sequelize equivalentes están en [`server/model/modelo.js`](server/model/modelo.js).

---

## API REST

El backend corre en `http://localhost:4000`. Resumen de los grupos de endpoints:

| Prefijo / grupo | Ejemplos |
|---|---|
| Sesión | `POST /` (login), `POST /logout`, `GET /session/check` |
| Contraseña | `POST /recuperar-contrasena/enviar-token`, `/validar-token`, `/cambiar-contrasena` |
| Alumno | `GET /Alumno/VerHorarios/:id`, `POST /AgregarBorrador/:id`, `POST /ImportarHorario`, `GET /ObtenerHistorial`, `GET /ObtenerMateriasReprobadas`, `POST /SubirComprobante`, `GET /TiempoReinscripcion` |
| Profesor | `GET /ObtenerCursos/Prof/:id`, `GET /AlumnosInscritosPL/:id`, `POST /GuardarAsistencias/:id`, `POST /RegistrarCalificaciones/:id/:periodo`, `GET /Reportes/Clases/Excel/:id`, `GET /Reportes/Clases/PDF/:id` |
| Administrador | `POST /RegistrarAlumno`, `PUT /EditarProfesor/:id`, `POST /RegistrarCurso`, `POST /AgregarDist/:id`, `POST /CrearGrupoETS`, `POST /Validar/:id`, `POST /GenerarCitas/:edo`, `POST /TerminarSemestre`, `GET /EstadisticasGenerales` |
| Chat | `GET /MensajesChat/:id`, `POST /GuardarMensajeChat`, `PUT /ActualizarMensajeChat/:id` |
| `/api/carreras` | CRUD de carreras |
| `/api/unidades` | CRUD de unidades de aprendizaje |
| `/api/datos-medicos` | Datos médicos y enfermedades del alumno |
| `/api/avisos` | Publicación y consulta de avisos (`/por-objetivo/:objetivo`) |
| `/api/profesor` | Evaluaciones de profesores |

---

## Instalación y ejecución

### Requisitos

- Node.js 18 o superior y npm
- MySQL 8

### Pasos

1. **Clonar el repositorio**

   ```bash
   git clone https://github.com/hxllel/Saes-R.git
   ```

   ```bash
   cd Saes-R
   ```

2. **Instalar dependencias**

   ```bash
   npm install
   ```

3. **Crear la base de datos** ejecutando los scripts en orden:

   ```bash
   for f in BD/0*.sql; do mysql -u root -p < "$f"; done
   ```

4. **Configurar las variables de entorno** en un archivo `.env` en la raíz (ver la siguiente sección).

5. **Levantar cliente y servidor a la vez**

   ```bash
   npm start
   ```

   - Frontend: <http://localhost:3000>
   - Backend: <http://localhost:4000>

6. *(Opcional)* Levantar el servicio de chatbot en `http://localhost:8000` para habilitar el asistente.

---

## Variables de entorno

| Variable | Descripción |
|---|---|
| `SESSION_SECRET` | Secreto para firmar la cookie de sesión |
| `DB_HOST` | Host de MySQL |
| `DB_PORT` | Puerto de MySQL (por defecto `3306`) |
| `DB_NAME` | Nombre de la base de datos (`SAES`) |
| `DB_USER` | Usuario de MySQL |
| `DB_PASSWORD` | Contraseña de MySQL |
| `DB_DIALECT` | `mysql` |
| `EMAIL_USER` | Cuenta de correo que envía las notificaciones |
| `EMAIL_PASSWORD` | Contraseña de aplicación de esa cuenta |
| `NODE_ENV` | `development` o `production` |
| `PORT` | *(Opcional)* Puerto del backend; por defecto `4000` |

> El archivo `.env` contiene credenciales y no debe subirse al repositorio.

---

## Scripts disponibles

| Comando | Acción |
|---|---|
| `npm start` | Ejecuta backend (nodemon) y frontend juntos con `concurrently` |
| `npm run server` | Solo el backend (`nodemon ./server/app.js`) |
| `npm run client` | Solo el frontend (`react-scripts start`) |
| `npm run build` | Build de producción del frontend en `build/` |
| `npm test` | Pruebas con Jest y Testing Library |
