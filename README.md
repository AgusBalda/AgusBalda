# Agustín Baldassari

**Desarrollador Full Stack · Java, Spring Boot, Angular y React**  
Córdoba, Argentina · [Portfolio](https://agustinbaldassari.com/) · [Contacto](mailto:agustibaldassari@gmail.com)

Desde 2021 desarrollo aplicaciones web para clientes. Antes de diseñar una pantalla, me interesa entender qué necesita resolver la persona que va a usarla. En mi trabajo en facturación y posventa aprendí cuánto importa poder reconstruir qué pasó con un pedido cuando algo sale mal.

[Explorar una publicación de producto](https://agustinbaldassari.com/#/proyectos/commercehub/demo) · [Seguir un pedido](https://agustinbaldassari.com/#/proyectos/logitrack/demo) · [Leer el caso de reservas](#reservas)

<a id="reservas"></a>
## La Playa del Festival · Reservas y control de ingreso

Desarrollé y puse en producción un sistema para un estacionamiento privado en Jesús María. Permite reservar por fecha, buscar vehículos por patente y registrar ingresos y cobros.

### ¿Qué pasa si dos teléfonos registran el mismo ingreso sin señal?

Para una nueva versión trabajé en la sincronización de los registros de acceso. El desafío era detectar un duplicado sin frenar el resto de la fila ni contabilizar dos veces una operación.

| En el ensayo con datos ficticios | Resultado observado |
| --- | --- |
| Dos teléfonos guardaron 21 registros sin conexión. | Al sincronizar, 20 pasaron a caja como pendientes de cobro. |
| Uno de los registros repetía un ingreso. | Quedó separado para revisión. Los demás pudieron procesarse. |
| Se volvió a enviar el lote. | Los importes se mantuvieron sin cambios. |

La distinción entre **ingreso registrado** y **pago confirmado** permite revisar lo que falta cobrar. El ensayo se realizó en un entorno de prueba y no representa operaciones de clientes.

## CommerceHub · Proyecto académico en desarrollo

Trabajo en un catálogo que reúne productos, stock y publicaciones. La interfaz usa React y TypeScript, y la API está desarrollada en Java con Spring Boot. Probé la integración con Mercado Libre mediante un proveedor simulado.

[Decisiones de arquitectura](https://agustinbaldassari.com/#/proyectos/commercehub) · [Demo con datos de ejemplo](https://agustinbaldassari.com/#/proyectos/commercehub/demo)

## Más ejemplos de mi trabajo

- [LogiTrack](https://agustinbaldassari.com/#/proyectos/logitrack/demo) · Cómo vincular un pedido con la reserva de stock y el seguimiento de la entrega.
- [ContaFlow](https://agustinbaldassari.com/#/proyectos/contaflow/demo) · Cómo pasar del saldo general al detalle de movimientos y cuentas pendientes.
- [AccessCore](https://agustinbaldassari.com/#/proyectos/accesscore/demo) · Cómo revisar permisos y consultar cambios de acceso.

Las tres demos funcionan con datos de ejemplo. En otro proyecto, **SANAR**, trabajé en la navegación móvil, las transiciones entre escenas y el despliegue con Docker.

## Formación y herramientas

Estudio la Tecnicatura Universitaria en Programación en la UTN, Facultad Regional Córdoba.

- **Backend y bases de datos** · Java, Spring Boot, Node.js, Express, SQL y PostgreSQL.
- **Frontend** · TypeScript, Angular y React.
- **Pruebas y despliegue** · Jest, Playwright, Git, Docker y Nginx.
