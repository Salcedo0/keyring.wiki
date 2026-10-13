# KeyRing · Propiedades en equilibrio

**KeyRing** es un dashboard para propietarios de inmuebles en arriendo, de corta estancia (tipo Airbnb) y de contrato fijo. Cada propietario registra sus propiedades, contratos, ingresos y gastos, y ve el desempeño de su negocio con indicadores, tablas filtrables, gráficos y un mapa. Valores en pesos colombianos.

Es una aplicación FullStack: un frontend SPA en Vue 3 que consume una API REST en Nest.js con base de datos SQLite, empaquetados con Docker para desplegarse en Google Cloud.

**Curso:** Ingeniería de Software para Aplicaciones Web (EAFIT) — Entregable 1, partes 1 y 2.

## Integrantes

| Integrante | Rol |
| --- | --- |
| Juan Andrés Salcedo | Arquitecto |
| Emmanuel Hernández | Backend y despliegue |
| Paula Arroyave | Frontend y datos de demostración |

## Entregable 1 — Parte 1 (Front-end SPA)

- [[Entregable]] — logo, modelo verbal, diagrama de clases, diagrama de arquitectura y correcciones del E1.
- [[Guía de estilo|Guia-de-estilo]] — formato del código y nombres del frontend.
- [[Reglas de programación|Reglas-de-programacion]] — reglas por categoría del frontend.

## Entregable 1 — Parte 2 (FullStack)

- [[Entregable 2|Entregable-2]] — diagrama de clases y los tres diagramas de arquitectura (simplificado, Front-end y Back-end).
- [[Guía de estilo (Back-end)|Guia-de-estilo-Backend]] — idioma, nombres, formato y orden del proyecto Nest.js.
- [[Reglas de programación (Back-end)|Reglas-de-programacion-Backend]] — reglas por categoría del proyecto Nest.js.
- [[FullStack]] — pantallazos de las secciones más importantes de la aplicación.

## Documentación técnica

- [[Arquitectura del Back-end|Arquitectura-del-Backend]] — cómo se corre la API, su estructura, el login y las reglas de negocio.
- [[Autenticación|Autenticacion]] — el login paso a paso frente a la guía de Nest, y por qué se agregó cada cosa.
- [[Contrato de la API|Contrato-de-la-API]] — endpoints, filtros, cuerpos, respuestas y errores.
- [[Decisiones]] — cada decisión importante: qué, por qué y qué se descartó.

## Enlaces

- Repositorio: https://github.com/Salcedo0/keyring
- Aplicación desplegada (GCP): http://34.121.178.26
