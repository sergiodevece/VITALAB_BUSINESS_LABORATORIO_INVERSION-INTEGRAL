# Arquitectura y alcance

[Volver al índice](../README.md)

## Problema simulado

Una gestora administra tres carteras para clientes ficticios. También tiene caja, patrimonio propio, gastos e ingresos. El software debe distinguir los fondos de cada titular, permitir seguir el origen de cada saldo y evitar que el mismo cargo se contabilice dos veces. Si el escenario incorpora automatización, esta no puede cambiar políticas ni saltarse las autorizaciones.

## Diseño de referencia

| Componente | Responsabilidad |
| --- | --- |
| Escenarios y tiempo virtual | Separar configuraciones, fechas, ventanas operativas y periodos de liquidación. No usar información posterior al instante simulado. |
| Libro contable | Registrar partida doble, derivar saldos de asientos confirmados, conservar referencias y corregir mediante nuevos movimientos. |
| Carteras y mercado simulado | Controlar aportaciones, participaciones, valoración y compraventa ficticia. Aplicar límites y comprobar liquidez antes de confirmar. |
| Gestora y fiscalidad SIM | Separar tesorería propia y fondos gestionados. Registrar presupuesto, gastos, comisiones e impuestos ficticios, sin duplicarlos al reabrir una ventana. |
| Frontera de operaciones | Vincular el actor a una identidad autorizada. Revalidar reglas y estado en el servidor; tratar peticiones nuevas y repetidas de forma explícita. |
| Interfaz y agentes | Alcance futuro: web adaptable/PWA y propuestas de agentes bajo políticas humanas. La salida de un modelo no escribe en el libro ni altera permisos. |

**Stack del primer bloque:** Python 3.14.6, Django 5.2.20, psycopg 3.3.10 y PostgreSQL 16.14. Se comprobó un clúster local de pruebas sin escucha TCP. El monolito modular es el diseño de referencia; el candidato del caso A es un recorrido local por comando, no una aplicación web publicada.

## Reglas que orientan el diseño

- Las aportaciones transfieren saldo desde cuentas externas ficticias prefinanciadas. Una operación ordinaria no emite SIM.
- Dinero decimal a dos posiciones; participaciones hasta ocho. El caso A usa redondeo monetario `ROUND_HALF_UP`. Los ajustes de precisión se deben poder explicar.
- Las tres asignaciones de un mandato forman una única transacción. Si una falla, no se retienen las otras.
- La idempotencia reconoce una petición repetida; una clave de negocio distinta protege contra duplicar un cargo aunque se envíe con una nueva clave de petición.
- Separar valoración, resultado realizado, obligación y pago. Las reglas fiscales son deliberadamente ficticias y no representan normativa real.
- Las pruebas de B y C deberán demostrar, respectivamente, integridad económica con valor cambiante y seguridad de la transacción bajo concurrencia y fallos. El caso A por sí solo no las acredita.

## Límites vigentes

Primer bloque: un recorrido mecánico, con datos sintéticos, periodo único y rescate íntegro. Dirección aceptó el candidato congelado de A y autorizó B como siguiente bloque, sin ampliar el alcance a C ni al producto completo. Acceso móvil, inferencia real, tolerancia a fallos y operación autónoma no se han acreditado. No se conectarán servicios bancarios ni se emplearán datos reales en este experimento.
