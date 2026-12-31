# Historial del proyecto

[Volver al índice](README.md)

## 2026-12-31 · Consolidación documental E–G

- D se aceptó como hito técnico local (21/34). El 16 de diciembre E alcanzó 52/52 dos veces en QA independiente y Dirección aceptó AC-21 (22/34).
- El 17 de diciembre F alcanzó 69/69 dos veces y recibió aceptación técnica local (28/34).
- G alcanzó 83/83 dos veces sin inferencia real; su aceptación y AC-30 siguen pendientes, al igual que AC-18. Se registran por separado las limitaciones del ensayo de Gemma.
- Se incorporan capturas originales de los recorridos SIM de F y sus huellas, sin publicar código, oráculos ni trazas privadas. [Balance de validación](docs/validacion.md#bloques-e-f-y-g--balance-del-31-de-diciembre-de-2026).

## 2026-12-16 · Inicio del bloque D

- Dirección abre el bloque de límites y cierres del motor económico. Se parte de A, B y C aceptados, con su regresión conjunta obligatoria. QA independiente favorable: dos ejecuciones con los 38 escenarios de D y la regresión ABC completa. D queda congelado para revisión, sin aceptación ni publicación de código.

## 2026-12-16 · Arranque y candidato del caso A

- **Mandato.** Se abre un laboratorio de inversión exclusivamente ficticio. Se definen tres escenarios de referencia y se conserva su oráculo antes de las pruebas.
- **Decisión de alcance.** Se autoriza primero el libro SIM y el ciclo A en un entorno local separado. La tesis es verificar pronto la partida doble, la reversión de operaciones incompletas y la prevención de cobros duplicados, antes de introducir complejidad adicional.
- **Implementación.** Codex entrega y congela un candidato local del primer bloque. No hay release ni despliegue.
- **Validación.** Doty reproduce la entrega con PostgreSQL y concilia contra el oráculo: dos ejecuciones de 10/10. [Resultados y límites](docs/validacion.md).
- **Decisión de Dirección.** Tras la revisión documental y aritmética favorable de Compañero, se acepta el candidato local de A. Se inicia B en una rama local independiente; reproducir A sobre el candidato B es obligatorio antes de revisarlo. C queda fuera de esta autorización.
- **QA de B.** Dos reproducciones independientes: 4/4 pruebas de B y 10/10 de A en el mismo candidato, sin alterar la referencia de A. Dirección acepta B y autoriza C en una rama nueva, con regresión obligatoria de A y B. C se reproduce independientemente dos veces: 19/19 pruebas en cada ejecución, incluidas A y B. Se verifican el solapamiento real, la idempotencia y las recuperaciones controladas. Dirección acepta C como hito técnico local. Se consolidan A, B y C como referencia obligatoria de regresión; el código y los artefactos quedan en privado. No se abre otra fase ni se acepta el producto completo.
- **Registro público.** Se crea el índice y se incorpora una síntesis de arquitectura, alcance, pruebas e hitos, separada del expediente de trabajo privado.
