# Reglas de programación (Back-end)

Reglas del proyecto Nest.js, divididas por categorías. Las generales, las del frontend y las de Git están en [[Reglas de programación|Reglas-de-programacion]].

Si un PR no sigue estas reglas, el arquitecto lo devuelve con el enlace a la regla.

## Módulos
1. Un módulo por recurso, con `entities/`, `dto/`, `*.service.ts`, `*.controller.ts` y `*.module.ts`.
2. `app.module.ts` solo conecta módulos; no tiene controladores ni servicios propios (salvo el `HomeModule`, que responde `GET /api`).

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

## Migraciones
1. El esquema solo cambia con migraciones (`npm run migration:generate`); `synchronize` está apagado.
2. Una migración ya subida no se edita: se crea otra.

## Seguridad
1. Las contraseñas se guardan con bcrypt; ninguna respuesta incluye el hash.
2. El token JWT firma solo el id y el rol; el secreto vive en `JWT_SECRETO` y nunca en el código.
3. CORS solo acepta el origen del front (`CORS_ORIGIN`).

## Variables de entorno
1. Toda variable que use el código está declarada en `backend/.env.example`, con un valor de ejemplo sin secretos reales.
