# HU-DB-001 · Sesiones y Dueño Principal inicial

**Estado:** contrato PostgreSQL implementado y probado. Integración con FastAPI pendiente.

| Repositorio | Rama base | Rama de entrega |
| --- | --- | --- |
| My-Cell-DB | `develop` | `hu-01-develop` |
| My-Cell-Docs | `develop` | `docs/hu-db-001` |

La migración crea `identity.users` e `identity.sessions`. PostgreSQL exige documento y correo únicos, vincula cada sesión a un usuario y genera su identificador UUID v4. La sesión registra actividad, vencimiento y cierre. [Historia en el backlog](backlog-my-cell-db.md#hu-db-001)

Se verificó con PostgreSQL 16 y Liquibase en Docker Compose. La segunda aplicación ejecutó cero changesets. Las pruebas de restricciones pasaron antes y después de revertir y reaplicar la migración. [Ficha de evidencia de PostgreSQL](https://github.com/My-Cell-Inventory/My-Cell-DB/blob/hu-01-develop/tests/constraints/hu-db-001.md)

## Pendientes de integración

- FastAPI debe verificar credenciales, renovar la actividad y rechazar sesiones vencidas. Quedan por definir el intervalo de inactividad y el formato del hash.
- HU-DB-002 completa el aprovisionamiento del Dueño Principal, su correo, rol y hash suministrado por entorno.
- HU-DB-006 agrega la clave foránea de `store_id` cuando exista la tabla de locales.
- HU-DB-039 incorpora la validación de base de datos en CI. La evidencia de esta entrega corresponde a la ejecución local.
