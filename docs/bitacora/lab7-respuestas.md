# Laboratorio 7 · Respuestas · E018

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?
Con 1 sesión (C01_N1) tuve 4,0 llamadas/s y un p95 de 258,0 ms; al subir a 8 sesiones (C01_N8) hice 7,0 llamadas/s pero el p95 se disparó a 2056,2 ms; y al bajar a 2 sesiones (C01_N2) conseguí 7,3 llamadas/s con un p95 de 311 ms (según docs/bitacora/lab7/evidencia/casos/20261125T181223Z_C01_entender.txt, docs/bitacora/lab7/evidencia/casos/20261125T183101Z_C01_validar.txt y docs/bitacora/lab7/evidencia/casos/20261125T183116Z_C01_observar.txt). Recomiendo dejar el pool en 2 sesiones porque coincide con las 2 CPU disponibles en la instancia (CPU_COUNT = 2), logrando el mismo rendimiento máximo sin generar cola de espera.
2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
Con 8 sesiones el evento que domina es resmgr:cpu quantum, ocupando el 75 % de las muestras de ASH (231 muestras esperando frente a 77 trabajando en CPU, según docs/bitacora/lab7/evidencia/casos/20261125T181334Z_C01_diagnosticar.txt). En Oracle Free esto significa que el gestor de recursos limita la base de datos a usar como máximo 2 CPU físicas simultáneas, así que las otras 6 sesiones no pueden trabajar a la vez y se quedan haciendo cola esperando su turno de CPU
3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
Con los datos de docs/bitacora/lab7/evidencia/casos/20261125T183116Z_C01_observar.txt, al multiplicar las llamadas por segundo (X) por la latencia media en segundos (R = MS_MEDIO / 1000) sale prácticamente el número de sesiones de cada tanda: en C01_N1 da 4,0 × 0,2426 = 0,97 (≈ 1,0 sesión), en C01_N2 da 7,3 × 0,2720 = 1,99 (≈ 2,0 sesiones) y en C01_N8 da 7,0 × 1,1200 = 7,84 (≈ 7,9 sesiones). Se comprueba que cuando las 2 CPU ya están saturadas, aumentar la concurrencia (N) solo dispara el tiempo de respuesta (R).
## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

## Parte G · Incidente 1 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 2 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 3 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
