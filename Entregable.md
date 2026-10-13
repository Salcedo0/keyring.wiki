# Entregable

Elementos del Entregable 1 Parte 1, actualizados a la aplicación FullStack. Los diagramas detallados del Entregable 1 Parte 2 están en [[Entregable 2|Entregable-2]].

Todos los diagramas están hechos en draw.io con la notación de las diapositivas del curso. Las fuentes editables (`.drawio`) están en esta wiki, en `images/entregable-2/`, y se abren en <https://app.diagrams.net>.

## 1. Logo

![KeyRing](images/logo/keyring-logo.png)

El logo combina una llave y una casa: el llavero (*keyring*) del propietario. El lema, *propiedades en equilibrio*, se refiere al balance entre los ingresos y los gastos de cada inmueble.

## 2. Modelo verbal

**Qué es.** Una aplicación web para propietarios de inmuebles en arriendo. Cada propietario registra sus propiedades (con su ubicación en el mapa), los contratos con sus inquilinos y cada ingreso o gasto, clasificado en una categoría de una lista fija (canon, corta estancia, administración, mantenimiento…). Con eso ve su utilidad por mes y por propiedad, sus gastos por categoría y sus contratos activos.

**Alcance.** Frontend SPA (Vue 3 + TypeScript) que consume una API REST propia (Nest.js + TypeORM + SQLite). La sesión usa un token JWT. Los datos viven en la base del backend; el frontend solo guarda la sesión. Todo se empaqueta con Docker para desplegarse en una máquina virtual de Google Cloud. Fuera de alcance en esta entrega: notificaciones, pagos en línea y aplicación móvil.

**Actores.**

| Actor | Qué hace |
| --- | --- |
| **Propietario** | Crea su cuenta, gestiona sus propiedades, contratos y transacciones, y consulta su dashboard. Solo ve sus propios datos. |
| **Administrador** | Tiene dos páginas propias: **Usuarios** (las cuentas y su rol) y **Reporte global** (propiedades, contratos activos, ingresos, gastos y utilidad de cada propietario). |

**Beneficio.** Reúne en un solo lugar la operación y la rentabilidad de cada inmueble, que hoy suele estar repartida entre plataformas de reserva, contratos en papel y hojas de cálculo.

## 3. Diagrama de clases

![Diagrama de clases](images/entregable-2/diagrama-clases.png)

El dominio tiene **cuatro clases**: `Usuario`, `Propiedad`, `Contrato` y `Transaccion`. Cada propietario tiene sus propiedades; cada propiedad, sus contratos y sus transacciones; y una transacción puede venir de un contrato (por ejemplo, el canon) o no (por ejemplo, el aseo). Las relaciones, las enumeraciones y las reglas del modelo están explicadas en [[Entregable 2|Entregable-2]].

## 4. Diagrama de arquitectura (Front-end SPA)

![Arquitectura del front-end](images/entregable-2/arquitectura-frontend.png)

- **Cliente–servidor.** El navegador pide la aplicación y el servidor (nginx, en un contenedor) responde con los archivos de la SPA. Desde ahí todo corre en el navegador: el router cambia de vista sin recargar la página, y los servicios piden a la API REST solo los datos, con el token en el encabezado `Authorization`.
- **Capas.** `router/` lleva cada dirección a una vista y protege las páginas internas (sesión) y las de administración (rol). `views/` tiene una vista por página; `components/` las piezas reutilizables (tablas, gráficos, mapa, formularios), que nunca llaman a la API; `composables/` la sesión y la carga de datos; `services/` es la única capa que habla con la API; `dtos/`, `interfaces/` y `utils/` tienen los tipos y las funciones auxiliares.
- **Despliegue.** Dos contenedores con `docker compose`: el front con nginx en el puerto 80 y la API en el puerto 3000. La base vive en un volumen para no perderse al reconstruir.
- El diagrama simplificado (cómo se conectan front y back) y el del Back-end están en [[Entregable 2|Entregable-2]].

## 5. Correcciones del Entregable 1

Lo que el docente observó en el E1P1 y cómo quedó en esta entrega:

| Observación | Estado | Evidencia |
| --- | --- | --- |
| `seed.ts` y `storage.ts` dentro de `services/` | Corregido | `services/` solo contiene la capa que habla con la API: un servicio por recurso y `http.ts` |
| Siembra con bandera versionada (`SEED_FLAG`) | Corregido | El front no siembra datos; todo sale de la base del back |
| JSDoc redundante (`@param`/`@returns` que repiten la firma) | Corregido | Comentarios `/** … */` de una línea que dicen qué hace la función; no queda ningún `@param` ni `@returns` en el código (ver [Guía de estilo](Guia-de-estilo)) |
| `generateId` con tres caminos | No aplica | Los ids los genera la base (autoincremental); el front ya no genera ids |
| Elementos del *store* que ya no aplican | No aplica | No hay Pinia ni stores de datos; el navegador solo guarda la sesión (`utils/almacenSesion.ts`) |

## Enlaces

- GitHub: https://github.com/Salcedo0/keyring
- GCP: http://IP_DE_LA_VM
