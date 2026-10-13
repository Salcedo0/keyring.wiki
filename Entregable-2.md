# Entregable 2

Elementos 1 y 2 del Entregable 1 Parte 2: el diagrama de clases del dominio y los diagramas de arquitectura.

## 1. Diagrama de clases

<img width="709" height="816" alt="image" src="https://github.com/user-attachments/assets/8e8b8822-fa97-4d3f-86fe-4e93bc35cd6d" />

- Cuatro clases de dominio, una de ellas el usuario. Las flechas van en el sentido en que se navega en el código: cada propiedad conoce a su dueño, cada contrato a su propiedad, y cada transacción a su propiedad y, si aplica, a su contrato.
- En la base, cada relación es una llave foránea: `propiedad.usuarioId`, `contrato.propiedadId`, `transaccion.propiedadId` y `transaccion.contratoId` (opcional). Al borrar un usuario se borran en cascada sus propiedades, contratos y transacciones; al borrar un contrato, sus transacciones quedan con `contratoId` vacío (`ON DELETE SET NULL`).
- `Inquilino` (nombre, documento, correo, teléfono) no es una tabla: sus datos se guardan como columnas del contrato.
- Enumeraciones: `Rol` (ADMIN, PROPIETARIO), `TipoPropiedad` (APARTAMENTO, CASA, LOFT, ESTUDIO, LOCAL), `Modalidad` (CORTA, FIJA, AMBAS), `TipoContrato` (CORTA, FIJA), `EstadoContrato` (ACTIVO, PENDIENTE, FINALIZADO, CANCELADO), `TipoTransaccion` (INGRESO, GASTO) y `CategoriaTransaccion` (de ingreso: ARRIENDO_CORTA, CANON, DEPOSITO, OTROS_INGRESOS; de gasto: ADMINISTRACION, MANTENIMIENTO, SERVICIOS_PUBLICOS, COMISION_PLATAFORMA, ASEO, IMPUESTOS). La categoría debe corresponder al tipo de la transacción.
- Las fechas se guardan como texto `AAAA-MM-DD` y el dinero en pesos enteros.

## 2. Diagramas de arquitectura

### 2.1 Diagrama simplificado: cómo se conectan Front y Back y cómo los clientes consumen la aplicación

<img width="1600" height="684" alt="image" src="https://github.com/user-attachments/assets/45a239c1-894c-456e-b468-ec1294c2dc40" />


El navegador descarga una sola vez la SPA desde nginx; desde ahí, la SPA habla directamente con la API REST. Ninguna página se recarga: el router de Vue cambia de vista y pide a la API solo los datos.

### 2.2 Diagrama de arquitectura del Front-end (SPA)

<img width="5080" height="4400" alt="image" src="https://github.com/user-attachments/assets/ebc7a0a3-f2fa-41ca-8c4c-01a0f5dd9f63" />


- **Relación cliente–servidor:** la SPA corre completa en el navegador; el único contacto con el servidor es `http.ts`, que agrega el token JWT y traduce los errores. Si el back responde 401, se cierra la sesión y se vuelve al login.
- **Capas:** el router protege las rutas (`meta.soloAdmin`); las vistas piden datos y guardan el estado de la página; los componentes nunca llaman a la API; los composables concentran la lógica repetida (consultas con sus cuatro estados y la sesión); los servicios son la única capa que conoce las rutas de la API; `utils` solo transforma datos.

### 2.3 Diagrama de arquitectura del Back-end (API REST)

<img width="6080" height="2600" alt="image" src="https://github.com/user-attachments/assets/9eee455f-176f-4176-9940-d9eccc9c37c1" />


- **Relación cliente–servidor:** la API es stateless; cada petición trae su token JWT y el guard global lo valida antes de llegar al controlador. Las rutas públicas llevan `@Publica()` y las de administración `@SoloAdmin()`.
- **Capas:** controladores (sin lógica) → DTO que validan lo que llega (un campo de más responde 400) → servicios con toda la regla de negocio (cada consulta filtra por el dueño: un recurso ajeno responde 404) → repositorios TypeORM → SQLite. Las reglas que se pueden expresar en SQL se repiten como `CHECK` o `UNIQUE` en la entidad.
- **Esquema:** cambia solo por migraciones (`synchronize` apagado); las migraciones pendientes se aplican solas al arrancar.
- **Módulos:** uno por recurso (`usuarios`, `propiedades`, `contratos`, `transacciones`, `tablero`, `autenticacion`, `reporte`) más `home` (`GET /api`).

## Enlaces

- GitHub: https://github.com/Salcedo0/keyring
- GCP: http://IP_DE_LA_VM
