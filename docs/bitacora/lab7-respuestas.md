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
CURSOR_SHARING = FORCE (tus cifras).
Con literales (LITERAL) las 5 000 llamadas tardaron 4 100 ms (0,82 ms por ficha) y generaron 5 056 hard parses (el 87 % del tiempo fue solo analizar). Con variables de enlace (BIND) el tiempo bajó a 300 ms (0,06 ms por ficha) con solo 31 hard parses, reutilizando un único cursor en la shared pool. Con el parámetro CURSOR_SHARING = FORCE el tiempo quedó en 430 ms (0,086 ms por ficha) y 28 hard parses, casi 10 veces más rápido que con literales pero aún más lento que la solución real con variables de enlace (evidencias docs/bitacora/lab7/evidencia/casos/20261125T184747Z_C03_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261125T184817Z_C03_solucionar.txt, docs/bitacora/lab7/evidencia/casos/20261125T184921Z_C03_validar.txt y docs/bitacora/lab7/evidencia/casos/20261125T184939Z_C03_observar.txt).
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
CURSOR_SHARING = FORCE es solo un parche temporal porque obliga a Oracle a reescribir todos los literales por variables del sistema (como :"SYS_B_0"), afectando incluso a literales que aportan selectividad real al optimizador y ocultando el defecto de código en la aplicación, además de ser más lento que usar variables de enlace nativas (430 ms frente a 300 ms en mi prueba, según docs/bitacora/lab7/evidencia/casos/20261125T184939Z_C03_observar.txt)[cite: 90]. El DBA lo detecta en V$SQL viendo cientos o miles de sentencias con SQL_ID distintos y una sola ejecución cada una que comparten exactamente la misma FORCE_MATCHING_SIGNATURE (en mi caso 697 SQL_ID distintos bajo la firma 14573098645096361820, evidencia docs/bitacora/lab7/evidencia/casos/20261125T184747Z_C03_diagnosticar.txt)
## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
Antes de solucionarlo (modo LEGADO, con política MANUAL), el informe completo de 1 000 000 de filas escribió y leyó 5 456 bloques en TEMP (42,6 MB / 43,0 MB), hizo una pasada a disco (1 PASS) y tardó 9 730 ms. Tras borrar el disparador y pasar a gestión automática (AUTO), el informe completo usó 0 bloques de TEMP, se ordenó entero en memoria (OPTIMAL, 63,7 MB) y bajó a 1 010 ms, mientras que la versión TOP 100 tardó solo 120 ms (evidencias docs/bitacora/lab7/evidencia/casos/20261126T161038Z_C04_entender.txt, docs/bitacora/lab7/evidencia/casos/20261126T161049Z_C04_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261126T162114Z_C04_validar.txt y docs/bitacora/lab7/evidencia/casos/20261126T162127Z_C04_observar.txt). El disparador de logon T6.C04_LEGADO se disparaba al entrar el usuario t6_inf y cambiaba la sesión a workarea_size_policy = MANUAL con sort_area_size = 1048576 (1 MB), anulando la PGA automática de la instancia
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
Porque el informe completo tiene que ordenar el millón de filas entero en su área de trabajo (necesita entre 48,0 MB y 63,7 MB), desbordando por completo el límite de 1 MB del disparador y teniendo que volcar datos a TEMP. En cambio, el TOP 100 (FETCH FIRST 100 ROWS ONLY) usa un operador de corte (SORT ORDER BY STOPKEY) que va descartando filas sobre la marcha y solo mantiene en memoria los 100 mejores registros, necesitando apenas unos kilobytes (0,0 MB redondeados en docs/bitacora/lab7/evidencia/casos/20261126T162127Z_C04_observar.txt).
## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
El predicado del plan real que delata el problema es: 2 - filter(TO_NUMBER("CODIGO_POSTAL")=:B1) (evidencia docs/bitacora/lab7/evidencia/casos/20261126T162731Z_C07_diagnosticar.txt). Sale de una conversión implícita de tipo: la columna CODIGO_POSTAL en la tabla PEDIDO es de tipo texto (VARCHAR2), pero la aplicación le pasa la variable de enlace :B1 como número (NUMBER, por ejemplo 30038), así que Oracle envuelve la columna en TO_NUMBER() para poder compararlos e inutiliza el índice IX_T6_PED_CP, obligando a hacer un TABLE ACCESS FULL
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
En la versión V1 (pasando un número) cada búsqueda consumía 5 228 lecturas (buffer gets) y la web tenía una latencia p95 de 86,5 ms; tras corregir el tipo de dato a texto en V2, bajó a 96 lecturas por búsqueda y un p95 de 3,4 ms usando INDEX RANGE SCAN sobre IX_T6_PED_CP (evidencias docs/bitacora/lab7/evidencia/casos/20261126T162708Z_C07_entender.txt, docs/bitacora/lab7/evidencia/casos/20261126T162731Z_C07_diagnosticar.txt y docs/bitacora/lab7/evidencia/casos/20261126T162928Z_C07_validar.txt). EXPLAIN PLAN no lo vio porque solo predice el plan sin ejecutar la sentencia ni hacer bind peeking, por lo que asume que la variable :CP tiene el mismo tipo texto que la columna y predice erróneamente que usará el índice
## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
Antes de crear el grupo de columnas, el optimizador estimaba 3 clientes (2,9 exactamente) cuando en realidad había 56, y calculaba 28 pedidos en la consulta completa frente a los 599 reales (evidencias docs/bitacora/lab7/evidencia/casos/20261126T163514Z_C08_entender.txt y docs/bitacora/lab7/evidencia/casos/20261126T163544Z_C08_diagnosticar.txt). Tras crear las estadísticas extendidas sobre (CIUDAD, COMUNIDAD), la estimación subió a 50 clientes (frente a los 56 reales) y a 496 pedidos en el join final (frente a los 599 reales, evidencias docs/bitacora/lab7/evidencia/casos/20261126T163712Z_C08_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261126T164113Z_C08_validar.txt). Leyendo el plan de dentro hacia afuera, la primera línea donde E-Rows se separa de A-Rows es la operación con Id 3 (TABLE ACCESS BY INDEX ROWID BATCHED sobre CLIENTE), donde se aplica el filtro filter("C"."COMUNIDAD"='COM09') tras buscar por ciudad y cae de 50 a 3 filas estimadas frente a las 56 reales (evidencia docs/bitacora/lab7/evidencia/casos/20261126T163544Z_C08_diagnosticar.txt)
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
Porque sin estadísticas extendidas el optimizador asume que las columnas CIUDAD y COMUNIDAD son estadísticamente independientes y multiplica sus selectividades por separado (100 000 filas × 1/2 000 ciudades × 1/17 comunidades ≈ 2,9 clientes). Sin embargo, en la realidad ambas columnas están totalmente correlacionadas: cada ciudad pertenece a una única comunidad autónoma (MAX_COMUNIDADES_POR_CIUDAD = 1), por lo que filtrar además por comunidad no reduce el número de clientes que ya salían al filtrar por ciudad (evidencias docs/bitacora/lab7/evidencia/casos/20261126T163514Z_C08_entender.txt y docs/bitacora/lab7/evidencia/casos/20261126T164125Z_C08_observar.txt).
## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
Según las estadísticas de la tabla T6.CARRITO antes de actualizarlas había 100 filas (STALE = YES tras 200 000 inserciones), pero las filas reales en la tabla eran 200 100, un desfase de 2 000 veces (evidencias docs/bitacora/lab7/evidencia/casos/20261126T165829Z_C12_entender.txt y docs/bitacora/lab7/evidencia/casos/20261126T165831Z_C12_diagnosticar.txt). Antes de recoger estadísticas, el optimizador elegía bucles anidados (NESTED LOOPS) accediendo 200 000 veces al índice PK_T6_PEDIDO y a la tabla PEDIDO, lo que consumía 212 241 lecturas lógicas. Tras ejecutar DBMS_STATS.GATHER_TABLE_STATS('T6', 'CARRITO', no_invalidate => FALSE), las estadísticas pasaron a reflejar las 200 100 filas reales (STALE = NO), el plan cambió a HASH JOIN con lectura completa de ambas tablas y las lecturas lógicas bajaron a 5 907 (evidencias docs/bitacora/lab7/evidencia/casos/20261126T165055Z_C12_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261126T165739Z_C12_validar.txt).
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
Porque la tarea automática de recogida de estadísticas (auto optimizer stats collection) solo se ejecuta dentro de las ventanas nocturnas de mantenimiento (a partir de las 22:00 en ORA$AT_WGRP_OS), de modo que si una carga masiva ocurre durante la madrugada o después de cerrarse la ventana nocturna, los informes de primera hora de la mañana se ejecutan con las estadísticas antiguas (evidencia docs/bitacora/lab7/evidencia/casos/20261126T165835Z_C12_observar.txt). Por eso debe ser el propio proceso o trabajo batch que realiza la carga el que recoja las estadísticas justo al terminar la inserción masiva (llamando a DBMS_STATS.GATHER_TABLE_STATS), antes de que los usuarios o informes consulten los datos nuevos.
## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
Primero puse la preferencia PUBLISH de T6.PEDIDO en FALSE y recogí las estadísticas con histograma sobre ESTADO, comprobando en DBA_TAB_PENDING_STATS que las nuevas estadísticas (1 000 000 filas a las 17:15:19) quedaban almacenadas como pendientes sin sobrescribir las publicadas en DBA_TAB_STATISTICS (17:14:58). Después activé optimizer_use_pending_statistics = TRUE únicamente en mi sesión y comprobé con EXPLAIN PLAN sobre PLAN_TABLE que la estimación de pedidos en estado E bajaba de 250 000 a las 185 277 reales (evidencia docs/bitacora/lab7/evidencia/casos/20261126T171522Z_C13_solucionar.txt). Al confirmar la mejora, las publiqué con DBMS_STATS.PUBLISH_PENDING_STATS, devolví PUBLISH a TRUE y verifiqué en DBA_TAB_STATISTICS (STALE_STATS = NO) y DBA_TAB_COL_STATISTICS (HISTOGRAM = FREQUENCY en ESTADO) que ya estaban activas sin pendientes en DBA_TAB_PENDING_STATS (evidencias docs/bitacora/lab7/evidencia/casos/20261126T171522Z_C13_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261126T171523Z_C13_validar.txt). Por último, consulté el historial de versiones en DBA_TAB_STATS_HISTORY (retención de 31 días), restauré las estadísticas de hace 60 segundos con RESTORE_TABLE_STATS verificando en DBA_TAB_COL_STATISTICS que ESTADO volvía a NONE, y bloqueé la tabla con LOCK_TABLE_STATS comprobando que STATTYPE_LOCKED pasaba a ALL en DBA_TAB_STATISTICS (evidencia docs/bitacora/lab7/evidencia/casos/20261126T171535Z_C13_observar.txt).
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
Al ejecutar DBMS_STATS.GATHER_TABLE_STATS sobre T6.PEDIDO mientras estaba bloqueada obtuve el error ORA-20005: object statistics are locked (stattype = ALL) (evidencia docs/bitacora/lab7/evidencia/casos/20261126T171535Z_C13_observar.txt). Si realmente hace falta actualizar sus estadísticas sin desbloquear la tabla de forma permanente, se puede forzar la recogida pasando el parámetro force => TRUE en la llamada a DBMS_STATS.GATHER_TABLE_STATS (o bien desbloquear temporalmente con UNLOCK_TABLE_STATS, recoger y volver a bloquear)
## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
Antes de crear el índice compuesto sobre (estado, canal, fecha_pedido), cada apertura del panel leía la tabla T6.PEDIDO completa y consumía 5 265 lecturas lógicas (20,6 ms por apertura) para devolver 2 056 pedidos (evidencia docs/bitacora/lab7/evidencia/casos/20261126T171937Z_C14_entender.txt). Tras crear el índice IX_T6_C14_PEND y hacerlo visible, las lecturas lógicas por apertura bajaron a 118 (0,5 ms por apertura, evidencias docs/bitacora/lab7/evidencia/casos/20261126T172014Z_C14_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261126T172118Z_C14_validar.txt). Para probarlo sin afectar al resto de sesiones, primero creé el índice con la cláusula INVISIBLE ONLINE y activé optimizer_use_invisible_indexes = TRUE únicamente en mi sesión; de este modo solo mi sesión usó el INDEX RANGE SCAN (116 lecturas en la prueba) mientras el resto de sesiones seguían ejecutando el plan antiguo hasta que lo publiqué con ALTER INDEX t6.ix_t6_c14_pend VISIBLE (evidencia docs/bitacora/lab7/evidencia/casos/20261126T172014Z_C14_solucionar.txt).
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
Al actualizar el canal de 20 000 pedidos, el redo generado fue de 9 008 KB sin mantener el índice, 10 403 KB con el índice INVISIBLE y 10 402 KB con el índice VISIBLE (evidencia docs/bitacora/lab7/evidencia/casos/20261126T172137Z_C14_observar.txt). Esto demuestra que un índice INVISIBLE no es gratuito en escritura: aunque el optimizador no lo elige para las consultas del resto de usuarios, Oracle lo mantiene actualizado en cada operación DML y genera prácticamente el mismo sobrecoste de redo que un índice VISIBLE.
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
