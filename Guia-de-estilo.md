# Guía de estilo

Formato y nombres del **frontend** (Vue 3 + TypeScript). La guía del backend está en [[Guía de estilo (Back-end)|Guia-de-estilo-Backend]].

El formato no se discute: lo decide Prettier. Antes de abrir un PR, en `frontend/`:

```bash
npm run format   # Prettier reescribe el formato
npm run build    # revisa los tipos y compila
```

## Prettier

Configuración en `frontend/.prettierrc.json`: 2 espacios, comillas simples, sin punto y coma y 100 caracteres por línea. El `.editorconfig` de la raíz fija UTF-8, fin de línea LF y salto de línea al final del archivo.

## Nombres

| Elemento | Formato | Ejemplo |
| --- | --- | --- |
| Vista | PascalCase + `View` | `ContratosView.vue` |
| Componente | PascalCase | `TablaDatos.vue` |
| Servicio | PascalCase + `Service` | `ContratoService.ts` |
| Tipos de lo que llega del back | archivo PascalCase + `Interface` | `ContratoInterface.ts` |
| Datos que se envían al back | `Guardar…DTO` | `GuardarContratoDTO.ts` |
| Composable | `use` + PascalCase | `useConsulta.ts` |
| Función y variable | camelCase | `cargarContratos` |
| Constante | MAYÚSCULAS | `COLUMNAS` |
| Booleano | empieza por `es`, `esta`, `tiene` o `hay` | `esAdmin` |

El código va en español, sin tildes ni eñes en los identificadores (`contrasena`). Los textos que ve el usuario sí llevan tildes.

Para acciones iguales, el mismo verbo: `obtener…` pide datos al back; `crear…`, `actualizar…` y `eliminar…` escriben; `cargar…` es una vista que pide datos y actualiza su estado; `guardar…` es un formulario que decide si crea o actualiza.
