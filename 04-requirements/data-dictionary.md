# Diccionario de Datos — MY CELL Tecnología · Sistema de Inventario MVP (SRS v1.2)

Modelo de dominio completo: **35 entidades** en 3FN (PostgreSQL).

**Convenciones de clave:** PK = llave primaria · FK = llave foránea · UK = restricción de unicidad. Los campos opcionales se indican en la descripción.

## Índice de tablas por módulo

- **RF-1 · Acceso, usuarios y roles:** `modulo`, `permiso`, `rol`, `rol_permiso`, `usuario`, `usuario_rol`, `usuario_modulo`, `sesion`, `codigo_verificacion`, `aceptacion_aviso`
- **RF-2 · Locales y vendedores:** `local`, `vendedor`
- **RF-3 · Productos y precios:** `categoria`, `producto`, `producto_costo_local`, `historial_precio_margen`
- **RF-4 · Entradas de mercancía e inventario:** `proveedor`, `carga`, `carga_linea`, `movimiento_inventario`
- **RF-5 · Ventas y caja:** `medio_pago`, `venta`, `venta_linea`, `movimiento_caja`, `cierre_caja`
- **RF-6 · Cambios y garantías:** `postventa`
- **RF-7 · Dañados, faltantes e inventario físico:** `danado`, `inventario_fisico`, `inventario_fisico_linea`
- **RF-9 · Notificaciones y bitácora:** `tipo_notificacion`, `notificacion`, `notificacion_destinatario`, `configuracion_smtp`, `tipo_accion`, `bitacora`

---

# RF-1 · Acceso, usuarios y roles

## 1. Tabla: modulo

| Nombre de la tabla: **modulo** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los módulos funcionales del sistema a los que se agrupan los permisos.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_modulo | SMALLINT |  | Identificador único del módulo |
| UK | codigo | VARCHAR | 5 | Código único del módulo (ej. RF-1) |
|  | nombre | VARCHAR | 60 | Nombre del módulo |

**Relaciones**

- **Módulo - Permiso (1:N):** Un módulo agrupa muchos permisos y un permiso pertenece a un solo módulo.
- **Módulo - Usuario (Pivote `usuario_modulo`) (N:M):** Un módulo puede estar habilitado para muchos usuarios y un usuario puede estar habilitado en muchos módulos.

---

## 2. Tabla: permiso

| Nombre de la tabla: **permiso** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los permisos individuales que pueden asignarse a los roles.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_permiso | SMALLINT |  | Identificador único del permiso |
| UK | codigo | VARCHAR | 40 | Código único del permiso |
|  | descripcion | VARCHAR | 120 | Descripción del permiso |
| FK | id_modulo | SMALLINT |  | Módulo al que pertenece el permiso (referencia a `modulo`) |

**Relaciones**

- **Permiso - Módulo (N:1):** Un permiso pertenece a un solo módulo y un módulo agrupa muchos permisos.
- **Permiso - Rol (Pivote `rol_permiso`) (N:M):** Un permiso puede asignarse a muchos roles y un rol puede tener muchos permisos.

**Nota:** Los permisos del módulo con código RF-2 son `locales_vendedores.gestionar` y `vendedores.listar_activos`.

---

## 3. Tabla: rol

| Nombre de la tabla: **rol** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los roles que puede desempeñar un usuario dentro del sistema.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_rol | SMALLINT |  | Identificador único del rol |
| UK | nombre | VARCHAR | 30 | Nombre único del rol |

**Relaciones**

- **Rol - Permiso (Pivote `rol_permiso`) (N:M):** Un rol puede tener muchos permisos y un permiso puede pertenecer a muchos roles.
- **Rol - Usuario (Pivote `usuario_rol`) (1:N):** Un rol puede asignarse a muchos usuarios; cada usuario tiene un único rol.

---

## 4. Tabla: rol_permiso (pivote N:M)

| Nombre de la tabla: **rol_permiso** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad pivote que almacenará los permisos asignados a cada rol.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK, FK | id_rol | SMALLINT |  | Rol al que se asigna el permiso (referencia a `rol`) |
| PK, FK | id_permiso | SMALLINT |  | Permiso asignado al rol (referencia a `permiso`) |

**Relaciones**

- **Rol_Permiso - Rol (N:1):** Cada registro pertenece a un solo rol; un rol puede tener muchos registros.
- **Rol_Permiso - Permiso (N:1):** Cada registro pertenece a un solo permiso; un permiso puede aparecer en muchos registros.

**Nota:** La llave primaria es compuesta (`id_rol`, `id_permiso`), lo que evita asignar dos veces el mismo permiso a un rol.

---

## 5. Tabla: usuario

| Nombre de la tabla: **usuario** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará la información de los usuarios del sistema.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_usuario | BIGINT |  | Identificador único del usuario |
| UK | numero_documento | VARCHAR | 20 | Número de documento de identidad del usuario |
|  | nombres | VARCHAR | 80 | Nombres del usuario |
|  | apellidos | VARCHAR | 80 | Apellidos del usuario |
| UK | email | VARCHAR | 120 | Correo electrónico del usuario |
|  | contrasena_hash | TEXT |  | Contraseña del usuario almacenada como hash |
| FK | id_local | BIGINT |  | Local al que pertenece el usuario como Encargado (opcional, referencia a `local`) |
|  | activo | BOOLEAN |  | Indica si la cuenta está activa (true) o inactiva (false) |
|  | creado_en | TIMESTAMPTZ |  | Fecha y hora de creación del usuario |
| FK | creado_por | BIGINT |  | Usuario que creó el registro (opcional, autorreferencia a `usuario`) |

**Relaciones**

- **Usuario - Rol (Pivote `usuario_rol`) (1:1):** Un usuario tiene un único rol y un rol puede asignarse a muchos usuarios.
- **Usuario - Módulo (Pivote `usuario_modulo`) (N:M):** Un usuario puede estar habilitado en muchos módulos y un módulo puede tener muchos usuarios habilitados; además, un usuario puede haber otorgado muchas habilitaciones (`otorgado_por`).
- **Usuario - Local (N:1, opcional):** Un usuario puede ser Encargado de un local y un local puede tener muchos usuarios.
- **Usuario - Sesión (1:N):** Un usuario puede abrir varias sesiones y una sesión pertenece a un solo usuario.
- **Usuario - Código de verificación (1:N):** Un usuario puede solicitar muchos códigos y un código pertenece a un solo usuario.
- **Usuario - Aceptación de aviso (1:N):** Un usuario puede ser registrado en muchas aceptaciones (`id_usuario_registrado`) y puede registrar muchas (`id_usuario_registrador`).
- **Usuario - Usuario (1:N, autorreferencia):** Un usuario puede haber creado a muchos usuarios (`creado_por`) y cada usuario fue creado por uno solo.
- **Usuario - Operaciones del sistema (1:N):** Un usuario puede registrar o anular cargas, ventas, movimientos de caja, cierres de caja, postventas, dañados e inventarios físicos, cambiar precios y márgenes, recibir notificaciones y generar registros de bitácora.

**Nota:** Cada local tiene como máximo un Encargado activo a la vez (índice único parcial). Existe un solo Dueño Principal.

---

## 6. Tabla: usuario_rol (pivote, 1 rol por usuario)

| Nombre de la tabla: **usuario_rol** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad pivote que almacenará el rol asignado a cada usuario.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK, FK, UK | id_usuario | BIGINT |  | Usuario al que se asigna el rol (referencia a `usuario`) |
| PK, FK | id_rol | SMALLINT |  | Rol asignado al usuario (referencia a `rol`) |
|  | asignado_en | TIMESTAMPTZ |  | Fecha y hora de asignación del rol |

**Relaciones**

- **Usuario_Rol - Usuario (1:1):** Cada usuario tiene un único registro de rol.
- **Usuario_Rol - Rol (N:1):** Cada registro pertenece a un solo rol; un rol puede aparecer en muchos registros.

**Nota:** La restricción UNIQUE sobre `id_usuario` garantiza que un usuario tenga un solo rol.

---

## 7. Tabla: usuario_modulo (pivote N:M · Dueños secundarios)

| Nombre de la tabla: **usuario_modulo** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad pivote que almacenará los módulos en los que un usuario (dueño secundario) está habilitado.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK, FK | id_usuario | BIGINT |  | Usuario habilitado (referencia a `usuario`) |
| PK, FK | id_modulo | SMALLINT |  | Módulo en el que se habilita al usuario (referencia a `modulo`) |
| FK | otorgado_por | BIGINT |  | Usuario que otorgó la habilitación (referencia a `usuario`) |
|  | otorgado_en | TIMESTAMPTZ |  | Fecha y hora en que se otorgó la habilitación |

**Relaciones**

- **Usuario_Módulo - Usuario (N:1):** Cada registro pertenece a un usuario habilitado; un usuario puede tener muchos registros.
- **Usuario_Módulo - Módulo (N:1):** Cada registro pertenece a un módulo; un módulo puede tener muchos registros.
- **Usuario_Módulo - Usuario otorgante (N:1):** Cada registro fue otorgado por un usuario (`otorgado_por`).

---

## 8. Tabla: sesion

| Nombre de la tabla: **sesion** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará las sesiones abiertas por los usuarios en el sistema.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_sesion | UUID |  | Identificador único de la sesión |
| FK | id_usuario | BIGINT |  | Usuario dueño de la sesión (referencia a `usuario`) |
|  | creada_en | TIMESTAMPTZ |  | Fecha y hora de inicio de la sesión |
|  | ultima_actividad | TIMESTAMPTZ |  | Fecha y hora de la última actividad registrada |
|  | expira_en | TIMESTAMPTZ |  | Fecha y hora de expiración de la sesión |
|  | cerrada_en | TIMESTAMPTZ |  | Fecha y hora de cierre de la sesión (opcional) |
|  | motivo_cierre | VARCHAR | 20 | Motivo del cierre de la sesión (opcional) |

**Relaciones**

- **Sesión - Usuario (N:1):** Un usuario puede registrar varias sesiones y una sesión pertenece a un solo usuario.

---

## 9. Tabla: codigo_verificacion

| Nombre de la tabla: **codigo_verificacion** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los códigos de verificación solicitados por los usuarios.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_codigo | BIGINT |  | Identificador único del código de verificación |
| FK | id_usuario | BIGINT |  | Usuario que solicita el código (referencia a `usuario`) |
|  | codigo_hash | TEXT |  | Código de verificación almacenado como hash |
|  | creado_en | TIMESTAMPTZ |  | Fecha y hora de creación del código |
|  | vence_en | TIMESTAMPTZ |  | Fecha y hora de vencimiento del código |
|  | intentos | SMALLINT |  | Número de intentos de verificación realizados |
|  | usado_en | TIMESTAMPTZ |  | Fecha y hora en que se usó el código (opcional) |

**Relaciones**

- **Código de verificación - Usuario (N:1):** Un usuario puede solicitar muchos códigos y un código pertenece a un solo usuario.

---

## 10. Tabla: aceptacion_aviso

| Nombre de la tabla: **aceptacion_aviso** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará la aceptación del aviso (política de tratamiento de datos) de un usuario registrado por otro usuario.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_aceptacion | BIGINT |  | Identificador único de la aceptación |
| FK | id_usuario_registrado | BIGINT |  | Usuario que acepta el aviso (referencia a `usuario`) |
| FK | id_usuario_registrador | BIGINT |  | Usuario que realizó el registro (referencia a `usuario`) |
|  | version_aviso | VARCHAR | 10 | Versión del aviso aceptado |
|  | aceptado_en | TIMESTAMPTZ |  | Fecha y hora de la aceptación |

**Relaciones**

- **Aceptación de aviso - Usuario registrado (N:1):** Un usuario puede tener muchas aceptaciones y cada aceptación pertenece a un usuario registrado.
- **Aceptación de aviso - Usuario registrador (N:1):** Un usuario puede registrar muchas aceptaciones y cada aceptación fue realizada por un usuario registrador.

---

# RF-2 · Locales y vendedores

## 11. Tabla: local

| Nombre de la tabla: **local** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará la información de los locales (puntos de venta) del negocio.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_local | BIGINT |  | Identificador único del local |
| UK | nombre | VARCHAR | 80 | Nombre único del local |
|  | direccion | VARCHAR | 150 | Dirección del local (opcional) |
|  | inicio_conteo_semestral | DATE |  | Fecha de inicio del conteo semestral del local (opcional) |
|  | activo | BOOLEAN |  | Indica si el local está activo (true) o inactivo (false) |
|  | creado_en | TIMESTAMPTZ |  | Fecha y hora de creación del local |

**Relaciones**

- **Local - Vendedor (1:N):** Un local tiene muchos vendedores y un vendedor pertenece a un solo local.
- **Local - Usuario (1:N, opcional) — asignación de Encargado:** Un local puede tener usuarios Encargados asignados y un usuario puede ser Encargado de un solo local.
- **Local - Producto (Pivote `producto_costo_local`) (N:M):** Un local maneja el costo promedio de muchos productos.
- **Local - Operaciones (1:N):** Un local tiene muchas cargas, movimientos de inventario, ventas, movimientos de caja, cierres de caja, dañados e inventarios físicos; además puede asociarse (opcional) a notificaciones y registros de bitácora.

**Nota:** Cada local tiene como máximo un Encargado activo a la vez (regla de negocio).

---

## 12. Tabla: vendedor

| Nombre de la tabla: **vendedor** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los vendedores que atienden en cada local.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_vendedor | BIGINT |  | Identificador único del vendedor |
|  | nombre | VARCHAR | 100 | Nombre del vendedor |
| FK | id_local | BIGINT |  | Local al que pertenece el vendedor (referencia a `local`) |
|  | activo | BOOLEAN |  | Indica si el vendedor está activo (true) o inactivo (false) |
|  | creado_en | TIMESTAMPTZ |  | Fecha y hora de creación del vendedor |

**Relaciones**

- **Vendedor - Local (N:1):** Un vendedor pertenece a un solo local y un local tiene muchos vendedores.
- **Vendedor - Venta (1:N, opcional):** Un vendedor puede estar asociado a muchas ventas y una venta puede tener un vendedor.
- **Vendedor - Dañado (1:N):** Un vendedor puede estar asociado a muchos registros de dañados y cada dañado tiene un vendedor obligatorio.

---

# RF-3 · Productos y precios

## 13. Tabla: categoria

| Nombre de la tabla: **categoria** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará las categorías de productos y su margen de ganancia por defecto.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_categoria | BIGINT |  | Identificador único de la categoría |
| UK | nombre | VARCHAR | 60 | Nombre de la categoría (único sobre el nombre normalizado) |
|  | margen | NUMERIC | 5,2 | Margen de ganancia de la categoría (opcional) |
|  | activa | BOOLEAN |  | Indica si la categoría está activa (true) o inactiva (false) |

**Relaciones**

- **Categoría - Producto (1:N, opcional):** Una categoría clasifica muchos productos y un producto puede pertenecer a una categoría.
- **Categoría - Historial de precio y margen (1:N, opcional):** Una categoría puede tener muchos cambios de margen registrados.

---

## 14. Tabla: producto

| Nombre de la tabla: **producto** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los productos que se compran y se venden en los locales.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_producto | BIGINT |  | Identificador único del producto |
| UK | nombre | VARCHAR | 150 | Nombre del producto (único sobre el nombre normalizado) |
| FK | id_categoria | BIGINT |  | Categoría del producto (opcional, referencia a `categoria`) |
|  | margen | NUMERIC | 5,2 | Margen de ganancia propio del producto (opcional) |
|  | precio_venta | NUMERIC | 12,2 | Precio de venta del producto (opcional) |
|  | stock_minimo | INTEGER |  | Cantidad mínima de existencias antes de alertar |
|  | dias_garantia | INTEGER |  | Días de garantía que ofrece el producto |
|  | activo | BOOLEAN |  | Indica si el producto está activo (true) o inactivo (false) |
|  | creado_en | TIMESTAMPTZ |  | Fecha y hora de creación del producto |

**Relaciones**

- **Producto - Categoría (N:1, opcional):** Un producto puede pertenecer a una categoría y una categoría tiene muchos productos.
- **Producto - Local (Pivote `producto_costo_local`) (N:M):** Un producto tiene un costo promedio en cada local.
- **Producto - Historial de precio y margen (1:N, opcional):** Un producto puede tener muchos cambios de precio o margen.
- **Producto - Carga (Pivote `carga_linea`) (N:M), Producto - Venta (Pivote `venta_linea`) (N:M) y Producto - Inventario físico (Pivote `inventario_fisico_linea`) (N:M).**
- **Producto - Movimiento de inventario (1:N), Producto - Dañado (1:N) y Producto - Postventa (1:N):** Un producto puede aparecer en muchos movimientos, registros de dañados y postventas (como devuelto o entregado).

---

## 15. Tabla: producto_costo_local (pivote N:M)

| Nombre de la tabla: **producto_costo_local** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad pivote que almacenará el costo promedio de cada producto en cada local.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK, FK | id_producto | BIGINT |  | Producto (referencia a `producto`) |
| PK, FK | id_local | BIGINT |  | Local (referencia a `local`) |
|  | costo_promedio | NUMERIC | 12,2 | Costo promedio del producto en el local |
|  | actualizado_en | TIMESTAMPTZ |  | Fecha y hora de la última actualización del costo |

**Relaciones**

- **Producto_Costo_Local - Producto (N:1):** Cada registro pertenece a un producto.
- **Producto_Costo_Local - Local (N:1):** Cada registro pertenece a un local.

**Nota:** La llave primaria es compuesta (`id_producto`, `id_local`): un solo costo promedio por producto y local.

---

## 16. Tabla: historial_precio_margen

| Nombre de la tabla: **historial_precio_margen** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará el historial de cambios de precio y margen de productos y categorías.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_historial | BIGINT |  | Identificador único del registro de historial |
| FK | id_producto | BIGINT |  | Producto modificado (opcional, referencia a `producto`) |
| FK | id_categoria | BIGINT |  | Categoría modificada (opcional, referencia a `categoria`) |
|  | campo | VARCHAR | 10 | Campo que fue modificado |
|  | valor_anterior | NUMERIC | 12,2 | Valor antes del cambio (opcional) |
|  | valor_nuevo | NUMERIC | 12,2 | Valor después del cambio |
| FK | cambiado_por | BIGINT |  | Usuario que realizó el cambio (referencia a `usuario`) |
|  | cambiado_en | TIMESTAMPTZ |  | Fecha y hora del cambio |

**Relaciones**

- **Historial - Producto (N:1, opcional):** Un producto puede tener muchos registros de historial.
- **Historial - Categoría (N:1, opcional):** Una categoría puede tener muchos registros de historial.
- **Historial - Usuario (N:1):** Un usuario puede realizar muchos cambios (`cambiado_por`).

**Nota:** Cada registro apunta a un producto O a una categoría, nunca a ambos.

---

# RF-4 · Entradas de mercancía e inventario

## 17. Tabla: proveedor

| Nombre de la tabla: **proveedor** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los proveedores que entregan mercancía.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_proveedor | BIGINT |  | Identificador único del proveedor |
| UK | nombre | VARCHAR | 120 | Nombre del proveedor (único sobre el nombre normalizado) |
|  | creado_en | TIMESTAMPTZ |  | Fecha y hora de creación del proveedor |

**Relaciones**

- **Proveedor - Carga (1:N, opcional):** Un proveedor entrega muchas cargas y una carga puede tener un proveedor.

---

## 18. Tabla: carga

| Nombre de la tabla: **carga** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará las entradas de mercancía a los locales (cabecera de la carga).

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_carga | BIGINT |  | Identificador único de la carga |
|  | tipo | VARCHAR | 10 | Tipo de carga (por ejemplo, inventario inicial) |
| FK | id_proveedor | BIGINT |  | Proveedor que entrega la mercancía (opcional, referencia a `proveedor`) |
| FK | id_local | BIGINT |  | Local que recibe la mercancía (referencia a `local`) |
|  | numero_documento | VARCHAR | 40 | Número del documento del proveedor (opcional) |
|  | fecha_documento | DATE |  | Fecha del documento del proveedor (opcional) |
|  | registrada_en | TIMESTAMPTZ |  | Fecha y hora de registro de la carga |
| FK | registrada_por | BIGINT |  | Usuario que registró la carga (referencia a `usuario`) |
|  | anulada_en | TIMESTAMPTZ |  | Fecha y hora de anulación (opcional) |
| FK | anulada_por | BIGINT |  | Usuario que anuló la carga (opcional, referencia a `usuario`) |
|  | motivo_anulacion | TEXT |  | Motivo de la anulación (opcional) |

**Relaciones**

- **Carga - Proveedor (N:1, opcional):** Una carga puede tener un proveedor y un proveedor entrega muchas cargas.
- **Carga - Local (N:1):** Un local recibe muchas cargas y cada carga pertenece a un solo local.
- **Carga - Usuario (N:1):** Una carga es registrada por un usuario y, si se anula, por un usuario anulador.
- **Carga - Producto (Pivote `carga_linea`) (N:M):** Una carga incluye muchos productos y un producto puede estar en muchas cargas.
- **Carga - Movimiento de inventario (1:N, origen):** Una carga origina muchos movimientos de inventario.

**Nota:** UNIQUE(`id_proveedor`, `numero_documento`) mientras `anulada_en` sea nulo; un solo inventario inicial por local mientras no se anule.

---

## 19. Tabla: carga_linea (pivote N:M)

| Nombre de la tabla: **carga_linea** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad pivote que almacenará los productos y cantidades de cada carga (detalle).

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK, FK | id_carga | BIGINT |  | Carga a la que pertenece la línea (referencia a `carga`) |
| PK, FK | id_producto | BIGINT |  | Producto recibido (referencia a `producto`) |
|  | cantidad | INTEGER |  | Cantidad de unidades recibidas |
|  | costo_unitario | NUMERIC | 12,2 | Costo unitario del producto en la carga |

**Relaciones**

- **Carga_Línea - Carga (N:1):** Una carga tiene una o más líneas.
- **Carga_Línea - Producto (N:1):** Un producto puede aparecer en muchas líneas de carga.

**Nota:** El total de la carga no se almacena, se calcula a partir de sus líneas.

---

## 20. Tabla: movimiento_inventario (kardex)

| Nombre de la tabla: **movimiento_inventario** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad (kardex) que almacenará cada entrada o salida de existencias de un producto en un local.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_movimiento | BIGINT |  | Identificador único del movimiento |
| FK | id_producto | BIGINT |  | Producto afectado (referencia a `producto`) |
| FK | id_local | BIGINT |  | Local donde ocurre el movimiento (referencia a `local`) |
|  | tipo | VARCHAR | 20 | Tipo de movimiento |
|  | cantidad | INTEGER |  | Cantidad de unidades del movimiento |
|  | registrado_en | TIMESTAMPTZ |  | Fecha y hora del movimiento |
| FK | id_carga | BIGINT |  | Carga de origen (opcional, referencia a `carga`) |
| FK | numero_venta | BIGINT |  | Venta de origen (opcional, referencia a `venta`) |
| FK | id_postventa | BIGINT |  | Postventa de origen (opcional, referencia a `postventa`) |
| FK | id_danado | BIGINT |  | Dañado de origen (opcional, referencia a `danado`) |
| FK | id_inventario_fisico | BIGINT |  | Inventario físico de origen (opcional, referencia a `inventario_fisico`) |

**Relaciones**

- **Movimiento - Producto (N:1) y Movimiento - Local (N:1):** Un producto y un local pueden tener muchos movimientos.
- **Movimiento - Carga, Venta, Postventa, Dañado, Inventario físico (N:1, opcional, origen):** Cada movimiento proviene de exactamente un origen.

**Nota:** Debe estar llena EXACTAMENTE UNA de las cinco llaves de origen. El stock no se guarda: se calcula a partir de los movimientos.

---

# RF-5 · Ventas y caja

## 21. Tabla: medio_pago

| Nombre de la tabla: **medio_pago** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los medios de pago disponibles.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_medio_pago | SMALLINT |  | Identificador único del medio de pago |
| UK | nombre | VARCHAR | 20 | Nombre único del medio de pago |

**Relaciones**

- **Medio de pago - Venta (1:N):** Un medio de pago se usa en muchas ventas.
- **Medio de pago - Movimiento de caja (1:N):** Un medio de pago se usa en muchos movimientos de caja.

---

## 22. Tabla: venta

| Nombre de la tabla: **venta** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará las ventas realizadas en los locales (cabecera de la venta).

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | numero_venta | BIGINT |  | Número único de la venta |
| FK | id_local | BIGINT |  | Local donde se realizó la venta (referencia a `local`) |
| FK | id_usuario | BIGINT |  | Usuario que registró la venta (referencia a `usuario`) |
| FK | id_vendedor | BIGINT |  | Vendedor asociado a la venta (opcional, referencia a `vendedor`) |
| FK | id_medio_pago | SMALLINT |  | Medio de pago utilizado (referencia a `medio_pago`) |
|  | vendida_en | TIMESTAMPTZ |  | Fecha y hora de la venta |
|  | anulada_en | TIMESTAMPTZ |  | Fecha y hora de anulación (opcional) |
| FK | anulada_por | BIGINT |  | Usuario que anuló la venta (opcional, referencia a `usuario`) |
|  | motivo_anulacion | TEXT |  | Motivo de la anulación (opcional) |

**Relaciones**

- **Venta - Local (N:1):** Un local registra muchas ventas.
- **Venta - Usuario (N:1):** Un usuario registra o anula muchas ventas.
- **Venta - Vendedor (N:1, opcional) y Venta - Medio de pago (N:1).**
- **Venta - Producto (Pivote `venta_linea`) (N:M):** Una venta incluye muchos productos y un producto puede estar en muchas ventas.
- **Venta - Movimiento de inventario y Venta - Movimiento de caja (1:N, origen).**

**Nota:** El total de la venta y su estado (activa/anulada) no se guardan, se derivan.

---

## 23. Tabla: venta_linea (pivote N:M)

| Nombre de la tabla: **venta_linea** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad pivote que almacenará los productos vendidos en cada venta (detalle).

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK, FK | numero_venta | BIGINT |  | Venta a la que pertenece la línea (referencia a `venta`) |
| PK, FK | id_producto | BIGINT |  | Producto vendido (referencia a `producto`) |
|  | cantidad | INTEGER |  | Cantidad de unidades vendidas |
|  | precio_unitario | NUMERIC | 12,2 | Precio unitario al momento de la venta |
|  | costo_unitario | NUMERIC | 12,2 | Costo unitario al momento de la venta |
|  | fecha_vencimiento_garantia | DATE |  | Fecha en que vence la garantía del producto vendido |

**Relaciones**

- **Venta_Línea - Venta (N:1):** Una venta tiene una o más líneas.
- **Venta_Línea - Producto (N:1):** Un producto puede aparecer en muchas líneas de venta.
- **Venta_Línea - Postventa (1:N):** Una línea de venta puede originar postventas (cambios o garantías), mediante llave compuesta.

---

## 24. Tabla: movimiento_caja

| Nombre de la tabla: **movimiento_caja** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los ingresos y retiros de dinero de la caja de cada local.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_movimiento_caja | BIGINT |  | Identificador único del movimiento de caja |
| FK | id_local | BIGINT |  | Local al que pertenece la caja (referencia a `local`) |
|  | tipo | VARCHAR | 7 | Tipo de movimiento de caja |
|  | monto | NUMERIC | 12,2 | Monto del movimiento |
| FK | id_medio_pago | SMALLINT |  | Medio de pago del movimiento (referencia a `medio_pago`) |
| FK | numero_venta | BIGINT |  | Venta de origen (opcional, referencia a `venta`) |
| FK | id_postventa | BIGINT |  | Postventa de origen (opcional, referencia a `postventa`) |
|  | descripcion | VARCHAR | 150 | Descripción del movimiento (opcional) |
| FK | registrado_por | BIGINT |  | Usuario que registró el movimiento (referencia a `usuario`) |
|  | registrado_en | TIMESTAMPTZ |  | Fecha y hora del movimiento |

**Relaciones**

- **Movimiento de caja - Local, Medio de pago y Usuario (N:1).**
- **Movimiento de caja - Venta / Postventa (N:1, opcional, origen):** Un movimiento puede originarse en una venta o en una postventa.

**Nota:** A lo sumo un origen (venta o postventa); si no tiene ninguno, es un retiro.

---

## 25. Tabla: cierre_caja

| Nombre de la tabla: **cierre_caja** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará el cierre diario de caja de cada local.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_cierre | BIGINT |  | Identificador único del cierre |
| FK | id_local | BIGINT |  | Local que realiza el cierre (referencia a `local`) |
|  | fecha_cierre | DATE |  | Fecha del cierre de caja |
|  | monto_esperado | NUMERIC | 12,2 | Monto que debería haber en caja según el sistema |
|  | monto_contado | NUMERIC | 12,2 | Monto contado físicamente |
| FK | cerrado_por | BIGINT |  | Usuario que realizó el cierre (referencia a `usuario`) |
|  | cerrado_en | TIMESTAMPTZ |  | Fecha y hora en que se realizó el cierre |

**Relaciones**

- **Cierre de caja - Local (N:1):** Un local tiene un cierre por día.
- **Cierre de caja - Usuario (N:1):** Un usuario puede realizar muchos cierres.

**Nota:** UNIQUE(`id_local`, `fecha_cierre`). La diferencia de caja no se guarda, se calcula.

---

# RF-6 · Cambios y garantías

## 26. Tabla: postventa (cambio o garantía)

| Nombre de la tabla: **postventa** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los cambios y garantías de productos previamente vendidos.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_postventa | BIGINT |  | Identificador único de la postventa |
|  | tipo | VARCHAR | 10 | Tipo de postventa (cambio o garantía) |
| FK | numero_venta | BIGINT |  | Venta original (parte de la FK compuesta a `venta_linea`) |
| FK | id_producto_devuelto | BIGINT |  | Producto devuelto (parte de la FK compuesta a `venta_linea`) |
|  | cantidad | INTEGER |  | Cantidad de unidades devueltas |
|  | estado_devuelto | VARCHAR | 10 | Estado del producto devuelto (opcional) |
| FK | id_producto_entregado | BIGINT |  | Producto entregado a cambio (opcional, referencia a `producto`) |
|  | precio_unitario_entregado | NUMERIC | 12,2 | Precio unitario del producto entregado (opcional) |
|  | descripcion_defecto | TEXT |  | Descripción del defecto (opcional) |
| FK | registrado_por | BIGINT |  | Usuario que registró la postventa (referencia a `usuario`) |
|  | registrado_en | TIMESTAMPTZ |  | Fecha y hora de registro |

**Relaciones**

- **Postventa - Línea de venta (N:1):** Una línea de venta puede tener muchas postventas (FK compuesta `numero_venta`, `id_producto_devuelto`).
- **Postventa - Producto entregado (N:1, opcional) y Postventa - Usuario (N:1).**
- **Postventa - Movimiento de inventario y Postventa - Movimiento de caja (1:N, origen).**

**Nota:** La FK (`numero_venta`, `id_producto_devuelto`) es compuesta hacia `venta_linea`.

---

# RF-7 · Dañados, faltantes e inventario físico

## 27. Tabla: danado

| Nombre de la tabla: **danado** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los productos dañados registrados en cada local.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_danado | BIGINT |  | Identificador único del registro de dañado |
| FK | id_local | BIGINT |  | Local donde se registra (referencia a `local`) |
| FK | id_producto | BIGINT |  | Producto dañado (referencia a `producto`) |
| FK | id_vendedor | BIGINT |  | Vendedor responsable o asociado (referencia a `vendedor`) |
|  | cantidad | INTEGER |  | Cantidad de unidades dañadas |
|  | costo_unitario | NUMERIC | 12,2 | Costo unitario del producto dañado |
|  | fecha_dano | DATE |  | Fecha en que ocurrió el daño |
|  | observacion | TEXT |  | Observación (opcional) |
| FK | registrado_por | BIGINT |  | Usuario que registró el dañado (referencia a `usuario`) |
|  | registrado_en | TIMESTAMPTZ |  | Fecha y hora de registro |

**Relaciones**

- **Dañado - Local, Producto, Vendedor (obligatorio) y Usuario (N:1).**
- **Dañado - Movimiento de inventario (1:N, origen).**

---

## 28. Tabla: inventario_fisico

| Nombre de la tabla: **inventario_fisico** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los conteos de inventario físico realizados en cada local (cabecera).

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_inventario_fisico | BIGINT |  | Identificador único del inventario físico |
| FK | id_local | BIGINT |  | Local donde se hace el conteo (referencia a `local`) |
|  | fecha_conteo | DATE |  | Fecha del conteo |
| FK | creado_por | BIGINT |  | Usuario que creó el inventario (referencia a `usuario`) |
|  | creado_en | TIMESTAMPTZ |  | Fecha y hora de creación |
|  | monto_resultante | NUMERIC | 12,2 | Monto resultante del conteo (opcional) |
|  | sentido | VARCHAR | 10 | Sentido del resultado del conteo (opcional) |
|  | observacion | TEXT |  | Observación (opcional) |
|  | cerrado_en | TIMESTAMPTZ |  | Fecha y hora de cierre (opcional) |
| FK | cerrado_por | BIGINT |  | Usuario que cerró el inventario (opcional, referencia a `usuario`) |

**Relaciones**

- **Inventario físico - Local (N:1) y Usuario (N:1):** Un local tiene muchos inventarios; un usuario los crea y los cierra.
- **Inventario físico - Producto (Pivote `inventario_fisico_linea`) (N:M).**
- **Inventario físico - Movimiento de inventario (1:N, origen).**

**Nota:** Los faltantes/sobrantes y el estado (pendiente/cerrado) no se guardan, se derivan.

---

## 29. Tabla: inventario_fisico_linea (pivote N:M)

| Nombre de la tabla: **inventario_fisico_linea** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad pivote que almacenará el detalle por producto de cada inventario físico.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK, FK | id_inventario_fisico | BIGINT |  | Inventario físico (referencia a `inventario_fisico`) |
| PK, FK | id_producto | BIGINT |  | Producto contado (referencia a `producto`) |
|  | stock_sistema | INTEGER |  | Existencias según el sistema al momento del conteo |
|  | cantidad_contada | INTEGER |  | Cantidad contada físicamente |
|  | costo_unitario | NUMERIC | 12,2 | Costo unitario del producto |

**Relaciones**

- **Línea - Inventario físico (N:1):** Un inventario tiene una o más líneas.
- **Línea - Producto (N:1):** Un producto puede aparecer en muchos inventarios.

---

# RF-9 · Notificaciones y bitácora

## 30. Tabla: tipo_notificacion

| Nombre de la tabla: **tipo_notificacion** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los tipos de notificación y su presentación visual.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_tipo | SMALLINT |  | Identificador único del tipo |
| UK | codigo | VARCHAR | 30 | Código único del tipo |
|  | nombre | VARCHAR | 60 | Nombre del tipo |
|  | icono | VARCHAR | 30 | Icono con que se muestra |
|  | tono | VARCHAR | 15 | Tono o color de la notificación |

**Relaciones**

- **Tipo de notificación - Notificación (1:N):** Un tipo se usa en muchas notificaciones.

---

## 31. Tabla: notificacion

| Nombre de la tabla: **notificacion** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará las notificaciones generadas por el sistema.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_notificacion | BIGINT |  | Identificador único de la notificación |
| FK | id_tipo | SMALLINT |  | Tipo de notificación (referencia a `tipo_notificacion`) |
| FK | id_local | BIGINT |  | Local relacionado (opcional, referencia a `local`) |
|  | mensaje | TEXT |  | Mensaje de la notificación |
|  | creada_en | TIMESTAMPTZ |  | Fecha y hora de creación |
|  | correo_enviado_en | TIMESTAMPTZ |  | Fecha y hora en que se envió por correo (opcional) |

**Relaciones**

- **Notificación - Tipo (N:1) y Notificación - Local (N:1, opcional).**
- **Notificación - Usuario (Pivote `notificacion_destinatario`) (N:M):** Una notificación tiene uno o más destinatarios y un usuario puede recibir muchas notificaciones.

---

## 32. Tabla: notificacion_destinatario (pivote N:M)

| Nombre de la tabla: **notificacion_destinatario** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad pivote que almacenará los destinatarios de cada notificación y si la leyeron.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK, FK | id_notificacion | BIGINT |  | Notificación (referencia a `notificacion`) |
| PK, FK | id_usuario | BIGINT |  | Usuario destinatario (referencia a `usuario`) |
|  | leida_en | TIMESTAMPTZ |  | Fecha y hora en que se leyó (opcional) |

**Relaciones**

- **Destinatario - Notificación (N:1) y Destinatario - Usuario (N:1).**

---

## 33. Tabla: configuracion_smtp (una sola fila)

| Nombre de la tabla: **configuracion_smtp** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará la configuración del servidor de correo (SMTP) para enviar notificaciones.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_configuracion | SMALLINT |  | Identificador de la configuración (siempre 1) |
|  | correo_destinatario | VARCHAR | 120 | Correo al que se envían las notificaciones |
|  | smtp_host | VARCHAR | 120 | Servidor SMTP |
|  | smtp_puerto | INTEGER |  | Puerto del servidor SMTP |
|  | smtp_usuario | VARCHAR | 120 | Usuario de autenticación SMTP |
|  | smtp_clave_cifrada | TEXT |  | Clave SMTP almacenada de forma cifrada |
|  | usar_tls | BOOLEAN |  | Indica si se usa TLS |
| FK | actualizado_por | BIGINT |  | Usuario que actualizó la configuración (referencia a `usuario`) |
|  | actualizado_en | TIMESTAMPTZ |  | Fecha y hora de la última actualización |

**Relaciones**

- **Configuración SMTP - Usuario (N:1):** Un usuario puede actualizar la configuración (`actualizado_por`).

**Nota:** Tabla de una sola fila (`id_configuracion` = 1).

---

## 34. Tabla: tipo_accion

| Nombre de la tabla: **tipo_accion** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará los tipos de acción que se registran en la bitácora.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_tipo_accion | SMALLINT |  | Identificador único del tipo de acción |
| UK | codigo | VARCHAR | 40 | Código único del tipo de acción |
|  | descripcion | VARCHAR | 120 | Descripción del tipo de acción |

**Relaciones**

- **Tipo de acción - Bitácora (1:N):** Un tipo de acción aparece en muchos registros de bitácora.

---

## 35. Tabla: bitacora

| Nombre de la tabla: **bitacora** | Fecha de creación: **26/11/2026** |
|---|---|

**Descripción:** Entidad que almacenará el registro de las acciones realizadas por los usuarios en el sistema.

| Clave | Campo | Tipo de dato | Tamaño | Descripción |
|---|---|---|---|---|
| PK | id_bitacora | BIGINT |  | Identificador único del registro |
| FK | id_usuario | BIGINT |  | Usuario que realizó la acción (referencia a `usuario`) |
| FK | id_local | BIGINT |  | Local relacionado (opcional, referencia a `local`) |
| FK | id_tipo_accion | SMALLINT |  | Tipo de acción (referencia a `tipo_accion`) |
|  | detalle | TEXT |  | Detalle de la acción |
|  | registrado_en | TIMESTAMPTZ |  | Fecha y hora del registro |

**Relaciones**

- **Bitácora - Usuario (N:1), Bitácora - Tipo de acción (N:1) y Bitácora - Local (N:1, opcional).**

---

# Restricciones y reglas a implementar en PostgreSQL

- `movimiento_inventario`: exactamente UNA llave de origen llena (`id_carga`, `numero_venta`, `id_postventa`, `id_danado`, `id_inventario_fisico`).
- `movimiento_caja`: a lo sumo un origen (venta o postventa); si no hay, es un retiro.
- `postventa`: (`numero_venta`, `id_producto_devuelto`) → FK compuesta a `venta_linea`.
- `historial_precio_margen`: apunta a producto O a categoría, nunca a ambos.
- `usuario_rol`: UNIQUE(`id_usuario`). Un solo Dueño Principal.
- `usuario`: un solo Encargado activo por local (índice único parcial).
- `carga`: UNIQUE(`id_proveedor`, `numero_documento`) mientras `anulada_en` IS NULL.
- `carga`: un solo inventario inicial por local mientras no se anule.
- `cierre_caja`: UNIQUE(`id_local`, `fecha_cierre`).
- `producto` y `proveedor`: índice único sobre el nombre normalizado.
- `configuracion_smtp`: una sola fila (`id_configuracion` = 1).
- Valores derivados que NO se guardan: stock, total de venta/carga, diferencia de caja, faltantes/sobrantes y estado (activa/anulada/cerrada/pendiente).
