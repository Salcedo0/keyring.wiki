# Entregable

En esta página están los elementos del Entregable 1 Parte 1, actualizados a la aplicación FullStack. Los diagramas del Entregable 1 Parte 2 están en [[Entregable 2|Entregable-2]].

## 1. Logo

![KeyRing](https://raw.githubusercontent.com/Salcedo0/keyring/main/frontend/src/assets/img/keyring-logo.png)

El logo combina una llave y una casa: es el llavero (keyring) del propietario. El lema, propiedades en equilibrio, habla del balance entre los ingresos y los gastos de cada inmueble.

## 2. Modelo verbal

KeyRing es una aplicación web para propietarios de inmuebles en arriendo, tanto de corta estancia como de contrato fijo. Cada propietario registra sus propiedades con su ubicación en el mapa, los contratos con sus inquilinos y cada ingreso o gasto, clasificado en una categoría (canon, corta estancia, administración, mantenimiento, entre otras). Con eso puede ver su utilidad por mes y por propiedad, sus gastos por categoría y sus contratos activos.

El proyecto tiene un frontend hecho en Vue 3 con TypeScript que consume una API REST propia hecha en Nest.js, con TypeORM y una base de datos SQLite. El inicio de sesión funciona con un token JWT. Todos los datos están en la base del backend y el frontend solo guarda la sesión. La aplicación se despliega con Docker en una máquina virtual de Google Cloud. Quedan por fuera de esta entrega las notificaciones, los pagos en línea y una aplicación móvil.

Hay dos actores. El propietario crea su cuenta, maneja sus propiedades, contratos y transacciones, y consulta su dashboard; solo puede ver sus propios datos. El administrador, además, puede ver los usuarios registrados por rol y eliminar cuentas.

El beneficio es tener en un solo lugar la operación y la rentabilidad de cada inmueble, que normalmente está repartida entre plataformas de reservas, contratos en papel y hojas de cálculo.

## 3. Diagrama de clases

<a href="https://github.com/user-attachments/assets/ced5ed61-813c-482a-b5af-68e93e45e6f5"><img width="600" alt="Diagrama de clases" src="https://github.com/user-attachments/assets/ced5ed61-813c-482a-b5af-68e93e45e6f5" /></a>

El modelo tiene cuatro clases: Usuario, Propiedad, Contrato y Transaccion. La explicación completa de las relaciones está en [[Entregable 2|Entregable-2]].

## 4. Diagrama de arquitectura

<a href="https://github.com/user-attachments/assets/dcf896a6-75c4-4a33-bbb1-c3263870e372"><img width="100%" alt="Diagrama de arquitectura del front-end" src="https://github.com/user-attachments/assets/dcf896a6-75c4-4a33-bbb1-c3263870e372" /></a>

El cliente entra desde el navegador y descarga la SPA. Desde ahí, el router decide qué página mostrar y protege las páginas internas y las de administrador. Las vistas usan componentes reutilizables (tablas, gráficos, filtros y mapas) y piden los datos a los services, que son los únicos que hablan con el backend a través de http.ts. Los composables guardan la lógica que se repite, como la sesión, y en dtos e interfaces está la forma de los datos que se envían y se reciben.

Los diagramas del backend y de cómo se conectan las dos partes están en [[Entregable 2|Entregable-2]].

## 5. Correcciones del Entregable 1

Estas son las observaciones del docente en el E1P1 y cómo quedaron en esta entrega:

| Observación | Estado | Cómo quedó |
| --- | --- | --- |
| seed.ts y storage.ts dentro de services | Corregido | En services solo quedan los archivos que hablan con la API |
| Siembra con bandera versionada (SEED_FLAG) | Corregido | El frontend ya no siembra datos, todo sale de la base del backend |
| JSDoc que repetía la firma (@param, @returns) | Corregido | Ahora los comentarios son de una línea y solo explican lo necesario |
| generateId con tres caminos | No aplica | Los ids los genera la base de datos |

Las observaciones de la sustentación se van agregando a esta tabla.

## Enlaces

- GitHub: https://github.com/Salcedo0/keyring
- GCP: http://IP_DE_LA_VM