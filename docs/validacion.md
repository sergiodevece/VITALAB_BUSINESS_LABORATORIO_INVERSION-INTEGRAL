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

## Bloques E, F y G · balance del 31 de diciembre de 2026

Esta actualización consolida los resultados locales del 16–17 de diciembre, conservando el registro anterior. No se repiten ni se alteran los ensayos para este balance.

| Bloque | Pruebas automáticas del candidato | Reproducción independiente por Doty | Aceptación de Dirección |
| --- | --- | --- | --- |
| D | 19 nuevas y 19 regresiones A–C; 38 escenarios D | 38/38 escenarios D y 19/19 regresiones, dos veces | 21/34 criterios aceptados localmente |
| E | 52/52: A 10, B 4, C 5, D 19, E 14 | 52/52, cada una de dos ejecuciones desde extracciones y bases independientes | 22/34 con AC-21 |
| F | 69/69: 52 regresiones, 17 nuevas; desde candidato y TAR limpio | 69/69, cada una de dos ejecuciones; recorrido Chrome aparte | 28/34 con AC-17, AC-19, AC-20, AC-22, AC-23 y AC-24 |
| G | 83/83: 69 regresiones, 14 nuevas; desde candidato y TAR limpio | 83/83, cada una de dos ejecuciones, cinco reconstrucciones y 69 cortes por ejecución; sin inferencia | No aceptado; AC-30 mecánico favorable, pendiente de decisión |

Las cifras cuentan métodos de prueba, no criterios de aceptación. No se suman los métodos y los escenarios cubiertos ni se agregan automáticamente las dos repeticiones como criterios nuevos. El cierre de D, posterior al registro histórico anterior, fue local y no constituyó aceptación global. Las reproducciones E–G utilizaron PostgreSQL real (16.14) y bases separadas, con migraciones; no SQLite como sustituto. Se conservó la regresión ABCD.

### E · Interfaz de operación y control de acceso

En el candidato local identificado como `befb5a6` se acreditó separación de perfiles, permisos por recurso, descargas y denegación de escritura desde Auditoría. El recorrido humano local registró un rescate de 100 SIM estimados y 95 SIM efectivamente pagados tras nueva valoración. Se conciliaron pago, asientos y justificante. Safari/Firefox solo contaban con comprobaciones parciales; no se acreditó acceso móvil físico, PWA ni HTTPS privado.

### F · Mandato, pausa y revalidación

En el candidato `bdb27eb`, se reprodujo una compra mecánica de cuatro DEF_SIM a 105 SIM: 420 SIM invertidos, 580 SIM disponibles y exposición del 42 %. Un segundo escenario rechazó cinco unidades a 101 SIM (exposición proyectada del 50,5 % frente al límite del 50 %), conservando el efectivo. Los ensayos concurrentes comprobaron resolución de una operación en curso antes del acuse de pausa, bloqueo de una segunda operación y revalidación posterior. También se ensayaron caducidad, revocación y reenvío sin doble compra. Dirección aceptó el hito técnico local el 17 de diciembre, tras el recorrido humano mecánico.

**Capturas de evidencia visual:** material original del recorrido automatizado de Codex en Chrome local, 17 de diciembre, desde el TAR F. Las imágenes se verificaron contra el manifiesto original; muestran exclusivamente cuentas ficticias, operaciones SIM y un adaptador mecánico de prueba. No son resultados de una decisión de IA ni certificación de seguridad. Las marcas y la interfaz corresponden al estado histórico del ensayo.

![Compra mecánica confirmada: 420 SIM invertidos, 580 disponibles y exposición del 42 %](evidencias/graphite-f-compra-confirmada.png)

![Pausa en escenario de exposición con una propuesta sin compra ni efectivo reservado](evidencias/graphite-f-pausa.png)

![Rechazo mecánico tras revalidación: exposición proyectada del 50,5 % y 1.000 SIM intactos](evidencias/graphite-f-rechazo.png)

| Captura | SHA-256 |
| --- | --- |
| Compra confirmada | `12ce06a81477fa8bba7ca05dbee13f3df8c997b16b261614466b75fbcdad988e` |
| Pausa | `91485d6730825278b5ecdf215f74ff1365ad0b29c642da6431088eaae40d8dfa` |
| Rechazo | `feafacdcaa5ebbe90447936b10dd78506115d6b49788ea4ed4da7b2b7d572c4d` |

### G · Reconstrucción de operaciones y separación de la IA

El candidato `1fc7b2e` se reprodujo sin conexión al modelo ni transporte de inferencia. Las cinco reconstrucciones partieron de bases vacías; por cada reproducción independiente se comprobaron 69 cortes. Cada reconstrucción coincidió byte a byte con su proyección de origen. La comparación entre corridas distintas normalizó identificadores nuevos de turnos/mandatos y excluyó las huellas de las peticiones que los incluyen; no se normalizaron importes ni decisiones. El contraste documental de Compañero fue favorable para proponer AC-30 en alcance mecánico, no otra ejecución y no aceptación. No se acredita la comparación con una decisión auténtica de IA.

Un ensayo integrado de IA no produjo ninguna consulta antes de caducar la supervisión. Un ensayo aislado posterior con Gemma local terminó por límite de salida, sin contenido estructurado de decisión. No se puede puntuar la corrección semántica y ese ensayo no acredita AC-18 ni demuestra la incapacidad general del modelo. No se convirtió el resultado en una decisión de mantener ni se ejecutó una compra por IA.

**Pendientes al cierre:** F-20/AC-18, comparación auténtica y reconstrucción del recorrido real del modelo (G-10/G-11/G-12/G-16, según su alcance), decisión sobre AC-30 y G, móvil/PWA (AC-25/AC-26) y restantes controles no acreditados. El total aceptado sigue en 28/34. No hay publicación de código, despliegue, cierre de otras puertas ni datos reales. Presupuesto adicional de la campaña: 0 €.

Las actas detalladas, oráculos, código local, trazas y paquetes de evidencias se mantienen bajo custodia privada. Esta síntesis y las tres capturas de la interfaz SIM son material documental, no una nueva prueba del producto.

## Regresión conjunta obligatoria

Cada candidato nuevo debe reproducir A, B y C sobre la misma revisión y con escenarios aislados, desde una extracción limpia de un artefacto cotejado con su commit. Son 19 controles originales: 10 de A, 4 de B y 5 de C; las pruebas nuevas se cuentan por separado. Una regresión impide aceptar el candidato y obliga a repetir A, B y C después de corregir. Si falta evidencia, el control queda pendiente. Los resultados históricos no acreditan el código nuevo.

## Criterio de aceptación

Cada revisión se vincula a su candidato exacto, entorno, migraciones y salidas originales. Se separan las pruebas del implementador, la reproducción independiente y la aceptación humana. Un saldo inconsistente, un efecto económico parcial o duplicado, o una operación sin permiso impide aceptar el recorrido afectado. Una prueba pendiente nunca se contabiliza como aprobada.

El expediente detallado, los oráculos y las trazas se custodian en privado. Esta página resume la evidencia: no es una certificación ni sustituye la revisión de Dirección.
