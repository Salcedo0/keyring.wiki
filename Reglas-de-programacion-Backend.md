# Reglas de programación (Back-end)

Las reglas esenciales para programar el proyecto Nest.js de KeyRing, divididas por categorías. El
estilo (idioma, nombres, formato) está en [Guía de estilo (Back-end)](Guia-de-estilo-Backend).

Si una regla choca con "hacerlo más elegante", gana la regla.

---

## 1. Principios

1. **KISS: lo más simple que funcione.** Antes de agregar una abstracción, una librería o un patrón,
   pregúntate si un `if` o una función corta resuelven el problema.
2. **Nada de funciones vacías ni código "por si acaso".** Cada ruta existe porque el front la usa.
3. **Legible antes que ingenioso.** Nada de trucos de una línea que haya que descifrar.
4. **Coherencia total.** Si ya existe una manera de hacer algo en el proyecto, se reutiliza.

---

## 2. Arquitectura y capas

Toda petición sigue el mismo camino:

```
petición  ──►  AutenticacionGuard  ──►  controller  ──►  service  ──►  repositorio (TypeORM)  ──►  SQLite
              (token y rol)            (DTO valida)    (reglas)
```

| Regla | Por qué |
| --- | --- |
| **Un módulo por recurso**, siempre con las mismas piezas: `entities/`, `dto/`, `service`, `controller`, `module` | Cualquiera sabe dónde buscar |
| **El controlador no tiene lógica**: recibe, llama a un método del servicio y responde | La lógica queda en un solo lugar |
| **El servicio tiene toda la lógica** y es el único que usa el repositorio de TypeORM | Las reglas de negocio no se repiten |
| Un módulo usa a otro **solo a través de su servicio exportado** (ej. `PropiedadesService.buscar` para revisar que la propiedad sea del usuario) | Las reglas del otro módulo se respetan |
| **Sin capas genéricas** (`BaseService`, repositorios propios, "helpers" de todo) | KISS: Nest y TypeORM ya dan lo necesario |
| Lo que comparten todos los módulos va en `comun/` (guard, decoradores, validaciones) | No se copia en cada módulo |

---

## 3. Modelo y base de datos

- **El dominio tiene cuatro clases**: `Usuario`, `Propiedad`, `Contrato` y `Transaccion`. Una
  clase nueva se discute con el equipo antes de crearla (decisión D8 en [Decisiones](Decisiones)).
- Los valores fijos (roles, estados, tipos, categorías) son listas `as const` en la entidad, y la
  base de datos los revisa con `@Check`. No se crea una tabla para una lista que no cambia.
- **Fechas como texto `AAAA-MM-DD`**, nunca con hora: así la zona horaria no cambia el día (D5).
- **Dinero en pesos enteros** (`integer`), sin decimales.
- Cada relación `@ManyToOne` dice qué pasa al borrar: `CASCADE` o `SET NULL`.
- La contraseña nunca se guarda: solo su hash, en una columna con `select: false`.
- **No hay datos de ejemplo.** Al arrancar solo se crea el primer ADMIN, con los datos del `.env`.

---

## 4. Validación de lo que llega

- **Todo cuerpo y todo filtro pasa por un DTO** con `class-validator`. No hay `@Body() datos: any`.
- La validación global (`main.ts`) usa `whitelist` y `forbidNonWhitelisted`: un campo que no está en
  el DTO se rechaza con `400`.
- Los filtros que llegan en la URL se convierten con `@Type(() => Number)` antes de validarlos.
- Las reglas que necesitan la base de datos (ej. "el contrato es de la misma propiedad") van en un
  método privado `validar()` del servicio.
- El back **nunca confía en el front**: aunque el formulario ya validó, el back valida de nuevo.

---

## 5. Seguridad y autenticación

- **Todas las rutas están protegidas por defecto** con el guard global (`APP_GUARD`). Solo el login
  y el registro llevan `@Publica()`.
- Las rutas de administración llevan `@SoloAdmin()`. El rol se lee de la base de datos en cada
  petición, no del token.
- El usuario se obtiene con `@UsuarioActual()`, nunca de un parámetro que mande el front.
- **Cada servicio filtra por dueño.** Un recurso de otro usuario responde `404`, igual que si no
  existiera, para no revelar qué ids existen.
- El login responde el mismo mensaje si el correo no existe o si la contraseña es incorrecta.
- CORS solo acepta las direcciones del front que estén en `CORS_ORIGIN`.
- Los secretos (`JWT_SECRETO`, datos del primer ADMIN) van en el `.env`. **La API no arranca si
  falta `JWT_SECRETO`.** El `.env` nunca se sube; se sube `.env.example` con valores de ejemplo.

El detalle de cada decisión del login está en [Autenticación](Autenticacion).

---

## 6. Errores

- Los errores se lanzan con las excepciones de Nest y **un mensaje en español** que diga qué pasó.
- Siempre el mismo código para el mismo caso:

| Código | Excepción | Cuándo |
| --- | --- | --- |
| `400` | `BadRequestException` / DTO | Datos inválidos o una regla de negocio rota |
| `401` | `UnauthorizedException` | Sin token, token vencido o cuenta eliminada |
| `403` | `ForbiddenException` | Un PROPIETARIO en una ruta de ADMIN |
| `404` | `NotFoundException` | No existe o es de otro usuario |
| `409` | `ConflictException` | Choca con datos existentes (correo repetido, propiedad con historial) |

- **Un error del usuario nunca debe terminar en `500`.** Si aparece un `500`, es un error de
  programación y se corrige.

---

## 7. Respuestas de la API

- La API responde **exactamente** lo que dice el [Contrato de la API](Contrato-de-la-API). Si una
  respuesta cambia, se actualiza primero el contrato.
- Las respuestas no incluyen objetos relacionados completos: llevan solo lo que el front muestra
  (ej. `propiedadNombre`).
- **Los cálculos de negocio los hace el back** (totales, utilidad, resumen por categoría, conteo por
  rol). El front solo los muestra.

---

## 8. Funciones

- **Tipos explícitos**: toda función y método declara el tipo de sus parámetros y de su retorno.
  Nada de `any`.
- **Cortas**: como guía, menos de 25 líneas. Si crece, se divide en funciones con buen nombre.
- **Una tarea** por función. Si para describirla hace falta la palabra "y", son dos.
- **Máximo 3 parámetros**; si hacen falta más, se recibe un objeto.
- **Retorno temprano** en vez de `if` anidados. Nunca más de 2 niveles de anidación.

---

## 9. Configuración

- Toda configuración que cambie entre equipos o servidores va en variables de entorno, leídas al
  arrancar (`entorno.ts`). Nada de direcciones, claves ni puertos escritos en el código.
- Una variable obligatoria se lee con `variableObligatoria()`, que detiene el arranque con un mensaje
  claro si falta.

---

## 10. Antes de subir un cambio

- [ ] El código compila: `npm run build`.
- [ ] Se formateó: `npm run format`.
- [ ] Toda función nueva declara su tipo de retorno.
- [ ] Se probó la ruta cambiada, incluidos sus errores (`400`, `404`, `409`…).
- [ ] Todo el código y los comentarios nuevos están en español.
- [ ] Si cambió una ruta o una respuesta, se actualizó el [Contrato de la API](Contrato-de-la-API).
- [ ] Si se tomó una decisión que alguien podría preguntar "¿por qué así?", se anotó en
  [Decisiones](Decisiones).
