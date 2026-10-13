# Entregable 2

Elementos 1 y 2 del Entregable 1 Parte 2: el diagrama de clases del dominio y los diagramas de arquitectura.

## 1. Diagrama de clases

<a href="https://github.com/user-attachments/assets/8e8b8822-fa97-4d3f-86fe-4e93bc35cd6d"><img width="600" alt="Diagrama de clases" src="https://github.com/user-attachments/assets/8e8b8822-fa97-4d3f-86fe-4e93bc35cd6d" /></a>

- Cuatro clases de dominio: `Usuario`, `Propiedad`, `Contrato` y `Transaccion`. Las relaciones se muestran con líneas y su multiplicidad: cada propiedad conoce a su dueño, cada contrato a su propiedad, y cada transacción a su propiedad y, si aplica, a su contrato.
- En la base, cada relación es una llave foránea: `propiedad.usuarioId`, `contrato.propiedadId`, `transaccion.propiedadId` y `transaccion.contratoId` (opcional). Al borrar un usuario se borran en cascada sus propiedades, contratos y transacciones; al borrar un contrato, sus transacciones quedan con `contratoId` vacío (`ON DELETE SET NULL`).
- El inquilino (nombre, documento, correo, teléfono) no es una clase ni una tabla: sus datos se guardan como columnas del contrato (`inquilinoNombre`, `inquilinoDocumento`, `inquilinoCorreo`, `inquilinoTelefono`).
- Valores fijos: `rol` (ADMIN, PROPIETARIO), `tipo` de propiedad (APARTAMENTO, CASA, LOFT, ESTUDIO, LOCAL), `modalidad` (CORTA, FIJA, AMBAS), `tipo` de contrato (CORTA, FIJA), `estado` del contrato (ACTIVO, PENDIENTE, FINALIZADO, CANCELADO) y `tipo` de transacción (INGRESO, GASTO). La base de datos los revisa con `CHECK`.
- La categoría no es una clase: es una lista fija en el back y cada transacción guarda su nombre. De ingreso: Arriendo corta estancia, Canon de arriendo, Depósito y Otros ingresos. De gasto: Administración, Mantenimiento, Servicios públicos, Comisión plataforma, Aseo e Impuestos y predial. La categoría debe corresponder al tipo de la transacción.
- Las fechas se guardan como texto `AAAA-MM-DD` y el dinero en pesos enteros.

## 2. Diagramas de arquitectura

### 2.1 Diagrama simplificado: cómo se conectan Front y Back y cómo los clientes consumen la aplicación

<a href="https://github.com/user-attachments/assets/45a239c1-894c-456e-b468-ec1294c2dc40"><img width="100%" alt="Arquitectura general" src="https://github.com/user-attachments/assets/45a239c1-894c-456e-b468-ec1294c2dc40" /></a>

El navegador descarga una sola vez la SPA desde nginx; desde ahí, la SPA habla directamente con la API REST. Ninguna página se recarga: el router de Vue cambia de vista y pide a la API solo los datos. La API lee y escribe en SQLite con TypeORM.

### 2.2 Diagrama de arquitectura del Front-end (SPA)

<a href="https://github.com/user-attachments/assets/ce7239ac-fab9-4208-bde5-100ab502ce9b"><img width="100%" alt="Arquitectura del front-end" src="https://github.com/user-attachments/assets/ce7239ac-fab9-4208-bde5-100ab502ce9b" /></a>

- **Relación cliente–servidor:** la SPA corre completa en el navegador; el único contacto con el servidor es `http.ts`, que agrega el token JWT y traduce los errores. Si el back responde 401, se cierra la sesión y se vuelve al login.
- **Capas:** el router protege las rutas (sesión y `meta.soloAdmin`); las vistas piden datos y guardan el estado de la página; los componentes nunca llaman a la API; los composables concentran la lógica repetida (la sesión y las consultas con su carga, error y datos); los servicios son la única capa que conoce las rutas de la API; `dtos` e `interfaces` definen lo que se envía y se recibe; `utils` solo transforma datos.

### 2.3 Diagrama de arquitectura del Back-end (API REST)

<a href="https://github.com/user-attachments/assets/27fb299a-a961-4738-891c-a4fd26cf1157"><img width="100%" alt="Arquitectura del back-end" src="https://github.com/user-attachments/assets/27fb299a-a961-4738-891c-a4fd26cf1157" /></a>

- **Relación cliente–servidor:** la API es stateless; cada petición trae su token JWT y el guard global lo valida antes de llegar al controlador. Las rutas públicas llevan `@Publica()` y las de administración `@SoloAdmin()`.
- **Capas:** controladores (sin lógica) → DTO que validan lo que llega (un campo de más responde 400) → servicios con toda la regla de negocio (cada consulta filtra por el dueño: un recurso ajeno responde 404) → repositorios TypeORM → SQLite. Las reglas que se pueden expresar en SQL se repiten como `CHECK` o `UNIQUE` en la entidad.
- **Esquema:** TypeORM crea y ajusta las tablas a partir de las entidades (`synchronize`); no hay migraciones.
- **Módulos:** uno por recurso (`autenticacion`, `usuarios`, `propiedades`, `contratos`, `transacciones` y `tablero`), más `comun/` con el guard, los decoradores y las validaciones. Algunos módulos usan el servicio de otro: autenticación usa usuarios, tablero usa transacciones, y transacciones y contratos usan propiedades.

## Enlaces

- GitHub: https://github.com/Salcedo0/keyring
- GCP: http://IP_DE_LA_VM