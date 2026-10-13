# Entregable 2

Elementos 1 y 2 del Entregable 1 Parte 2: el diagrama de clases del dominio y los diagramas de arquitectura.

Todos los diagramas están hechos en draw.io con la notación de las diapositivas del curso: marcos Cliente / Servidor, proyectos en azul, paquetes, módulos en gris, clases/archivos en blanco, flechas naranja de petición/respuesta y flechas negras de comunicación. Las fuentes editables (`.drawio`) están en esta wiki, en `images/entregable-2/`, y se abren en <https://app.diagrams.net>.

## 1. Diagrama de clases

![Diagrama de clases](images/entregable-2/diagrama-clases.png)

El dominio tiene **cuatro clases** y **cuatro relaciones**. En la base de datos cada relación es una llave foránea:

| Relación | Llave foránea | Al eliminar el "uno" |
| --- | --- | --- |
| `Usuario` 1 — 0..* `Propiedad` | `propiedad.usuarioId` | Se eliminan sus propiedades (`ON DELETE CASCADE`) |
| `Propiedad` 1 — 0..* `Contrato` | `contrato.propiedadId` | `ON DELETE CASCADE` |
| `Propiedad` 1 — 0..* `Transaccion` | `transaccion.propiedadId` | `ON DELETE CASCADE` |
| `Contrato` 0..1 — 0..* `Transaccion` | `transaccion.contratoId` (puede ser `null`) | La transacción se conserva, sin contrato (`ON DELETE SET NULL`) |

La API no deja eliminar una propiedad que ya tiene contratos o transacciones (responde `409`), así que la cascada solo actúa cuando el ADMIN elimina a un usuario.

Notas del modelo:

- **Las categorías no son una clase:** son una lista fija en el back (`CATEGORIAS`, en `transaccion.entity.ts`) y cada transacción guarda el nombre de su categoría. De ingreso: arriendo corta estancia, canon de arriendo, depósito y otros ingresos. De gasto: administración, mantenimiento, servicios públicos, comisión plataforma, aseo, e impuestos y predial. La categoría debe corresponder al tipo de la transacción.
- **El inquilino no es una clase:** sus datos (`inquilinoNombre`, `inquilinoDocumento`, `inquilinoCorreo`, `inquilinoTelefono`) son columnas del contrato. Así el modelo queda en cuatro clases (decisión D8 en [[Decisiones]]).
- Enumeraciones: `Rol` (ADMIN, PROPIETARIO), `TipoPropiedad` (APARTAMENTO, CASA, LOFT, ESTUDIO, LOCAL), `Modalidad` (CORTA, FIJA, AMBAS), `TipoContrato` (CORTA, FIJA), `EstadoContrato` (ACTIVO, PENDIENTE, FINALIZADO, CANCELADO) y `TipoTransaccion` (INGRESO, GASTO). La base de datos las revisa con `CHECK`.
- Las fechas se guardan como texto `AAAA-MM-DD` para que la zona horaria nunca cambie el día, y el dinero en pesos enteros.
- La contraseña nunca se guarda: solo su hash (`contrasenaHash`, bcrypt), que no sale en ninguna respuesta de la API.

## 2. Diagramas de arquitectura

### 2.1 Diagrama simplificado: cómo se conectan Front y Back y cómo los clientes consumen la aplicación

![Arquitectura general](images/entregable-2/arquitectura-general.png)

El navegador descarga la SPA (Vue) desde el contenedor de nginx (puerto 80). Desde ahí, los servicios de `src/services` llaman a la API REST (Nest, puerto 3000) con axios y envían el token JWT en cada petición. La API revisa el token con un guard global y lee y escribe en SQLite con TypeORM. La base vive en un volumen de Docker para no perderse al reconstruir.

### 2.2 Diagrama de arquitectura del Front-end (SPA)

![Arquitectura del front-end](images/entregable-2/arquitectura-frontend.png)

- **Relación cliente–servidor:** la SPA corre completa en el navegador; el único contacto con el servidor es `services/http.ts`, que agrega el token JWT y traduce los errores a español. Si el back responde 401, se cierra la sesión y se vuelve al login.
- **Capas:**
  - **`router/`**: las rutas y las guardias de sesión y de rol (`meta.soloAdmin`).
  - **`views/` (VM / V)**: una página por ruta; piden los datos y guardan el estado de la página.
  - **`components/` (V)**: piezas reutilizables (layout, tabla, gráficos, mapa, formularios). Reciben `props` y emiten eventos; nunca llaman a la API.
  - **`composables/` (VM)**: la sesión (`useSesion`) y la carga de datos con sus cuatro estados (`useConsulta`). No hay store: los datos vienen del back y la sesión se guarda en `localStorage`.
  - **`dtos/`, `interfaces/`, `utils/` (M)**: la forma de lo que se envía y se recibe, y funciones auxiliares (formato de pesos y fechas, validaciones, etiquetas de los enums).
  - **`services/` (M)**: un servicio por recurso; son los únicos que conocen las rutas de la API.

### 2.3 Diagrama de arquitectura del Back-end (API REST)

![Arquitectura del back-end](images/entregable-2/arquitectura-backend.png)

- **Relación cliente–servidor:** la API no guarda estado entre peticiones; cada petición trae su token JWT y el guard global lo valida antes de llegar al controlador. Las rutas públicas (login y registro) llevan `@Publica()` y las de administración `@SoloAdmin()`.
- **Capas:**
  - **`main.ts`, `app.module.ts` y `entorno.ts`**: arrancan la API, cargan el `.env` y configuran CORS, la validación, TypeORM, el JWT y el guard global.
  - **Un módulo por recurso** (`autenticacion`, `usuarios`, `propiedades`, `contratos`, `transacciones`, `tablero`, `reporte`): controller (sin lógica) → service (reglas de negocio y cálculos) → repositorio de TypeORM → entidad. Los DTO validan con `class-validator` lo que llega: un campo de más responde 400.
  - **`comun/`**: el guard de autenticación, los decoradores `@Publica()`, `@SoloAdmin()` y `@UsuarioActual()`, y las validaciones de fechas.
  - **Base de datos**: SQLite con cuatro tablas (`usuario`, `propiedad`, `contrato`, `transaccion`). TypeORM crea las tablas a partir de las entidades.
- **Seguridad de los datos:** cada servicio filtra por el dueño; un recurso de otro propietario responde 404, igual que uno que no existe.

## Enlaces

- GitHub: https://github.com/Salcedo0/keyring
- GCP: http://IP_DE_LA_VM
