ENCARGO TÉCNICO A ANTIGRAVITY

Investigación comparativa y propuesta de arquitectura para los seis consensos SDV-SDI_SGM

Fecha: 14 de diciembre de 2026
Proyecto: SDV-SDI_SGM
Responsable de la dirección técnica y auditoría: Cris
Responsable de la decisión final: Usuario
Colaborador de investigación: Antigravity
Naturaleza del encargo: Investigación técnica y documental. No autoriza implementación ni ejecución.

---

1. Objetivo general

Se solicita realizar una investigación técnica comparativa para determinar cómo deberían estructurarse operativamente los seis consensos del proyecto SDV-SDI_SGM.

El proyecto cuenta con seis investigaciones matemáticas y metodológicas aprobadas documentalmente. Sin embargo, todavía no existe una arquitectura completa y aprobada que determine para cada consenso:

- Qué modelos deben proporcionar las estimaciones.
- Qué stems se utilizarán en las ramas instrumental y vocal.
- Cuántas estimaciones necesita cada rama.
- Qué variantes y configuraciones concretas convienen.
- Qué diversidad real existe entre los modelos seleccionados.
- Qué modelos pueden ser redundantes o presentar errores correlacionados.
- Qué representaciones y dominios son compatibles con cada método.
- Cómo proteger la naturalidad vocal, la integridad tímbrica y la espacialidad.
- Qué riesgos de bleed, pérdida de información o artefactos introduce cada combinación.

El propósito de esta investigación es aportar evidencia suficiente para que Cris pueda consolidar una arquitectura técnicamente coherente, diferenciada por consenso y compatible con las seis investigaciones aprobadas.

No se busca encontrar un único conjunto universal de modelos para los seis consensos. Cada investigación tiene objetivos, formulaciones, restricciones y necesidades propias. La arquitectura debe respetar esas diferencias.

Tampoco se debe asumir que aumentar el número de modelos mejora automáticamente el resultado. La cardinalidad debe justificarse por las necesidades del método y por la diversidad efectiva de las estimaciones.

2. Pregunta central de investigación

¿Cómo debe estructurarse cada uno de los seis consensos —Inv. 1 a Inv. 6— para obtener estimaciones instrumentales y vocales compatibles, suficientemente diversas y útiles para su método matemático, sin introducir redundancia innecesaria ni comprometer la naturalidad y la integridad del audio?

La respuesta debe considerar por separado:

1. La rama instrumental "branch_sdv".
2. La rama vocal "branch_sdi".
3. Las necesidades particulares de cada investigación.
4. La compatibilidad entre los modelos y sus salidas.
5. Las limitaciones de evidencia disponible.

3. Responsabilidades y autoridad

3.1 Antigravity

Antigravity debe:

- Leer las fuentes proporcionadas antes de emitir recomendaciones.
- Investigar compatibilidades y limitaciones técnicas.
- Contrastar los modelos y variantes disponibles.
- Identificar redundancias, dependencias y riesgos.
- Presentar alternativas razonadas.
- Separar hechos documentados, inferencias, recomendaciones e incógnitas.
- Citar las fuentes que respalden sus afirmaciones.
- Indicar qué información no pudo verificar.
- Entregar un informe comparativo completo y reproducible en cuanto a sus referencias documentales.

Antigravity no debe:

- Modificar los documentos oficiales de las investigaciones.
- Cambiar unilateralmente decisiones ya aprobadas.
- Presentar recomendaciones como decisiones aprobadas.
- Declarar modelos validados acústicamente sin pruebas.
- Ejecutar separaciones, procesar audio real o realizar pruebas de MVSEP.
- Implementar motores, scripts o herramientas.
- Modificar repositorios o publicar cambios en GitHub.
- Declarar un ganador definitivo entre modelos o arquitecturas sin evidencia experimental suficiente.

3.2 Cris

Cris es responsable de:

- Definir el alcance técnico de la investigación.
- Comprobar la coherencia de las recomendaciones con los contratos matemáticos aprobados.
- Auditar las fuentes y afirmaciones del informe.
- Identificar recomendaciones aprovechables, puntos que requieren corrección y cuestiones que deben investigarse nuevamente.
- Consolidar posteriormente las seis fichas técnicas y la matriz maestra.
- Emitir el dictamen técnico correspondiente.

La investigación de Antigravity será un insumo para la decisión técnica de Cris, no un reemplazo de la auditoría independiente.

3.3 Usuario

El usuario conserva la autoridad final sobre las decisiones, aprobaciones, cambios de arquitectura y autorizaciones de ejecución.

Una recomendación de Antigravity o un dictamen favorable de Cris no equivale por sí solo a una aprobación del usuario.

4. Reglas técnicas invariables

Toda recomendación debe respetar estas condiciones:

1. Derivación desde el Mix Original:
   
   "SDV = Mix Original - estimación instrumental consensuada"
   
   "SDI = Mix Original - estimación vocal consensuada"

2. Las ramas "branch_sdv" y "branch_sdi" son independientes. Pueden utilizar modelos, stems, cardinalidades, familias de consenso, dominios y configuraciones diferentes.

3. No se exige que "SDV + SDI = Mix Original". No se debe imponer complementariedad perfecta como condición universal.

4. Se debe preservar la independencia estéreo L/R. No se permite downmix mono como parte del cálculo del consenso.

5. No se deben compartir automáticamente pesos, decisiones o estimaciones entre L y R. Cualquier acoplamiento estadístico debe estar expresamente permitido por la investigación correspondiente.

6. La calidad estadística no equivale automáticamente a calidad perceptual.

7. La limpieza máxima no es el único objetivo. Deben protegerse los detalles musicales legítimos, incluso cuando sean minoritarios o difíciles de separar.

8. No se debe declarar un modelo superior únicamente por métricas externas, SDR, puntuaciones de benchmark o descripciones comerciales.

9. No se debe asumir que todos los modelos que entregan un stem llamado "vocals" o "instrumental" producen estimaciones equivalentes.

10. No se debe asumir que dos modelos son independientes por pertenecer a familias o nombres comerciales diferentes.

5. Criterios perceptuales prioritarios

Las recomendaciones deben tener presentes los objetivos acústicos del proyecto:

- Naturalidad vocal y conservación del timbre.
- Intimidad vocal y espacialidad 3D.
- Conservación de respiraciones y consonantes.
- Conservación de sibilancias legítimas sin agresividad artificial.
- Protección de coros, armonías y voces secundarias.
- Conservación de colas de reverberación y profundidad espacial.
- Integridad estéreo L/R.
- Reducción del bleed instrumental sin mutilar el cuerpo o la textura vocal.
- Conservación de transitorios, armónicos y detalles musicales.
- Ausencia de agudos artificialmente agresivos y fatiga auditiva.

Debe considerarse expresamente que un modelo con elevada capacidad de conservar el cuerpo o la plenitud de una voz puede introducir también mayor contaminación instrumental. La plenitud vocal (Fullness) y la limpieza o ausencia de bleed (Bleedless) deben analizarse como dimensiones distintas, no como sinónimos.

No se debe recomendar una arquitectura que maximice una dimensión ignorando las demás.

6. FUENTES OBLIGATORIAS DE CONSULTA

Antigravity debe estudiar las fuentes siguientes antes de formular la arquitectura.

No basta con leer los resúmenes de este encargo. Los documentos originales contienen requisitos, condiciones y restricciones que deben prevalecer sobre cualquier recomendación externa.

6.1 Documento de investigación sobre modelos MVSEP

El usuario adjuntará junto con este encargo el archivo:

"modelos MVSEP.md"

Este documento debe analizarse como material técnico de referencia para identificar:

- Modelos y variantes disponibles.
- Identificadores y configuraciones documentadas.
- Tipos de stems y representaciones.
- Diferencias entre Fullness, Bleedless y otras dimensiones de separación.
- Posibles especializaciones por rama.
- Compatibilidades y limitaciones conocidas.
- Recomendaciones previas que puedan servir como hipótesis de trabajo.

Condiciones:

1. No asumir que todo lo contenido en el informe está validado experimentalmente.
2. No atribuirle una autoría concreta si el propio documento no la acredita.
3. No convertir sus recomendaciones en decisiones aprobadas.
4. Verificar los identificadores, parámetros y etiquetas de salida contra fuentes disponibles cuando sea posible.
5. Señalar cualquier dato que no pueda confirmarse.

6.2 Seis investigaciones oficiales

Repositorio oficial:

https://github.com/Yasuken1986/G-mini_v2

Índice de investigaciones:

https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/README.md

Documentos que deben leerse completos:

1. Investigación 1 — Promedios y ponderaciones
   
   https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_1_Promedios_y_Ponderaciones.md

2. Investigación 2 — Consensos robustos
   
   https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_2_Consensos_Robustos.md

3. Investigación 3 — Consensos adaptativos y selección
   
   https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_3_Consensos_Adaptativos_y_Seleccion.md

4. Investigación 4 — Consensos estadísticos y probabilísticos
   
   https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_4_Consensos_Estadisticos_y_Probabilisticos.md

5. Investigación 5 — Fusiones específicas para audio
   
   https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_5_Fusiones_Especificas_para_Audio.md

6. Investigación 6 — Consensos híbridos
   
   https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_6_Consensos_Hibridos.md

El índice y los documentos oficiales constituyen el contrato de referencia. Si una propuesta de modelos contradice una condición matemática o técnica obligatoria, debe descartarse o presentarse como una incompatibilidad pendiente, nunca como una razón para alterar silenciosamente el contrato.

6.3 Matriz contractual CR-01

Repositorio de laboratorio:

https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB

Referencia CR-01.2:

https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/commit/3b11d63b35cde3fa33298c28a8673815e3eaa919

CR-01.2 es la matriz contractual maestra de referencia. Debe utilizarse para comprobar las restricciones compartidas y evitar que una propuesta de arquitectura contradiga el contrato general.

No se solicita reabrir ni reescribir CR-01. La tarea es utilizarlo como restricción.

6.4 Diseños operativos disponibles de C1 a C4

Se deben estudiar las versiones de referencia siguientes:

C1 — Consenso 1

Ficha técnica CR-02.1:

https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/bd183d395b3188996bfe26d973bbd09b277bd558/auditorias/continuidad/CR_02_1_FICHA_TECNICA_INVESTIGACION_1.md

C2 — Consenso 2

Diseño operativo v0.4, última corrección documental:

https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/commit/3d5b8847e55817c302f82bae2dbb89c3f7846b6c

C3 — Consenso 3

Diseño operativo v0.2:

https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/60b967e28b6e42237c09b274943320843c0d13e4/auditorias/continuidad/DISENO_OPERATIVO_CONSENSO_3_V0_2.md

C4 — Consenso 4

Diseño operativo v0.2:

https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/51af39a747d7b8aa48ae64caf4eea6cb70ac9b68/auditorias/continuidad/DISENO_OPERATIVO_CONSENSO_4_V0_2.md

Importante: C1–C4 no tienen el mismo estado de arquitectura ni el mismo nivel de cierre. No se debe interpretar la existencia de una ficha o diseño operativo como aprobación automática de todos sus modelos candidatos.

Si un enlace de commit no permite localizar directamente el archivo, Antigravity debe navegar al árbol de ese commit y comprobar la ruta exacta. No debe sustituir una versión fijada por la versión más reciente de una rama sin registrar la diferencia.

6.5 Documento maestro de continuidad

El usuario también proporciona el documento:

"SDV-SDI_SGM_DOCUMENTO_MAESTRO_CONTINUIDAD_2026-12-13.md"

Debe utilizarse para comprender:

- La gobernanza y las responsabilidades.
- El estado real de las seis investigaciones.
- Las reglas técnicas invariables.
- El orden previsto de diseño.
- La separación entre aprobación documental, implementación y validación.
- Las limitaciones de las pruebas ya realizadas.
- El flujo de trabajo con CodeRabbit, Arena.ai y Antigravity.

Este documento es una fuente de continuidad, pero no sustituye la lectura de los contratos oficiales.

6.6 Repositorios de referencia

- Investigaciones oficiales: https://github.com/Yasuken1986/G-mini_v2
- Laboratorio CodeRabbit: https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB
- Proyecto principal: https://github.com/Yasuken1986/SDV-SDI_SGM

No se solicita modificar ninguno de estos repositorios.

---

7. ESTADO DE ARQUITECTURA Y DECISIONES POR CONSENSO

La investigación debe partir de este estado, sin elevar propuestas a decisiones aprobadas.

C1 — Investigación 1: promedios y ponderaciones

Estado: diseño documental aprobado y validación sintética del piloto cerrada dentro del alcance auditado.

Arquitectura de referencia:

- Core-4 como propuesta de estructura de entradas.
- Cuatro modelos de referencia por rama en el diseño operativo.
- Rama SDV con estimaciones instrumentales.
- Rama SDI con estimaciones vocales.
- Vías de operación consideradas: fusión en waveform y consenso de máscaras en STFT común.

El Core-4 es una arquitectura de referencia aprobada documentalmente para C1; no demuestra que todos sus modelos sean perceptualmente óptimos ni que estén validados con audio real.

La validación sintética del piloto C1 fue cerrada con 34 casos PASS dentro del alcance auditado. No demuestra calidad acústica ni integración de producción.

C2 — Investigación 2: consensos robustos

Estado: diseño documental v0.4 aprobado por el usuario.

Arquitectura de referencia:

- Core-4 más HyperACE v2 como quinta estimación especializada.
- Para SDV: variante instrumental de HyperACE v2.
- Para SDI: variante vocal de HyperACE v2.
- Cada rama contempla exactamente una variante MelBand entre las opciones documentadas.
- No se establece K=6 como requisito.

El Core-5 es una decisión de arquitectura de referencia para C2. No debe interpretarse como una exigencia contractual universal de Investigación 2 ni extrapolarse automáticamente a los demás consensos.

La compatibilidad real, las etiquetas de salida y el comportamiento acústico de los modelos siguen sujetos a verificación.

C3 — Investigación 3: consensos adaptativos y selección

Estado: diseño documental v0.2 considerado aprobado; arquitectura de modelos aún no cerrada.

El diseño contempla como propuesta operativa K=5 por rama y deja K=6 como posibilidad condicionada a que aporte una especialización genuinamente distinta.

No se ha aprobado una selección final de modelos para las dos ramas.

Existe una preocupación específica que debe investigarse: añadir modelos de elevada Fullness puede aportar cuerpo y textura, pero también aumentar el bleed instrumental. No debe añadirse un especialista de Fullness por defecto ni repetirse esa decisión en todos los consensos.

El piloto de C3 cuenta con validación sintética complementaria auditada, pero no está integrado en el motor principal ni probado con audio real.

C4 — Investigación 4: consensos estadísticos y probabilísticos

Estado: diseño operativo v0.2 disponible y dictamen técnico favorable para aprobación documental; la aprobación final del usuario y el cierre de arquitectura no deben presumirse.

El diseño mantiene abiertas las decisiones definitivas sobre modelos, stems, cardinalidad y representación.

Se han considerado como candidatos adicionales modelos como BS Roformer Multi SW y MVSep Multichannel BS en modo Per-Channel. Son alternativas de investigación, no miembros aprobados de la arquitectura.

Debe examinarse si ofrecen diversidad estadística real frente a Core-4, si respetan la independencia L/R y si son compatibles con cada rama.

C5 — Investigación 5: fusiones específicas para audio

Estado: investigación documental aprobada; ficha operativa y arquitectura por completar.

C5 debe establecer las restricciones de representación y dominio que condicionan las fusiones de audio.

No debe reducirse a elegir modelos. Debe determinar qué combinaciones de waveform, STFT compleja, máscaras, ratios, fase y representaciones multi-resolución son matemáticamente y físicamente coherentes.

C6 — Investigación 6: consensos híbridos

Estado: investigación documental aprobada; ficha operativa y arquitectura por completar.

C6 es exploratoria. Sus arquitecturas híbridas candidatas no implican que la hibridación sea obligatoria ni superior.

Debe justificarse cada combinación mediante su aporte real y sus riesgos. Las comparaciones por ablación serán necesarias en una etapa experimental futura, pero no forman parte de este encargo documental.

---

8. ADVERTENCIA SOBRE EL ESTADO DE VALIDACIÓN

Ninguno de los estados anteriores permite afirmar que los seis consensos estén implementados o validados con audio real.

En particular:

- La aprobación documental no es validación funcional.
- La validación sintética no es evaluación auditiva.
- La compatibilidad declarada por un catálogo no es compatibilidad verificada en el flujo del proyecto.
- Una métrica externa no es una garantía de naturalidad.
- Un modelo candidato no es un modelo aprobado.
- Una arquitectura propuesta no es una arquitectura autorizada para implementar.

9. LÍNEAS DE INVESTIGACIÓN OBLIGATORIAS

La investigación debe comparar las arquitecturas desde varias perspectivas. No basta con presentar una lista de modelos recomendados.

9.1 Compatibilidad matemática y contractual

Para cada consenso, determinar:

- Qué tipo de estimación admite el método.
- Qué dominio de operación resulta compatible.
- Si requiere señales, espectros complejos, magnitudes, máscaras, ratios u otra representación.
- Qué requisitos de cardinalidad impone cada estimador.
- Qué condiciones de compatibilidad deben cumplir las entradas.
- Qué parámetros son obligatorios y cuáles son configurables.
- Qué fallbacks son válidos y cuáles no.
- Qué modelos o salidas no pueden combinarse sin una transformación adicional.
- Qué transformaciones podrían alterar la información relevante para el método.

No se debe recomendar un modelo únicamente porque tenga buenos resultados de separación. Debe entregar una representación compatible con el consenso al que se propone incorporarlo.

Si una combinación requiere una conversión, se debe explicar:

1. Qué conversión es necesaria.
2. Si está permitida por el contrato.
3. Qué información se conserva.
4. Qué información se pierde o modifica.
5. Qué riesgos introduce.
6. Qué evidencia respalda esa conclusión.

9.2 Diversidad arquitectónica y redundancia

Analizar si los modelos candidatos ofrecen estimaciones realmente distintas o si comparten características que podrían producir errores correlacionados.

Examinar, cuando exista información suficiente:

- Familia arquitectónica.
- Diseño de separación.
- Resolución temporal y frecuencial.
- Tratamiento de armónicos y transitorios.
- Tratamiento de voz principal y voces secundarias.
- Especialización instrumental o vocal.
- Estrategia de entrenamiento conocida.
- Representación de salida.
- Dependencias o componentes compartidos.
- Comportamiento conocido ante reverberación, coros y mezclas densas.

No asumir independencia estadística por diferencias de nombre, versión o familia comercial.

Cuando no existan datos que permitan medir correlación entre errores, clasificarla como UNKNOWN. Se puede formular una hipótesis de diversidad, pero no presentarla como una medición.

La investigación debe distinguir:

- Diversidad arquitectónica documentada.
- Diversidad funcional inferida.
- Independencia estadística medida.
- Complementariedad acústica observada.
- Compatibilidad matemática demostrada.

Son propiedades diferentes y no deben intercambiarse.

9.3 Análisis acústico por dimensiones

Para cada modelo candidato, estudiar por separado las siguientes dimensiones cuando las fuentes lo permitan:

Dimensión| Pregunta técnica
Fullness| ¿Conserva cuerpo, textura y presencia de la voz?
Bleedless| ¿Reduce contaminación instrumental sin destruir información vocal?
L1Freq| ¿Qué comportamiento se documenta respecto a la separación o representación frecuencial?
Transitorios| ¿Conserva ataques y detalles transitorios?
Armónicos| ¿Preserva estructura armónica y timbre?
Respiraciones| ¿Puede conservar respiraciones naturales?
Consonantes| ¿Evita pérdidas o deformaciones de articulación?
Sibilancias| ¿Conserva sibilancias legítimas sin crear agresividad?
Coros| ¿Conserva voces secundarias y armonías?
Reverberación| ¿Qué comportamiento tiene ante reverberación y colas?
Espacialidad| ¿Qué se conoce sobre la conservación de información estéreo y espacial?
Artefactos| ¿Qué defectos o riesgos están documentados?

Si no hay evidencia para una dimensión, indicarlo. No asignar puntuaciones subjetivas ni inventar clasificaciones.

Fullness y Bleedless deben permanecer separados en el análisis. Un modelo puede conservar más cuerpo vocal y, al mismo tiempo, dejar pasar más instrumentos. Otro puede limpiar mejor y perder parte de la textura vocal. Esa tensión debe reflejarse en las recomendaciones.

9.4 Compatibilidad de stems y semántica

No basta con comparar nombres de salida.

Analizar qué significa realmente cada stem y qué contiene potencialmente:

- "vocals"
- "instrumental"
- "other"
- "instrum"
- "lead"
- "backing vocals"
- Otros stems específicos que aparezcan en los modelos.

Determinar si las salidas representan categorías equivalentes o si tienen diferencias semánticas relevantes.

Examinar especialmente:

- Voz principal frente a backing vocals.
- Coros y armonías.
- Voces guturales o técnicas vocales particulares.
- Reverberación vocal.
- Reverberación instrumental.
- Instrumentos que pueden confundirse con componentes vocales.
- Contenido residual o compartido entre stems.

No asumir que dos stems con el mismo nombre contienen exactamente el mismo material.

9.5 Independencia estéreo L/R

La arquitectura debe respetar el procesamiento estéreo independiente.

Investigar:

- Qué modelos procesan cada canal de forma independiente.
- Qué modelos utilizan información multicanal.
- Qué significa exactamente el modo "Per-Channel" en cada modelo.
- Si existe acoplamiento entre canales.
- Si se comparten pesos, máscaras, decisiones o estadísticas.
- Si la salida conserva la correspondencia temporal y de canal.
- Si alguna opción implica downmix o mezcla de información L/R.

Una etiqueta "Per-Channel" no basta por sí sola para demostrar independencia completa. Debe verificarse el comportamiento documentado y señalar los límites de la evidencia.

No recomendar "mono_shared", downmix ni una estrategia que mezcle los canales como sustituto de la independencia L/R.

9.6 Procedencia, alineación e identidad de las entradas

Determinar qué requisitos debe cumplir cada estimación antes de ingresar a un consenso:

- Correspondencia con el mismo Mix Original.
- Identidad de archivo y evidencia de procedencia.
- Frecuencia de muestreo.
- Número de canales.
- Número de muestras y duración.
- Alineación temporal.
- Integridad de la salida.
- Etiqueta del modelo y configuración.
- Identidad del stem.
- Representación y formato.
- Evidencia de que no se aplicaron desplazamientos, recortes o correcciones ocultas.

No recomendar autoalineación, desplazamientos temporales ni correcciones de señal como si fueran operaciones inocuas. Cualquier excepción debe justificarse y contrastarse con los contratos.

9.7 Cardinalidad: justificar K por rama y por consenso

Este punto es central.

No se debe imponer K=4, K=5 o K=6 como una regla universal.

Para cada consenso se debe determinar:

1. Qué mínimo exige el documento para cada estimador.
2. Qué cantidad de entradas necesita la arquitectura propuesta.
3. Qué aporta cada entrada adicional.
4. Si una entrada nueva introduce diversidad o solo redundancia.
5. Qué ocurre cuando una entrada no está disponible.
6. Si SDV y SDI requieren cantidades diferentes.
7. Si una rama puede suspenderse sin invalidar indebidamente la otra.
8. Qué condiciones impiden operar con K insuficiente.

El número final debe ser una consecuencia de las necesidades matemáticas, la diversidad útil y la compatibilidad de las estimaciones.

Una arquitectura con menos entradas puede ser preferible si conserva diversidad suficiente y reduce redundancia. Una arquitectura con más entradas solo se justifica cuando cada estimación adicional aporta una función identificable y compatible.

9.8 Selección de modelos por rama

La selección debe realizarse separadamente para:

- "branch_sdv": estimaciones instrumentales.
- "branch_sdi": estimaciones vocales.

No se debe asumir que un mismo modelo, familia o número de estimaciones es óptimo para ambas.

Para cada modelo propuesto, explicar:

- Qué función cumple.
- Qué aporta frente a los demás.
- Por qué es compatible con el método.
- Qué riesgo introduce.
- Qué alternativa podría sustituirlo.
- Qué información falta para aprobarlo.

9.9 Parámetros y configuraciones

Cuando se recomiende un modelo, especificar con precisión:

- Nombre del modelo.
- Identificador exacto de MVSEP, cuando esté disponible.
- Variante o configuración.
- Parámetros adicionales.
- Stem de salida requerido.
- Rama a la que se asigna.
- Fuente que acredita el identificador y la configuración.
- Compatibilidad conocida.
- Incertidumbres.

No inventar identificadores, parámetros ni etiquetas de salida.

Si un valor no está documentado, escribir "UNKNOWN" o "PENDIENTE DE VERIFICACIÓN", según corresponda.

9.10 Riesgo de especialización extrema

Evaluar si incorporar un modelo muy especializado mejora realmente la diversidad o provoca que una rama dependa demasiado de una característica concreta.

Estudiar especialmente:

- Especialistas de Fullness.
- Modelos con énfasis en limpieza extrema.
- Modelos de separación de voz principal y backing vocals.
- Modelos de reverberación.
- Modelos multicanal.
- Modelos multi-resolución o subbandas.

No distribuir automáticamente los mismos especialistas entre los seis consensos. Una especialización debe incorporarse solo cuando el método y el objetivo acústico la justifiquen.

---

10. COMPARACIÓN ESPECÍFICA ENTRE LAS SEIS INVESTIGACIONES

La investigación debe reconocer las diferencias metodológicas entre las seis líneas.

C1 — Promedios y ponderaciones

Analizar qué arquitectura de estimaciones ofrece una base razonable para agregación lineal y ponderada.

Comparar:

- Fusión directa de señales.
- Consenso de máscaras.
- Compatibilidad de las representaciones.
- Sensibilidad a estimaciones redundantes.
- Riesgo de que un promedio diluya detalles musicales legítimos.
- Necesidad de diversidad entre entradas.

No convertir el Core-4 de referencia en una obligación para otros consensos.

C2 — Consensos robustos

Analizar si la arquitectura de C2 necesita entradas con perfiles de error diferentes para que la robustez tenga sentido.

Estudiar:

- Qué tipos de discrepancia pueden tratarse como atípicos.
- Qué modelos podrían aportar diversidad real.
- Riesgo de que un detalle vocal minoritario legítimo sea tratado como outlier.
- Consecuencias de utilizar demasiadas estimaciones similares.
- Requisitos de cardinalidad de cada estimador robusto.

No asumir que un modelo más limpio siempre debe recibir más peso ni que un desacuerdo equivale a un error.

C3 — Consensos adaptativos y selección

Analizar qué diversidad necesita un selector adaptativo para tomar decisiones útiles.

Comparar, como mínimo, las siguientes posibilidades conceptuales:

- Core-4 sin especialista adicional.
- Core-4 más una estimación especializada de perfil moderado.
- Core-4 más un especialista de Fullness controlado.
- Una arquitectura alternativa más pequeña si aporta diversidad suficiente.

Estas posibilidades son escenarios de análisis, no decisiones ya aprobadas.

Investigar si un selector puede distinguir:

- Fullness útil frente a bleed.
- Detalle vocal legítimo frente a contaminación.
- Diferencias de perfil frente a errores reales.
- Especialización útil frente a redundancia.

No asumir que un algoritmo adaptativo puede identificar automáticamente la calidad perceptual de cada estimación.

C4 — Consensos estadísticos y probabilísticos

Analizar qué diversidad y cantidad de entradas son necesarias para estimar discrepancias y dependencias con estabilidad.

Examinar:

- Correlación y redundancia entre modelos.
- Dependencia entre estimaciones.
- Necesidades de cardinalidad por modalidad.
- Sensibilidad a matrices mal condicionadas.
- Riesgo de regularización excesiva.
- Compatibilidad de los modelos con las observaciones estadísticas utilizadas.

No afirmar que una matriz estadística puede reconocer por sí sola la calidad perceptual ni identificar arquitecturas clonadas sin evidencia.

C5 — Fusiones específicas para audio

Esta investigación debe tener especial relevancia transversal.

Analizar:

- Compatibilidad entre waveform y STFT.
- Compatibilidad de espectros complejos.
- Máscaras y ratios.
- Tratamiento de magnitud y fase.
- Diferencias de resolución temporal y frecuencial.
- Multi-resolución y subbandas.
- Reconstrucción y consistencia.
- Riesgos de cancelación.
- Compatibilidad de frecuencia de muestreo y longitud.
- Condiciones de alineación.
- COLA/NOLA cuando correspondan a las transformaciones STFT/iSTFT.

No asumir que dos salidas son combinables porque ambas puedan convertirse a WAV.

C6 — Consensos híbridos

Analizar las tres arquitecturas híbridas H1, H2 y H3 definidas en la investigación oficial.

Para cada una:

- Qué familias combina.
- Qué aporta cada etapa.
- Qué requisitos hereda.
- Qué complejidad introduce.
- Qué riesgos de dependencia o duplicación aparecen.
- Qué condiciones justificarían preferirla a una solución más simple.

La arquitectura híbrida solo debe recomendarse si su aporte es identificable y justificado. La complejidad adicional no constituye una mejora por sí misma.

11. ENTREGABLES OBLIGATORIOS

El informe final debe permitir que Cris tome decisiones sin tener que reconstruir por su cuenta toda la investigación.

Se solicitan los siguientes entregables.

11.1 Matriz maestra comparativa C1–C6

Presentar una tabla que incluya, como mínimo:

Campo| Contenido requerido
Consenso| C1, C2, C3, C4, C5 o C6
Rama| SDV, SDI o ambas
Objetivo| Función de la arquitectura
Modelos candidatos| Nombre e identificador exacto
Configuración| Variante y parámetros verificables
Stem| Salida específica requerida
Cardinalidad| K recomendado y justificación
Diversidad| Aporte frente a las otras entradas
Redundancia| Riesgos conocidos o inferidos
Representación| Waveform, STFT, máscara, ratio u otra
Compatibilidad| Condiciones y restricciones
Fullness| Evidencia o incertidumbre
Bleedless| Evidencia o incertidumbre
Riesgos| Pérdidas, artefactos y dependencias
Alternativas| Sustitutos técnicamente razonables
Confianza| Nivel de respaldo de la recomendación
Estado| Hecho, inferencia, recomendación o desconocido

La matriz debe mostrar claramente que SDV y SDI pueden tener arquitecturas diferentes.

11.2 Ficha individual para cada consenso

Preparar seis fichas independientes, una por consenso.

Cada ficha debe incluir:

1. Objetivo y naturaleza del consenso.
2. Requisitos heredados de su investigación.
3. Arquitectura candidata para SDV.
4. Arquitectura candidata para SDI.
5. Modelos y configuraciones exactos.
6. Stems requeridos.
7. Justificación de cada entrada.
8. Cardinalidad propuesta.
9. Compatibilidad matemática y de representación.
10. Independencia estéreo.
11. Diversidad y redundancia.
12. Riesgos acústicos.
13. Alternativas descartadas.
14. Información pendiente.
15. Recomendación final de Antigravity, claramente identificada como propuesta.

11.3 Comparación de alternativas

No presentar únicamente una arquitectura favorita.

Cuando existan alternativas razonables, comparar al menos:

- Arquitectura recomendada.
- Alternativa más sencilla.
- Alternativa con mayor especialización, si está justificada.

Explicar qué se gana y qué se sacrifica con cada opción.

Si una sola opción es claramente defendible con la evidencia disponible, explicar por qué y señalar las limitaciones que impiden una comparación más amplia.

11.4 Lista de modelos descartados

Incluir los modelos que inicialmente parezcan atractivos, pero que no se recomienden.

Para cada uno, explicar si se descarta por:

- Incompatibilidad matemática.
- Incompatibilidad de representación.
- Falta de diversidad.
- Redundancia probable.
- Riesgo de bleed.
- Pérdida de información vocal.
- Falta de un stem adecuado.
- Falta de información técnica.
- Cardinalidad innecesaria.
- Otra razón documentada.

Distinguir entre:

- DESCARTADO: existe una razón técnica suficiente para excluirlo.
- NO RECOMENDADO POR AHORA: hay alternativas mejores o menor justificación.
- PENDIENTE DE VERIFICACIÓN: faltan datos para decidir.
- CANDIDATO VÁLIDO: puede considerarse dentro de la arquitectura.

No convertir la ausencia de información en una prueba de incompatibilidad.

11.5 Matriz de riesgos

Presentar una matriz que permita identificar los principales riesgos:

- Modelos redundantes.
- Errores correlacionados.
- Exceso de Fullness con bleed.
- Limpieza excesiva y pérdida de textura.
- Pérdida de respiraciones o consonantes.
- Pérdida de coros y armonías.
- Alteración de reverberación.
- Incompatibilidad de fase o representación.
- Diferencias de frecuencia de muestreo.
- Desalineación temporal.
- Acoplamiento estéreo no deseado.
- Cardinalidad insuficiente.
- Complejidad innecesaria.

Para cada riesgo, indicar probabilidad cualitativa solo cuando haya fundamento, impacto potencial, evidencia disponible y medida preventiva propuesta.

No inventar probabilidades numéricas.

11.6 Recomendación de arquitectura global

Después de analizar individualmente los seis consensos, presentar una propuesta global que responda:

1. ¿Qué elementos de infraestructura pueden ser compartidos?
2. ¿Qué elementos deben permanecer específicos por consenso?
3. ¿Qué modelos podrían reutilizarse sin generar redundancia excesiva?
4. ¿Qué modelos deberían reservarse para una investigación concreta?
5. ¿Qué diferencias deben existir entre SDV y SDI?
6. ¿Qué restricciones de C5 deben condicionar transversalmente las demás arquitecturas?
7. ¿Qué función específica cumple C6 frente a las cinco familias anteriores?
8. ¿Qué arquitectura resulta más sencilla sin sacrificar requisitos importantes?

No forzar una infraestructura común si las diferencias metodológicas justifican motores separados.

---

12. CLASIFICACIÓN EPISTÉMICA OBLIGATORIA

Cada afirmación técnica importante debe identificarse con una de estas categorías:

- DOCUMENTED_FACT: hecho respaldado directamente por una fuente documental o técnica identificable.
- INFERENCE: deducción razonada a partir de hechos documentados.
- RECOMMENDATION: propuesta técnica de Antigravity.
- UNKNOWN: información que no se pudo verificar.
- PENDING_EXPERIMENTAL_VALIDATION: hipótesis o compatibilidad que requiere una prueba experimental para confirmarse.

Ejemplos:

- Un identificador de modelo que aparece en documentación verificable: "DOCUMENTED_FACT".
- La posibilidad de que dos arquitecturas compartan errores por características similares: "INFERENCE", si existe fundamento.
- Recomendar un modelo como quinta entrada: "RECOMMENDATION".
- No disponer de información sobre el tratamiento interno de canales: "UNKNOWN".
- Suponer que una combinación mejora la naturalidad vocal: "PENDING_EXPERIMENTAL_VALIDATION".

No mezclar estas categorías en una misma afirmación sin explicar qué parte corresponde a cada una.

13. FUENTES, CITAS Y TRAZABILIDAD

Toda recomendación relevante debe incluir referencias.

Se solicita:

- Enlaces directos a documentación oficial.
- Identificación del documento y sección.
- Identificador exacto del modelo cuando esté disponible.
- Fuente que respalda sus parámetros.
- Fuente que acredita el tipo de salida o stem.
- Referencia de cualquier benchmark citado.
- Fecha de consulta cuando la información pueda cambiar.
- Advertencia cuando una fuente sea secundaria, comercial o no verificable.

No utilizar afirmaciones de foros, descripciones comerciales o puntuaciones aisladas como prueba concluyente.

Cuando se utilicen fuentes externas, separar claramente:

1. Lo que afirma la fuente.
2. Lo que Antigravity deduce.
3. Lo que recomienda.
4. Lo que todavía requiere validación.

14. PREGUNTAS QUE EL INFORME DEBE RESOLVER

El informe final debe responder expresamente:

1. ¿Qué modelos y stems son más adecuados para cada rama de cada consenso?
2. ¿Es razonable mantener Core-4 en C1?
3. ¿La quinta entrada de Core-5 en C2 aporta diversidad suficiente y está justificada?
4. ¿C3 necesita realmente cinco entradas o puede funcionar con menos?
5. ¿Qué tipo de especialización aporta valor a C3 sin aumentar excesivamente el bleed?
6. ¿Qué arquitectura de modelos resulta razonable para C4 y qué candidatos adicionales merecen consideración?
7. ¿Qué restricciones de C5 obligan a separar o transformar determinadas representaciones?
8. ¿Qué combinaciones híbridas de C6 tienen una justificación real frente a métodos más simples?
9. ¿Qué modelos podrían reutilizarse en varios consensos sin introducir redundancia innecesaria?
10. ¿Qué modelos deberían permanecer exclusivos de un consenso?
11. ¿Qué diferencias de arquitectura deben existir entre SDV y SDI?
12. ¿Qué información falta para convertir las recomendaciones en decisiones documentales aprobables?
13. ¿Qué aspectos no pueden resolverse sin pruebas experimentales y deben permanecer abiertos?

Si una pregunta no puede responderse con la evidencia disponible, no se debe completar por intuición. Debe quedar expresamente pendiente.

15. LÍMITES DE EJECUCIÓN Y PROHIBICIONES

Este encargo autoriza exclusivamente investigación, análisis comparativo y documentación.

No autoriza:

- Ejecutar MVSEP.
- Subir archivos de audio a servicios externos.
- Procesar audio real.
- Generar stems.
- Ejecutar motores de separación.
- Crear o modificar scripts.
- Ejecutar pruebas sintéticas.
- Ejecutar estrés o regresión.
- Modificar documentos oficiales.
- Modificar repositorios.
- Crear commits o publicar cambios.
- Iniciar C7.
- Declarar validación acústica o perceptual.

Cualquier propuesta que requiera una prueba debe describirla como trabajo futuro, con sus precondiciones y el tipo de evidencia que permitiría obtener.

No se debe solicitar al usuario ningún archivo de audio para completar esta fase documental.

16. FORMATO Y ORGANIZACIÓN DEL INFORME FINAL

El informe debe ser completo, ordenado y suficientemente detallado para permitir una auditoría independiente.

Estructura recomendada:

1. Resumen ejecutivo.
2. Fuentes consultadas y versiones.
3. Metodología de comparación.
4. Criterios de compatibilidad matemática.
5. Comparación de modelos y stems.
6. Análisis de Fullness y Bleedless.
7. Diversidad, redundancia y correlación.
8. Independencia estéreo.
9. Matriz maestra C1–C6.
10. Ficha individual C1.
11. Ficha individual C2.
12. Ficha individual C3.
13. Ficha individual C4.
14. Ficha individual C5.
15. Ficha individual C6.
16. Modelos descartados y alternativas.
17. Matriz de riesgos.
18. Arquitectura global recomendada.
19. Decisiones pendientes.
20. Limitaciones de la investigación.
21. Fuentes y referencias.

El informe debe evitar repetir innecesariamente el contenido de las investigaciones oficiales. Debe centrarse en la comparación, compatibilidad y propuesta de arquitectura.

Si el informe es demasiado extenso, puede dividirse en varios archivos Markdown, pero debe incluir un índice principal que explique su relación y orden.

17. CRITERIOS DE CALIDAD Y CONDICIÓN DE CIERRE

La investigación se considerará documentalmente completa cuando:

- Se hayan revisado las seis investigaciones oficiales.
- Se hayan considerado CR-01 y los diseños C1–C4 disponibles.
- Se haya analizado el archivo "modelos MVSEP.md".
- Se haya comparado cada consenso de forma independiente.
- Se hayan diferenciado SDV y SDI.
- Se haya justificado la cardinalidad de cada rama.
- Se hayan examinado compatibilidad, diversidad y redundancia.
- Se hayan separado Fullness y Bleedless.
- Se hayan señalado las limitaciones de evidencia.
- Se hayan documentado alternativas y descartes.
- Se haya presentado una arquitectura global coherente.
- Las recomendaciones estén respaldadas por fuentes.
- Las incógnitas permanezcan explícitamente identificadas.

No es obligatorio resolver todas las incógnitas. Es obligatorio identificarlas correctamente y no ocultarlas.

18. INSTRUCCIÓN FINAL

Investiga con profundidad, pero mantén la investigación dentro del alcance documental.

No te limites a confirmar las arquitecturas que ya se han propuesto. Puedes cuestionar una recomendación anterior cuando encuentres una razón técnica sólida, pero debes explicar qué evidencia justifica reconsiderarla.

No cambies los contratos matemáticos para acomodar modelos.

No fuerces K=5 ni K=6.

No añadas especialistas de Fullness a todos los consensos por defecto.

No confundas diversidad arquitectónica con independencia estadística demostrada.

No confundas limpieza con naturalidad.

No confundas una recomendación documental con una validación experimental.

El resultado que necesitamos no es una lista de los modelos aparentemente mejores, sino una arquitectura razonada, diferenciada y compatible con las seis investigaciones.

Entrega el informe para revisión independiente de Cris. Detente al finalizar la investigación documental. No implementes ni ejecutes nada.