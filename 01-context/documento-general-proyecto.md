# Documento general del proyecto MY CELL Tecnología

Sistema de Inventario MVP · SRS v1.2 · Noviembre de 2026

## Resumen

MY CELL centraliza la mercancía, las ventas y la caja de una tienda de accesorios para celulares con uno o varios locales. Este documento describe el diseño técnico previsto.

## Problema, objetivos y alcance

Los registros dispersos dificultan conciliar las existencias y el dinero de cada local. El objetivo es registrar los movimientos, conocer las ganancias y pérdidas y poder rastrear el origen de una diferencia.

| Área | Alcance del MVP |
| --- | --- |
| Operación | Catálogo por nombre, inventario inicial, carga manual y CSV, ventas, caja, cambios y garantías. |
| Control | Dañados, faltantes, sobrantes, inventario físico semestral y permisos por rol. |
| Seguimiento | Reportes con exportación CSV, alertas en panel y por correo SMTP, y bitácora. |
| Ampliaciones | El asistente de facturas con IA, WhatsApp y el seguimiento por serial o IMEI quedan fuera del MVP. |

## Roles, módulos y documentación

| Perfil | Responsabilidad |
| --- | --- |
| Dueño Principal | Accede a todos los módulos y administra los permisos de los Dueños secundarios. |
| Dueño secundario | Opera en los módulos autorizados. |
| Encargado | Registra ventas, caja, cambios, garantías y dañados de su local. Consulta los datos permitidos. |
| Vendedor | Figura en las ventas cuando corresponde y como responsable de dañados. Su registro carece de credenciales. |

RF-1 a RF-3 cubren acceso, locales, vendedores, productos y precios. RF-4 a RF-6 cubren mercancía, inventario, ventas, caja, cambios y garantías. RF-7 a RF-9 cubren dañados, conteos, reportes, notificaciones y bitácora.

El [SRS v1.2](../04-requirements/srs-sistema-inventario-mvp-mycell.md) fija las reglas. El [índice UML](../08-uml/diagram-index.md) reúne los modelos y flujos. El [diccionario de datos](../04-requirements/data-dictionary.md) describe claves y restricciones. El [prototipo](../12-ux-ui/README.md) permite revisar las pantallas con datos ficticios.

## Arquitectura y datos

El frontend web consume la API REST de FastAPI por HTTP y JSON. El backend valida los permisos y las reglas del negocio y trabaja con PostgreSQL.

| Proyecto | Responsabilidad |
| --- | --- |
| My-Cell-DB | Esquema, restricciones, datos iniciales y migraciones. PostgreSQL almacena los datos, Liquibase versiona los cambios SQL y Docker Compose levanta el entorno local. |
| My-Cell-Backend | API, autenticación, autorización, reglas de negocio y transacciones en una aplicación Python con FastAPI, organizada por módulos. |
| My-Cell-Frontend | Interfaz web en React y TypeScript con formularios, tablas, navegación por rol y temas claro y oscuro. |

### Entorno local con Docker

MY CELL usará **Docker** para ejecutar los componentes del proyecto en contenedores. **Docker Compose** coordinará el arranque local de PostgreSQL, Liquibase y el backend FastAPI, y permitirá levantar el frontend en un contenedor cuando se configure. El volumen de PostgreSQL conservará los datos entre reinicios, y Liquibase aplicará los cambios del esquema antes de que el backend utilice la base de datos.

### Organización de la base de datos

- `01_ddl/` contiene esquemas, tablas, restricciones, índices y vistas.
- `02_dml/` contiene datos iniciales.
- `03_dcl/` define privilegios de PostgreSQL.
- `04_tcl/` reúne scripts de transacciones y recuperación manual.
- `05_rollbacks/` conserva las reversiones disponibles.
- `06_migrations/` registra la evolución del esquema y los datos.
- `changelog-master.yaml` determina el orden de ejecución en Liquibase.

### Organización del backend

En `app/`, `main.py` inicializa la API y registra rutas, `config/` reúne la configuración y `shared/` contiene componentes transversales. Cada módulo funcional en `app/modules/` incluye el enrutador, los esquemas, los modelos, los servicios y los repositorios según sus necesidades. El flujo es `router → service → repository → PostgreSQL`. Las pruebas se organizan en `tests/`.

### Organización del frontend

`app/` contiene las rutas y layouts. `features/` agrupa pantallas, componentes y lógica por funcionalidad. `shared/` reúne los componentes reutilizables, la autenticación, el tema, los hooks y el cliente HTTP. `assets/` contiene los recursos visuales y `tests/` las pruebas.

## Patrones de diseño

| Patrón | Aplicación en MY CELL |
| --- | --- |
| Adaptador | `AdaptadorCargaCsv` convierte filas en líneas de carga. `RegistrarCarga` aplica las reglas comunes a las entradas manuales y por CSV. |
| Fachada | `FachadaVentas` coordina la venta, la salida de existencias y el movimiento de caja aplicable en una misma transacción. |
| Observador | `PublicadorEventos` avisa a `ObservadorNotificaciones` después de confirmar operaciones como un cierre con diferencia o una alerta de stock bajo. |
| Repositorio | Los contratos `RepositorioProducto` y `RepositorioVenta` separan la lógica del negocio del acceso a datos. Es un patrón de persistencia. |

Estrategia, Estado, Comando y Cadena de responsabilidad son opciones de evolución si aparecen algoritmos intercambiables, estados con comportamientos más complejos, ejecución diferida o validaciones configurables.

## Venta y resultados esperados

1. El Encargado selecciona productos, cantidades y medio de pago y confirma desde su local.
2. El backend valida rol, local, precio asignado y existencias.
3. PostgreSQL guarda la venta con sus valores históricos, la salida de stock y el movimiento de caja que corresponda en una sola transacción.
4. La interfaz muestra el consecutivo. Las notificaciones se procesan después de confirmar la operación.

Las pruebas prioritarias cubren el aislamiento entre locales, el stock insuficiente, cargas duplicadas, la conservación del costo histórico y la reversión de operaciones incompletas. Quedan por definir el enrutador web, la biblioteca de acceso a PostgreSQL y el entorno de despliegue.

El Documento general del proyecto FaceLit sirvió como referencia de estructura.
