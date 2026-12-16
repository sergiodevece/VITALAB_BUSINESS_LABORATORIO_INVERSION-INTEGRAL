# Plan de validación y resultados

[Volver al índice](../README.md)

Los resultados esperados se fijan antes de probar el software. El oráculo es la referencia contra la que se contrastan las salidas, no el resultado de una prueba. Su original se conserva en privado y no se modifica para acomodar la implementación.

## Tres casos de referencia

| Caso | Qué comprueba | Estado |
| --- | --- | --- |
| **A · Ciclo completo** | Apertura, aportaciones y reparto 50/30/20, operaciones de mercado, comisiones, rescates, gasto, cierre y pagos fiscales. | QA reproducido y candidato local aceptado por Dirección. |
| **B · Valoración, FIFO y riesgo** | Segunda aportación al valor vigente, rescate parcial con imputación a los lotes más antiguos y venta previa si el límite de exposición lo exige. | En desarrollo; pendiente de QA del candidato con la regresión completa de A. |
| **C · Concurrencia y recuperación** | Dos rescates que no pueden satisfacerse juntos; solo uno se confirma. Una repetición no mueve el saldo y la recuperación no duplica el efecto. | Previsto; no ejecutado en el bloque A. |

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

**Pendiente:** AC-02, AC-03 y AC-07 a AC-34. Incluyen, entre otros, cambios de tarifa y periodo, excepciones de precisión y fiscalidad, control de información futura, identidad y autorización en web, recuperación, pausa y reanudación, PWA móvil e inferencia real. Una política programada no cuenta como evidencia de IA.

## Revisión y decisión

Compañero recalculó 27 referencias intermedias y los 17 valores finales a partir del oráculo original; todos coincidieron. Su revisión fue documental y aritmética, no una nueva ejecución ni una inspección de código. Dirección aceptó A y autorizó B el 16 de diciembre. La aceptación no se extiende a las demás filas ni al producto completo.

## Criterio de aceptación

Cada revisión se vincula a su candidato exacto, entorno, migraciones y salidas originales. Se separan las pruebas del implementador, la reproducción independiente y la aceptación humana. Un saldo inconsistente, un efecto económico parcial o duplicado, o una operación sin permiso impide aceptar el recorrido afectado. Una prueba pendiente nunca se contabiliza como aprobada.

El expediente detallado, los oráculos y las trazas se custodian en privado. Esta página resume la evidencia: no es una certificación ni sustituye la revisión de Dirección.
