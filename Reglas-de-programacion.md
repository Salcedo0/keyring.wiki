# Reglas de programación

Reglas generales, del **frontend** (Vue 3) y de Git. Las reglas del backend están en [[Reglas de programación (Back-end)|Reglas-de-programacion-Backend]].

Si un PR no sigue estas reglas, el arquitecto lo devuelve con el enlace a la regla.

## Generales
1. Toda función y método declara el tipo de sus parámetros y de su retorno. Nada de `any`.
2. Funciones cortas, con una sola tarea y retorno temprano.
3. Comentarios solo para explicar un porqué. No se deja código comentado.
4. Toda variable de entorno está en el `.env.example`; el `.env` real nunca se sube.
5. `npm run lint` y `npm run build` pasan sin errores antes de abrir un PR.

## Frontend (Vue 3)

**Rutas**
1. Toda ruta apunta a una vista de `src/views/`.
2. Las páginas internas exigen sesión y las de administración llevan `meta.soloAdmin`. Esa protección vive en el guard del router, no en las vistas.

**Vistas**
1. Toda vista es un SFC con `<script setup lang="ts">`.
2. Las vistas que listan datos los piden con `useConsulta` y muestran los cuatro estados: cargando, error, vacío y con datos.
3. Crear y editar usan la misma vista de formulario: si la ruta trae `id`, edita.

**Componentes**
1. Reciben datos por `props` y avisan con eventos. Nunca llaman a la API.
2. Los cálculos van en un `computed` con nombre, no en el `template`.

**Servicios**
1. Cada recurso tiene su clase `XService` en `XService.ts`, con métodos `static async` (`PropiedadService.obtenerPropiedades()`). Cada método hace una sola petición y devuelve datos tipados. Si se pasa como callback, se envuelve: `useConsulta(() => PropiedadService.obtenerPropiedades(), [])`.
2. Solo los servicios conocen las rutas de la API. Solo `http.ts` conoce la dirección del servidor, el token y la traducción de errores.

**Interfaces y DTO**
1. Lo que llega del back son `interface` en `src/interfaces/`. La principal de cada archivo se llama igual que el archivo: `PropiedadInterface` en `PropiedadInterface.ts`. Los tipos auxiliares conservan su nombre (`TipoPropiedad`, `FiltrosContratos`).
2. Lo que se envía al back son `type` en `src/dtos/` (`GuardarPropiedadDTO`, `IngresoDTO`).

**Datos**
1. El frontend no inventa datos: nada de semillas ni listas de negocio escritas a mano. Solo los textos de los enums viven en `utils/etiquetas.ts`.
2. `localStorage` solo guarda la sesión.

## Git
1. Una rama por issue y un PR revisado por el arquitecto; nada entra directo a `main`.
2. Commits en español, en imperativo y con prefijo: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`.
3. Un commit, un cambio.
