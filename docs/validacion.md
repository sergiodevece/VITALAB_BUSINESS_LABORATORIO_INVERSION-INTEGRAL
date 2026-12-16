# Plan de validación y resultados

[Volver al índice](../README.md)

Los resultados esperados se fijan antes de probar el software. El oráculo es la referencia contra la que se contrastan las salidas, no el resultado de una prueba. Su original se conserva en privado y no se modifica para acomodar la implementación.

## Tres casos de referencia

| Caso | Qué comprueba | Estado |
| --- | --- | --- |
| **A · Ciclo completo** | Apertura, aportaciones y reparto 50/30/20, operaciones de mercado, comisiones, rescates, gasto, cierre y pagos fiscales. | QA reproducido y candidato local aceptado por Dirección. |
| **B · Valoración, FIFO y riesgo** | Segunda aportación al valor vigente, rescate parcial con imputación a los lotes más antiguos y venta previa si el límite de exposición lo exige. | QA independiente favorable; aceptado como hito técnico local. |
| **C · Concurrencia y recuperación** | Dos rescates que no pueden satisfacerse juntos; solo uno se confirma. Una repetición no mueve el saldo y la recuperación no duplica el efecto. | QA independiente favorable, incluidas las regresiones de A y B; aceptado como hito técnico local. |

## Resultado del candidato A · 16 de diciembre de 2026

El candidato de Codex se reprodujo independientemente desde un TAR verificado y extraído de nuevo. PostgreSQL real, dos bases de ensayo desechables: **10/10 pruebas por ejecución**, sin usar SQLite como sustituto. Se compararon **17 valores finales** y se reconstruyeron saldos desde las **26 operaciones** de ambas trazas.

| Saldo o control | Resultado |
| --- | ---: |
| Cliente | 10.016 SIM |
| Gestora | 10.015 SIM |
| Administración ficticia | 9 SIM |
| Proveedor ficticio | 20 SIM |
| Carteras y obligaciones pendientes | 0 SIM |
| Mercado (contrapartida) | −60 SIM |
| Total conciliado, incluida la contrapartida | 20.000 SIM |

**Cobertura reproducida:** AC-01, recorrido completo; AC-04, repetición y conflicto de petición; AC-05, reversión de toda la asignación al fallar el segundo tramo; AC-06, prevención de comisiones e impuestos duplicados. Los controles auxiliares de la suite no acreditan por sí solos otras filas de la matriz.

**Fuera de la reproducción del caso A:** AC-02, AC-03 y AC-07 a AC-34. Incluyen, entre otros, cambios de tarifa y periodo, excepciones de precisión y fiscalidad, control de información futura, identidad y autorización en web, recuperación, pausa y reanudación, PWA móvil e inferencia real. Una política programada no cuenta como evidencia de IA.

## Revisión y decisión

Compañero recalculó 27 referencias intermedias y los 17 valores finales a partir del oráculo original; todos coincidieron. Su revisión fue documental y aritmética, no una nueva ejecución ni una inspección de código. Dirección aceptó A y autorizó B el 16 de diciembre. La aceptación no se extiende a las demás filas ni al producto completo.

## QA del candidato B · 16 de diciembre de 2026

Dos reproducciones independientes desde el candidato local, en PostgreSQL: **4/4 pruebas de B** y **10/10 de la regresión original de A** por ejecución. Se cotejaron 18 valores finales de B y se volvieron a cotejar los 17 de A contra las referencias originales.

La traza de B confirma que se espera sin pagar ni consumir lotes cuando la exposición proyectada supera el límite. Solo se confirma el pago tras la venta autorizada y la actualización de la ventana. La exposición final es del 50 %. El coste FIFO es 750 SIM, la ganancia realizada 150 SIM y el impuesto ficticio 30 SIM. Patrimonio final del cliente: 2.170 SIM.

Se reproduce AC-02 además de la regresión AC-01/04/05/06. Esa revisión, por sí sola, no acredita AC-03 ni AC-07 a AC-34. Dirección aceptó posteriormente B como hito técnico local.

La revisión documental y aritmética de B fue favorable. Una contraprueba mostró que pagar antes de la venta mantendría los mismos valores finales, pero dejaría temporalmente la exposición por encima del límite. La traza del candidato permite descartar ese orden incorrecto. Dirección autorizó C, que deberá reproducir A y B sobre el mismo candidato.

## QA del candidato C · 16 de diciembre de 2026

Dos reproducciones independientes desde el candidato local, en PostgreSQL: **19/19 pruebas en cada ejecución** (10 de A, 4 de B, 5 de C). Coincidieron 17 valores de A, 18 de B y 11 campos de C en cada carrera.

En cuatro carreras efectivamente solapadas se comprobó el bloqueo entre conexiones independientes. Cada carrera terminó con un único rescate de 800 SIM y un rechazo por participaciones insuficientes, sin segundos pagos. Quedaron 800 SIM y 2 participaciones para el cliente; 200 SIM y 2 emitidas en la cartera, sin impuesto, ganancia ni reservas residuales.

Se verificaron el reenvío idempotente, el conflicto de carga distinta, los fallos controlados antes y después de confirmar, y la recuperación de una concesión vencida sin duplicar efectos económicos. Esto acredita AC-03 y el control de AC-04 en C, además de las regresiones de A y B. No acredita restauración de copias ni disponibilidad de un servicio. Dirección aceptó C tras revisar esta evidencia.

La revisión documental y aritmética de C fue favorable. Su contraprueba explica por qué comprobar el saldo actual no basta en un reintento: la operación ya confirmada debe devolver el resultado original, incluso cuando queden menos participaciones que las solicitadas. Las doce secuencias teóricas de la revisión no son ejecuciones adicionales del producto. En conjunto, A, B y C respaldan AC-01 a AC-06 en los escenarios probados; quedan 28 criterios por acreditar y Dirección aceptó C como hito técnico local, sin autorizar otra fase.

## Bloque D · límites y cierres económicos

Dos reproducciones independientes desde el candidato local, en PostgreSQL: **38/38 escenarios por ejecución** (22 de entradas y riesgo, 6 de periodos y rescates, 10 de empresa y liquidaciones), cubiertos por 19 métodos nuevos. Las **19 regresiones originales de A, B y C** pasaron en cada ejecución y se contabilizan por separado. Se contrastaron 198 campos y 376 cortes por ejecución.

Los casos prueban, entre otros, que se distinguen falta de saldo y exceso de exposición; se descartan precios de otro instante; se paga el último residuo exacto; se libera una reserva solo una vez; y una comisión pendiente tributa al cobrarse, sin contar dos veces el patrimonio gestionado. Una regresión de cobro único se detectó y corrigió antes de congelar el candidato.

Sobre este candidato hay evidencia técnica para **21 de 34 criterios**, no aceptación de producto. D espera la decisión de Dirección. No se acredita web/PWA, integración de IA, recuperación de producción o rendimiento a escala.

## Regresión conjunta obligatoria

Cada candidato nuevo debe reproducir A, B y C sobre la misma revisión y con escenarios aislados, desde una extracción limpia de un artefacto cotejado con su commit. Son 19 controles originales: 10 de A, 4 de B y 5 de C; las pruebas nuevas se cuentan por separado. Una regresión impide aceptar el candidato y obliga a repetir A, B y C después de corregir. Si falta evidencia, el control queda pendiente. Los resultados históricos no acreditan el código nuevo.

## Criterio de aceptación

Cada revisión se vincula a su candidato exacto, entorno, migraciones y salidas originales. Se separan las pruebas del implementador, la reproducción independiente y la aceptación humana. Un saldo inconsistente, un efecto económico parcial o duplicado, o una operación sin permiso impide aceptar el recorrido afectado. Una prueba pendiente nunca se contabiliza como aprobada.

El expediente detallado, los oráculos y las trazas se custodian en privado. Esta página resume la evidencia: no es una certificación ni sustituye la revisión de Dirección.
