# Entregable 2

Elementos 1 y 2 del Entregable 1 Parte 2: el diagrama de clases del dominio y los diagramas de arquitectura.

## 1. Diagrama de clases

```mermaid
classDiagram
  direction LR
  class Usuario {
    id: number
    nombre: string
    correo: string
    contrasenaHash: string
    rol: Rol
  }
  class Propiedad {
    id: number
    nombre: string
    direccion: string
    ciudad: string
    tipo: TipoPropiedad
    modalidad: Modalidad
    latitud: number
    longitud: number
  }
  class Contrato {
    id: number
    inquilino: Inquilino
    tipo: TipoContrato
    fechaInicio: string
    fechaFin: string
    valor: number
    estado: EstadoContrato
  }
  class Transaccion {
    id: number
    tipo: TipoTransaccion
    categoria: CategoriaTransaccion
    monto: number
    fecha: string
    descripcion: string
  }
  Propiedad "*" --> "1" Usuario : dueño
  Contrato "*" --> "1" Propiedad : propiedad
  Transaccion "*" --> "1" Propiedad : propiedad
  Transaccion "*" --> "0..1" Contrato : contrato
```

- Cuatro clases de dominio, una de ellas el usuario. Las flechas van en el sentido en que se navega en el código: cada propiedad conoce a su dueño, cada contrato a su propiedad, y cada transacción a su propiedad y, si aplica, a su contrato.
- En la base, cada relación es una llave foránea: `propiedad.usuarioId`, `contrato.propiedadId`, `transaccion.propiedadId` y `transaccion.contratoId` (opcional). Al borrar un usuario se borran en cascada sus propiedades, contratos y transacciones; al borrar un contrato, sus transacciones quedan con `contratoId` vacío (`ON DELETE SET NULL`).
- `Inquilino` (nombre, documento, correo, teléfono) no es una tabla: sus datos se guardan como columnas del contrato.
- Enumeraciones: `Rol` (ADMIN, PROPIETARIO), `TipoPropiedad` (APARTAMENTO, CASA, LOFT, ESTUDIO, LOCAL), `Modalidad` (CORTA, FIJA, AMBAS), `TipoContrato` (CORTA, FIJA), `EstadoContrato` (ACTIVO, PENDIENTE, FINALIZADO, CANCELADO), `TipoTransaccion` (INGRESO, GASTO) y `CategoriaTransaccion` (de ingreso: ARRIENDO_CORTA, CANON, DEPOSITO, OTROS_INGRESOS; de gasto: ADMINISTRACION, MANTENIMIENTO, SERVICIOS_PUBLICOS, COMISION_PLATAFORMA, ASEO, IMPUESTOS). La categoría debe corresponder al tipo de la transacción.
- Las fechas se guardan como texto `AAAA-MM-DD` y el dinero en pesos enteros.

## 2. Diagramas de arquitectura

### 2.1 Diagrama simplificado: cómo se conectan Front y Back y cómo los clientes consumen la aplicación

```mermaid
flowchart LR
  U["Cliente: navegador del usuario"] -- "1. abre la aplicación (puerto 80)" --> N["nginx: entrega la SPA"]
  N -- "2. archivos estáticos (HTML, JS, CSS)" --> U
  U -- "3. HTTP/JSON a /api (puerto 3000, token en Authorization)" --> A["API REST Nest.js"]
  A -- "4. consultas SQL" --> D[("SQLite")]
```

El navegador descarga una sola vez la SPA desde nginx; desde ahí, la SPA habla directamente con la API REST. Ninguna página se recarga: el router de Vue cambia de vista y pide a la API solo los datos.

### 2.2 Diagrama de arquitectura del Front-end (SPA)

```mermaid
flowchart LR
  subgraph CLI["Cliente: navegador"]
    subgraph SPA["SPA Vue 3"]
      R["Router<br>guard de sesión y rol"]
      V["Vistas<br>una por página"]
      C["Componentes<br>reciben props, emiten eventos"]
      CO["Composables<br>useConsulta, useSesion"]
      S["Servicios<br>una petición por función"]
      H["http.ts<br>axios, token, errores en español"]
      UT["utils<br>funciones puras y etiquetas"]
    end
  end
  R --> V
  V --> C
  V --> CO
  CO --> S
  V --> S
  C -.-> UT
  V -.-> UT
  S --> H
  H -- "HTTP/JSON" --> API["Servidor: API REST"]
```

- **Relación cliente–servidor:** la SPA corre completa en el navegador; el único contacto con el servidor es `http.ts`, que agrega el token JWT y traduce los errores. Si el back responde 401, se cierra la sesión y se vuelve al login.
- **Capas:** el router protege las rutas (`meta.soloAdmin`); las vistas piden datos y guardan el estado de la página; los componentes nunca llaman a la API; los composables concentran la lógica repetida (consultas con sus cuatro estados y la sesión); los servicios son la única capa que conoce las rutas de la API; `utils` solo transforma datos.

### 2.3 Diagrama de arquitectura del Back-end (API REST)

```mermaid
flowchart LR
  CLI["Cliente: SPA en el navegador"] -- "HTTP/JSON a /api" --> G
  subgraph SRV["Servidor: API Nest.js"]
    G["Guard JWT global<br>@Publica y @SoloAdmin"]
    CT["Controladores<br>reciben y responden"]
    DTO["DTO<br>validación class-validator"]
    SV["Servicios<br>reglas de negocio y cálculos"]
    RP["Repositorios TypeORM"]
    G --> CT --> DTO --> SV --> RP
  end
  RP --> DB[("SQLite en el volumen /data")]
  MG["Migraciones TypeORM<br>se aplican al arrancar"] --> DB
```

- **Relación cliente–servidor:** la API es stateless; cada petición trae su token JWT y el guard global lo valida antes de llegar al controlador. Las rutas públicas llevan `@Publica()` y las de administración `@SoloAdmin()`.
- **Capas:** controladores (sin lógica) → DTO que validan lo que llega (un campo de más responde 400) → servicios con toda la regla de negocio (cada consulta filtra por el dueño: un recurso ajeno responde 404) → repositorios TypeORM → SQLite. Las reglas que se pueden expresar en SQL se repiten como `CHECK` o `UNIQUE` en la entidad.
- **Esquema:** cambia solo por migraciones (`synchronize` apagado); las migraciones pendientes se aplican solas al arrancar.
- **Módulos:** uno por recurso (`usuarios`, `propiedades`, `contratos`, `transacciones`, `tablero`, `autenticacion`, `reporte`) más `home` (`GET /api`).

## Enlaces

- GitHub: https://github.com/Salcedo0/keyring
- GCP: http://IP_DE_LA_VM
