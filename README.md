![Gastos Viaje](assets/cover.svg)

# Gastos Viaje

**Caja compartida · Múltiples monedas · Registro sin conexión**

Una aplicación web instalable para organizar una caja común de viaje, registrar movimientos y consultar saldos en PEN, USD y BOB.

## El problema

Compartir gastos durante un viaje exige conservar el importe original, distinguir los cambios de moneda de los gastos y registrar operaciones aun cuando la conexión sea irregular.

## La propuesta

| Necesidad | Respuesta del producto |
| :--- | :--- |
| Llevar una caja común | Registro de ingresos, gastos y viáticos. |
| Operar con distintas monedas | Movimientos y cambios entre PEN, USD y BOB. |
| Entender cada operación | Importe original, cotización histórica, categoría y autor. |
| Continuar durante el viaje | Registro local persistente y sincronización posterior. |
| Revisar y corregir | Exportación Excel, correcciones y anulaciones con historial. |

## Recorrido de uso

**Registrar movimiento → Identificar moneda y categoría → Sincronizar → Revisar saldos y exportar**

La interfaz distingue los registros locales, pendientes y confirmados por el servidor.

## Decisiones de producto

- **Monedas explícitas:** conservar importes originales y su contexto de conversión.
- **Saldos comprensibles:** separar cambios de moneda de ingresos y gastos.
- **Continuidad:** permitir registros nuevos sin conexión y reintentar su envío.
- **Correcciones trazables:** mantener historial al corregir o anular movimientos.

## Tecnologías

**Firebase · Cloud Firestore · PWA · Exportación Excel**

## Alcance y estado

Aplicación preparada para instalación web en iPhone y Android, con acceso restringido a miembros de la caja. La documentación incluye comprobaciones de tipos, pruebas y reglas de acceso en un entorno de demostración.

Queda pendiente la aceptación en ambos teléfonos y la ampliación de filtros. Las correcciones requieren conexión para detectar cambios de otro dispositivo; los registros nuevos pueden realizarse sin conexión.

## Sobre esta presentación

Este repositorio contiene únicamente documentación y una portada editorial original; no incluye código de la aplicación, credenciales, datos de usuarios ni configuración de servicios. La portada no es una captura de la interfaz.

[← Volver al perfil de Martin Costas](https://github.com/pincho23)
