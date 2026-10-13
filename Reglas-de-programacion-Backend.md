# Reglas de programación (Back-end)

Reglas del proyecto Nest.js, divididas por categorías. Las generales, las del frontend y las de Git están en [[Reglas de programación|Reglas-de-programacion]].

Si un PR no sigue estas reglas, el arquitecto lo devuelve con el enlace a la regla.

## Módulos
1. Un módulo por recurso, con `entities/`, `dto/`, `*.service.ts`, `*.controller.ts` y `*.module.ts`.
2. `app.module.ts` solo conecta módulos; no tiene controladores ni servicios propios. `GET /api` lo responde el `HomeModule`, público, solo para comprobar que la API está corriendo.

## Controladores
1. Reciben, llaman al servicio y responden. Sin lógica.
2. Las rutas están protegidas por defecto; las públicas llevan `@Publica()` y las de administración `@SoloAdmin()`.

## Servicios
1. Tienen toda la regla de negocio y lanzan las excepciones de Nest con mensajes en español.
2. Propiedades, contratos, transacciones y tablero filtran siempre por el dueño: un recurso de otro propietario responde 404, igual que uno que no existe.
3. Los cálculos que muestra el front (totales, utilidad, conteos por categoría o por rol) se hacen aquí, nunca en el cliente.

## DTO y entidades
1. Todo cuerpo y todo filtro se validan con un DTO (`class-validator`); un campo de más responde 400.
2. Las reglas que se pueden expresar en SQL se repiten en la entidad con `@Check` o `unique`.

## Base de datos y migraciones
1. El esquema solo cambia con migraciones: `synchronize` está apagado y la API aplica sola las migraciones pendientes al arrancar (`migrationsRun`).
2. Para cambiar el esquema: se edita la entidad, se corre `npm run migration:generate -- src/migrations/NombreDelCambio` y se hace commit de la migración generada. `npm run migration:revert` deshace la última.
3. Una migración ya subida no se edita: se crea otra.
4. La configuración de la base está una sola vez, en `src/data-source.ts`.

## Seguridad
1. Las contraseñas se guardan con bcrypt; ninguna respuesta incluye el hash.
2. El token JWT firma solo el id y el rol; el secreto vive en `JWT_SECRETO` y nunca en el código.
3. CORS solo acepta el origen del front (`CORS_ORIGIN`).

## Variables de entorno
1. Toda variable que use el código está declarada en `backend/.env.example` (y en el `.env.example` de la raíz, si la usa el despliegue), con un valor de ejemplo sin secretos reales.

## Calidad
1. `npm run lint` (Oxlint) y `npm run build` pasan sin errores antes de abrir un PR.

## Datos de demostración
1. Solo se crean con `npm run demo`, que pasa por los servicios de la API (se aplican todas las reglas). Nunca en el frontend ni al arrancar.