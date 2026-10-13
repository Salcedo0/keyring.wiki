# Entregable

Elementos del Entregable 1 Parte 1, actualizados a la aplicación FullStack. Los diagramas detallados del Entregable 1 Parte 2 están en [[Entregable 2|Entregable-2]].

## 1. Logo

![KeyRing](https://raw.githubusercontent.com/Salcedo0/keyring/main/frontend/src/assets/img/keyring-logo.png)

El logo combina una llave y una casa: el llavero (*keyring*) del propietario. El lema, *propiedades en equilibrio*, se refiere al balance entre los ingresos y los gastos de cada inmueble.

## 2. Modelo verbal

**Qué es.** Una aplicación web para propietarios de inmuebles en arriendo. Cada propietario registra sus propiedades (con su ubicación en el mapa), los contratos con sus inquilinos y cada ingreso o gasto, clasificado en una categoría fija (canon, corta estancia, administración, mantenimiento…). Con eso ve su utilidad por mes y por propiedad, sus gastos por categoría y sus contratos activos.

**Alcance.** Frontend SPA (Vue 3 + TypeScript) que consume una API REST propia (Nest.js + TypeORM + SQLite). La sesión usa un token JWT. Los datos viven en la base del backend; el frontend solo guarda la sesión. Todo se despliega con Docker en una máquina virtual de Google Cloud. Fuera de alcance en esta entrega: notificaciones, pagos en línea y aplicación móvil.

**Actores.**
- **Propietario:** crea su cuenta, gestiona sus propiedades, contratos y transacciones, y consulta su dashboard. Solo ve sus propios datos.
- **Administrador:** gestiona las cuentas de usuario y consulta el reporte global del negocio (propiedades, contratos activos y utilidad de cada propietario).

**Beneficio.** Reúne en un solo lugar la operación y la rentabilidad de cada inmueble, que hoy suele estar repartida entre plataformas de reserva, contratos en papel y hojas de cálculo.

## 3. Diagrama de clases

El diagrama de clases del dominio (4 clases: Usuario, Propiedad, Contrato, Transaccion) está en [[Entregable 2|Entregable-2]], con el detalle de las enumeraciones y las reglas del modelo.

## 4. Diagrama de arquitectura

```mermaid
flowchart LR
  subgraph NAV["Navegador · SPA Vue 3"]
    V["Vistas"] --> C["Componentes"]
    V --> S["Servicios"]
    S --> H["http.ts (axios + token)"]
  end
  subgraph VM["VM de GCP · docker compose"]
    N["frontend: nginx, puerto 80"]
    subgraph API["backend: Nest.js, puerto 3000"]
      G["Guard JWT"] --> CT["Controladores"] --> SV["Servicios"] --> R["Repositorios TypeORM"]
    end
    DB[("SQLite en el volumen /data")]
  end
  N -- "entrega la SPA" --> V
  H -- "HTTP/JSON en /api" --> G
  R --> DB
```

- **Cliente–servidor.** nginx solo entrega los archivos de la SPA y devuelve `index.html` para cualquier ruta del router. Desde ahí el navegador le habla directo a la API: JSON por HTTP, con el token en el encabezado `Authorization`.
- **Despliegue.** Dos contenedores con `docker compose`; la base vive en un volumen para no perderse al reconstruir.
- El detalle por separado —diagrama simplificado, capas del Front-end y capas del Back-end— está en [[Entregable 2|Entregable-2]].

## 5. Correcciones del Entregable 1

Lo que el docente observó en el E1P1 y cómo quedó en esta entrega:

| Observación | Estado | Evidencia |
| --- | --- | --- |
| `seed.ts` y `storage.ts` dentro de `services/` | Corregido | `services/` solo contiene la capa que habla con la API (`PropiedadService.ts`, `http.ts`, …) |
| Siembra con bandera versionada (`SEED_FLAG`) | Corregido | El front no siembra datos; todo sale de la base del back |
| JSDoc redundante (`@param`/`@returns` que repiten la firma) | Corregido | Comentarios `/** … */` de una línea (ver [[Guía de estilo|Guia-de-estilo]]) |
| `generateId` con tres caminos | No aplica | Los ids los genera la base (autoincremental) |

Las observaciones hechas en la sustentación se agregan a esta misma tabla con su evidencia.

## Enlaces

- GitHub: https://github.com/Salcedo0/keyring
- GCP: http://IP_DE_LA_VM
