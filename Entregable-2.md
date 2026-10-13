# Entregable 2

En esta página están los elementos 1 y 2 del Entregable 1 Parte 2: el diagrama de clases y los diagramas de arquitectura.

## 1. Diagrama de clases

<a href="https://github.com/user-attachments/assets/8e8b8822-fa97-4d3f-86fe-4e93bc35cd6d"><img width="600" alt="Diagrama de clases" src="https://github.com/user-attachments/assets/8e8b8822-fa97-4d3f-86fe-4e93bc35cd6d" /></a>

El modelo de KeyRing tiene cuatro clases: Usuario, Propiedad, Contrato y Transaccion. Un usuario puede tener varias propiedades, y cada propiedad puede tener varios contratos y varias transacciones. Una transacción puede estar ligada a un contrato o no, por ejemplo un gasto de aseo no viene de ningún contrato.

En la base de datos cada relación es una llave foránea. Si se borra un usuario, se borran también sus propiedades, contratos y transacciones. Si se borra un contrato, sus transacciones no se pierden, solo quedan sin contrato.

Los datos del inquilino (nombre, documento, correo y teléfono) no son una clase aparte, se guardan como columnas del contrato. Las categorías tampoco son una clase: son una lista fija en el back (por ejemplo Canon de arriendo, Depósito, Mantenimiento o Aseo) y cada transacción guarda el nombre de su categoría, que tiene que ser del mismo tipo que la transacción (ingreso o gasto).

Algunos campos solo aceptan ciertos valores, como el rol (ADMIN o PROPIETARIO), el tipo de propiedad, la modalidad, el tipo y el estado del contrato, y el tipo de transacción. Las fechas se guardan como texto en formato AAAA-MM-DD y los valores en pesos, sin decimales.

## 2. Diagramas de arquitectura

### 2.1 Diagrama simplificado

![Arquitectura general](images/entregable-2/arquitectura-general.png)

El usuario entra desde el navegador y nginx le entrega la SPA hecha en Vue. A partir de ahí la aplicación no recarga páginas: cuando necesita datos, los pide a la API REST hecha en Nest, enviando el token de la sesión. La API guarda y consulta la información en una base de datos SQLite usando TypeORM. Las tablas las crean las migraciones, que la API aplica sola al arrancar.

### 2.2 Diagrama de arquitectura del Front-end (SPA)

![Arquitectura del front-end](images/entregable-2/arquitectura-frontend.png)

El front corre completo en el navegador y la única parte que habla con el servidor es http.ts, que agrega el token a cada petición. Si el back responde que la sesión ya no es válida, se cierra la sesión y se vuelve al login.

El proyecto está dividido en capas. El router decide qué vista mostrar y no deja entrar a las páginas internas sin sesión, ni a las de administrador sin ese rol. Las vistas son las páginas y piden los datos que necesitan. Los componentes son piezas reutilizables como la tabla, los gráficos o los filtros, y nunca llaman a la API. Los composables guardan la lógica que se repite, como la sesión y la carga de datos. Los services son clases con métodos estáticos y son los únicos que conocen las rutas de la API. Los dtos y las interfaces definen qué se envía y qué se recibe, y en utils están las funciones de apoyo como el formato de pesos y fechas.

### 2.3 Diagrama de arquitectura del Back-end (API REST)

![Arquitectura del back-end](images/entregable-2/arquitectura-backend.png)

Cada petición que llega a la API trae el token de la sesión, y un guard global lo revisa antes de que llegue al controlador. Las rutas de login y registro son públicas, y las de administración solo las puede usar un ADMIN.

El back tiene un módulo por cada recurso: home (`GET /api`, que dice si la API está corriendo), autenticacion, usuarios, propiedades, contratos, transacciones, tablero y reporte. Dentro de cada módulo, el controller recibe la petición, los DTO validan los datos que llegan y el service tiene las reglas de negocio. Por ejemplo, cada usuario solo puede ver y modificar sus propias propiedades, contratos y transacciones. Los services guardan y consultan la información con TypeORM. Las tablas las crean las migraciones de `src/migrations`, que la API aplica sola al arrancar.

Algunos módulos usan el service de otro: autenticacion usa el de usuarios, tablero usa el de transacciones, contratos y transacciones usan el de propiedades, y reporte usa el de usuarios. En la carpeta comun están el guard, los decoradores y las validaciones que comparten todos los módulos. Fuera de los módulos están `data-source.ts` (la configuración de la base, que comparten la API y el CLI de migraciones) y `demo.ts` (el script `npm run demo`).

## Enlaces

- GitHub: https://github.com/Salcedo0/keyring
- GCP: http://34.121.178.26