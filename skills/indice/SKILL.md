---
name: indice
description: "Índice de los 39 formularios de Recursos civiles: reposición, apelación, casación y queja — Recursos II. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Recursos civiles: reposición, apelación, casación y queja — Recursos II: índice de formularios

> Plugin `formularios-recursos-civiles-recursos-2` · 39 formularios · normativa revisada el 25-11-2026.

## Qué es

Para recurrir en el proceso civil: reposición y revisión contra resoluciones del Letrado de la Administración de Justicia, apelación y oposición o impugnación, casación tras el Real Decreto-ley 5/2023, queja, nulidad de actuaciones, aclaración y complemento de sentencia, y revisión de sentencias firmes.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-recursos-civiles-recursos-2:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-recursos-civiles`: Demandas y solicitudes y Contestaciones y oposiciones
- `formularios-recursos-civiles-recursos-1`: Recursos I
- `formularios-recursos-civiles-tramite-y-comunicaciones`: Escritos de trámite y Comunicaciones y cartas

### Recursos (39)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1273 | Recurso de reposición ante el Letrado de la Administración de Justicia contra decretos | `recurso-reposicion-ante-letrado-administracion-civ-1273` |
| CIV-1277 | Recurso de reposición contra una providencia o un auto civil | `recurso-reposicion-contra-providencia-auto-civil-civ-1277` |
| CIV-1278 | Recurso de revisión contra un decreto del Letrado de la Administración de Justicia, modelo general | `recurso-revision-contra-decreto-letrado-administracion-civ-1278` |
| CIV-1281 | Recurso de reposición contra la diligencia que exige la tasa judicial por falta de hecho imponible | `recurso-reposicion-contra-diligencia-exige-tasa-civ-1281` |
| CIV-1283 | Recurso de reposición frente al auto que aprecia la falta de competencia territorial | `recurso-reposicion-frente-auto-aprecia-falta-civ-1283` |
| CIV-1286 | Recurso de casación por interés casacional frente a doctrina del TSJ (Derecho civil catalán) | `recurso-casacion-interes-casacional-frente-doctrina-civ-1286` |
| CIV-1289 | Recurso de reposición oral contra la inadmisión de una prueba propuesta | `recurso-reposicion-oral-contra-inadmision-prueba-civ-1289` |
| CIV-1293 | Recurso de reposición por indefensión en la práctica de la prueba | `recurso-reposicion-indefension-practica-prueba-civ-1293` |
| CIV-1295 | Recurso de queja por vulneración del derecho al juez predeterminado por la ley (art. 24 CE) | `recurso-queja-vulneracion-derecho-juez-predeterminado-civ-1295` |
| CIV-1299 | Recurso por defecto de jurisdicción en conflicto negativo de competencia | `recurso-defecto-jurisdiccion-conflicto-negativo-civ-1299` |
| CIV-1302 | Recurso de revisión contra el decreto del LAJ que estima el desahucio por falta de pago | `recurso-revision-contra-decreto-laj-estima-desahucio-civ-1302` |
| CIV-1303 | Recurso de revisión contra el decreto del LAJ que da por terminado el desahucio por enervación | `recurso-revision-contra-decreto-laj-da-terminado-civ-1303` |
| CIV-1305 | Recurso de casación por conflicto en la aplicación del Derecho civil foral o especial | `recurso-casacion-conflicto-aplicacion-derecho-civil-civ-1305` |
| CIV-1308 | Recurso directo de revisión contra la diligencia que cambia el procedimiento por razón de cuantía | `recurso-directo-revision-contra-diligencia-cambia-civ-1308` |
| CIV-1309 | Recurso de revisión del demandante contra el decreto que inadmite la demanda en juicio ordinario | `recurso-revision-demandante-contra-decreto-inadmite-civ-1309` |
| CIV-1310 | Recurso de reposición genérico contra una diligencia de ordenación del LAJ | `recurso-reposicion-generico-contra-diligencia-civ-1310` |
| CIV-1313 | Recurso de reposición del demandado contra el decreto que admite la demanda en juicio ordinario | `recurso-reposicion-demandado-contra-decreto-admite-civ-1313` |
| CIV-1314 | Recurso directo de revisión contra el decreto que alza la suspensión por prejudicialidad penal | `recurso-directo-revision-contra-decreto-alza-civ-1314` |
| CIV-1315 | Recurso directo de revisión contra el decreto del LAJ que inadmite un recurso de reposición | `recurso-directo-revision-contra-decreto-laj-inadmite-civ-1315` |
| CIV-1323 | Recurso en interés de ley ante el Tribunal Supremo (régimen anterior al RDL 5 2023) | `recurso-interes-ley-ante-tribunal-supremo-regimen-civ-1323` |
| CIV-1330 | Recurso de casación por razón de la cuantía (régimen anterior al RDL 5 2023) | `recurso-casacion-razon-cuantia-regimen-anterior-rdl-5-civ-1330` |
| CIV-1331 | Recurso de casación por interés casacional (régimen anterior al RDL 5 2023) | `recurso-casacion-interes-casacional-regimen-anterior-civ-1331` |
| CIV-1337 | Recurso en proceso que lleva aparejado el lanzamiento (escrito) | `recurso-proceso-lleva-aparejado-lanzamiento-escrito-civ-1337` |
| CIV-1339 | Recurso de revisión contra el decreto del LAJ que inadmite la demanda | `recurso-revision-contra-decreto-laj-inadmite-demanda-civ-1339` |
| CIV-1341 | Recurso de queja contra la denegación del recurso de casación (anterior al RDL 5 2023) | `recurso-queja-contra-denegacion-recurso-casacion-civ-1341` |
| CIV-1357 | Recurso de reposición oral contra la inadmisión de prueba en la audiencia previa | `recurso-reposicion-oral-contra-inadmision-prueba-civ-1357` |
| CIV-1358 | Recurso de reposición oral contra la admisión de prueba en la audiencia previa | `recurso-reposicion-oral-contra-admision-prueba-civ-1358` |
| CIV-1362 | Recurso de reposición oral genérico contra la resolución sobre admisión de prueba, con protesta | `recurso-reposicion-oral-generico-contra-resolucion-civ-1362` |
| CIV-1363 | Recurso de reposición del demandante contra la admisión de la reconvención por ser inadmisible | `recurso-reposicion-demandante-contra-admision-civ-1363` |
| CIV-1367 | Recurso de casación por interés casacional genérico | `recurso-casacion-interes-casacional-generico-civ-1367` |
| CIV-1368 | Recurso de reposición genérico contra resoluciones judiciales o del LAJ | `recurso-reposicion-generico-contra-resoluciones-civ-1368` |
| CIV-1381 | Recurso de reposición contra diligencia de ordenación que resuelve materia propia de providencia | `recurso-reposicion-contra-diligencia-ordenacion-civ-1381` |
| CIV-2796 | Recurso de reposición contra el auto de la Audiencia que deniega prueba en segunda instancia | `recurso-reposicion-contra-auto-audiencia-deniega-civ-2796` |
| CIV-2803 | Recurso de queja contra la inadmisión de la apelación por no citar los pronunciamientos impugnados | `recurso-queja-contra-inadmision-apelacion-no-citar-civ-2803` |
| CIV-2804 | Recurso de queja contra el auto que inadmite la apelación por haberse presentado fuera de plazo | `recurso-queja-contra-auto-inadmite-apelacion-haberse-civ-2804` |
| CIV-2806 | Recurso de reposición contra el auto que admite a trámite la reconvención en proceso matrimonial | `recurso-reposicion-contra-auto-admite-tramite-civ-2806` |
| CIV-2813 | Recurso de reposición que pide la nulidad de actuaciones por no demandar al Ministerio Fiscal | `recurso-reposicion-pide-nulidad-actuaciones-no-civ-2813` |
| CIV-2815 | Recurso de reposición contra la negativa a celebrar a puerta cerrada el juicio de paternidad | `recurso-reposicion-contra-negativa-celebrar-puerta-civ-2815` |
| CIV-2818 | Recurso de reposición contra el auto que inadmite una petición en un juicio civil de tráfico | `recurso-reposicion-contra-auto-inadmite-peticion-civ-2818` |
