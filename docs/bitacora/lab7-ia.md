He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E018

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab7-ia.md (junto a lab7-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: el del Lab 6 (lab6-ia.md) no se toca.
- Si NO has usado IA: deja solo la línea «No he usado IA.» y borra la entrada de ejemplo.
- Si la has usado: borra la línea «No he usado IA.» y escribe UNA entrada por cada uso, con los 7 campos.
  Un campo vacío es una entrada incompleta (D3: −0,5 por entrada).
- Preguntar a la IA como tutor o corregir la ortografía de un texto propio está permitido: decláralo también.
  Si no copiaste código, escribe «no aplica» en «Código recibido» y en «Evidencia de ejecución» (no cuentan como vacíos).
  Los demás campos son siempre obligatorios.
- Una entrada con TODOS los campos vacíos (la de ejemplo sin tocar) no cuenta: se ignora.
- El código copiado de una IA puntúa si lo EJECUTAS en tu contenedor, lo EXPLICAS con tus palabras,
  dices para qué lo usaste y adjuntas aquí el código y el prompt LITERAL.
-->

He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E018

## Entrada 1
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):**
```text
me sale este error: antiago@DESKTOP-VNM9S6H ~/oracle-database-lab (main)
$ bash scripts/t6/instalar.sh
source ~/.bashrc
type caso t6 incidente
== 1 · Docker y el contenedor oralab-26ai ==
  [OK]    Docker responde
  [OK]    contenedor oralab-26ai en marcha
== 2 · La base de datos ==
  [OK]    instancia abierta
  [FALLO] FREEPDB1 no está en READ WRITE (MOUNTED)
          -> ALTER PLUGGABLE DATABASE FREEPDB1 OPEN; (y SAVE STATE)
  [OK]    modo ARCHIVELOG (herencia del Lab 5)
  [OK]    CPU visibles para la base: 2 (Oracle Free usa como mucho 2)
  [FALLO] no encuentro TIENDASUR.PEDIDO con 1 000 000 de pedidos
          -> es la carga de volumen del Lab 5 (scripts/lab5/V004 y V005). Sin ella no hay banco T6
  [AVISO] el banco T6 aún no existe: lo crea  caso --preparar  (unos 40 s)
  [OK]    zona de recuperación (FRA) al 0 %
== 3 · Tu código de alumno ==
  [OK]    ESTUDIANTE=E018: tus salidas irán a docs/bitacora/lab7/evidencia/ con tu cabecera
== 4 · Alias en ~/.bashrc ==
  [OK]    alias caso, t6 e incidente → /home/santiago/oracle-database-lab/scripts/t6
== 5 · Git ==
  [OK]    .gitignore ignora scripts/t6/salidas/ (las salidas sueltas; la evidencia va en docs/bitacora/lab7)

HAY 2 FALLO(S). Corrígelos y vuelve a ejecutar: bash /home/santiago/oracle-database-lab/scripts/t6/instalar.sh
caso is aliased to `bash "/home/santiago/oracle-database-lab/scripts/t6/caso.sh"'
t6 is aliased to `bash "/home/santiago/oracle-database-lab/scripts/t6/t6.sh"'
incidente is aliased to `bash "/home/santiago/oracle-database-lab/scripts/t6/incidente.sh"'
```
**Código recibido (el fragmento, o la ruta del archivo donde está):** 
ALTER PLUGGABLE DATABASE FREEPDB1 OPEN;
ALTER PLUGGABLE DATABASE FREEPDB1 SAVE STATE;
**Dónde lo usé (parte, script o pregunta):**Parte A.2 (scripts/t6/instalar.sh)
**Propósito (para qué lo necesitaba):**diagnosticar y resolver los dos fallos iniciales del script de instalación porque la PDB FREEPDB1 estaba cerrada (MOUNTED) y no se detectaba la tabla TIENDASUR.PEDIDO.
**Qué hace (con mis palabras; línea a línea si es SQL corto):**ALTER PLUGGABLE DATABASE FREEPDB1 OPEN;: abre la base de datos conectable FREEPDB1 en modo lectura y escritura (READ WRITE) para permitir el acceso a los datos del esquema TIENDASUR y poder instalar el banco T6.
ALTER PLUGGABLE DATABASE FREEPDB1 SAVE STATE;: guarda el estado abierto de la PDB para que Oracle la levante automáticamente cada vez que se reinicie la instancia o el contenedor.
**Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):**  no aplica