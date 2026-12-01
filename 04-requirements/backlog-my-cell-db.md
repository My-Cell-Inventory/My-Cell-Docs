| ID de HU | Título | Módulo | RF/CU | Tarjeta del tablero | Prioridad indicada | Dependencias |
|---|---|---|---|---|---|---|
| [HU-DB-001](#hu-db-001) | Sesiones y Dueño Principal inicial | RF-1 | RF-1.1–RF-1.2; RN-1.5–RN-1.6 | #1 | Crítica | Tablero: Datos semilla. BD: #39; con #2 para asignar el rol semilla. |
| [HU-DB-002](#hu-db-002) | Roles y permisos por módulo | RF-1 | RF-1.7, RF-1.10; RN-1.1, RN-1.3, RN-1.6–RN-1.9 | #2 | Crítica | Tablero: #1. BD: #1 (usuario). |
| [HU-DB-003](#hu-db-003) | Registro compartido de bitácora | RF-1/9 | RF-9.7; RN-1.10, RN-9.4 | #3 | Alta | Tablero: #1. BD: #1; #6 para FK de local. |
| [HU-DB-004](#hu-db-004) | Alta de Dueños y aceptación del aviso | RF-1 | RF-1.8–RF-1.10; RN-1.7, RN-1.9–RN-1.10 | #4 | Alta | Tablero: #2, #3. BD: #1–#3. |
| [HU-DB-005](#hu-db-005) | Recuperación de acceso y configuración SMTP | RF-1/9 | RF-1.3, RF-9.6; RN-1.11 | #5 | Alta | Tablero: #1. BD: #1. |
| [HU-DB-006](#hu-db-006) | Locales y consulta del Encargado actual | RF-2 | RF-2.1–RF-2.2; RN-2.1–RN-2.2 | #6 | Crítica | Tablero: #2. BD: #39; #1–#3 para FKs diferidas; #7 para consulta con Encargado. |
| [HU-DB-007](#hu-db-007) | Alta y asignación inicial de Encargado | RF-1 | RF-1.4; RN-1.2, RN-1.10 | #7 | Crítica | Tablero: #4, #6. BD: #1–#4, #6. |
| [HU-DB-008](#hu-db-008) | Relevo y desactivación de usuarios | RF-1 | RF-1.5–RF-1.6, RF-1.9; RN-1.4, RN-1.6, RN-1.9 | #8 | Media | Tablero: #7. BD: #1–#3, #7. |
| [HU-DB-009](#hu-db-009) | Vendedores por local | RF-2 | RF-2.3–RF-2.5; RN-2.3–RN-2.4 | #9 | Media | Tablero: #6. BD: #6. |
| [HU-DB-010](#hu-db-010) | Catálogo y nombre normalizado | RF-3 | RF-3.1–RF-3.2, RF-3.7, RF-3.10; RN-3.1, RN-3.5–RN-3.6, RN-3.8, RN-3.10 | #10 | Crítica | Tablero: #2. BD: #39. |
| [HU-DB-011](#hu-db-011) | Precios, margen e historial | RF-3 | RF-3.3–RF-3.4, RF-3.8; RN-3.2, RN-3.7 | #11 | Crítica | Tablero: #10. BD: #1, #6, #10; #12 ofrece costo de entrada. |
| [HU-DB-012](#hu-db-012) | Cargas manuales y libro de inventario | RF-4/3 | RF-4.1, RF-4.9; RF-3.5; RN-4.1–RN-4.3, RN-4.6, RN-4.8, RN-4.10 | #12 | Crítica | Tablero: #10, #11, #3. BD: #1, #3, #6, #10–#11; FKs de orígenes futuros en #18, #23, #26 y #33. |
| [HU-DB-013](#hu-db-013) | Inventario inicial por local | RF-4 | RF-4.8; RN-4.5 | #13 | Crítica | Tablero: #12. BD: #12. |
| [HU-DB-014](#hu-db-014) | Consulta de inventario operativo | RF-4 | RF-4.9–RF-4.10; RN-4.1, RN-4.3 | #14 | Alta | Tablero: #12. BD: #11–#12. |
| [HU-DB-015](#hu-db-015) | Confirmación atómica de cargas CSV | RF-4 | RF-4.2–RF-4.7; RN-4.4, RN-4.6–RN-4.8 | #15 | Alta | Tablero: #12, #13. BD: #10–#13. |
| [HU-DB-016](#hu-db-016) | Panel y lectura por destinatario | RF-9 | RF-9.1–RF-9.2; RN-9.1–RN-9.2 | #16 | Alta | Tablero: #2. BD: #1–#2, #6. |
| [HU-DB-017](#hu-db-017) | Proyección de catálogo para Encargado | RF-3 | RF-3.6; RN-3.4, RN-3.6 | #17 | Crítica | Tablero: #7, #11. BD: #7, #10–#11. |
| [HU-DB-018](#hu-db-018) | Registro transaccional de ventas | RF-5/9 | RF-5.1–RF-5.5, RF-9.4; RN-5.1–RN-5.7, RN-3.6, RNF-3 | #18 | Crítica | Tablero: #7, #11, #12, #13, #16, #17. BD: #3, #7, #9–#13, #16–#17; #23 completa FK de postventa en caja. |
| [HU-DB-019](#hu-db-019) | Ventas y caja del día | RF-5/8 | RF-5.7, RF-8.9–RF-8.10; RN-5.4, RN-8.4 | #19 | Crítica | Tablero: #18. BD: #18; #20 agrega diferencia al existir cierre. |
| [HU-DB-020](#hu-db-020) | Retiros y cierre diario de caja | RF-5/9 | RF-5.6, RF-5.10; RF-9.5; RN-5.7 | #20 | Alta | Tablero: #18, #16. BD: #16, #18. |
| [HU-DB-021](#hu-db-021) | Anulación de venta con compensación | RF-5 | RF-5.11; RN-5.3, RNF-3 | #21 | Alta | Tablero: #18, #20. BD: #3, #12, #18, #20. |
| [HU-DB-022](#hu-db-022) | Historial de ventas y cierres | RF-5 | RF-5.8, RF-5.12 | #22 | Media | Tablero: #18, #20. BD: #18–#20. |
| [HU-DB-023](#hu-db-023) | Búsqueda de recibo y persistencia común de postventa | RF-5/6 | RF-5.9; RF-6.1–RF-6.2; RN-6.1–RN-6.2, RN-6.9 | #23 | Alta | Tablero: #18. BD: #18; completa FKs de origen de #12 y #18. |
| [HU-DB-024](#hu-db-024) | Cambios y diferencia de caja | RF-6 | RF-6.3–RF-6.5, RF-6.9; RF-9.3; RN-6.3–RN-6.5 | #24 | Alta | Tablero: #23, #20. BD: #3, #12, #16, #20, #23. |
| [HU-DB-025](#hu-db-025) | Garantías y reemplazos | RF-6 | RF-6.6–RF-6.9; RF-9.3; RN-6.6–RN-6.9 | #25 | Alta | Tablero: #23, #24. BD: #12, #16, #23–#24. |
| [HU-DB-026](#hu-db-026) | Dañados con responsable y costo histórico | RF-7 | RF-7.1–RF-7.3; RF-9.3; RN-7.1–RN-7.3 | #26 | Alta | Tablero: #9, #12, #16. BD: #3, #9, #11–#12, #16. |
| [HU-DB-027](#hu-db-027) | Historial de postventa y dañados | RF-6/7 | RF-6.10, RF-7.7 | #27 | Media | Tablero: #24, #25, #26. BD: #23–#26. |
| [HU-DB-028](#hu-db-028) | Consultas base y filtros de reportes | RF-8 | RF-8.11; CU 8.16 del tablero | #28 | Alta | Tablero: #18. BD: #18; #25–#26, #33–#34 para fuentes adicionales. |
| [HU-DB-029](#hu-db-029) | Stock valorizado, mínimos y alerta | RF-8/9 | RF-8.1–RF-8.2, RF-9.3 | #29 | Alta | Tablero: #12, #16, #28. BD: #11–#12, #14, #16, #28. |
| [HU-DB-030](#hu-db-030) | Ganancia, pérdida y comparativo por local | RF-8 | RF-8.3–RF-8.5; RN-8.1–RN-8.3, RN-8.5 | #30 | Crítica | Tablero: #18, #25, #26, #28. BD: #18, #25–#26, #28; #34 añade faltantes. |
| [HU-DB-031](#hu-db-031) | Rotación y reportes de incidencias | RF-8 | RF-8.6–RF-8.8 | #31 | Media | Tablero: #26, #27, #28. BD: #12, #18, #26–#28. |
| [HU-DB-032](#hu-db-032) | Kardex por producto y local | RF-4 | RF-4.11; RN-4.1, RN-4.8 | #32 | Media | Tablero: #12. BD: #12; origen ampliado por #18, #23, #26, #33 y #41. |
| [HU-DB-033](#hu-db-033) | Conteo físico y diferencias | RF-7 | RF-7.4–RF-7.6; RN-7.3–RN-7.5 | #33 | Alta | Tablero: #12, #25. BD: #6, #11–#12, #25. |
| [HU-DB-034](#hu-db-034) | Cierre físico y monto manual | RF-7 | RF-7.8–RF-7.10; RN-7.6–RN-7.8; RF-8.3–RF-8.5 | #34 | Alta | Tablero: #33. BD: #3, #12, #30, #33. |
| [HU-DB-035](#hu-db-035) | Recordatorio semestral por local | RF-7 | RF-7.11; RN-7.4, RN-9.1 | #35 | Media | Tablero: #33, #16. BD: #6, #16, #33; #36 habilita correo. |
| [HU-DB-036](#hu-db-036) | Estado de correo y continuidad del panel | RF-9 | RF-9.3, RF-9.6, RF-6.9, RF-7.3, RF-7.11; RNF-7 | #36 | Media | Tablero: #5, #16. BD: #5, #16. |
| [HU-DB-037](#hu-db-037) | Consulta filtrada de bitácora | RF-9 | RF-9.8 | #37 | Media | Tablero: #3. BD: #3, #6. |
| [HU-DB-038](#hu-db-038) | Datos para exportar reportes a CSV | RF-8 | RF-8.12 | #38 | Baja | Tablero: #28, #29, #30, #31. BD: #28–#31; #34 para faltantes incorporados. |
| [HU-DB-039](#hu-db-039) | Instalación versionada y validación en CI | Plataforma | RNF-3, RNF-8–10; arquitectura solicitada | — | Por definir | Tablero: Sin tarjeta. BD: Ninguno. |
| [HU-DB-040](#hu-db-040) | Eliminación segura de productos sin historial | RF-3 | RF-3.9; RN-3.9, RNF-3 | — | Por definir | Tablero: Sin tarjeta. BD: #10–#12; revisar nuevas FKs al incorporar #18, #23, #26 y #33. |
| [HU-DB-041](#hu-db-041) | Listado y anulación de cargas | RF-4 | RF-4.12–RF-4.13; RN-4.6, RN-4.8–RN-4.9 | — | Por definir | Tablero: Sin tarjeta. BD: #3, #11–#12, #14; #18 para probar intercalado de ventas. |
| [HU-DB-042](#hu-db-042) | Respaldo diario y restauración comprobada | Operación | RNF-5; RNF-3 | — | Por definir | Tablero: Sin tarjeta. BD: #39; validar con datos de #12 y #18. |

## MY CELL · Backlog de My-Cell-DB

El índice conserva la secuencia, los identificadores y las prioridades de las 38 tarjetas. Las HU sin tarjeta figuran al final. Los números con # en BD señalan HU por su número de tres dígitos. Las etapas agrupan el trabajo y el módulo figura en cada historia para conservar el orden transversal del tablero. La numeración RF corresponde al SRS v1.2 y los CU conservan la numeración del tablero.

**Fuentes.** SRS v1.2 del 26/11/2026, secciones 3 a 7 (Texto pegado con fecha 20261129-170054). Diccionario v1.2 de 35 tablas (Texto pegado (2)(1)). MER PlantUML v1.2 (Texto pegado (4)). Tablero HTML de siete etapas (Texto pegado (3)).

**Secuencia técnica.** Ejecutar HU-DB-039 como habilitador. Crear usuario y sesión, agregar catálogos y rol y completar entonces la semilla de #1 con #2. Crear local en #6 antes de sus FKs diferidas. Crear catálogos antes de sus semillas y tablas referenciadas antes de agregar FKs de tipos de origen de kardex/caja. Cada etapa puede integrar y probar su subconjunto habilitado. Documentar las pruebas dependientes de historias posteriores y completarlas cuando sus datos existan.

**Convenciones de entrega.** Una base PostgreSQL con esquema propuesto `mycell`. Los nombres de archivos de cambios y pruebas son propuestos. Cada YAML se incorpora al changelog de su carpeta y, en el orden de dependencias, a `changelog-master.yaml`. Si un cambio de versión necesita rellenar datos, validarlos o ajustar restricciones en bases ya instaladas, agregar un changeset nuevo en `06_migrations/changelog.yaml` y una prueba con datos previos en `tests/migrations/`. Mantener los changesets publicados y probar su nueva aplicación con Docker Compose y GitHub Actions. Para consultas, medir con datos representativos antes de crear índices o vistas adicionales. RNF-4 fija menos de 3 segundos para venta y reportes habituales, medidos de punta a punta con volumen acordado.

**Integridad transversal.** Las PK compuestas de tablas puente identifican una combinación. Las FKs conservan las referencias históricas sin baja en cascada de operaciones. Los campos obligatorios se derivan del MER, con las excepciones pendientes al final. Las reglas de varias filas, como saldo suficiente y unidades reclamadas, requieren bloqueos compartidos por todas las operaciones que escriben el mismo agregado. La prueba de concurrencia debe usar dos conexiones. FastAPI decide permisos por rol, módulo y local, y coordina cambios de inventario, caja y auditoría. Conservar instantes en TIMESTAMPTZ y calcular el día operativo en America/Bogota.

**Criterio común de reversión.** Un fallo de negocio se verifica mediante reversión de su transacción. Para un cambio de esquema, ensayar reversión y reaplicación en una base aislada. Si retirar tablas o semillas puede perder datos o romper referencias, conservarlos mediante corrección hacia adelante o restauración desde copia verificada. Acordar responsable, recuperación de escrituras posteriores y ventana de restauración antes de autorizar el retiro. Reservar `04_tcl/` para la recuperación manual.

## Etapa 1 · Base de seguridad

<a id="hu-db-001"></a>
### HU-DB-001 · Sesiones y Dueño Principal inicial

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-1 |
| Origen SRS | RF-1.1–RF-1.2; RN-1.5–RN-1.6 |
| Tarjeta y CU | #1 · 1.1 Iniciar sesión (documento + contraseña) · 1.2 Cerrar sesión · 1.3 Expirar sesión |
| Prioridad indicada | Crítica |
| Actor | Dueño Principal |
| Alcance | Sesiones y Dueño Principal inicial |
| Dependencias funcionales | Datos semilla |
| Prerrequisitos técnicos | #39; con #2 para asignar el rol semilla |

#### Descripción (INVEST)

Como Dueño Principal, quiero iniciar sesión con mi documento y cerrar mi sesión, para administrar el negocio con una cuenta identificable.

La unidad de entrega es sesiones y dueño principal inicial. Se verifica con fixtures de los prerrequisitos. La estimación considera 2 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: un documento y credencial inicial válidos.
  **Cuando** autentico al usuario y cierro su sesión,
  **Entonces** la prueba de integración comprueba la sesión asociada, su expiración y el cierre persistido.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: un documento repetido.
  **Cuando** intento duplicar el documento o reutilizar una sesión vencida,
  **Entonces** PostgreSQL rechaza el duplicado. Con sesión inactiva vencida, Integración rechaza su uso.

#### Detalle técnico

- **Reglas y responsabilidades.** Documento y correo únicos según diccionario; semilla completa con #2, una sola vez y hash suministrado por entorno sin secreto versionado. FastAPI verifica credenciales, renueva actividad y aplica expiración.
- **Archivos y orden.** `01_ddl/03_tables/0000changelog.yaml` incluye `001_create_identity_tables.sql`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-001.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `usuario` (nueva), `sesion` (nueva).
  - `usuario` · `id_usuario` BIGINT [PK], `numero_documento` VARCHAR(20) [UK], `nombres` VARCHAR(80), `apellidos` VARCHAR(80), `email` VARCHAR(120) [UK], `contrasena_hash` TEXT, `id_local` BIGINT [FK, opcional, → local], `activo` BOOLEAN, `creado_en` TIMESTAMPTZ, `creado_por` BIGINT [FK, opcional, → usuario].
  - `sesion` · `id_sesion` UUID [PK], `id_usuario` BIGINT [FK, → usuario], `creada_en` TIMESTAMPTZ, `ultima_actividad` TIMESTAMPTZ, `expira_en` TIMESTAMPTZ, `cerrada_en` TIMESTAMPTZ [opcional], `motivo_cierre` VARCHAR(20) [opcional].
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-1.1–RF-1.2; RN-1.5–RN-1.6 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Duración de inactividad, formato de hash, correo y mecanismo de aprovisionamiento del Principal.
- Preparar datos de éxito y de error con resultados esperados para sesiones y dueño principal inicial.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-001` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-002"></a>
### HU-DB-002 · Roles y permisos por módulo

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-1 |
| Origen SRS | RF-1.7, RF-1.10; RN-1.1, RN-1.3, RN-1.6–RN-1.9 |
| Tarjeta y CU | #2 · 1.18 Aplicar permisos por rol y módulo · 1.19 Rechazar acción no autorizada |
| Prioridad indicada | Crítica |
| Actor | Dueño Principal |
| Alcance | Roles y permisos por módulo |
| Dependencias funcionales | #1 |
| Prerrequisitos técnicos | #1 (usuario) |

#### Descripción (INVEST)

Como Dueño Principal, quiero delegar módulos concretos, para controlar qué operaciones realiza cada Dueño secundario.

La unidad de entrega es roles y permisos por módulo. Se verifica con fixtures de los prerrequisitos. La estimación considera 6 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: un secundario habilitado para RF-3.
  **Cuando** consulto su rol y módulos,
  **Entonces** PostgreSQL devuelve un rol y el módulo otorgado con su autor.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: un segundo rol para el mismo usuario.
  **Cuando** asigno un segundo rol o intento cargar sin permiso,
  **Entonces** PostgreSQL rechaza la fila. Sin RF-4, Integración deniega cargar mercancía.

#### Detalle técnico

- **Reglas y responsabilidades.** Sembrar RF-1 a RF-9, roles y permisos; unicidad de rol por usuario y asignaciones. Resolver representación de Principal, secundario y Encargado antes de aplicar unicidad de Principal e inactivación protegida. FastAPI comprueba cada acción, incluido ámbito local.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-002.yaml`, `02_dml/00_inserts/hu-db-002.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-002.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** módulos, roles y permisos; Principal parametrizado de #1.
- **Modelo afectado.** `modulo` (nueva), `permiso` (nueva), `rol` (nueva), `rol_permiso` (nueva), `usuario_rol` (nueva), `usuario_modulo` (nueva).
  - `modulo` · `id_modulo` SMALLINT [PK], `codigo` VARCHAR(5) [UK], `nombre` VARCHAR(60).
  - `permiso` · `id_permiso` SMALLINT [PK], `codigo` VARCHAR(40) [UK], `descripcion` VARCHAR(120), `id_modulo` SMALLINT [FK, → modulo].
  - `rol` · `id_rol` SMALLINT [PK], `nombre` VARCHAR(30) [UK].
  - `rol_permiso` · `id_rol` SMALLINT [PK, FK, → rol], `id_permiso` SMALLINT [PK, FK, → permiso].
  - `usuario_rol` · `id_usuario` BIGINT [PK, FK, UK, → usuario], `id_rol` SMALLINT [PK, FK, → rol], `asignado_en` TIMESTAMPTZ.
  - `usuario_modulo` · `id_usuario` BIGINT [PK, FK, → usuario], `id_modulo` SMALLINT [PK, FK, → modulo], `otorgado_por` BIGINT [FK, → usuario], `otorgado_en` TIMESTAMPTZ.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-1.7, RF-1.10; RN-1.1, RN-1.3, RN-1.6–RN-1.9 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Matriz de permisos, códigos semilla y representación del subtipo Principal.
- Preparar datos de éxito y de error con resultados esperados para roles y permisos por módulo.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-002` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-003"></a>
### HU-DB-003 · Registro compartido de bitácora

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-1/9 |
| Origen SRS | RF-9.7; RN-1.10, RN-9.4 |
| Tarjeta y CU | #3 · 1.20 = 9.13 Registrar en bitácora |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Registro compartido de bitácora |
| Dependencias funcionales | #1 |
| Prerrequisitos técnicos | #1; #6 para FK de local |

#### Descripción (INVEST)

Como Dueño, quiero conservar quién realizó cada acción importante, para rastrear cambios del negocio.

La unidad de entrega es registro compartido de bitácora. Se verifica con fixtures de los prerrequisitos. La estimación considera 2 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: una operación sobre un usuario.
  **Cuando** confirmo la operación auditada,
  **Entonces** la prueba de integración comprueba actor, acción, fecha, detalle y local cuando aplique.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: un tipo de acción inexistente.
  **Cuando** inserto el registro o fuerzo un fallo de la acción auditada,
  **Entonces** PostgreSQL rechaza el registro. Si falla una acción que exige auditoría, Integración verifica que su registro de éxito tampoco persista.

#### Detalle técnico

- **Reglas y responsabilidades.** Sembrar catálogo de acciones progresivamente; FK de local en 01_ddl/04_alter/ después de #6. FastAPI escribe la auditoría dentro de la transacción de negocio y evita incluir secretos.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-003.yaml`, `02_dml/00_inserts/hu-db-003.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-003.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** tipos de acción según operaciones habilitadas.
- **Modelo afectado.** `tipo_accion` (nueva), `bitacora` (nueva).
  - `tipo_accion` · `id_tipo_accion` SMALLINT [PK], `codigo` VARCHAR(40) [UK], `descripcion` VARCHAR(120).
  - `bitacora` · `id_bitacora` BIGINT [PK], `id_usuario` BIGINT [FK, → usuario], `id_local` BIGINT [FK, opcional, → local], `id_tipo_accion` SMALLINT [FK, → tipo_accion], `detalle` TEXT, `registrado_en` TIMESTAMPTZ.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-9.7; RN-1.10, RN-9.4 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Catálogo y contenido mínimo para usuarios, precios, mercancía, ventas, caja, postventa, dañados e inventario.
- Preparar datos de éxito y de error con resultados esperados para registro compartido de bitácora.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-003` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-004"></a>
### HU-DB-004 · Alta de Dueños y aceptación del aviso

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-1 |
| Origen SRS | RF-1.8–RF-1.10; RN-1.7, RN-1.9–RN-1.10 |
| Tarjeta y CU | #4 · 1.9 Registrar Dueño · 1.10 Aviso de mayoría de edad · 1.11 Editar usuario · 1.17 Asignar módulos |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Alta de Dueños y aceptación del aviso |
| Dependencias funcionales | #2, #3 |
| Prerrequisitos técnicos | #1–#3 |

#### Descripción (INVEST)

Como Dueño, quiero registrar a un Dueño secundario con aceptación y módulos asignados, para delegar la gestión y conservar evidencia del alta.

La unidad de entrega es alta de dueños y aceptación del aviso. Se verifica con fixtures de los prerrequisitos. La estimación considera 1 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: un registro autorizado y aceptación explícita.
  **Cuando** confirmo el alta del Dueño secundario,
  **Entonces** la prueba de integración encuentra usuario, versión del aviso, registrador, fecha y bitácora.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: Sin aceptación.
  **Cuando** confirmo el alta o registro una aceptación con referencia inválida,
  **Entonces** la prueba de integración verifica que el alta no deje filas. PostgreSQL rechaza una aceptación con registrador inexistente.

#### Detalle técnico

- **Reglas y responsabilidades.** Crear solo la evidencia reutilizada en #7; usar roles y módulos de #2. FastAPI valida quién registra y quién puede asignar módulos, y conserva historial del usuario.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-004.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-004.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `aceptacion_aviso` (nueva), `usuario` (#1), `usuario_modulo` (#2).
  - `aceptacion_aviso` · `id_aceptacion` BIGINT [PK], `id_usuario_registrado` BIGINT [FK, → usuario], `id_usuario_registrador` BIGINT [FK, → usuario], `version_aviso` VARCHAR(10), `aceptado_en` TIMESTAMPTZ.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-1.8–RF-1.10; RN-1.7, RN-1.9–RN-1.10 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Versión del aviso y datos de Principal, secundario y registrador.
- Preparar datos de éxito y de error con resultados esperados para alta de dueños y aceptación del aviso.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-004` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-005"></a>
### HU-DB-005 · Recuperación de acceso y configuración SMTP

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-1/9 |
| Origen SRS | RF-1.3, RF-9.6; RN-1.11 |
| Tarjeta y CU | #5 · 1.4 Recuperar contraseña · 1.5 Enviar código · 1.6 Validar código · 1.7 Nueva contraseña · 9.12 Configurar SMTP |
| Prioridad indicada | Alta |
| Actor | Encargado |
| Alcance | Recuperación de acceso y configuración SMTP |
| Dependencias funcionales | #1 |
| Prerrequisitos técnicos | #1 |

#### Descripción (INVEST)

Como Encargado, quiero recuperar mi contraseña mediante un código temporal, para volver a operar cuando olvide mi contraseña.

La unidad de entrega es recuperación de acceso y configuración smtp. Se verifica con fixtures de los prerrequisitos. La estimación considera 2 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: código vigente y sin uso.
  **Cuando** confirmo el cambio de contraseña,
  **Entonces** la prueba de integración comprueba cambio de hash y marca de consumo en la misma transacción.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: código vencido, agotado o consumido.
  **Cuando** intento recuperar la contraseña o insertar otra configuración,
  **Entonces** la prueba de integración comprueba que el hash queda igual; PostgreSQL rechaza configuración SMTP con una segunda clave distinta de 1.

#### Detalle técnico

- **Reglas y responsabilidades.** Intentos no negativos, expiración posterior a creación y SMTP singleton con puerto válido. FastAPI genera seis dígitos, protege el código, consume de forma transaccional y responde igual ante correo desconocido; configurar la clave cifrada sin seed de credenciales.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-005.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-005.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `codigo_verificacion` (nueva), `configuracion_smtp` (nueva).
  - `codigo_verificacion` · `id_codigo` BIGINT [PK], `id_usuario` BIGINT [FK, → usuario], `codigo_hash` TEXT, `creado_en` TIMESTAMPTZ, `vence_en` TIMESTAMPTZ, `intentos` SMALLINT, `usado_en` TIMESTAMPTZ [opcional].
  - `configuracion_smtp` · `id_configuracion` SMALLINT [PK], `correo_destinatario` VARCHAR(120), `smtp_host` VARCHAR(120), `smtp_puerto` INTEGER, `smtp_usuario` VARCHAR(120), `smtp_clave_cifrada` TEXT, `usar_tls` BOOLEAN, `actualizado_por` BIGINT [FK, → usuario], `actualizado_en` TIMESTAMPTZ.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-1.3, RF-9.6; RN-1.11 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Vigencia y límite definitivos (10 min y 5 son sugerencias), revocación de sesiones, gestión de clave de cifrado.
- Preparar datos de éxito y de error con resultados esperados para recuperación de acceso y configuración smtp.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-005` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.


## Etapa 2 · Estructura del negocio

<a id="hu-db-006"></a>
### HU-DB-006 · Locales y consulta del Encargado actual

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-2 |
| Origen SRS | RF-2.1–RF-2.2; RN-2.1–RN-2.2 |
| Tarjeta y CU | #6 · 2.1 Crear/editar local · 2.2 Desactivar local · 2.3 Listar locales · 2.4 Encargado actual |
| Prioridad indicada | Crítica |
| Actor | Dueño |
| Alcance | Locales y consulta del Encargado actual |
| Dependencias funcionales | #2 |
| Prerrequisitos técnicos | #39; #1–#3 para FKs diferidas; #7 para consulta con Encargado |

#### Descripción (INVEST)

Como Dueño, quiero identificar mis locales y saber quién tiene acceso a cada uno, para organizar la operación por establecimiento.

La unidad de entrega es locales y consulta del encargado actual. Se verifica con fixtures de los prerrequisitos. La estimación considera 1 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: dos locales.
  **Cuando** consulto los locales y su Encargado actual,
  **Entonces** PostgreSQL devuelve ambos y permite identificar el local sin Encargado asignado; con #7 se comprueba el Encargado actual.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: un nombre duplicado.
  **Cuando** intento duplicar un nombre o desactivo un local con historial,
  **Entonces** PostgreSQL rechaza el alta; al desactivar, Integración conserva las referencias históricas y bloquea nuevas operaciones donde corresponda.

#### Detalle técnico

- **Reglas y responsabilidades.** Crear local y completar FKs de usuario y bitácora en 01_ddl/04_alter/. Consulta con relación opcional al Encargado activo, habilitada con #7; FastAPI autoriza la desactivación.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-006.yaml`, `01_ddl/04_alter/hu-db-006.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-006.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `local` (nueva), `usuario` (#1), `bitacora` (#3).
  - `local` · `id_local` BIGINT [PK], `nombre` VARCHAR(80) [UK], `direccion` VARCHAR(150) [opcional], `inicio_conteo_semestral` DATE [opcional], `activo` BOOLEAN, `creado_en` TIMESTAMPTZ.
- **Claves diferidas.** Crear primero las tablas nuevas y agregar después las referencias que esta entrega habilita.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-2.1–RF-2.2; RN-2.1–RN-2.2 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Política de desactivación con operaciones abiertas y criterio de nombre único.
- Preparar datos de éxito y de error con resultados esperados para locales y consulta del encargado actual.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-006` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-007"></a>
### HU-DB-007 · Alta y asignación inicial de Encargado

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-1 |
| Origen SRS | RF-1.4; RN-1.2, RN-1.10 |
| Tarjeta y CU | #7 · 1.8 Registrar Encargado y asignarlo a un local |
| Prioridad indicada | Crítica |
| Actor | Dueño |
| Alcance | Alta y asignación inicial de Encargado |
| Dependencias funcionales | #4, #6 |
| Prerrequisitos técnicos | #1–#4, #6 |

#### Descripción (INVEST)

Como Dueño, quiero asignar un Encargado a un local con evidencia del aviso, para habilitar a la persona que operará el establecimiento.

La unidad de entrega es alta y asignación inicial de encargado. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: un local activo.
  **Cuando** confirmo el alta del Encargado,
  **Entonces** la prueba de integración comprueba un único local, rol y aceptación persistidos.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: dos altas simultáneas para el mismo local.
  **Cuando** confirmo altas en competencia o referencio un local inexistente,
  **Entonces** solo una confirma. Con local inexistente, PostgreSQL rechaza la referencia.

#### Detalle técnico

- **Reglas y responsabilidades.** Índice parcial para Encargado activo: si el rol vive en usuario_rol, un índice de usuario no puede consultar esa tabla; acordar un discriminador coherente, una estructura de asignación o una garantía transaccional con bloqueo por local. FastAPI limita acceso al local.
- **Archivos y orden.** `01_ddl/04_alter/hu-db-007.yaml`, `01_ddl/10_indexes/hu-db-007.yaml` para índices confirmados. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-007.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `usuario` (#1), `usuario_rol` (#2), `aceptacion_aviso` (#4), `local` (#6).
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-1.4; RN-1.2, RN-1.10 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Mecanismo de unicidad aprobado y fixture concurrente con dos Encargados.
- Preparar datos de éxito y de error con resultados esperados para alta y asignación inicial de encargado.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-007` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-008"></a>
### HU-DB-008 · Relevo y desactivación de usuarios

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-1 |
| Origen SRS | RF-1.5–RF-1.6, RF-1.9; RN-1.4, RN-1.6, RN-1.9 |
| Tarjeta y CU | #8 · 1.12 Cambiar Encargado · 1.13 Revocar acceso · 1.14 Desactivar/reactivar · 1.15 Validar Principal · 1.16 Rechazar |
| Prioridad indicada | Media |
| Actor | Dueño |
| Alcance | Relevo y desactivación de usuarios |
| Dependencias funcionales | #7 |
| Prerrequisitos técnicos | #1–#3, #7 |

#### Descripción (INVEST)

Como Dueño, quiero relevar a un Encargado y conservar sus operaciones, para retirar acceso sin perder historial.

La unidad de entrega es relevo y desactivación de usuarios. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: un relevo válido.
  **Cuando** confirmo el relevo de Encargado,
  **Entonces** la prueba de integración verifica asignación activa nueva, revocación del anterior y bitácora después de confirmar.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: fallo al asignar al nuevo.
  **Cuando** intento completar el relevo o desactivar al Principal,
  **Entonces** la prueba de integración verifica reversión completa; un intento de desactivar al Principal se rechaza.

#### Detalle técnico

- **Reglas y responsabilidades.** Reutilizar identidad y unicidad de #2/#7. FastAPI bloquea local, desactiva o reasigna según política, invalida sesiones y conserva FKs en ventas y demás operaciones.
- **Archivos y orden.** Prueba de contrato sobre los changesets de los prerrequisitos. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-008.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `usuario` (#1), `usuario_rol` (#2), `sesion` (#1), `bitacora` (#3).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-1.5–RF-1.6, RF-1.9; RN-1.4, RN-1.6, RN-1.9 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir tratamiento del Encargado saliente y condiciones de reactivación sin colisión.
- Preparar datos de éxito y de error con resultados esperados para relevo y desactivación de usuarios.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-008` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-009"></a>
### HU-DB-009 · Vendedores por local

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-2 |
| Origen SRS | RF-2.3–RF-2.5; RN-2.3–RN-2.4 |
| Tarjeta y CU | #9 · 2.5 Registrar vendedor · 2.6 Editar · 2.7 Desactivar · 2.8 Listar activos · 2.9 Filtrar por local |
| Prioridad indicada | Media |
| Actor | Dueño |
| Alcance | Vendedores por local |
| Dependencias funcionales | #6 |
| Prerrequisitos técnicos | #6 |

#### Descripción (INVEST)

Como Dueño, quiero mantener el listado de vendedores de cada local, para atribuir ventas y dañados a la persona correspondiente.

La unidad de entrega es vendedores por local. Se verifica con fixtures de los prerrequisitos. La estimación considera 1 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: Dados vendedores de dos locales.
  **Cuando** consulto vendedores activos de A,
  **Entonces** PostgreSQL devuelve solo los activos de A.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: un local inexistente.
  **Cuando** inserto el vendedor o desactivo uno con historial,
  **Entonces** PostgreSQL rechaza el vendedor; Integración comprueba que desactivarlo conserva operaciones de #18/#26.

#### Detalle técnico

- **Reglas y responsabilidades.** FK obligatoria a local; evaluar índice por local para listado de activos. FastAPI valida pertenencia y vigencia al operar; la identificación del vendedor es un dato de negocio.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-009.yaml`, `01_ddl/10_indexes/hu-db-009.yaml` para índices confirmados. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-009.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `vendedor` (nueva).
  - `vendedor` · `id_vendedor` BIGINT [PK], `nombre` VARCHAR(100), `id_local` BIGINT [FK, → local], `activo` BOOLEAN, `creado_en` TIMESTAMPTZ.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-2.3–RF-2.5; RN-2.3–RN-2.4 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir si se admite corregir el local del vendedor con historial.
- Preparar datos de éxito y de error con resultados esperados para vendedores por local.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-009` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.


## Etapa 3 · Catálogo e inventario

<a id="hu-db-010"></a>
### HU-DB-010 · Catálogo y nombre normalizado

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-3 |
| Origen SRS | RF-3.1–RF-3.2, RF-3.7, RF-3.10; RN-3.1, RN-3.5–RN-3.6, RN-3.8, RN-3.10 |
| Tarjeta y CU | #10 · 3.1 Crear/editar producto · 3.2 SKU único · 3.3 Categorías · 3.4 Desactivar |
| Prioridad indicada | Crítica |
| Actor | Dueño |
| Alcance | Catálogo y nombre normalizado |
| Dependencias funcionales | #2 |
| Prerrequisitos técnicos | #39 |

#### Descripción (INVEST)

Como Dueño, quiero reconocer cada producto por su nombre, para evitar duplicados al registrar mercancía.

La unidad de entrega es catálogo y nombre normalizado. Se verifica con fixtures de los prerrequisitos. La estimación considera 2 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: categoría disponible.
  **Cuando** registro el producto,
  **Entonces** PostgreSQL lo devuelve como pendiente mediante precio nulo.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: los datos de fallo o límite especificados en el DoR.
  **Cuando** repito el alta normalizada o envío días o mínimo negativos,
  **Entonces** Con «Fúnda  Negra» y « funda negra », la segunda alta se rechaza en PostgreSQL; también se rechazan días o mínimo negativos.

#### Detalle técnico

- **Reglas y responsabilidades.** Unicidad por nombre normalizado, sin SKU; definir normalización reproducible de case, tildes y espacios, incluyendo índice o clave derivada si corresponde. Categoría opcional; pendiente derivado de precio. FastAPI advierte antes de renombrar.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-010.yaml`, `01_ddl/10_indexes/hu-db-010.yaml` para índices confirmados. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-010.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `categoria` (nueva), `producto` (nueva).
  - `categoria` · `id_categoria` BIGINT [PK], `nombre` VARCHAR(60) [UK], `margen` NUMERIC(5,2) [opcional], `activa` BOOLEAN.
  - `producto` · `id_producto` BIGINT [PK], `nombre` VARCHAR(150) [UK], `id_categoria` BIGINT [FK, opcional, → categoria], `margen` NUMERIC(5,2) [opcional], `precio_venta` NUMERIC(12,2) [opcional], `stock_minimo` INTEGER, `dias_garantia` INTEGER, `activo` BOOLEAN, `creado_en` TIMESTAMPTZ.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-3.1–RF-3.2, RF-3.7, RF-3.10; RN-3.1, RN-3.5–RN-3.6, RN-3.8, RN-3.10 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir normalización Unicode y alcance para categorías/proveedores; acordar valores iniciales de mínimo y garantía.
- Preparar datos de éxito y de error con resultados esperados para catálogo y nombre normalizado.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-010` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-011"></a>
### HU-DB-011 · Precios, margen e historial

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-3 |
| Origen SRS | RF-3.3–RF-3.4, RF-3.8; RN-3.2, RN-3.7 |
| Tarjeta y CU | #11 · 3.5 Margen · 3.6 Precio final · 3.7 Precio sugerido · 3.8 Historial de precios |
| Prioridad indicada | Crítica |
| Actor | Dueño |
| Alcance | Precios, margen e historial |
| Dependencias funcionales | #10 |
| Prerrequisitos técnicos | #1, #6, #10; #12 ofrece costo de entrada |

#### Descripción (INVEST)

Como Dueño, quiero fijar precios y conservar cambios de margen, para saber qué valor se aplicó y quién lo cambió.

La unidad de entrega es precios, margen e historial. Se verifica con fixtures de los prerrequisitos. La estimación considera 2 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: costo 100 y margen efectivo 20 %.
  **Cuando** calculo el sugerido y confirmo el precio final,
  **Entonces** la prueba de integración obtiene sugerido 120 y, al fijar 125, comprueba historial con autor y valores anterior/nuevo.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: un registro de historial que apunte a producto y categoría a la vez.
  **Cuando** confirmo el cambio o intento registrar historial con dos destinos,
  **Entonces** PostgreSQL rechaza la fila; un fallo de historial revierte el cambio de precio en integración.

#### Detalle técnico

- **Reglas y responsabilidades.** PK de costo por producto/local; costo actualizado por #12. FastAPI calcula sugerido y precedencia de margen; historial con exactamente un destino y dominio de campo coherente.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-011.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-011.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `producto_costo_local` (nueva), `historial_precio_margen` (nueva), `producto` (#10), `categoria` (#10).
  - `producto_costo_local` · `id_producto` BIGINT [PK, FK, → producto], `id_local` BIGINT [PK, FK, → local], `costo_promedio` NUMERIC(12,2), `actualizado_en` TIMESTAMPTZ.
  - `historial_precio_margen` · `id_historial` BIGINT [PK], `id_producto` BIGINT [FK, opcional, → producto], `id_categoria` BIGINT [FK, opcional, → categoria], `campo` VARCHAR(10), `valor_anterior` NUMERIC(12,2) [opcional], `valor_nuevo` NUMERIC(12,2), `cambiado_por` BIGINT [FK, → usuario], `cambiado_en` TIMESTAMPTZ.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-3.3–RF-3.4, RF-3.8; RN-3.2, RN-3.7 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Unidad y rango de margen, redondeo COP, precedencia y edición de un valor a nulo.
- Preparar datos de éxito y de error con resultados esperados para precios, margen e historial.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-011` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-012"></a>
### HU-DB-012 · Cargas manuales y libro de inventario

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-4/3 |
| Origen SRS | RF-4.1, RF-4.9; RF-3.5; RN-4.1–RN-4.3, RN-4.6, RN-4.8, RN-4.10 |
| Tarjeta y CU | #12 · 4.1 Entrada manual · 4.10 Aplicar entradas · 4.11 Calcular stock · 3.9 Costo promedio |
| Prioridad indicada | Crítica |
| Actor | Dueño |
| Alcance | Cargas manuales y libro de inventario |
| Dependencias funcionales | #10, #11, #3 |
| Prerrequisitos técnicos | #1, #3, #6, #10–#11; FKs de orígenes futuros en #18, #23, #26 y #33 |

#### Descripción (INVEST)

Como Dueño, quiero conservar el documento y las líneas de cada entrada, para saber qué mercancía ingresó y a qué costo.

La unidad de entrega es cargas manuales y libro de inventario. Se verifica con fixtures de los prerrequisitos. La estimación considera 4 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: 10 unidades a 100 y 10 nuevas a 200.
  **Cuando** confirmo la carga manual,
  **Entonces** la prueba de integración verifica documento, líneas, saldo 20 y promedio 150 por local, usando registrada_en.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: documento activo duplicado, cantidad/costo no positivo o movimiento con dos orígenes.
  **Cuando** confirmo la carga o inserto un movimiento inválido,
  **Entonces** PostgreSQL rechaza la escritura; si falla una línea, Integración verifica ausencia de carga parcial.

#### Detalle técnico

- **Reglas y responsabilidades.** Proveedor por nombre normalizado; unicidad parcial proveedor/documento activo numerado; documento sin número genera aviso por proveedor/fecha/total, sin unicidad dura. PK carga/producto; total derivado. Kardex con exactamente un origen y FKs diferidas por entrega, sin habilitar orígenes futuros antes de su FK. FastAPI bloquea la operación por producto/local y actualiza costo y bitácora al confirmar.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-012.yaml`, `01_ddl/04_alter/hu-db-012.yaml`, `01_ddl/10_indexes/hu-db-012.yaml` para índices confirmados. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-012.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `proveedor` (nueva), `carga` (nueva), `carga_linea` (nueva), `movimiento_inventario` (nueva), `producto_costo_local` (#11).
  - `proveedor` · `id_proveedor` BIGINT [PK], `nombre` VARCHAR(120) [UK], `creado_en` TIMESTAMPTZ.
  - `carga` · `id_carga` BIGINT [PK], `tipo` VARCHAR(10), `id_proveedor` BIGINT [FK, opcional, → proveedor], `id_local` BIGINT [FK, → local], `numero_documento` VARCHAR(40) [opcional], `fecha_documento` DATE [opcional], `registrada_en` TIMESTAMPTZ, `registrada_por` BIGINT [FK, → usuario], `anulada_en` TIMESTAMPTZ [opcional], `anulada_por` BIGINT [FK, opcional, → usuario], `motivo_anulacion` TEXT [opcional].
  - `carga_linea` · `id_carga` BIGINT [PK, FK, → carga], `id_producto` BIGINT [PK, FK, → producto], `cantidad` INTEGER, `costo_unitario` NUMERIC(12,2).
  - `movimiento_inventario` · `id_movimiento` BIGINT [PK], `id_producto` BIGINT [FK, → producto], `id_local` BIGINT [FK, → local], `tipo` VARCHAR(20), `cantidad` INTEGER, `registrado_en` TIMESTAMPTZ, `id_carga` BIGINT [FK, opcional, → carga], `numero_venta` BIGINT [FK, opcional, → venta], `id_postventa` BIGINT [FK, opcional, → postventa], `id_danado` BIGINT [FK, opcional, → danado], `id_inventario_fisico` BIGINT [FK, opcional, → inventario_fisico].
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-4.1, RF-4.9; RF-3.5; RN-4.1–RN-4.3, RN-4.6, RN-4.8, RN-4.10 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Fijar dominios de tipo, signo y precedencia temporal; acuerdo sobre documento sin número y precisión.
- Preparar datos de éxito y de error con resultados esperados para cargas manuales y libro de inventario.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-012` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-013"></a>
### HU-DB-013 · Inventario inicial por local

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-4 |
| Origen SRS | RF-4.8; RN-4.5 |
| Tarjeta y CU | #13 · 4.2 Registrar inventario inicial |
| Prioridad indicada | Crítica |
| Actor | Dueño |
| Alcance | Inventario inicial por local |
| Dependencias funcionales | #12 |
| Prerrequisitos técnicos | #12 |

#### Descripción (INVEST)

Como Dueño, quiero registrar el primer conteo de cada local, para partir de un saldo de mercancía comprobable.

La unidad de entrega es inventario inicial por local. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: dos locales sin inventario inicial.
  **Cuando** registro el inventario inicial en cada local,
  **Entonces** PostgreSQL devuelve dos cargas y saldos separados.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: un inicial activo en A.
  **Cuando** intento registrar otro inicial activo para A,
  **Entonces** PostgreSQL rechaza un segundo inicial activo para A.

#### Detalle técnico

- **Reglas y responsabilidades.** Reusar la carga tipo inicial con índice parcial por local; FastAPI valida que represente el punto de partida y contabiliza líneas y costo en una transacción.
- **Archivos y orden.** `01_ddl/04_alter/hu-db-013.yaml`, `01_ddl/10_indexes/hu-db-013.yaml` para índices confirmados. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-013.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `carga` (#12), `carga_linea` (#12), `movimiento_inventario` (#12).
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-4.8; RN-4.5 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir proveedor y fecha opcionales según tipo y si se admite inicial después de otras entradas.
- Preparar datos de éxito y de error con resultados esperados para inventario inicial por local.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-013` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-014"></a>
### HU-DB-014 · Consulta de inventario operativo

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-4 |
| Origen SRS | RF-4.9–RF-4.10; RN-4.1, RN-4.3 |
| Tarjeta y CU | #14 · 4.12 Consultar inventario |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Consulta de inventario operativo |
| Dependencias funcionales | #12 |
| Prerrequisitos técnicos | #11–#12 |

#### Descripción (INVEST)

Como Dueño, quiero consultar saldo, costo y valor por local, para verificar las existencias después de una carga.

La unidad de entrega es consulta de inventario operativo. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: entradas y salidas del mismo producto en dos locales.
  **Cuando** consulto inventario del local A,
  **Entonces** PostgreSQL devuelve el saldo neto de A y su valoración.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: acceso de Encargado.
  **Cuando** consulto inventario como Encargado,
  **Entonces** la prueba de integración rechaza la consulta de stock y costo.

#### Detalle técnico

- **Reglas y responsabilidades.** Consulta reutilizable en 01_ddl/05_views/ si se comparte con #29, con índice candidato por local/producto en 01_ddl/10_indexes/. FastAPI aplica permisos y filtros.
- **Archivos y orden.** `01_ddl/10_indexes/hu-db-014.yaml` para índices confirmados, `01_ddl/05_views/hu-db-014.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-014.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `movimiento_inventario` (#12), `producto_costo_local` (#11), `producto` (#10).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-4.9–RF-4.10; RN-4.1, RN-4.3 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir alcance de productos sin movimientos y costo ausente.
- Preparar datos de éxito y de error con resultados esperados para consulta de inventario operativo.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-014` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-015"></a>
### HU-DB-015 · Confirmación atómica de cargas CSV

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-4 |
| Origen SRS | RF-4.2–RF-4.7; RN-4.4, RN-4.6–RN-4.8 |
| Tarjeta y CU | #15 · 4.3 Plantilla CSV · 4.4 Cargar CSV · 4.5 Validar · 4.6 Vista previa · 4.7 Filas con error · 4.8 Guardar todo o nada · 4.9 Crear productos con SKU nuevo |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Confirmación atómica de cargas CSV |
| Dependencias funcionales | #12, #13 |
| Prerrequisitos técnicos | #10–#13 |

#### Descripción (INVEST)

Como Dueño, quiero previsualizar y confirmar un archivo de mercancía, para evitar cargas parciales y altas accidentales.

La unidad de entrega es confirmación atómica de cargas csv. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: una descripción conocida y otra nueva.
  **Cuando** confirmo la carga CSV,
  **Entonces** la prueba de integración comprueba reutilización, producto nuevo pendiente y saldos correctos.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: descripción repetida al normalizar, valor no positivo o fallo de última línea.
  **Cuando** valido y confirmo el CSV,
  **Entonces** la prueba de integración comprueba errores por fila y ausencia de nuevas filas persistidas en toda la operación.

#### Detalle técnico

- **Reglas y responsabilidades.** Reusar #10/#12; FastAPI prepara plantilla, valida encabezados, prevé suma y coincidencias, revalida al confirmar y escribe todo, incluido proveedor y productos nuevos, en una transacción. PostgreSQL resuelve colisiones concurrentes mediante unicidad.
- **Archivos y orden.** Prueba de contrato sobre los changesets de los prerrequisitos. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-015.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `proveedor` (#12), `producto` (#10), `carga` (#12), `carga_linea` (#12), `movimiento_inventario` (#12), `producto_costo_local` (#11).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-4.2–RF-4.7; RN-4.4, RN-4.6–RN-4.8 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir formato de fechas/decimales, límite del archivo y política de reintento.
- Preparar datos de éxito y de error con resultados esperados para confirmación atómica de cargas csv.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-015` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.


## Etapa 4 · Operación diaria

Entrega 1 · MVP operativo: el Dueño carga y fija precios, el Encargado vende y cierra caja

<a id="hu-db-016"></a>
### HU-DB-016 · Panel y lectura por destinatario

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-9 |
| Origen SRS | RF-9.1–RF-9.2; RN-9.1–RN-9.2 |
| Tarjeta y CU | #16 · 9.1 Panel · 9.2 Marcar leídas · 9.3 Alertas del rol · 9.4 Generar alerta |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Panel y lectura por destinatario |
| Dependencias funcionales | #2 |
| Prerrequisitos técnicos | #1–#2, #6 |

#### Descripción (INVEST)

Como Dueño, quiero ver mis alertas pendientes y marcarlas leídas, para seguir incidencias sin perder las recién recibidas.

La unidad de entrega es panel y lectura por destinatario. Se verifica con fixtures de los prerrequisitos. La estimación considera 3 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: una alerta para dos usuarios.
  **Cuando** marco el aviso como leído para el primer usuario,
  **Entonces** PostgreSQL devuelve el otro como no leído.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: el mismo destinatario duplicado.
  **Cuando** duplico el destinatario o marco un aviso ajeno,
  **Entonces** PostgreSQL rechaza la fila; Integración rechaza marcar una alerta ajena.

#### Detalle técnico

- **Reglas y responsabilidades.** Sembrar tipos para eventos de #18, #20, #24–26, #29 y #35. PK alerta/usuario; índice candidato por usuario para no leídas. FastAPI crea destinatarios autorizados y limita al Encargado a caja descuadrada de su local.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-016.yaml`, `01_ddl/10_indexes/hu-db-016.yaml` para índices confirmados, `02_dml/00_inserts/hu-db-016.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-016.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** tipos de notificación según los eventos habilitados.
- **Modelo afectado.** `tipo_notificacion` (nueva), `notificacion` (nueva), `notificacion_destinatario` (nueva).
  - `tipo_notificacion` · `id_tipo` SMALLINT [PK], `codigo` VARCHAR(30) [UK], `nombre` VARCHAR(60), `icono` VARCHAR(30), `tono` VARCHAR(15).
  - `notificacion` · `id_notificacion` BIGINT [PK], `id_tipo` SMALLINT [FK, → tipo_notificacion], `id_local` BIGINT [FK, opcional, → local], `mensaje` TEXT, `creada_en` TIMESTAMPTZ, `correo_enviado_en` TIMESTAMPTZ [opcional].
  - `notificacion_destinatario` · `id_notificacion` BIGINT [PK, FK, → notificacion], `id_usuario` BIGINT [PK, FK, → usuario], `leida_en` TIMESTAMPTZ [opcional].
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-9.1–RF-9.2; RN-9.1–RN-9.2 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Tipos y destinatarios definidos; política del correo se completa en #36.
- Preparar datos de éxito y de error con resultados esperados para panel y lectura por destinatario.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-016` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-017"></a>
### HU-DB-017 · Proyección de catálogo para Encargado

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-3 |
| Origen SRS | RF-3.6; RN-3.4, RN-3.6 |
| Tarjeta y CU | #17 · 3.10 Catálogo del Encargado · 3.11 Ocultar costo, margen y cantidades |
| Prioridad indicada | Crítica |
| Actor | Encargado |
| Alcance | Proyección de catálogo para Encargado |
| Dependencias funcionales | #7, #11 |
| Prerrequisitos técnicos | #7, #10–#11 |

#### Descripción (INVEST)

Como Encargado, quiero consultar los productos listos para vender y su precio, para atender al cliente desde mi catálogo.

La unidad de entrega es proyección de catálogo para encargado. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: un producto activo con precio y otro pendiente.
  **Cuando** consulto el catálogo del Encargado,
  **Entonces** la prueba de integración recibe solo nombre y precio del primero.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: un producto inactivo o un intento de consultar costos.
  **Cuando** consulto el catálogo o solicito el costo,
  **Entonces** la prueba de integración verifica exclusión o denegación según la operación.

#### Detalle técnico

- **Reglas y responsabilidades.** Proyección de solo nombre y precio, opcionalmente vista en 01_ddl/05_views/; FastAPI evita exponer otros campos y valida sesión y local. La vista no sustituye autorización.
- **Archivos y orden.** `01_ddl/05_views/hu-db-017.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-017.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `producto` (#10).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-3.6; RN-3.4, RN-3.6 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Acordar contrato de salida y si el catálogo incluye todos los ofertables o solo surtido local, sin filtrar por saldo de forma que lo revele.
- Preparar datos de éxito y de error con resultados esperados para proyección de catálogo para encargado.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-017` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-018"></a>
### HU-DB-018 · Registro transaccional de ventas

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-5/9 |
| Origen SRS | RF-5.1–RF-5.5, RF-9.4; RN-5.1–RN-5.7, RN-3.6, RNF-3 |
| Tarjeta y CU | #18 · 5.1 Registrar venta · 5.2 Validar existencias · 5.3 Rechazar por stock · 5.4 N.º consecutivo · 5.5 Vence garantía · 5.6 Ingreso a caja · 9.11 Venta bajo costo |
| Prioridad indicada | Crítica |
| Actor | Encargado |
| Alcance | Registro transaccional de ventas |
| Dependencias funcionales | #7, #11, #12, #13, #16, #17 |
| Prerrequisitos técnicos | #3, #7, #9–#13, #16–#17; #23 completa FK de postventa en caja |

#### Descripción (INVEST)

Como Encargado, quiero registrar una venta con recibo y garantía, para entregar el comprobante y reflejar la operación en caja.

La unidad de entrega es registro transaccional de ventas. Se verifica con fixtures de los prerrequisitos. La estimación considera 4 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: stock 5 y una venta de 2.
  **Cuando** confirmo la venta y solicito el recibo,
  **Entonces** la prueba de integración comprueba recibo único, línea con precio/costo históricos y fecha de garantía, saldo 3 e ingreso a caja; si precio menor al costo queda la alerta.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: fallo después de insertar cabecera o líneas.
  **Cuando** confirmo las operaciones y consulto todas sus escrituras,
  **Entonces** la prueba de integración verifica ausencia de venta, líneas, salida e ingreso; dos ventas concurrentes del último stock no pueden confirmar ambas. Con vendedor ajeno al local se rechaza.

**Escenario de reversión en cada punto de escritura**

- **Dado** un local con cinco unidades, saldo de caja conocido y una venta de dos unidades preparada.
  **Cuando** se fuerza un error después de cada paso, en ejecuciones separadas, tras insertar la cabecera, la línea, la salida de inventario y el ingreso a caja,
  **Entonces** una conexión nueva comprueba que no existen filas de esa venta en las cuatro tablas, el stock sigue en cinco y la caja conserva el saldo original. Verificar con la prueba transaccional de PostgreSQL y repetir mediante FastAPI.

**Escenario de competencia por la última unidad**

- **Dado** un saldo de una unidad y dos solicitudes en conexiones distintas para el mismo producto y local.
  **Cuando** las solicitudes intentan confirmar al mismo tiempo,
  **Entonces** solo una confirma y el stock queda en cero. La otra respuesta indica falta de existencias sin revelar la cantidad al Encargado. Verificar con FastAPI y PostgreSQL.

#### Detalle técnico

- **Reglas y responsabilidades.** Sembrar efectivo y transferencia; PK de recibo y línea compuesta, cantidades positivas, FK origen venta en kardex, y máximo un origen en caja. FastAPI bloquea por producto/local en orden estable, revalida disponibilidad y precio, coordina escrituras y no devuelve cantidad disponible al Encargado.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-018.yaml`, `01_ddl/04_alter/hu-db-018.yaml`, `02_dml/00_inserts/hu-db-018.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-018.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** efectivo y transferencia.
- **Modelo afectado.** `medio_pago` (nueva), `venta` (nueva), `venta_linea` (nueva), `movimiento_caja` (nueva), `movimiento_inventario` (#12).
  - `medio_pago` · `id_medio_pago` SMALLINT [PK], `nombre` VARCHAR(20) [UK].
  - `venta` · `numero_venta` BIGINT [PK], `id_local` BIGINT [FK, → local], `id_usuario` BIGINT [FK, → usuario], `id_vendedor` BIGINT [FK, opcional, → vendedor], `id_medio_pago` SMALLINT [FK, → medio_pago], `vendida_en` TIMESTAMPTZ, `anulada_en` TIMESTAMPTZ [opcional], `anulada_por` BIGINT [FK, opcional, → usuario], `motivo_anulacion` TEXT [opcional].
  - `venta_linea` · `numero_venta` BIGINT [PK, FK, → venta], `id_producto` BIGINT [PK, FK, → producto], `cantidad` INTEGER, `precio_unitario` NUMERIC(12,2), `costo_unitario` NUMERIC(12,2), `fecha_vencimiento_garantia` DATE.
  - `movimiento_caja` · `id_movimiento_caja` BIGINT [PK], `id_local` BIGINT [FK, → local], `tipo` VARCHAR(7), `monto` NUMERIC(12,2), `id_medio_pago` SMALLINT [FK, → medio_pago], `numero_venta` BIGINT [FK, opcional, → venta], `id_postventa` BIGINT [FK, opcional, → postventa], `descripcion` VARCHAR(150) [opcional], `registrado_por` BIGINT [FK, → usuario], `registrado_en` TIMESTAMPTZ.
- **Claves diferidas.** Crear primero las tablas nuevas y agregar después las referencias que esta entrega habilita.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-5.1–RF-5.5, RF-9.4; RN-5.1–RN-5.7, RN-3.6, RNF-3 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir alcance del consecutivo y huecos de secuencia, día colombiano y contrato de bloqueo común.
- Preparar datos de éxito y de error con resultados esperados para registro transaccional de ventas.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-018` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-019"></a>
### HU-DB-019 · Ventas y caja del día

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-5/8 |
| Origen SRS | RF-5.7, RF-8.9–RF-8.10; RN-5.4, RN-8.4 |
| Tarjeta y CU | #19 · 5.7 = 8.9 Ventas del día · 5.8 = 8.15 Limitar al local · 8.10 Resumen de caja |
| Prioridad indicada | Crítica |
| Actor | Encargado |
| Alcance | Ventas y caja del día |
| Dependencias funcionales | #18 |
| Prerrequisitos técnicos | #18; #20 agrega diferencia al existir cierre |

#### Descripción (INVEST)

Como Encargado, quiero ver qué vendí y el resumen de caja de hoy, para seguir la operación de mi local.

La unidad de entrega es ventas y caja del día. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: ventas y movimientos a ambos lados de la medianoche colombiana.
  **Cuando** consulto ventas y caja del día,
  **Entonces** la consulta del día devuelve solo el intervalo local correcto y agrega ingresos menos egresos.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: Encargado de A solicitando B u otro día.
  **Cuando** solicito otro local u otro día como Encargado,
  **Entonces** la prueba de integración deniega; el Dueño autorizado puede consultar el día en varios locales.

#### Detalle técnico

- **Reglas y responsabilidades.** Consultas por local/fecha con límites de instante; candidatos de índice por local y vendida_en/registrado_en. Integrar diferencia calculada con #20 y proyección sin costos para Encargado.
- **Archivos y orden.** `01_ddl/10_indexes/hu-db-019.yaml` para índices confirmados, `01_ddl/05_views/hu-db-019.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-019.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `venta` (#18), `venta_linea` (#18), `movimiento_caja` (#18), `cierre_caja` (#20).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-5.7, RF-8.9–RF-8.10; RN-5.4, RN-8.4 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Acordar tratamiento de ventas anuladas y presentación de efectivo/transferencia.
- Preparar datos de éxito y de error con resultados esperados para ventas y caja del día.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-019` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-020"></a>
### HU-DB-020 · Retiros y cierre diario de caja

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-5/9 |
| Origen SRS | RF-5.6, RF-5.10; RF-9.5; RN-5.7 |
| Tarjeta y CU | #20 · 5.12 Retiro de caja · 5.13 Cierre · 5.14 Esperado, contado y diferencia · 9.10 Caja descuadrada |
| Prioridad indicada | Alta |
| Actor | Encargado |
| Alcance | Retiros y cierre diario de caja |
| Dependencias funcionales | #18, #16 |
| Prerrequisitos técnicos | #16, #18 |

#### Descripción (INVEST)

Como Encargado, quiero registrar retiros y comparar el conteo con lo esperado, para cerrar la caja e identificar diferencias.

La unidad de entrega es retiros y cierre diario de caja. Se verifica con fixtures de los prerrequisitos. La estimación considera 1 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: esperado 100 y contado 90.
  **Cuando** registro el cierre,
  **Entonces** la prueba de integración verifica cierre, diferencia de −10 y alerta al Dueño y Encargado.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: cierre repetido para el mismo local y día.
  **Cuando** intento cerrar otra vez o registrar un retiro con medio inválido,
  **Entonces** PostgreSQL lo rechaza; un retiro con medio inexistente se rechaza por FK.

#### Detalle técnico

- **Reglas y responsabilidades.** Retiro como egreso sin origen, monto positivo; cierre único local/fecha, diferencia derivada contado menos esperado. FastAPI determina ventana, registra autor y coordina cierre y alerta.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-020.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-020.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `movimiento_caja` (#18), `cierre_caja` (nueva), `notificacion` (#16).
  - `cierre_caja` · `id_cierre` BIGINT [PK], `id_local` BIGINT [FK, → local], `fecha_cierre` DATE, `monto_esperado` NUMERIC(12,2), `monto_contado` NUMERIC(12,2), `cerrado_por` BIGINT [FK, → usuario], `cerrado_en` TIMESTAMPTZ.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-5.6, RF-5.10; RF-9.5; RN-5.7 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir medio de retiro, alcance por medio y comportamiento de escrituras posteriores o concurrentes al cierre.
- Preparar datos de éxito y de error con resultados esperados para retiros y cierre diario de caja.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-020` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-021"></a>
### HU-DB-021 · Anulación de venta con compensación

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-5 |
| Origen SRS | RF-5.11; RN-5.3, RNF-3 |
| Tarjeta y CU | #21 · 5.16 Anular venta · 5.17 Devolver stock · 5.18 Ajustar caja |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Anulación de venta con compensación |
| Dependencias funcionales | #18, #20 |
| Prerrequisitos técnicos | #3, #12, #18, #20 |

#### Descripción (INVEST)

Como Dueño, quiero anular una venta errónea con motivo, para corregir existencias y caja conservando el recibo original.

La unidad de entrega es anulación de venta con compensación. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: una venta activa.
  **Cuando** confirmo la anulación,
  **Entonces** la prueba de integración verifica autor/fecha/motivo, devolución de unidades y egreso compensatorio sin borrar la venta.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: fallo en el ajuste de caja.
  **Cuando** confirmo la anulación y consulto venta, caja y stock,
  **Entonces** la prueba de integración comprueba que la venta sigue activa y el stock no cambió; una segunda anulación no duplica efectos.

#### Detalle técnico

- **Reglas y responsabilidades.** Coherencia de campos de anulación y conservación de instantáneas. FastAPI bloquea venta y saldos, valida autorización y coordina compensaciones y auditoría.
- **Archivos y orden.** `01_ddl/04_alter/hu-db-021.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-021.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `venta` (#18), `venta_linea` (#18), `movimiento_inventario` (#12), `movimiento_caja` (#18).
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-5.11; RN-5.3, RNF-3 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Política para venta con postventa, caja cerrada y costo de reincorporación.
- Preparar datos de éxito y de error con resultados esperados para anulación de venta con compensación.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-021` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-022"></a>
### HU-DB-022 · Historial de ventas y cierres

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-5 |
| Origen SRS | RF-5.8, RF-5.12 |
| Tarjeta y CU | #22 · 5.9 Ventas por rango y local · 5.15 Historial de cierres |
| Prioridad indicada | Media |
| Actor | Dueño |
| Alcance | Historial de ventas y cierres |
| Dependencias funcionales | #18, #20 |
| Prerrequisitos técnicos | #18–#20 |

#### Descripción (INVEST)

Como Dueño, quiero consultar ventas y diferencias de cierre por periodo, para revisar el desempeño de cada local.

La unidad de entrega es historial de ventas y cierres. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: cierres y ventas en dos locales.
  **Cuando** consulto el historial filtrado,
  **Entonces** PostgreSQL devuelve el conjunto esperado y sus totales derivados.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: rango invertido o acceso de Encargado al historial completo.
  **Cuando** solicito el historial con rango inválido o perfil no autorizado,
  **Entonces** la prueba de integración rechaza la petición.

#### Detalle técnico

- **Reglas y responsabilidades.** Reusar índices de #19 y unicidad de cierre; separar agregación de líneas y cierres para evitar multiplicación de filas. FastAPI limita acceso.
- **Archivos y orden.** `01_ddl/10_indexes/hu-db-022.yaml` para índices confirmados, `01_ddl/05_views/hu-db-022.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-022.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `venta` (#18), `venta_linea` (#18), `cierre_caja` (#20).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-5.8, RF-5.12 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir filtros de estado, extremos de fechas y paginación.
- Preparar datos de éxito y de error con resultados esperados para historial de ventas y cierres.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-022` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.


## Etapa 5 · Postventa y pérdidas

Entrega 2 · Postventa funcionando

<a id="hu-db-023"></a>
### HU-DB-023 · Búsqueda de recibo y persistencia común de postventa

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-5/6 |
| Origen SRS | RF-5.9; RF-6.1–RF-6.2; RN-6.1–RN-6.2, RN-6.9 |
| Tarjeta y CU | #23 · 5.10 Buscar venta · 5.11 Solo producto y garantía · 6.1 Verificar plazo · 6.2 Bloquear vencido · 6.3 Unidad ya reclamada |
| Prioridad indicada | Alta |
| Actor | Encargado |
| Alcance | Búsqueda de recibo y persistencia común de postventa |
| Dependencias funcionales | #18 |
| Prerrequisitos técnicos | #18; completa FKs de origen de #12 y #18 |

#### Descripción (INVEST)

Como Encargado, quiero verificar el plazo y las unidades reclamables de una venta, para atender cambios y garantías válidos.

La unidad de entrega es búsqueda de recibo y persistencia común de postventa. Se verifica con fixtures de los prerrequisitos. La estimación considera 1 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: línea de 3 unidades y una reclamada.
  **Cuando** busco el recibo y verifico su elegibilidad,
  **Entonces** la prueba de integración devuelve fecha, producto, vigencia y valida internamente que quedan 2 reclamables.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: producto ajeno al recibo.
  **Cuando** intento registrar el reclamo,
  **Entonces** PostgreSQL rechaza la FK compuesta; con plazo vencido o dos reclamos concurrentes que superan lo vendido, Integración rechaza el excedente.

#### Detalle técnico

- **Reglas y responsabilidades.** Una tabla para cambio y garantía, FK compuesta a venta_linea, cantidad positiva y FKs de producto entregado/autor. FastAPI bloquea línea antes de sumar reclamos de ambos tipos, valida vencimiento y limita la proyección. Añadir FKs de origen postventa en 01_ddl/04_alter/.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-023.yaml`, `01_ddl/04_alter/hu-db-023.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-023.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `venta` (#18), `venta_linea` (#18), `postventa` (nueva), `movimiento_inventario` (#12), `movimiento_caja` (#18).
  - `postventa` · `id_postventa` BIGINT [PK], `tipo` VARCHAR(10), `numero_venta` BIGINT [FK], `id_producto_devuelto` BIGINT [FK], `cantidad` INTEGER, `estado_devuelto` VARCHAR(10) [opcional], `id_producto_entregado` BIGINT [FK, opcional, → producto], `precio_unitario_entregado` NUMERIC(12,2) [opcional], `descripcion_defecto` TEXT [opcional], `registrado_por` BIGINT [FK, → usuario], `registrado_en` TIMESTAMPTZ.
- **Claves diferidas.** Crear primero las tablas nuevas y agregar después las referencias que esta entrega habilita.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-5.9; RF-6.1–RF-6.2; RN-6.1–RN-6.2, RN-6.9 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir día límite, semántica de días 0, ámbito de búsqueda del Encargado y manejo de venta anulada.
- Preparar datos de éxito y de error con resultados esperados para búsqueda de recibo y persistencia común de postventa.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-023` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-024"></a>
### HU-DB-024 · Cambios y diferencia de caja

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-6 |
| Origen SRS | RF-6.3–RF-6.5, RF-6.9; RF-9.3; RN-6.3–RN-6.5 |
| Tarjeta y CU | #24 · 6.4 Registrar cambio · 6.5 Diferencia de precio · 6.6 Movimiento de caja · 6.7 Reingresar al stock · 6.11 = 9.7 Avisar al Dueño |
| Prioridad indicada | Alta |
| Actor | Encargado |
| Alcance | Cambios y diferencia de caja |
| Dependencias funcionales | #23, #20 |
| Prerrequisitos técnicos | #3, #12, #16, #20, #23 |

#### Descripción (INVEST)

Como Encargado, quiero registrar un cambio y su diferencia de precio, para entregar el reemplazo y ajustar la caja.

La unidad de entrega es cambios y diferencia de caja. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: devolución buena y reemplazo más caro.
  **Cuando** confirmo el cambio,
  **Entonces** la prueba de integración verifica reingreso, salida del reemplazo, ingreso de diferencia y aviso al Dueño; si es más barato registra egreso.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: reemplazo sin saldo o fallo de caja.
  **Cuando** confirmo el cambio y verifico el estado persistido,
  **Entonces** la prueba de integración confirma que no se consumen unidades reclamables ni quedan movimientos parciales.

#### Detalle técnico

- **Reglas y responsabilidades.** Reusar #23; monto positivo con signo por tipo de movimiento, cero sin movimiento. FastAPI aplica precios, stock y alerta en una transacción; devolución defectuosa usa la capacidad de #25.
- **Archivos y orden.** Prueba de contrato sobre los changesets de los prerrequisitos. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-024.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `postventa` (#23), `venta_linea` (#18), `movimiento_inventario` (#12), `movimiento_caja` (#18), `notificacion` (#16).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-6.3–RF-6.5, RF-6.9; RF-9.3; RN-6.3–RN-6.5 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir precio base, método de pago para diferencia y transición de devolución defectuosa.
- Preparar datos de éxito y de error con resultados esperados para cambios y diferencia de caja.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-024` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-025"></a>
### HU-DB-025 · Garantías y reemplazos

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-6 |
| Origen SRS | RF-6.6–RF-6.9; RF-9.3; RN-6.6–RN-6.9 |
| Tarjeta y CU | #25 · 6.8 Registrar garantía · 6.9 Fuera del stock · 6.10 Descontar reemplazo sin ingreso |
| Prioridad indicada | Alta |
| Actor | Encargado |
| Alcance | Garantías y reemplazos |
| Dependencias funcionales | #23, #24 |
| Prerrequisitos técnicos | #12, #16, #23–#24 |

#### Descripción (INVEST)

Como Encargado, quiero registrar una garantía y el reemplazo entregado, para separar el producto defectuoso del stock disponible.

La unidad de entrega es garantías y reemplazos. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: producto vendido defectuoso y reemplazo disponible.
  **Cuando** confirmo la garantía,
  **Entonces** la prueba de integración registra defecto, descuenta reemplazo y deja alerta al Dueño, con cero ingresos por garantía.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: reclamo vencido, unidades ya reclamadas o fallo de reemplazo.
  **Cuando** confirmo la garantía y consulto sus efectos,
  **Entonces** la prueba de integración verifica que no quede una garantía parcial.

#### Detalle técnico

- **Reglas y responsabilidades.** Usar el tipo de garantía en postventa; el producto defectuoso ya salió al venderse, queda separado sin descontarlo dos veces. FastAPI aplica #23 y conserva evidencia de reclamo sin clasificarlo como dañado o faltante.
- **Archivos y orden.** Prueba de contrato sobre los changesets de los prerrequisitos. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-025.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `postventa` (#23), `venta_linea` (#18), `movimiento_inventario` (#12), `notificacion` (#16).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-6.6–RF-6.9; RF-9.3; RN-6.6–RN-6.9 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir cuándo se exige descripción/reemplazo y si pueden entregarse cantidades distintas.
- Preparar datos de éxito y de error con resultados esperados para garantías y reemplazos.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-025` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-026"></a>
### HU-DB-026 · Dañados con responsable y costo histórico

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-7 |
| Origen SRS | RF-7.1–RF-7.3; RF-9.3; RN-7.1–RN-7.3 |
| Tarjeta y CU | #26 · 7.1 Registrar dañado · 7.2 Descontar y registrar pérdida · 7.9 = 9.8 Avisar al Dueño |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Dañados con responsable y costo histórico |
| Dependencias funcionales | #9, #12, #16 |
| Prerrequisitos técnicos | #3, #9, #11–#12, #16 |

#### Descripción (INVEST)

Como Dueño, quiero registrar un dañado con su vendedor y costo, para conocer la pérdida del local y su causa.

La unidad de entrega es dañados con responsable y costo histórico. Se verifica con fixtures de los prerrequisitos. La estimación considera 1 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: vendedor activo del local y una unidad a costo 100.
  **Cuando** confirmo el dañado,
  **Entonces** la prueba de integración verifica pérdida histórica 100, salida de stock y alerta con responsable.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: vendedor nulo PostgreSQL rechaza; con vendedor de otro local o saldo insuficiente.
  **Cuando** confirmo el dañado y verifico el estado persistido,
  **Entonces** la prueba de integración rechaza sin registrar pérdida.

#### Detalle técnico

- **Reglas y responsabilidades.** FK obligatoria de vendedor y cantidad positiva; añadir FK de origen dañado al kardex. Evaluar FK compuesta para coherencia vendedor/local. FastAPI coordina instantánea del costo, movimiento y aviso.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-026.yaml`, `01_ddl/04_alter/hu-db-026.yaml`, `01_ddl/10_indexes/hu-db-026.yaml` para índices confirmados. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-026.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `danado` (nueva), `vendedor` (#9), `movimiento_inventario` (#12), `notificacion` (#16).
  - `danado` · `id_danado` BIGINT [PK], `id_local` BIGINT [FK, → local], `id_producto` BIGINT [FK, → producto], `id_vendedor` BIGINT [FK, → vendedor], `cantidad` INTEGER, `costo_unitario` NUMERIC(12,2), `fecha_dano` DATE, `observacion` TEXT [opcional], `registrado_por` BIGINT [FK, → usuario], `registrado_en` TIMESTAMPTZ.
- **Claves diferidas.** Crear primero las tablas nuevas y agregar después las referencias que esta entrega habilita.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-7.1–RF-7.3; RF-9.3; RN-7.1–RN-7.3 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir admisión de observación vacía y fecha de evento frente a registro.
- Preparar datos de éxito y de error con resultados esperados para dañados con responsable y costo histórico.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-026` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-027"></a>
### HU-DB-027 · Historial de postventa y dañados

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-6/7 |
| Origen SRS | RF-6.10, RF-7.7 |
| Tarjeta y CU | #27 · 6.12 Cambios y garantías · 7.3 Dañados del periodo |
| Prioridad indicada | Media |
| Actor | Dueño |
| Alcance | Historial de postventa y dañados |
| Dependencias funcionales | #24, #25, #26 |
| Prerrequisitos técnicos | #23–#26 |

#### Descripción (INVEST)

Como Dueño, quiero consultar cambios, garantías y dañados de un periodo, para revisar incidencias y responsables.

La unidad de entrega es historial de postventa y dañados. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: eventos de dos locales.
  **Cuando** consulto postventa y dañados del periodo,
  **Entonces** las consultas por fecha/local devuelven postventas separadas por tipo y dañados con su vendedor.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: Encargado ajeno al local.
  **Cuando** consulto el historial con alcance restringido,
  **Entonces** la prueba de integración rechaza acceso; vendedores desactivados siguen apareciendo en historial autorizado.

#### Detalle técnico

- **Reglas y responsabilidades.** Postventa obtiene local desde venta; índices candidatos de danado por local/fecha y de postventa por recibo/fecha contrastados con filtros. FastAPI diferencia el acceso a dañados y al listado de postventa.
- **Archivos y orden.** `01_ddl/10_indexes/hu-db-027.yaml` para índices confirmados, `01_ddl/05_views/hu-db-027.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-027.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `postventa` (#23), `venta` (#18), `danado` (#26), `vendedor` (#9).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-6.10, RF-7.7 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Confirmar permisos de Encargado para dañados de su local y fecha atribuida a cada evento.
- Preparar datos de éxito y de error con resultados esperados para historial de postventa y dañados.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-027` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.


## Etapa 6 · Reportes del Dueño

Entrega 3 · Ganancias y pérdidas por local

<a id="hu-db-028"></a>
### HU-DB-028 · Consultas base y filtros de reportes

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-8 |
| Origen SRS | RF-8.11; CU 8.16 del tablero |
| Tarjeta y CU | #28 · 8.16 Consultar reporte (base) · 8.11 Filtrar por fecha, local y producto |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Consultas base y filtros de reportes |
| Dependencias funcionales | #18 |
| Prerrequisitos técnicos | #18; #25–#26, #33–#34 para fuentes adicionales |

#### Descripción (INVEST)

Como Dueño, quiero filtrar reportes por fecha, local y producto, para comparar resultados sobre el mismo alcance.

La unidad de entrega es consultas base y filtros de reportes. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: ventas de dos productos en dos locales.
  **Cuando** aplico los filtros al reporte,
  **Entonces** PostgreSQL devuelve solo las líneas esperadas.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: rango inválido o usuario sin RF-8.
  **Cuando** ejecuto el reporte con filtros o permiso inválidos,
  **Entonces** la prueba de integración rechaza el reporte.

#### Detalle técnico

- **Reglas y responsabilidades.** Definir contrato reutilizable para intervalos semiabiertos, producto y local; extender por fuente cuando exista. Evaluar índices con el plan de consulta; FastAPI aplica permisos y presenta COP y hora colombiana.
- **Archivos y orden.** `01_ddl/10_indexes/hu-db-028.yaml` para índices confirmados, `01_ddl/05_views/hu-db-028.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-028.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `venta` (#18), `venta_linea` (#18), `producto` (#10), `local` (#6).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-8.11; CU 8.16 del tablero y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir fechas, granularidad, tamaños y datos representativos para RNF-4.
- Preparar datos de éxito y de error con resultados esperados para consultas base y filtros de reportes.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-028` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-029"></a>
### HU-DB-029 · Stock valorizado, mínimos y alerta

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-8/9 |
| Origen SRS | RF-8.1–RF-8.2, RF-9.3 |
| Tarjeta y CU | #29 · 8.1 Stock y valor · 8.2 Stock bajo · 9.9 Alertar stock bajo |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Stock valorizado, mínimos y alerta |
| Dependencias funcionales | #12, #16, #28 |
| Prerrequisitos técnicos | #11–#12, #14, #16, #28 |

#### Descripción (INVEST)

Como Dueño, quiero ver el valor y los productos debajo del mínimo, para priorizar reposiciones por local.

La unidad de entrega es stock valorizado, mínimos y alerta. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: saldo 3, mínimo 5 y costo 100.
  **Cuando** consulto stock valorizado y ejecuto la evaluación de alerta,
  **Entonces** la consulta devuelve valor 300 y clasificación de stock bajo; Integración comprueba aviso al Dueño.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: saldo igual al mínimo.
  **Cuando** evalúo el umbral o solicito la información como Encargado,
  **Entonces** el resultado no clasifica como debajo del umbral; un Encargado no recibe los datos en integración.

#### Detalle técnico

- **Reglas y responsabilidades.** Reutilizar saldo de #14, plantear vista si aporta reutilización; FastAPI define el momento de alerta y deduplicación. Correo por #36.
- **Archivos y orden.** `01_ddl/10_indexes/hu-db-029.yaml` para índices confirmados, `01_ddl/05_views/hu-db-029.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-029.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `producto` (#10), `producto_costo_local` (#11), `movimiento_inventario` (#12), `notificacion` (#16).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-8.1–RF-8.2, RF-9.3 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir tratamiento de productos sin saldo previo y repetición de alertas.
- Preparar datos de éxito y de error con resultados esperados para stock valorizado, mínimos y alerta.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-029` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-030"></a>
### HU-DB-030 · Ganancia, pérdida y comparativo por local

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-8 |
| Origen SRS | RF-8.3–RF-8.5; RN-8.1–RN-8.3, RN-8.5 |
| Tarjeta y CU | #30 · 8.13 Calcular ganancia/pérdida · 8.14 Garantías aparte · 8.3 Por producto · 8.4 Por local · 8.5 Comparativo |
| Prioridad indicada | Crítica |
| Actor | Dueño |
| Alcance | Ganancia, pérdida y comparativo por local |
| Dependencias funcionales | #18, #25, #26, #28 |
| Prerrequisitos técnicos | #18, #25–#26, #28; #34 añade faltantes |

#### Descripción (INVEST)

Como Dueño, quiero comparar margen real y pérdidas entre locales, para identificar dónde gana y pierde el negocio.

La unidad de entrega es ganancia, pérdida y comparativo por local. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: ventas sobre y bajo costo, dañados y garantías.
  **Cuando** consulto ganancias y pérdidas del periodo,
  **Entonces** la consulta separa contribuciones usando costos históricos y garantiza que la venta bajo costo se descuente una sola vez; con #34 incluye faltantes cerrados.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: cambio posterior de costo de catálogo.
  **Cuando** recalculo el histórico después de cambiar el catálogo,
  **Entonces** PostgreSQL devuelve el mismo histórico; una garantía queda fuera de la pérdida del local.

#### Detalle técnico

- **Reglas y responsabilidades.** Agregar cada fuente antes de unir por producto/local/periodo. Usar instantáneas de costo, excluir efectos anulados según política y separar garantías. Vista normal si se comparte la consulta, con plan medido. FastAPI aplica acceso y presenta el comparativo.
- **Archivos y orden.** `01_ddl/10_indexes/hu-db-030.yaml` para índices confirmados, `01_ddl/05_views/hu-db-030.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-030.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `venta` (#18), `venta_linea` (#18), `danado` (#26), `postventa` (#23), `inventario_fisico` (#33), `inventario_fisico_linea` (#33).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-8.3–RF-8.5; RN-8.1–RN-8.3, RN-8.5 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Acordar denominador del margen, tratamiento de anulaciones/postventa y reconciliación de faltantes con monto manual.
- Preparar datos de éxito y de error con resultados esperados para ganancia, pérdida y comparativo por local.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-030` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-031"></a>
### HU-DB-031 · Rotación y reportes de incidencias

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-8 |
| Origen SRS | RF-8.6–RF-8.8 |
| Tarjeta y CU | #31 · 8.6 Más vendidos y sin movimiento · 8.7 Dañados por vendedor · 8.8 Cambios y garantías |
| Prioridad indicada | Media |
| Actor | Dueño |
| Alcance | Rotación y reportes de incidencias |
| Dependencias funcionales | #26, #27, #28 |
| Prerrequisitos técnicos | #12, #18, #26–#28 |

#### Descripción (INVEST)

Como Dueño, quiero identificar productos sin movimiento y motivos de incidencia, para ajustar compras y revisar la operación.

La unidad de entrega es rotación y reportes de incidencias. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: un producto sin actividad, otro vendido y dañados de dos vendedores.
  **Cuando** consulto rotación e incidencias,
  **Entonces** las consultas incluyen el primero, ordenan ventas por unidades y separan incidencias por vendedor/tipo.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: una garantía.
  **Cuando** genero los reportes de incidencias con filtro local,
  **Entonces** la consulta nunca la incluye en el grupo de dañados; un filtro de local excluye los eventos ajenos.

#### Detalle técnico

- **Reglas y responsabilidades.** Usar antijoin para inactividad con alcance local/temporal acordado; reutilizar consultas de #27 y filtros de #28. Medir índices solo para patrones concretos.
- **Archivos y orden.** `01_ddl/10_indexes/hu-db-031.yaml` para índices confirmados, `01_ddl/05_views/hu-db-031.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-031.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `producto` (#10), `movimiento_inventario` (#12), `venta_linea` (#18), `danado` (#26), `postventa` (#23).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-8.6–RF-8.8 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir universo local de productos y tipos que cuentan como movimiento.
- Preparar datos de éxito y de error con resultados esperados para rotación y reportes de incidencias.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-031` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-032"></a>
### HU-DB-032 · Kardex por producto y local

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-4 |
| Origen SRS | RF-4.11; RN-4.1, RN-4.8 |
| Tarjeta y CU | #32 · 4.13 Kardex |
| Prioridad indicada | Media |
| Actor | Dueño |
| Alcance | Kardex por producto y local |
| Dependencias funcionales | #12 |
| Prerrequisitos técnicos | #12; origen ampliado por #18, #23, #26, #33 y #41 |

#### Descripción (INVEST)

Como Dueño, quiero seguir cada movimiento de un producto, para reconstruir cómo cambió el saldo.

La unidad de entrega es kardex por producto y local. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: entradas, salidas y compensaciones.
  **Cuando** consulto el kardex,
  **Entonces** PostgreSQL devuelve origen, cantidad y orden por fecha de registro más identificador, con saldo reconstruible.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: dos movimientos a la misma hora.
  **Cuando** consulto dos páginas consecutivas del kardex,
  **Entonces** la paginación conserva orden determinista y evita duplicados; un local ajeno al filtro queda fuera.

#### Detalle técnico

- **Reglas y responsabilidades.** Reutilizar el libro; índice candidato local/producto/registrado_en/id_movimiento. Conservar movimientos de carga anulada y sus compensaciones.
- **Archivos y orden.** `01_ddl/10_indexes/hu-db-032.yaml` para índices confirmados, `01_ddl/05_views/hu-db-032.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-032.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `movimiento_inventario` (#12).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-4.11; RN-4.1, RN-4.8 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir saldo de apertura al filtrar fechas y navegación a cada origen.
- Preparar datos de éxito y de error con resultados esperados para kardex por producto y local.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-032` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.


## Etapa 7 · Control y automatización

Entrega 4 · Control semestral completo

<a id="hu-db-033"></a>
### HU-DB-033 · Conteo físico y diferencias

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-7 |
| Origen SRS | RF-7.4–RF-7.6; RN-7.3–RN-7.5 |
| Tarjeta y CU | #33 · 7.4 Crear inventario físico · 7.5 Registrar conteo · 7.6 Comparar con el stock |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Conteo físico y diferencias |
| Dependencias funcionales | #12, #25 |
| Prerrequisitos técnicos | #6, #11–#12, #25 |

#### Descripción (INVEST)

Como Dueño, quiero comparar el conteo de un local con su saldo en el sistema, para detectar faltantes y sobrantes.

La unidad de entrega es conteo físico y diferencias. Se verifica con fixtures de los prerrequisitos. La estimación considera 2 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: saldo de referencia 10 y conteo 8.
  **Cuando** comparo el conteo con el saldo de referencia,
  **Entonces** PostgreSQL devuelve faltante 2; con conteo 12 devuelve sobrante 2.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: conteo negativo, producto inexistente o línea duplicada.
  **Cuando** registro el conteo inválido,
  **Entonces** PostgreSQL rechaza la fila.

#### Detalle técnico

- **Reglas y responsabilidades.** Cabecera y detalle con PK conteo/producto, instantáneas de stock y costo; agregar FK origen conteo al kardex. FastAPI toma snapshot consistente y separa garantías del disponible.
- **Archivos y orden.** `01_ddl/03_tables/hu-db-033.yaml`, `01_ddl/04_alter/hu-db-033.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-033.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `inventario_fisico` (nueva), `inventario_fisico_linea` (nueva), `movimiento_inventario` (#12).
  - `inventario_fisico` · `id_inventario_fisico` BIGINT [PK], `id_local` BIGINT [FK, → local], `fecha_conteo` DATE, `creado_por` BIGINT [FK, → usuario], `creado_en` TIMESTAMPTZ, `monto_resultante` NUMERIC(12,2) [opcional], `sentido` VARCHAR(10) [opcional], `observacion` TEXT [opcional], `cerrado_en` TIMESTAMPTZ [opcional], `cerrado_por` BIGINT [FK, opcional, → usuario].
  - `inventario_fisico_linea` · `id_inventario_fisico` BIGINT [PK, FK, → inventario_fisico], `id_producto` BIGINT [PK, FK, → producto], `stock_sistema` INTEGER, `cantidad_contada` INTEGER, `costo_unitario` NUMERIC(12,2).
- **Claves diferidas.** Crear primero las tablas nuevas y agregar después las referencias que esta entrega habilita.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-7.4–RF-7.6; RN-7.3–RN-7.5 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Fijar instante de captura y tratamiento de ventas entre conteo y cierre.
- Preparar datos de éxito y de error con resultados esperados para conteo físico y diferencias.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-033` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-034"></a>
### HU-DB-034 · Cierre físico y monto manual

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-7 |
| Origen SRS | RF-7.8–RF-7.10; RN-7.6–RN-7.8; RF-8.3–RF-8.5 |
| Tarjeta y CU | #34 · 7.7 Monto y observación · 7.8 Cerrar inventario · 7.10 Resultado (Encargado) |
| Prioridad indicada | Alta |
| Actor | Dueño |
| Alcance | Cierre físico y monto manual |
| Dependencias funcionales | #33 |
| Prerrequisitos técnicos | #3, #12, #30, #33 |

#### Descripción (INVEST)

Como Dueño, quiero cerrar el conteo con el monto que he decidido, para conservar el resultado y mostrarlo al Encargado.

La unidad de entrega es cierre físico y monto manual. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: un conteo revisado.
  **Cuando** cierro el inventario físico,
  **Entonces** la prueba de integración conserva monto manual, sentido, observación y autor, aplica el ajuste acordado y muestra al Encargado solo el resultado autorizado.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: cierre repetido o fallo en ajustes.
  **Cuando** intento cerrar y comparo el estado previo y posterior,
  **Entonces** la prueba de integración comprueba ausencia de movimientos dobles o de un cierre parcial.

#### Detalle técnico

- **Reglas y responsabilidades.** Restricciones de coherencia entre campos de cierre y monto; FastAPI bloquea conteo/saldos y coordina ajustes y bitácora. Reporte #30 usa costo de faltante, separado del monto manual.
- **Archivos y orden.** `01_ddl/04_alter/hu-db-034.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-034.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `inventario_fisico` (#33), `inventario_fisico_linea` (#33), `movimiento_inventario` (#12).
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-7.8–RF-7.10; RN-7.6–RN-7.8; RF-8.3–RF-8.5 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir cuándo ajustar sobrantes/faltantes, sentido y monto cero, conflictos por movimientos posteriores y alcance del resultado visible.
- Preparar datos de éxito y de error con resultados esperados para cierre físico y monto manual.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-034` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-035"></a>
### HU-DB-035 · Recordatorio semestral por local

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-7 |
| Origen SRS | RF-7.11; RN-7.4, RN-9.1 |
| Tarjeta y CU | #35 · 7.11 Recordar próximo inventario |
| Prioridad indicada | Media |
| Actor | Dueño |
| Alcance | Recordatorio semestral por local |
| Dependencias funcionales | #33, #16 |
| Prerrequisitos técnicos | #6, #16, #33; #36 habilita correo |

#### Descripción (INVEST)

Como Dueño, quiero recibir aviso del próximo conteo de cada local, para programar el control semestral.

La unidad de entrega es recordatorio semestral por local. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: fecha base de un local y reloj controlado.
  **Cuando** ejecuto el proceso de recordatorios,
  **Entonces** la prueba de integración verifica el aviso al vencimiento semestral y que un reintento no genere duplicados según el contrato aprobado.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: local sin fecha base.
  **Cuando** ejecuto el planificador,
  **Entonces** la prueba de integración verifica que el planificador no crea un aviso con fecha inventada.

#### Detalle técnico

- **Reglas y responsabilidades.** Usar inicio_conteo_semestral e historial; FastAPI planifica y registra alerta con #16. Definir identificación persistente del evento por local/ciclo si el modelo actual no basta.
- **Archivos y orden.** Prueba de contrato sobre los changesets de los prerrequisitos. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-035.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `local` (#6), `inventario_fisico` (#33), `notificacion` (#16).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-7.11; RN-7.4, RN-9.1 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Acordar ancla, fin de mes, anticipación, reprogramación e idempotencia.
- Preparar datos de éxito y de error con resultados esperados para recordatorio semestral por local.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-035` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-036"></a>
### HU-DB-036 · Estado de correo y continuidad del panel

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-9 |
| Origen SRS | RF-9.3, RF-9.6, RF-6.9, RF-7.3, RF-7.11; RNF-7 |
| Tarjeta y CU | #36 · 9.5 Enviar correo SMTP · 9.6 Respaldo en panel si falla |
| Prioridad indicada | Media |
| Actor | Dueño |
| Alcance | Estado de correo y continuidad del panel |
| Dependencias funcionales | #5, #16 |
| Prerrequisitos técnicos | #5, #16 |

#### Descripción (INVEST)

Como Dueño, quiero recibir alertas por correo y conservarlas en el panel, para consultarlas aunque falle SMTP.

La unidad de entrega es estado de correo y continuidad del panel. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: alerta persistida y SMTP correcto.
  **Cuando** proceso el envío de la alerta,
  **Entonces** la prueba de integración registra correo_enviado_en tras la entrega confirmada por el transporte.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: fallo SMTP simulado.
  **Cuando** proceso el correo y consulto el panel,
  **Entonces** la prueba de integración mantiene la alerta visible y sin fecha de envío.

#### Detalle técnico

- **Reglas y responsabilidades.** Reusar SMTP de #5 y panel de #16. FastAPI envía tras confirmar la transacción, protege credenciales y define reintentos; el campo actual indica éxito global, no estado por destinatario.
- **Archivos y orden.** Prueba de contrato sobre los changesets de los prerrequisitos. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-036.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `configuracion_smtp` (#5), `notificacion` (#16), `notificacion_destinatario` (#16).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-9.3, RF-9.6, RF-6.9, RF-7.3, RF-7.11; RNF-7 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir destinatario operativo, política de reintentos y si se requiere estado por destinatario; alcance de correo para venta bajo costo.
- Preparar datos de éxito y de error con resultados esperados para estado de correo y continuidad del panel.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-036` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-037"></a>
### HU-DB-037 · Consulta filtrada de bitácora

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-9 |
| Origen SRS | RF-9.8 |
| Tarjeta y CU | #37 · 9.14 Consultar bitácora · 9.15 Filtrar |
| Prioridad indicada | Media |
| Actor | Dueño |
| Alcance | Consulta filtrada de bitácora |
| Dependencias funcionales | #3 |
| Prerrequisitos técnicos | #3, #6 |

#### Descripción (INVEST)

Como Dueño, quiero filtrar la bitácora por usuario, local, acción y fecha, para reconstruir quién hizo un cambio.

La unidad de entrega es consulta filtrada de bitácora. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: acciones de varios usuarios y locales.
  **Cuando** consulto la bitácora filtrada,
  **Entonces** la consulta combinada devuelve solo las filas esperadas y permite identificar autores desactivados.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: usuario sin permiso.
  **Cuando** consulto la bitácora con filtros o permisos restringidos,
  **Entonces** la prueba de integración rechaza; un registro de alcance global no aparece al filtrar por un local concreto.

#### Detalle técnico

- **Reglas y responsabilidades.** Reutilizar bitácora; índice candidato por fecha y por combinación frecuente, sujeto a plan de consulta. FastAPI aplica permisos y paginación por fecha/ID.
- **Archivos y orden.** `01_ddl/10_indexes/hu-db-037.yaml` para índices confirmados, `01_ddl/05_views/hu-db-037.yaml` si se adopta una vista. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-037.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `bitacora` (#3), `tipo_accion` (#3), `usuario` (#1), `local` (#6).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-9.8 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Acordar combinaciones habituales, retención y tratamiento de eventos sin local.
- Preparar datos de éxito y de error con resultados esperados para consulta filtrada de bitácora.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-037` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-038"></a>
### HU-DB-038 · Datos para exportar reportes a CSV

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-8 |
| Origen SRS | RF-8.12 |
| Tarjeta y CU | #38 · 8.12 Exportar a CSV |
| Prioridad indicada | Baja |
| Actor | Dueño |
| Alcance | Datos para exportar reportes a CSV |
| Dependencias funcionales | #28, #29, #30, #31 |
| Prerrequisitos técnicos | #28–#31; #34 para faltantes incorporados |

#### Descripción (INVEST)

Como Dueño, quiero descargar los datos del reporte filtrado, para analizarlos fuera de MY CELL con los mismos resultados.

La unidad de entrega es datos para exportar reportes a csv. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: filtros dados.
  **Cuando** exporto el reporte filtrado,
  **Entonces** la prueba de integración verifica que filas y agregados del CSV coinciden con la consulta autorizada.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: usuario sin permiso o un local fuera de su alcance.
  **Cuando** solicito exportar,
  **Entonces** la prueba de integración deniega la exportación.

#### Detalle técnico

- **Reglas y responsabilidades.** Reusar consultas y filtros, ordenar de forma determinista. FastAPI genera CSV y controla permisos y límites; entrega de base de datos mediante prueba de contrato, sin duplicar tablas ni consultas.
- **Archivos y orden.** Prueba de contrato sobre los changesets de los prerrequisitos. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-038.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `venta_linea` (#18), `danado` (#26), `postventa` (#23), `movimiento_inventario` (#12).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-8.12 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir columnas por reporte, orden, formato y volumen de exportación.
- Preparar datos de éxito y de error con resultados esperados para datos para exportar reportes a csv.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-038` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.


## Entregas complementarias del SRS y la arquitectura

<a id="hu-db-039"></a>
### HU-DB-039 · Instalación versionada y validación en CI

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | Plataforma |
| Origen SRS | RNF-3, RNF-8–10; arquitectura solicitada |
| Tarjeta y CU | Sin tarjeta en el tablero |
| Prioridad indicada | Por definir |
| Actor | Desarrolladora |
| Alcance | Instalación versionada y validación en CI |
| Dependencias funcionales | Sin tarjeta |
| Prerrequisitos técnicos | Ninguno |

#### Descripción (INVEST)

Como Desarrolladora, quiero recrear el esquema y verificar el historial de cambios, para probar cada entrega desde cero y sobre una base previa.

La unidad de entrega es instalación versionada y validación en ci. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: PostgreSQL vacío.
  **Cuando** inicio el entorno y aplico Liquibase dos veces,
  **Entonces** la prueba comprueba mycell, historial de Liquibase y segunda aplicación sin cambios pendientes.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: changelog inválido o migración fallida de prueba.
  **Cuando** ejecuto la validación de CI,
  **Entonces** CI falla y evidencia el estado resultante; una actualización válida conserva el fixture anterior.

#### Detalle técnico

- **Reglas y responsabilidades.** Configurar changelog-master.yaml, 01_ddl/changelog.yaml y 01_ddl/01_schemas/, Docker Compose, .env.example, liquibase.properties.example, README.md y .github/workflows/ci.yml; definir rol migrador y rol de ejecución con 03_dcl/00_roles/ y 01_grants/ cuando aplique, en orden creación/privilegios. Usar docker/liquibase/Dockerfile solo si se justifica.
- **Archivos y orden.** `01_ddl/01_schemas/hu-db-039.yaml`, `03_dcl/changelog.yaml` y sus YAML de roles y concesiones, si aplican. Integrar después de los prerrequisitos de BD. Evidencia en `tests/migrations/hu-db-039.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RNF-3, RNF-8–10; arquitectura solicitada y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Acordar versiones fijadas, servicios Compose, concesiones, credenciales de CI y matriz de versiones.
- Preparar datos de éxito y de error con resultados esperados para instalación versionada y validación en ci.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-039` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-040"></a>
### HU-DB-040 · Eliminación segura de productos sin historial

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-3 |
| Origen SRS | RF-3.9; RN-3.9, RNF-3 |
| Tarjeta y CU | Sin tarjeta en el tablero |
| Prioridad indicada | Por definir |
| Actor | Dueño |
| Alcance | Eliminación segura de productos sin historial |
| Dependencias funcionales | Sin tarjeta |
| Prerrequisitos técnicos | #10–#12; revisar nuevas FKs al incorporar #18, #23, #26 y #33 |

#### Descripción (INVEST)

Como Dueño, quiero eliminar un producto creado por error antes de usarlo, para mantener limpio el catálogo.

La unidad de entrega es eliminación segura de productos sin historial. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: producto que nunca tuvo movimientos.
  **Cuando** confirmo la baja definitiva,
  **Entonces** la prueba de integración comprueba eliminación conforme a la política de referencias.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL e integración reproduce el siguiente caso: producto de una carga ya anulada.
  **Cuando** solicito eliminar el producto,
  **Entonces** la prueba de integración rechaza eliminar; PostgreSQL protege la referencia histórica frente a eliminación directa.

#### Detalle técnico

- **Reglas y responsabilidades.** FK sin cascada donde se preserva historial. FastAPI comprueba uso y coordina bloqueo con altas de movimientos. Resolver si el historial de precios sin movimientos impide la baja y cómo se conserva.
- **Archivos y orden.** Prueba de contrato sobre los changesets de los prerrequisitos. Integrar después de los prerrequisitos de BD. Evidencia en `tests/schema/hu-db-040.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `producto` (#10), `carga_linea` (#12), `movimiento_inventario` (#12), `historial_precio_margen` (#11).
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RF-3.9; RN-3.9, RNF-3 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Inventario de referencias, política de dependencias sin movimientos y prueba de carrera con primera entrada.
- Preparar datos de éxito y de error con resultados esperados para eliminación segura de productos sin historial.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-040` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-041"></a>
### HU-DB-041 · Listado y anulación de cargas

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | RF-4 |
| Origen SRS | RF-4.12–RF-4.13; RN-4.6, RN-4.8–RN-4.9 |
| Tarjeta y CU | Sin tarjeta en el tablero |
| Prioridad indicada | Por definir |
| Actor | Dueño |
| Alcance | Listado y anulación de cargas |
| Dependencias funcionales | Sin tarjeta |
| Prerrequisitos técnicos | #3, #11–#12, #14; #18 para probar intercalado de ventas |

#### Descripción (INVEST)

Como Dueño, quiero ver mis remisiones y anular una carga errónea, para corregir el inventario y volver a registrar el documento.

La unidad de entrega es listado y anulación de cargas. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de Integración reproduce el siguiente caso: carga activa y saldo suficiente.
  **Cuando** consulto el listado y confirmo la anulación,
  **Entonces** la prueba de integración verifica listado con proveedor/documento/local/total/estado, compensación, costo recalculado, productos conservados y reingreso permitido del mismo documento.

**Escenario de error o de límite**

- **Dado** que el entorno de Integración reproduce el siguiente caso: los datos de fallo o límite especificados en el DoR.
  **Cuando** intento anular y consulto los efectos,
  **Entonces** Si una línea dejaría stock negativo, Integración rechaza y comprueba que ni estado, ni saldos, ni costos cambian. Anular dos veces no duplica efectos.

#### Detalle técnico

- **Reglas y responsabilidades.** Anulación con autor, fecha y motivo coherentes; conservar líneas y compensar en kardex. FastAPI bloquea saldos en orden, recalcula costo según replay acordado sin reescribir costos históricos de venta, audita y confirma o revierte todo.
- **Archivos y orden.** `01_ddl/04_alter/hu-db-041.yaml`. Integrar después de los prerrequisitos de BD. Evidencia en `tests/constraints/hu-db-041.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Modelo afectado.** `carga` (#12), `carga_linea` (#12), `movimiento_inventario` (#12), `producto_costo_local` (#11).
- **Reversión.** Documentar inversa en el changeset o `05_rollbacks/` según el tipo de cambio. Probar retirada en orden inverso de FK sobre fixtures y reaplicación. Para datos operativos, aplicar la política común de recuperación.

#### DoR

- Confirmar RF-4.12–RF-4.13; RN-4.6, RN-4.8–RN-4.9 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Acordar replay contable, empate temporal, costo cuando saldo llega a cero y alcance de anulación de inventario inicial.
- Preparar datos de éxito y de error con resultados esperados para listado y anulación de cargas.

#### DoD

- Changesets integrados al changelog maestro, registro de aplicación en Docker Compose y segunda ejecución sin cambios pendientes.
- Ficha `hu-db-041` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

<a id="hu-db-042"></a>
### HU-DB-042 · Respaldo diario y restauración comprobada

#### Caracterización

| Campo | Valor |
|---|---|
| Módulo | Operación |
| Origen SRS | RNF-5; RNF-3 |
| Tarjeta y CU | Sin tarjeta en el tablero |
| Prioridad indicada | Por definir |
| Actor | Dueño |
| Alcance | Respaldo diario y restauración comprobada |
| Dependencias funcionales | Sin tarjeta |
| Prerrequisitos técnicos | #39; validar con datos de #12 y #18 |

#### Descripción (INVEST)

Como Dueño, quiero recuperar inventario y caja si se pierde la base, para retomar la operación con datos comprobados.

La unidad de entrega es respaldo diario y restauración comprobada. Se verifica con fixtures de los prerrequisitos. La estimación considera 0 tablas nuevas, las rutas y las pruebas de esta HU. La estrategia técnica es negociable dentro de las reglas citadas.

#### Criterios (Gherkin)

**Escenario exitoso**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: una copia de un día que contiene ventas y cargas.
  **Cuando** restauro la copia en un entorno aislado,
  **Entonces** la prueba verifica saldos, recibos, FKs y registro Liquibase.

**Escenario de error o de límite**

- **Dado** que el entorno de PostgreSQL reproduce el siguiente caso: copia incompleta.
  **Cuando** valido el respaldo antes de promoverlo,
  **Entonces** la prueba rechaza la promoción de la base restaurada y conserva la original.

#### Detalle técnico

- **Reglas y responsabilidades.** Documentar respaldo al menos diario y recuperación manual en 04_tcl/01_manual_recoveries/; operación y programación a cargo del despliegue. Validar actualización Liquibase sobre la copia restaurada en tests/migrations/.
- **Archivos y orden.** Prueba de contrato sobre los changesets de los prerrequisitos. Integrar después de los prerrequisitos de BD. Evidencia en `tests/migrations/hu-db-042.md` como ficha de casos, con prueba automatizada junto a ella.
- **Datos iniciales.** Usar fixtures aislados de prueba. Esta historia no incorpora semillas propias.
- **Reversión.** Revertir solo el objeto nuevo si se añade vista o índice. Para cambios de comportamiento conservar el esquema compartido y verificar la reversión de la transacción cuando haya escrituras.

#### DoR

- Confirmar RNF-5; RNF-3 y disponer de los prerrequisitos de base de datos de la caracterización.
- Resolver antes de implementar. Definir destino, retención, cifrado, responsable, pérdida de datos tolerable y tiempos de recuperación.
- Preparar datos de éxito y de error con resultados esperados para respaldo diario y restauración comprobada.

#### DoD

- Ejecución reproducible en Docker Compose con el changelog maestro aplicado. Integrar cualquier vista, índice o restricción acordados al changelog y verificar su aplicación.
- Ficha `hu-db-042` y evidencia de los escenarios con filas esperadas/obtenidas o error observado y estado final. Para criterios de integración, adjuntar el resultado contra PostgreSQL con FastAPI. Mientras el servicio no exista, registrar el criterio pendiente y adjuntar por separado la prueba de contrato de PostgreSQL.
- Adjuntar resultado de reversión/reaplicación cuando se incorporen cambios de esquema. Si conservar datos requiere corrección hacia adelante o restauración, adjuntar la prueba de recuperación acordada.

## Revisión final

### Trazabilidad y cobertura del MVP

| Requisitos del SRS | Cobertura de base de datos |
|---|---|
| RF-1.1–1.3 | #1 y #5 |
| RF-1.4–1.6 | #7 y #8 |
| RF-1.7–1.10 | #2, #4 y #8 |
| RF-2.1–2.5 | #6 y #9 |
| RF-3.1–3.4 | #10 y #11 |
| RF-3.5–3.8 | #11, #12 y #17, con desactivación en #10 |
| RF-3.9–3.10 | #40 y #10, con productos pendientes de CSV en #15 |
| RF-4.1–4.7 | #12 y #15 |
| RF-4.8–4.11 | #13, #14 y #32, con motor de saldo en #12 |
| RF-4.12–4.13 | #41 |
| RF-5.1–5.5 | #18 |
| RF-5.6–5.12 | #19–#23 |
| RF-6.1–6.10 | #23–#25, #27 y #36 |
| RF-7.1–7.11 | #26–#27 y #33–#36 |
| RF-8.1–8.12 | #19, #28–#31, #34 y #38 |
| RF-9.1–9.8 | #3, #5, #16, #18, #20, #24–#26, #29 y #35–#37 |

Cada RF publicado tiene soporte de datos o una prueba de contrato asignada. Las 35 tablas tienen una sola HU que las crea. La plantilla, previsualización y exportación CSV, permisos, menús, planificación y SMTP se verifican en el servicio. RNF-1, interfaz web adaptable, corresponde a la aplicación. RNF-2 se apoya en #1–#5 y HTTPS corresponde al despliegue. RNF-4 requiere medición de #18 y #28–#32 con volumen acordado. RNF-6 se apoya en tipos monetarios e instantes, con formato e idioma a cargo de la aplicación. RNF-5 se atiende en #42. RNF-3, RNF-8, RNF-9 y RNF-10 se reflejan en #39 y en las pruebas por local y transacción. La matriz describe cobertura planificada. La ejecución de pruebas queda para la implementación.

### Ejecución para una desarrolladora

El orden de trabajo conserva las etapas del tablero y admite anticipar habilitadores. Preparar #39 al iniciar. En la primera etapa, completar la cuenta semilla entre #1 y #2 y habilitar bitácora desde #3, con la referencia de local incorporada en #6. Para incorporar operaciones después del catálogo, compartir las mismas pruebas de bloqueo entre entradas, ventas, postventa, dañados, conteos y anulaciones. Preparar #41 cuando #12 y #14 estén disponibles y extender la prueba cuando #18 permita intercalar ventas. Los cambios de #40 se validan con las referencias presentes en cada entrega posterior. #42 se prueba cuando existan datos representativos de mercancía, caja y ventas.

### Discrepancias y decisiones abiertas

| Fuente o diferencia | Regla aplicada y decisión |
|---|---|
| Tarjetas #10 y #15 mencionan SKU | RN-3.1 y RN-4.7 identifican por nombre normalizado exacto. Las historias aplican esa identidad y conservan el texto original de las tarjetas para trazabilidad. Falta acordar normalización y representación indexable. |
| El tablero usa numeración propia y omite eliminación, anulación/listado de cargas y respaldo | RF-3.9, RF-4.12–4.13 y RNF-5 se agregan como #40–#42. #39 habilita la arquitectura pedida. Las cuatro HU quedan «Por definir», tras las tarjetas. |
| El diccionario requiere un índice parcial de Encargado activo y el rol está en otra tabla | RN-1.1–1.2 y RN-1.6 mandan. Un predicado de índice se evalúa en su propia tabla. #2/#7 deben resolver representación de subtipos, protección del Principal y unicidad por local. |
| La tabla de roles de usuario tiene PK compuesta y unicidad adicional de usuario | Mantener un solo rol por usuario según RN-1.1. Acordar si se conserva la PK compuesta más UK o se simplifica a PK de usuario. |
| Semilla del Principal y aceptación del aviso | RN-1.6 exige una semilla y RN-1.10 exige aceptación al registrar usuarios. Acordar tratamiento del aprovisionamiento inicial. #1/#2 completan juntos la cuenta utilizable. |
| El inventario inicial comparte estructura con remisiones de proveedor | RN-4.2 y RN-4.5 distinguen capacidades. #12/#13 deben fijar campos obligatorios por tipo y qué hacer si ya existe operación. |
| Anulación de carga y recálculo con movimientos intercalados | RN-4.6 y RN-4.9 autorizan repetir el documento tras anular y conservar historial. #41 requiere acordar recálculo, saldo cero y cronología. RN-8.5 conserva costos de venta históricos. |
| Numeración de recibos y anulación con caja o postventa posteriores | RF-5.2 pide consecutivo. Acordar alcance, huecos y políticas de anulación con dependencias de caja o postventa en #18/#21/#23. |
| RN-9.1 establece panel y correo y las tarjetas entregan cada canal en etapas distintas | #16 habilita el panel. #36 añade correo y conserva el aviso ante fallos por RNF-7. Acordar correo de venta bajo costo, destinatarios por local y estado por destinatario. |
| El tablero ubica faltantes después del reporte de pérdidas | #30 entrega ventas y dañados, con garantías aparte. #34 añade faltantes a costo histórico según RN-8.2 y conserva el monto manual separado según RN-7.7. |
| Eliminación de producto sin movimientos con otras referencias | RN-3.9 permite eliminar producto sin movimientos. #40 debe resolver conservación de referencias sin efecto de stock, como historial de precio. Una carga anulada cuenta como historial y bloquea borrar el producto. |
| Catálogo admite valores nulos y el historial exige valor nuevo | RF-3.8 exige historia de precio y margen. #11 debe decidir si se pueden quitar y cómo registrar el cambio. |
| Garantía separada y reclamos por unidades agrupadas | RN-6.6 y RN-6.9 exigen separar defectuosos y limitar reclamos. #23/#25 usan FK compuesta y cantidad acumulada serializada. Acordar el límite inclusivo, garantía de cero días y devolución defectuosa. |
