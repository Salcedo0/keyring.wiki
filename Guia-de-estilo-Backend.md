# Guía de estilo de programación (Back-end)

Guía de estilo propia del equipo para el proyecto Nest.js de KeyRing (opción i del entregable). El
formato (espacios, comillas, largo de línea) no se discute a mano: lo aplica **Prettier** (sección 3).
Esta guía cubre lo que Prettier no puede decidir: idioma, nombres, orden y comentarios.

El objetivo es uno: que cualquier persona del equipo pueda abrir cualquier archivo del back,
entenderlo en minutos y cambiarlo sin miedo.

---

## 1. Idioma

- Todo lo que escribimos va **en español**: variables, funciones, clases, archivos, rutas,
  comentarios, mensajes de error y commits.
- **Sin tildes ni eñes en identificadores ni nombres de archivo** (`contrasena`, `direccion`,
  `Transaccion`). En los mensajes que ve el usuario sí van todas las tildes
  (`'La transacción no existe'`).
- Se queda como lo define la herramienta: los decoradores y clases de Nest y TypeORM
  (`@Controller`, `@Injectable`, `Repository`), y los sufijos de Nest en los nombres de clase y de
  archivo (`Module`, `Controller`, `Service`, `Dto`, `.entity`).
- Nunca se mezclan idiomas: si el método se llama `buscarParaIngreso`, su comentario también está en
  español.

---

## 2. Nombres

| Elemento | Formato | Ejemplo |
| --- | --- | --- |
| Carpeta de módulo | plural, minúsculas | `propiedades/`, `transacciones/` |
| Archivo | `recurso.pieza.ts`, minúsculas con guiones | `propiedades.service.ts`, `guardar-propiedad.dto.ts` |
| Entidad (clase) | singular, PascalCase | `Propiedad`, `Contrato` |
| Módulo, controlador, servicio | plural + sufijo de Nest | `PropiedadesModule`, `PropiedadesController`, `PropiedadesService` |
| DTO de entrada | `Guardar` + recurso + `Dto` | `GuardarContratoDto` (sirve para crear y para actualizar) |
| DTO de filtros | `Filtro` + recursos + `Dto` | `FiltroContratosDto` |
| Lista de valores fijos | MAYÚSCULAS, `as const` | `ESTADOS_CONTRATO = ['ACTIVO', …] as const` |
| Tipo derivado de esa lista | PascalCase, singular | `type EstadoContrato = (typeof ESTADOS_CONTRATO)[number]` |
| Función, variable, columna | camelCase | `fechaInicio`, `listarEntreFechas` |
| Booleano | empieza por `es`, `esta`, `tiene`, `hay` | `hayAdmin`, `esPublica` |
| Decorador propio | PascalCase en español | `@Publica()`, `@SoloAdmin()`, `@UsuarioActual()` |
| Ruta de la API | sustantivo en plural, minúsculas con guiones | `/propiedades/:id`, `/transacciones/resumen-por-categoria` |

### Verbos de los métodos

Siempre el mismo verbo para la misma acción, en todos los servicios:

| Verbo | Qué hace | Respuesta HTTP |
| --- | --- | --- |
| `listar` | Varios registros, con filtros | `200` |
| `buscar` | Uno por id; si no existe lanza `NotFoundException` | `200` / `404` |
| `crear` | Inserta | `201` |
| `actualizar` | Reemplaza los datos | `200` |
| `eliminar` | Borra | `204` |
| `validar` (privado) | Reglas de negocio que necesitan la base de datos | `400` / `409` |

En los controladores, cada método se llama igual que el método del servicio que llama.

---

## 3. Formato con Prettier

La configuración está en `backend/.prettierrc.json`:

```json
{ "semi": false, "singleQuote": true, "printWidth": 100 }
```

- 2 espacios, comillas simples, sin punto y coma, máximo 100 caracteres por línea (la misma
  configuración del frontend).
- El `.editorconfig` de la raíz fija UTF-8, fin de línea LF y salto de línea al final del archivo.
- Antes de subir cambios se ejecuta:

```bash
cd backend
npm run format
```

- En VS Code: instalar la extensión **Prettier – Code formatter** y activar *Format On Save*. Así
  el archivo queda con el formato del equipo cada vez que se guarda.

### Imports

Primero los paquetes externos, una línea en blanco y después los archivos del proyecto. Los imports
propios terminan en `.js` (el proyecto usa módulos ES) y los que solo traen tipos usan `import type`:

```ts
import { Injectable, NotFoundException } from '@nestjs/common'
import { InjectRepository } from '@nestjs/typeorm'
import { Repository } from 'typeorm'

import { PropiedadesService } from '../propiedades/propiedades.service.js'
import type { GuardarContratoDto } from './dto/guardar-contrato.dto.js'
import { Contrato } from './entities/contrato.entity.js'
```

---

## 4. Orden dentro de cada archivo

Siempre el mismo orden, para encontrar todo rápido:

| Archivo | Orden |
| --- | --- |
| `*.entity.ts` | 1. listas de valores fijos y sus tipos · 2. `@Entity()` y sus `@Check` · 3. `id` · 4. datos · 5. llave foránea y su relación |
| `*.dto.ts` | Los campos en el mismo orden que la entidad, cada uno con sus decoradores de validación encima |
| `*.service.ts` | 1. tipos de respuesta y funciones puras · 2. la clase: constructor, métodos públicos (`listar`, `buscar`, `crear`, `actualizar`, `eliminar`) y al final los privados |
| `*.controller.ts` | `@Get()`, rutas fijas (`'resumen-por-categoria'`) **antes** de `':id'`, y después `@Post`, `@Put`, `@Delete` |
| `*.module.ts` | `imports`, `controllers`, `providers`, `exports` |

---

## 5. Comentarios

- **En español, siempre.**
- Explican el **porqué**, no el qué. El qué ya lo dice el código.
- Los métodos públicos cuyo nombre no lo dice todo llevan una línea `/** … */`.
- **No se deja código comentado** (para eso está git) ni `TODO` sueltos.

```ts
// Mal: repite lo que el código ya dice.
// busca el usuario por id
const usuario = await this.usuariosService.buscarPorId(contenido.sub)

// Bien: explica una decisión que no es obvia.
// Un token sigue siendo válido hasta que vence, aunque el ADMIN haya eliminado la cuenta.
const usuario = await this.usuariosService.buscarPorId(contenido.sub)
```

---

## 6. Tipos

- TypeScript en modo estricto. **Nada de `any`.**
- Los métodos públicos de los servicios declaran lo que devuelven (`Promise<ContratoRespuesta>`).
- Los valores fijos (roles, estados, tipos) son listas `as const` con su tipo derivado, nunca textos
  sueltos repetidos en varios archivos.

---

## 7. Git

- **Commits en español**, en imperativo y con prefijo: `feat:`, `fix:`, `docs:`, `refactor:`,
  `style:`, `chore:`. Ejemplo: `fix: responder 401 si la cuenta del token ya no existe`.
- Un commit, un cambio.
- **Solo personas del equipo figuran como autores.** No se agregan herramientas de IA como
  contribuidoras ni coautoras.
- Nunca se suben `.env`, `node_modules`, `dist` ni `database.sqlite` (ya están en `.gitignore`).

---

Las reglas de cómo se programa (capas, validación, seguridad, errores) están en
[Reglas de programación (Back-end)](Reglas-de-programacion-Backend). La guía del frontend está en
[Guía de estilo](Guia-de-estilo).
