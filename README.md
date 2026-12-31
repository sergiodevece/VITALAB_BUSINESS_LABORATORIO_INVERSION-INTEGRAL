# Laboratorio de Inversión Integral

**VITALAB Business · Experimento de ingeniería de software**

¿Qué podemos automatizar en la operativa de una gestora ficticia sin perder el control sobre cada movimiento? Este proyecto simula aportaciones, carteras, comisiones, rescates, gastos y liquidaciones, con un libro contable auditable. Todo opera en **SIM**, una unidad ficticia: no hay dinero real, clientes reales, conexiones bancarias ni órdenes a intermediarios. No es un servicio ni una recomendación de inversión.

## Estado · 31 de diciembre de 2026

**Hito local aceptado: Graphite F (28/34 criterios).** El candidato posterior G obtuvo 83/83 pruebas en cada una de dos reproducciones independientes sin inferencia del modelo. G no ha sido aceptado por Dirección; AC-30 dispone de evidencia mecánica favorable, pendiente de decisión, y AC-18 sigue sin acreditar. No existe una versión pública ejecutable ni validación global del producto. Todos los datos y las operaciones siguen siendo ficticios.

[Resultados E, F y G, límites y capturas reales de los ensayos](docs/validacion.md#bloques-e-f-y-g--balance-del-31-de-diciembre-de-2026).

## Estado histórico · 16 de diciembre de 2026

El **caso A**, un ciclo contable completo, tiene un candidato local congelado. El QA separado de la implementación reprodujo **10/10 pruebas dos veces** sobre PostgreSQL y cotejó **17 valores finales** contra un oráculo previo. Compañero emitió una revisión documental y aritmética favorable; Dirección aceptó el bloque A y autorizó B. El **caso B** tiene un candidato local con QA independiente: 4/4 pruebas de B y 10/10 de regresión de A en dos ejecuciones. Dirección ha aceptado B como hito técnico local y ha autorizado C.

El **caso C** tiene QA independiente favorable: dos ejecuciones de 19/19 pruebas, incluidas las regresiones de A y B. Dirección ha aceptado C como hito técnico local. A, B y C forman la regresión obligatoria de cada nuevo candidato. A, B y C permanecen aceptados como hitos locales; D todavía no. **D tiene QA independiente favorable**: 38/38 escenarios, dos veces, además de las 19 regresiones originales. D aporta evidencia técnica para 15 criterios más, **21 de 34** en total sobre el mismo candidato, pendiente de aceptación. Interfaz web/móvil e IA quedan fuera de D. No hay despliegue ni versión pública ejecutable.

## Documentación

- [Arquitectura y alcance](docs/arquitectura.md)
- [Plan de validación y resultados](docs/validacion.md)
- [Historial de hitos y decisiones](CHANGELOG.md)

Este repositorio es el registro público del proyecto. Los originales de trabajo, el código del candidato y la evidencia detallada permanecen en custodia privada. Cualquier futura publicación de código o artefactos se decidirá por separado.

**VITALAB — Tecnología creada desde la experiencia humana real.**
