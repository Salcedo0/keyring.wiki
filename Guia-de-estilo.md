# Guía de estilo

Formato y nombres del **frontend** (Vue 3 + TypeScript). La guía del backend está en [[Guía de estilo (Back-end)|Guia-de-estilo-Backend]].

El formato no se discute: lo decide Prettier. Antes de abrir un PR, en `frontend/`:

```bash
npm run format   # Prettier reescribe el formato
npm run lint     # Oxlint revisa errores comunes
npm run build    # revisa los tipos y compila
```

## Prettier

Configuración en `frontend/.prettierrc.json`: 2 espacios, comillas simples, con punto y coma (`"semi": true`) y 100 caracteres por línea. El `.editorconfig` de la raíz fija UTF-8, fin de línea LF y salto de línea al final del archivo.

## Lint

`npm run lint` corre **Oxlint** sobre `src/` (archivos `.ts` y `.vue`) con sus reglas por defecto. Debe terminar sin errores antes de abrir un PR. No se desactivan reglas en bloque.

## Nombres

| Elemento | Formato | Ejemplo |
| --- | --- | --- |
| Vista | PascalCase + `View` | `ContratosView.vue` |
| Componente | PascalCase | `TablaDatos.vue` |
| Servicio | clase PascalCase + `Service` con métodos `static async`, en `XService.ts` | `ContratoService.obtenerContratos()` |
| Tipos de lo que llega del back | `interface`; la principal se llama igual que el archivo | `ContratoInterface` en `ContratoInterface.ts` |
| Datos que se envían al back | `type` (no `interface`) en `src/dtos/` | `GuardarContratoDTO`, `IngresoDTO` |
| Composable | `use` + PascalCase | `useConsulta.ts` |
| Función y variable | camelCase | `cargarContratos` |
| Constante | MAYÚSCULAS | `COLUMNAS` |
| Booleano | empieza por `es`, `esta`, `tiene` o `hay` | `esAdmin` |

Los tipos auxiliares conservan su nombre: `TipoContrato`, `EstadoContrato`, `FiltrosContratos`, `Opcion`, `Columna`, `Sesion`…

El código va en español, sin tildes ni eñes en los identificadores (`contrasena`). Los textos que ve el usuario sí llevan tildes.

Para acciones iguales, el mismo verbo: `obtener…` pide datos al back; `crear…`, `actualizar…` y `eliminar…` escriben; `cargar…` es una vista que pide datos y actualiza su estado; `guardar…` es un formulario que decide si crea o actualiza.

## Orden dentro de un componente

Siempre el mismo orden en el `<script setup lang="ts">`, para encontrar todo rápido: 1. `import` · 2. `props`, `emits` y `defineModel` · 3. estado (`ref`, `reactive`, `useConsulta`) · 4. `computed` · 5. funciones · 6. `onMounted` y `watch`.

## Comentarios

- En español, siempre. Explican el **porqué**, no el qué.
- Cada método de un servicio y cada función exportada de `utils/` lleva **un comentario `/** … */` de una línea** que dice qué hace. **Sin `@param` ni `@returns`**: el tipo y el nombre ya los dice la firma.
- No se deja código comentado ni `TODO` sueltos.

```ts
export class ContratoService {
  /** Lista los contratos. Los filtros en null no se envían (el back devuelve todos). */
  static async obtenerContratos(filtros?: Partial<FiltrosContratos>): Promise<ContratoInterface[]> {
```

## Estilos

- Tailwind. Los colores de la marca se definen una sola vez en `assets/css/principal.css`, con nombres que dicen para qué sirven: `marca`, `tinta`, `fondo`, `ingreso`, `gasto`. **Prohibido escribir colores sueltos** (`#A35A44`) en los componentes.
- Los gráficos usan los mismos colores desde `utils/paleta.ts` (Chart.js no lee las clases de Tailwind).
- Las clases que se repiten tienen nombre propio en `principal.css`: `tarjeta`, `boton-primario`, `boton-secundario`, `campo`, `etiqueta`.
- Títulos con Fraunces y texto con Figtree. El logo siempre se muestra con el componente `LogoKeyRing`.
