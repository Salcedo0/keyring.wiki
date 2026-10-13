# Guía de estilo (Back-end)

Formato y convenciones del **backend** (Nest.js + TypeORM). La guía del frontend está en [[Guía de estilo|Guia-de-estilo]].

El formato no se discute: lo decide Prettier. Antes de abrir un PR, en `backend/`:

```bash
npm run format   # Prettier reescribe el formato
npm run build    # revisa los tipos y compila
```

## Prettier

Configuración en `backend/.prettierrc.json`: 2 espacios, comillas simples, sin punto y coma y 100 caracteres por línea (la misma del frontend). El `.editorconfig` de la raíz fija UTF-8, fin de línea LF y salto de línea al final del archivo.

## Nombres

| Elemento | Formato | Ejemplo |
| --- | --- | --- |
| Archivos de Nest | kebab-case con su sufijo | `contratos.service.ts`, `guardar-contrato.dto.ts` |
| Módulo | PascalCase + `Module`, en `*.module.ts` | `TransaccionesModule` |
| Controlador | PascalCase + `Controller`, en `*.controller.ts` | `ContratosController` |
| Servicio | PascalCase + `Service`, en `*.service.ts` | `ContratosService` |
| Entidad | PascalCase, en `entities/*.entity.ts` | `Propiedad` |
| DTO | PascalCase + `Dto`, en `dto/*.dto.ts` | `GuardarContratoDto` |
| Migración | PascalCase + timestamp, en `migrations/` | `Inicial1729000000000` |
| Métodos y variables | camelCase | `buscarPorUsuario` |
| Constante | MAYÚSCULAS | `CATEGORIAS_INGRESO` |

El código va en español, sin tildes ni eñes en los identificadores (`contrasena`). Los mensajes de error que llegan al usuario sí llevan tildes.

## Estructura

Un módulo por recurso, cada uno con `entities/`, `dto/`, `*.service.ts`, `*.controller.ts` y `*.module.ts`. Lo compartido (guard, decoradores, utilidades) vive en `comun/`. `app.module.ts` solo conecta módulos.

## Variables de entorno

Toda variable que use el código aparece en `backend/.env.example` con un valor de ejemplo. El `.env` real nunca se sube al repositorio.
