# Guía de estilo (Back-end)

Formato y convenciones del **backend** (Nest.js + TypeORM). La guía del frontend está en [[Guía de estilo|Guia-de-estilo]].

El formato no se discute: lo decide Prettier. Antes de abrir un PR, en `backend/`:

```bash
npm run format   # Prettier reescribe el formato
npm run lint     # Oxlint revisa errores comunes
npm run build    # revisa los tipos y compila
```

## Prettier

Configuración en `backend/.prettierrc.json`: 2 espacios, comillas simples, con punto y coma (`"semi": true`) y 100 caracteres por línea (la misma del frontend). El `.editorconfig` de la raíz fija UTF-8, fin de línea LF y salto de línea al final del archivo.

## Nombres

| Elemento | Formato | Ejemplo |
| --- | --- | --- |
| Archivos de Nest | kebab-case con su sufijo | `contratos.service.ts`, `guardar-contrato.dto.ts` |
| Módulo | PascalCase + `Module`, en `*.module.ts` | `TransaccionesModule` |
| Controlador | PascalCase + `Controller`, en `*.controller.ts` | `ContratosController` |
| Servicio | PascalCase + `Service`, en `*.service.ts` | `ContratosService` |
| Entidad | PascalCase, en `entities/*.entity.ts` | `Propiedad` |
| DTO | PascalCase + `Dto`, en `dto/*.dto.ts` | `GuardarContratoDto` |
| Métodos y variables | camelCase | `buscarPorUsuario` |
| Constante | MAYÚSCULAS | `CATEGORIAS` |
| Migración | la genera el CLI: `<timestamp>-Nombre.ts` en `src/migrations/`, clase `Nombre<timestamp>` | `1791874734927-Inicial.ts` |
| Script suelto | minúsculas, en la raíz de `src/` | `demo.ts`, `data-source.ts` |

El código va en español, sin tildes ni eñes en los identificadores (`contrasena`). Los mensajes de error que llegan al usuario sí llevan tildes.

## Estructura

Un módulo por recurso, cada uno con `entities/`, `dto/`, `*.service.ts`, `*.controller.ts` y `*.module.ts`. Lo compartido (guard, decoradores, utilidades) vive en `comun/`. `app.module.ts` solo conecta módulos. La configuración de la base está una sola vez en `data-source.ts` (la usan la API y el CLI de migraciones); las migraciones viven en `migrations/`.

## Variables de entorno

Toda variable que use el código aparece con un valor de ejemplo en `backend/.env.example` (desarrollo, incluye los `DEMO_*` del script de demo) y, si la usa el despliegue, en el `.env.example` de la raíz (Docker). El `.env` real nunca se sube al repositorio.