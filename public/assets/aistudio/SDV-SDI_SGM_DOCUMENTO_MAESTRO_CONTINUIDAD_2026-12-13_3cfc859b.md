# SDV-SDI_SGM --- Documento Maestro de Continuidad

## Traslado a un nuevo proyecto y plan de trabajo de las seis investigaciones

**Fecha de corte:** 13 de diciembre de 2026\
**Proyecto:** SDV-SDI_SGM\
**Documento:** Continuidad operativa y técnica\
**Estado:** Base de continuidad; no constituye autorización de
implementación ni de ejecución.

------------------------------------------------------------------------

## 1. Propósito de este documento

Este documento permite trasladar el trabajo a un nuevo proyecto de
ChatGPT sin perder el contexto técnico, las decisiones aprobadas, el
estado real de las seis investigaciones ni la forma de colaboración
acordada.

El objetivo inmediato del nuevo proyecto será **diseñar la estructura
operativa de los seis consensos**, usando como contrato los seis
documentos de investigación ya aprobados documentalmente. Todavía no se
ha definido ni aprobado la estructura real completa de entradas, stems,
modelos, variantes, configuraciones y manifiestos de los seis consensos.

La prioridad es evitar dos errores:

1.  Confundir una investigación documental aprobada con un motor
    implementado o validado.
2.  Diseñar pruebas o preparar archivos de audio antes de haber
    determinado qué necesita realmente cada consenso.

Este documento resume el estado conocido al corte indicado. Los enlaces
a GitHub son las fuentes de referencia para recuperar los documentos y
artefactos originales.

------------------------------------------------------------------------

## 2. Dirección técnica y autoridad

### 2.1 Responsabilidades

-   **Usuario / responsable del proyecto:** conserva la autoridad final
    sobre decisiones, aprobaciones, alcance, ejecución de audio real y
    aceptación de resultados.
-   **Cris --- directora técnica y coordinadora:** organiza el orden de
    trabajo, convierte los documentos aprobados en un plan de diseño,
    asigna tareas a los colaboradores, revisa sus entregas, realiza
    auditorías independientes y emite dictámenes técnicos. Debe decidir
    los detalles técnicos razonables sin trasladar al usuario decisiones
    especializadas innecesarias. Debe señalar claramente lo que no está
    demostrado.
-   **CodeRabbit --- diseño final de scripts y pruebas sintéticas:**
    colaborador principal para diseñar, implementar y corregir scripts
    dentro de alcances autorizados. Es el colaborador preferido para la
    construcción final del código y para pruebas sintéticas
    reproducibles.
-   **Arena.ai --- pruebas extensas y contraste técnico:** colaborador
    especializado en campañas de pruebas amplias, estrés, regresión,
    casos límite y verificación independiente de herramientas. Cris
    coordina cuándo entra Arena y define el contrato de pruebas para
    evitar ejecuciones fuera de alcance.
-   **Antigravity --- investigación técnica y documentación:**
    colaborador para investigar bibliografía, alternativas técnicas,
    compatibilidades, riesgos y redactar documentación técnica. Se
    incorpora cuando Cris identifique una pregunta de investigación
    concreta o una brecha documental; no se le asigna trabajo redundante
    ni se le pide reabrir investigaciones ya aprobadas sin una causa
    material.

### 2.2 Secuencia de colaboración

La secuencia ordinaria será:

1.  **Cris analiza y define el problema.** Revisa el contrato
    documental, identifica lo decidido y lo pendiente, y prepara un
    alcance preciso.
2.  **Antigravity investiga cuando haga falta.** Se utiliza en la fase
    de investigación o documentación si existe una incógnita técnica que
    no pueda resolverse con los documentos aprobados y la evidencia
    disponible. Cris delimita la pregunta y audita la respuesta.
3.  **Cris consolida el diseño.** Traduce la evidencia a una
    especificación verificable y separa requisitos, decisiones abiertas
    y propuestas.
4.  **CodeRabbit desarrolla el script.** Recibe una especificación
    aprobada, implementa únicamente el alcance autorizado y publica los
    cambios en GitHub.
5.  **Cris audita el código y el diff.** Comprueba contrato, alcance,
    trazabilidad, errores y ausencia de cambios ajenos.
6.  **CodeRabbit ejecuta las pruebas sintéticas autorizadas.** Publica
    fixtures, runner, resultados e informe reproducible.
7.  **Arena.ai realiza pruebas extensas cuando corresponda.** Entra
    después de que exista una versión delimitada y una base sintética
    estable. Sus pruebas complementan, no sustituyen, la auditoría de
    Cris.
8.  **Cris audita los resultados y emite el dictamen.** Distingue PASS,
    PASS_LIMITED, FAIL, BLOCKED y NOT_EXECUTED según la evidencia.
9.  **El usuario realiza las pruebas con audio real y la evaluación
    auditiva**, cuando el diseño y el código hayan alcanzado las
    condiciones necesarias y exista autorización expresa.

Esta secuencia no es rígida si aparece una necesidad técnica concreta,
pero cualquier cambio de orden debe tener una razón documentada.

------------------------------------------------------------------------

## 3. Reglas de gobernanza permanentes

1.  El usuario conserva la autoridad final.
2.  Una aprobación documental no autoriza implementación, publicación,
    pruebas sintéticas, ejecución de motores, procesamiento de audio
    real ni evaluación auditiva.
3.  Cada autorización se interpreta dentro del alcance concreto
    acordado. No es una autorización general para fases posteriores.
4.  No ejecutar código, motores, pruebas o audio real sin autorización
    explícita.
5.  No modificar documentos o código aprobados sin autorización
    explícita.
6.  No hacer merge, force-push, reset ni cambios destructivos sin
    autorización expresa.
7.  No declarar PASS para pruebas no ejecutadas. Usar `NOT_EXECUTED`
    cuando corresponda.
8.  `BLOCKED` se reserva para una precondición no disponible; no debe
    utilizarse como sustituto de `NOT_EXECUTED`.
9.  Los resultados parciales no permiten declarar un ganador global.
10. CodeRabbit y Arena.ai pueden ejecutar pruebas dentro del alcance
    autorizado; el usuario conserva la evaluación auditiva final de
    audio real.
11. Todo trabajo de colaboradores que se considere terminado debe estar
    publicado y accesible en GitHub. Una ruta local, un adjunto o un
    bloque de código no reemplazan la publicación.
12. Toda entrega de código debe identificar repositorio, rama, SHA de
    commit, archivos cambiados, enlaces directos, comparación con la
    base y pruebas ejecutadas o expresamente no ejecutadas.
13. Cris no debe editar ni publicar directamente en GitHub en nombre del
    usuario. Los colaboradores realizan la publicación y Cris audita.
14. No reabrir investigaciones aprobadas por mejoras cosméticas. Solo
    hacerlo ante un defecto material y con decisión explícita.
15. Las incógnitas deben quedar declaradas; no se deben rellenar con
    suposiciones.

------------------------------------------------------------------------

## 4. Reglas técnicas invariables de SDV-SDI_SGM

Las reglas siguientes están registradas en el índice de investigaciones
y deben mantenerse como invariantes:

1.  **Derivación desde el Mix Original:**
    -   `SDV = Mix Original - estimación instrumental consensuada`
    -   `SDI = Mix Original - estimación vocal consensuada`
2.  Las ramas instrumental (`branch_sdv`) y vocal (`branch_sdi`) son
    independientes. Pueden tener diferentes modelos, stems,
    cardinalidades, familias de consenso, dominios y configuraciones.
3.  No se exige complementariedad perfecta ni reconstrucción exacta
    `SDV + SDI = Mix`.
4.  El procesamiento estéreo debe conservar independencia L/R. Está
    prohibido el downmix mono como parte del cálculo del consenso.
5.  Las guías/estimaciones externas son evidencia de estimación; no
    sustituyen al Mix Original como fuente de fase y referencia para la
    derivación final cuando así lo establece el diseño.
6.  La calidad estadística no equivale automáticamente a calidad
    perceptual. La protección de detalles musicales legítimos
    ---consonantes, respiraciones, transitorios, coros, colas de
    reverberación y espacialidad--- es prioritaria.
7.  Ningún método se declara ganador sin evidencia experimental
    controlada y evaluación auditiva adecuada.
8.  Naturalidad, integridad tímbrica y espacialidad deben evaluarse
    junto con bleed y limpieza. No se optimiza únicamente la supresión
    máxima.

------------------------------------------------------------------------

## 5. Estado global de las seis investigaciones

El índice oficial de investigaciones de `G-mini_v2` registra las seis
líneas como **aprobadas documentalmente**. Esto no significa que estén
implementadas ni que se hayan probado con audio real.

  -----------------------------------------------------------------------
  Investigación     Tema              Estado documental Implementación /
                                                        audio real
  ----------------- ----------------- ----------------- -----------------
  Inv. 1            Promedios y       Aprobada          No implementada;
                    ponderaciones     documentalmente   no ejecutada; no
                                                        evaluada

  Inv. 2            Consensos         Aprobada          No implementada;
                    robustos          documentalmente   no ejecutada; no
                                                        evaluada

  Inv. 3            Consensos         Aprobada          Piloto específico
                    adaptativos y     documentalmente   corregido y
                    selección                           validado
                                                        sintéticamente en
                                                        laboratorio; no
                                                        integrado al
                                                        proyecto
                                                        principal ni
                                                        probado con audio
                                                        real

  Inv. 4            Consensos         Aprobada          No implementada;
                    estadísticos y    documentalmente   no ejecutada; no
                    probabilísticos                     evaluada

  Inv. 5            Fusiones          Aprobada          No implementada;
                    específicas para  documentalmente   no ejecutada; no
                    audio                               evaluada

  Inv. 6            Consensos         Aprobada          No implementada;
                    híbridos          documentalmente   no ejecutada; no
                    (exploratoria)                      evaluada
  -----------------------------------------------------------------------

**Nota sobre Inv. 5:** existe una adenda numérica complementaria que fue
considerada técnicamente apta para aprobación documental; la aprobación
humana de esa adenda quedó pendiente en el estado de continuidad
conocido. No confundirla con el estado del documento principal de Inv.
5.

### 5.1 Documentos fuente oficiales

Repositorio:
[Yasuken1986/G-mini_v2](https://github.com/Yasuken1986/G-mini_v2)

Índice:
[public/investigaciones/README.md](https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/README.md)

-   [Investigación 1 --- Promedios y
    ponderaciones](https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_1_Promedios_y_Ponderaciones.md)
-   [Investigación 2 --- Consensos
    robustos](https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_2_Consensos_Robustos.md)
-   [Investigación 3 --- Consensos adaptativos y
    selección](https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_3_Consensos_Adaptativos_y_Seleccion.md)
-   [Investigación 4 --- Consensos estadísticos y
    probabilísticos](https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_4_Consensos_Estadisticos_y_Probabilisticos.md)
-   [Investigación 5 --- Fusiones específicas para
    audio](https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_5_Fusiones_Especificas_para_Audio.md)
-   [Investigación 6 --- Consensos
    híbridos](https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_6_Consensos_Hibridos.md)

------------------------------------------------------------------------

## 6. Síntesis técnica de las seis líneas

Esta sección identifica la naturaleza de cada investigación. No
reemplaza sus documentos ni define todavía la configuración real de cada
consenso.

### Investigación 1 --- Promedios y ponderaciones

Estudia agregaciones lineales y ponderaciones: - Media aritmética. -
Media ponderada estática. - Ponderación por frecuencia. - Ponderación
por tiempo. - Ponderación tiempo-frecuencia. - Comparación entre fusión
directa de señales y consenso de máscaras.

El documento contempla ramas instrumental y vocal independientes,
estimaciones compatibles de ambas clases y procesamiento L/R
independiente. El mínimo operativo de las variantes de consenso
estudiadas es, en general, `K >= 2`; con `K=1` no existe consenso entre
modelos.

### Investigación 2 --- Consensos robustos

Estudia agregadores resistentes a estimaciones atípicas y discrepancias
extremas. Incluye familias como mediana, estimadores M y variantes
robustas en los dominios admitidos.

La cardinalidad importa: `K=2` no permite un consenso robusto útil en
las formulaciones centrales; los mínimos dependen del estimador y deben
extraerse de la especificación exacta antes de configurar una rama. Debe
protegerse el detalle musical minoritario legítimo: un desacuerdo
estadístico no demuestra que una estimación sea acústicamente
incorrecta.

### Investigación 3 --- Consensos adaptativos y selección

Estudia perfiles y selección adaptativa de estimaciones, pesos por
contexto y reglas de fallback deterministas. Su piloto de referencia
trabaja con acreditación de procedencia/alineación, perfiles de modelos,
prior, pesos convexos y trazabilidad en `report.json`.

La implementación piloto corregida existe en el laboratorio CodeRabbit,
pero no equivale a una integración en el motor principal ni a una
evaluación auditiva real.

### Investigación 4 --- Consensos estadísticos y probabilísticos

Estudia estructuras estadísticas y probabilísticas para modelar
discrepancias, dependencia/redundancia entre estimaciones y
regularización. Su diseño debe revisarse directamente en el documento
aprobado para identificar qué descriptores, matrices, parámetros y
requisitos de cardinalidad corresponden a cada modalidad.

No se debe asumir que un modelo estadístico identifica por sí mismo
clones arquitectónicos ni que una covarianza menor implica mejor
resultado perceptual.

### Investigación 5 --- Fusiones específicas para audio

Estudia compatibilidad entre representaciones y dominios propios del
audio: waveform, STFT compleja, máscaras, ratios, fase, consistencia de
reconstrucción, cancelación y enfoques multi-resolución/subbandas.

Su función es impedir fusiones matemáticamente incompatibles o
físicamente incoherentes. Antes de decidir stems o motores, debe
verificarse qué representación entrega cada modelo y qué
transformaciones son admisibles.

### Investigación 6 --- Consensos híbridos (exploratoria)

Estudia combinaciones acotadas de familias anteriores. Presenta tres
arquitecturas híbridas candidatas (H1, H2 y H3), pero la hibridación no
es obligatoria ni se presume superior.

La regla de parsimonia exige preferir una solución simple cuando el
híbrido no aporta una mejora clara, repetible y libre de nuevos
artefactos. Las comparaciones por ablación son obligatorias para
justificar una arquitectura híbrida.

------------------------------------------------------------------------

## 7. Trabajo pendiente prioritario: diseñar la estructura de los seis consensos

### 7.1 Punto de partida

**Todavía no existe una especificación real aprobada que determine la
estructura completa de los seis consensos.** No está cerrado para cada
uno: - Número definitivo de estimaciones instrumentales y vocales. -
Stems exactos que se van a utilizar. - Familias, modelos, variantes y
configuraciones. - Criterios de selección de cada modelo. - Dominio de
combinación y representación intermedia. - Tratamiento de voz principal,
coros, armonías, reverberación y bleed. - Contrato de procedencia,
alineación, identidad y calidad de cada entrada. - Parámetros concretos
y reglas de fallback. - Estructura de carpetas, manifiestos y
reportes. - Matriz de pruebas sintéticas y posteriores pruebas reales.

Las cantidades observadas en fixtures sintéticos de Inv. 3 ---por
ejemplo, combinaciones de tres entradas en una rama y dos en otra--- son
datos de prueba, **no una decisión de diseño para los consensos
reales**.

Tampoco deben reutilizarse automáticamente los 17 WAV de pruebas duales
anteriores de Elis. Pertenecen a otras pruebas y no constituyen la base
acordada para diseñar los seis consensos de estas investigaciones.

### 7.2 Método de diseño por consenso

Cris dirigirá una ficha técnica independiente para cada consenso. Cada
ficha deberá contener:

1.  **Identidad y objetivo:** qué investigación implementa y qué
    problema acústico resuelve.
2.  **Contrato heredado:** requisitos exactos del documento aprobado que
    resultan aplicables.
3.  **Mix Original:** formato, frecuencia de muestreo, profundidad,
    canales, longitud y referencia de identidad.
4.  **Entradas instrumentales:** stems requeridos para la rama SDV,
    procedencia, modelos y cantidad.
5.  **Entradas vocales:** stems requeridos para la rama SDI,
    procedencia, modelos y cantidad.
6.  **Tratamiento semántico:** voz principal, backing vocals, coros,
    armonías, respiraciones, sibilancias, reverb y colas.
7.  **Compatibilidad:** formato, sample rate, longitud, alineación,
    canales, fase, representación y restricciones de mezcla.
8.  **Algoritmo/dominio:** waveform, STFT compleja, máscaras, ratios u
    otro dominio permitido por la investigación.
9.  **Parámetros:** valores definidos por el documento, valores abiertos
    y valores que requieren calibración.
10. **Cardinalidad y fallbacks:** condiciones con K=0, K=1, K mínimo,
    suspensión de rama y errores.
11. **Salidas:** SDV, SDI, reportes, métricas, trazabilidad y residuos
    si proceden.
12. **Estructura operativa:** carpetas, nombres, manifiesto y esquema de
    metadatos.
13. **Pruebas:** pruebas sintéticas, estrés, regresión y criterios
    posteriores de audio real.
14. **Riesgos y limitaciones:** artefactos posibles y protecciones.
15. **Estado de decisión:** requisito documental, decisión propuesta por
    Cris o decisión pendiente de aprobación del usuario.

### 7.3 Separación obligatoria de estados

En cada ficha se usarán tres categorías:

-   **Exigido por documento aprobado:** requisito que no se puede
    alterar por conveniencia.
-   **Decisión de diseño abierta:** aspecto que el documento no cierra o
    deja configurable.
-   **Propuesta de Cris:** recomendación técnica razonada, todavía no
    aprobada por el usuario.

No convertir una propuesta en requisito ni atribuir a una investigación
decisiones que no aparecen en su documento.

### 7.4 Orden de trabajo de las fichas

El orden será **Inv. 1 → Inv. 2 → Inv. 3 → Inv. 4 → Inv. 5 → Inv. 6**.

Razones: - Inv. 1 establece las referencias lineales y la estructura
base de agregación. - Inv. 2 introduce robustez y sus restricciones de
cardinalidad. - Inv. 3 introduce selección/perfiles y adaptación. - Inv.
4 añade estructura estadística/probabilística. - Inv. 5 establece las
restricciones de representación y dominio de audio que deben respetar
los diseños. - Inv. 6 evalúa combinaciones híbridas de las familias
anteriores y debe ser la última, porque depende de entender qué aportan
y qué limitaciones tienen las cinco anteriores.

La secuencia no significa que Inv. 5 sea técnicamente secundaria: sus
restricciones de representación deben comprobarse transversalmente desde
el inicio y consolidarse antes de cerrar cualquier diseño que opere en
waveform/STFT/máscaras.

### 7.5 Entregable de esta etapa

Al terminar las seis fichas, Cris preparará una **Matriz Maestra de los
Seis Consensos** que compare: - Entradas por rama. - Stems y modelos
candidatos. - Cardinalidad admisible. - Dominio de operación. -
Representación y fase. - Parámetros y fallbacks. - Artefactos/riesgos. -
Salidas y trazabilidad. - Dependencias entre consensos. - Decisiones aún
pendientes.

Después se preparará el diseño general del sistema y se determinará si
conviene una infraestructura común con motores específicos o una
arquitectura distinta por familia. No se asumirá de antemano que los
seis consensos deban compartir el mismo motor.

------------------------------------------------------------------------

## 8. Cuándo recurrir a Antigravity

Antigravity no debe intervenir por rutina en cada paso. Cris lo
convocará cuando ocurra una de estas situaciones:

1.  El documento aprobado deja una cuestión técnica abierta que requiere
    bibliografía o comparación externa.
2.  Hay dos o más modelos/stems candidatos cuya compatibilidad no puede
    establecerse con la información disponible.
3.  Se necesita contrastar una formulación matemática, una
    representación de audio o una restricción de implementación.
4.  Aparece un riesgo técnico no cubierto por las investigaciones
    aprobadas.
5.  Se requiere redactar una adenda documental o una investigación
    complementaria sin reabrir el documento aprobado.

**No recurrir a Antigravity** para repetir el análisis que ya está
suficientemente resuelto, reescribir investigaciones aprobadas por
estilo, decidir unilateralmente la configuración final o ejecutar
pruebas de código que corresponden a CodeRabbit/Arena.

Flujo con Antigravity: - Cris formula una pregunta cerrada y entrega el
contexto y las restricciones. - Antigravity entrega fuentes, evidencia,
inferencias, hipótesis y limitaciones separadas. - Cris verifica fuentes
y coherencia con las investigaciones aprobadas. - El usuario aprueba
cualquier cambio que altere decisiones o alcance ya acordados.

------------------------------------------------------------------------

## 9. Orden de trabajo de CodeRabbit y Arena.ai

### 9.1 CodeRabbit: responsable principal del script final

CodeRabbit se utilizará para: - Diseñar la arquitectura del script a
partir de una especificación cerrada. - Implementar el alcance
autorizado. - Corregir defectos identificados por auditoría. - Crear
pruebas unitarias y sintéticas reproducibles. - Publicar fixtures,
runners, resultados, informes y commits aislados.

Condiciones: - Un encargo por fase, con objetivo, alcance, archivos
permitidos, restricciones, entregables y criterios de aceptación. - No
ejecutar audio real ni evaluación auditiva. - No ampliar el alcance ni
modificar documentos/módulos ajenos. - Publicar los cambios en GitHub
con SHA, rama y compare. - No considerar un parche local como entrega
terminada.

### 9.2 Arena.ai: campañas extensas de prueba

Arena se utilizará después de que: - exista un script candidato
publicado; - Cris haya realizado una primera auditoría estática; - las
pruebas básicas sintéticas de CodeRabbit estén disponibles; - el
contrato de prueba esté delimitado.

Arena podrá encargarse de: - pruebas extensas de casos límite; - estrés
y volumen; - regresión; - combinaciones de entradas; - robustez ante
datos inválidos; - repetibilidad y determinismo; - comparación de
resultados entre versiones; - detección de fallos no cubiertos por el
conjunto inicial.

Cris definirá el plan y revisará los resultados. Arena no podrá
modificar código o contratos por iniciativa propia dentro de una campaña
de pruebas. Si encuentra un defecto, lo documentará y CodeRabbit
preparará la corrección bajo autorización.

### 9.3 Secuencia de verificación recomendada

**Diseño documental → revisión de Cris → implementación CodeRabbit →
auditoría estática de Cris → pruebas sintéticas CodeRabbit → auditoría
de resultados Cris → pruebas extensas Arena → auditoría comparativa Cris
→ autorización del usuario para audio real.**

Si Arena encuentra defectos, volver a CodeRabbit para corrección y
repetir únicamente las pruebas afectadas más la regresión pertinente.
Evitar repetir campañas completas sin justificación.

------------------------------------------------------------------------

## 10. Investigación 3: estado detallado del piloto y validación sintética

Esta es la línea que ha avanzado más allá de la aprobación documental en
el laboratorio.

### 10.1 Documento y plan de corrección

Documento aprobado: - [Investigación 3 --- documento
oficial](https://github.com/Yasuken1986/G-mini_v2/blob/main/public/investigaciones/Investigacion_3_Consensos_Adaptativos_y_Seleccion.md)

Plan único de corrección V3.1: - [Plan V3.1 --- commit
d772d234](https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/d772d234b84b3b11d27c29951c42341f1929af29/auditorias/continuidad/PLAN_UNICO_CORRECCION_PILOTO_INVESTIGACION_3_V3_1.md)

La decisión numérica aprobada para `τ_config` es `1e-12`, aplicada
únicamente a las comprobaciones de convexidad de configuración
correspondientes. No sustituye `sum_tol`, no convierte pesos cero en
positivos ni oculta valores negativos o inválidos.

### 10.2 Implementación piloto

Módulo: `experimentos/v2_evaluaciones/elis/motor/consenso_inv3.py`

Repositorio:
[SDV-SDI_SGM_CODERABBIT_LAB](https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB)

Commits relevantes: - Base original auditada:
`7ff7171b5443cb7a9f0c9561b2bc6da224333dc8` - Primer intento no aprobado:
`f7772aec62a63aad0ea796058bd058102b6faf33` - Corrección I3-03:
`750fe2b3a25fb60b4bb75616d29301a454693cca` - Corrección I3-06 aprobada
estáticamente: `5daa53eb91c7ee3cc91534d7fc48a3336ffa03d9`

Cris aprobó estáticamente las correcciones I3-03 e I3-06. Esto no
equivale a aprobación funcional global ni a integración en el proyecto
principal.

### 10.3 Validación sintética inicial

Commit: `d765452978bd56c08667f7c1bda1b5e7d25b6cd6`

-   [Informe de validación
    inicial](https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/d765452978bd56c08667f7c1bda1b5e7d25b6cd6/auditorias/validacion_inv3/INFORME.md)
-   [Resultados JSON
    iniciales](https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/d765452978bd56c08667f7c1bda1b5e7d25b6cd6/auditorias/validacion_inv3/resultados.json)

Resultados: - 48 PASS. - 1 FAIL histórico adicional de igualdad binaria
del contenedor WAV. - 1 NOT_EXECUTED (I3-11 opcional). - El fallo D06 se
localizó en metadatos del chunk RIFF `PEAK`; las muestras y sus hashes
coincidían. Se conserva como FAIL histórico de la comprobación
adicional, pero no se considera por sí solo incumplimiento contractual
de I3-10 cuando las muestras son idénticas.

### 10.4 Adenda de validación complementaria

Commit: `e1aab67e68b0b54d3c3ada84632ef315d4be87bf`

-   [Informe de
    adenda](https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/e1aab67e68b0b54d3c3ada84632ef315d4be87bf/auditorias/adenda_validacion_inv3/INFORME.md)
-   [Resultados JSON de la
    adenda](https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/e1aab67e68b0b54d3c3ada84632ef315d4be87bf/auditorias/adenda_validacion_inv3/resultados.json)
-   [Comparación con la validación
    inicial](https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/compare/d765452978bd56c08667f7c1bda1b5e7d25b6cd6...e1aab67e68b0b54d3c3ada84632ef315d4be87bf)

Cris auditó independientemente la publicación y aprobó la cobertura
complementaria: - 8 casos nuevos PASS, ejecutados en dos rondas según el
informe del colaborador. - K=0 y K=1: suspensión y diagnóstico sin WAV
de salida. - Colisiones de ID y SHA-256, incluida reserva del hash del
Mix. - Independencia L/R: perturbación de L y comprobación de R
idéntico. - Fallo durante publicación parcial: limpieza de artefactos
parciales y preservación del destino anterior.

Observaciones: - El informe declara dos ejecuciones coincidentes, pero
solo conserva un `resultados.json`; la segunda ronda no puede
verificarse independientemente desde un segundo archivo de resultados. -
La prueba de publicación parcial cubre un fallo recuperable durante la
copia; no demuestra atomicidad ante apagado, concurrencia o
interrupciones externas.

### 10.5 Estado acumulado de Inv. 3

-   **56 PASS** acumulados.
-   **1 FAIL histórico adicional no contractual** (metadatos RIFF/PEAK;
    muestras coincidentes).
-   **1 NOT_EXECUTED** (I3-11 opcional/aplazable).
-   Cobertura complementaria aprobada por Cris.
-   Sin audio real.
-   Sin evaluación auditiva.
-   Sin integración en el motor principal.
-   C7 permanece `NOT_EXECUTED`.

Por tanto, puede afirmarse que la **validación sintética del piloto de
Inv. 3 está cerrada dentro del alcance auditado**, pero no que Inv. 3
esté validada funcionalmente con audio real ni que el sistema completo
esté terminado.

------------------------------------------------------------------------

## 11. Repositorios y ubicación de trabajo

### Repositorios principales

-   Investigación y documentos:
    [Yasuken1986/G-mini_v2](https://github.com/Yasuken1986/G-mini_v2)
-   Laboratorio de colaboración y validación:
    [Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB](https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB)
-   Proyecto principal:
    [Yasuken1986/SDV-SDI_SGM](https://github.com/Yasuken1986/SDV-SDI_SGM)

El laboratorio CodeRabbit no debe confundirse con el repositorio
principal del motor. Los cambios de laboratorio no se integran
automáticamente al proyecto principal.

### Ubicación de pruebas en el dispositivo

Todos los resultados y archivos de pruebas SDV-SDI_SGM deben quedar
bajo:

`/storage/emulated/0/Download/GitHub Store/lab_sgm/Proyecto SDV-SDI_SGM/Pruebas Diciembre`

No utilizar la raíz de `Download` para estos resultados.

### Entorno conocido

-   Dispositivo: Poco X6 Pro, 12 GB RAM / 512 GB almacenamiento.
-   Android 16 / HyperOS 3.
-   Termux aarch64; versión conocida 0.119.0-beta.3.
-   Python 3.14.6, NumPy 2.5.4, SoundFile 0.14.0 (versiones reportadas
    en el último entorno conocido).
-   Interfaz de audio: FiiO KA11 USB-C.
-   Auriculares: KZ ZS10 Pro 2.
-   Para evaluación con KA11: Dolby/Xiaomi Sound desactivados; evitar
    mono.
-   No asumir que el entorno continúa idéntico: verificar versiones
    antes de una ejecución autorizada.

------------------------------------------------------------------------

## 12. Referencias auditivas y criterios de evaluación

Referencias utilizadas históricamente para escuchar resultados: -
Theatre of Tragedy --- *Highlights* - Tristania --- *Lethean River* -
Elis --- *Die Stadt* - Epica --- *The Obsessive Devotion* - Referencias
anteriores: Tristania --- *Lost*; Within Temptation --- *Mad World*;
Evanescence --- *Whisper*; Theatre of Tragedy --- *Envision*.

Criterios prioritarios: - Naturalidad vocal y tímbrica. - Intimidad
vocal y espacialidad 3D. - Conservación de respiraciones, consonantes,
sibilancias y colas de reverberación. - Integridad estéreo L/R y
profundidad espacial. - Bajo bleed instrumental sin mutilar el cuerpo o
la textura vocal. - Ausencia de agudos agresivos o fatiga auditiva. - No
normalizar, cambiar ganancia, aplicar EQ, limitación o dither salvo que
un ensayo lo autorice expresamente. - No evaluar una separación estéreo
mediante downmix mono.

Las referencias son material de evaluación posterior; no constituyen
autorización para procesarlas.

------------------------------------------------------------------------

## 13. Lo que no debe hacerse al iniciar el nuevo proyecto

-   No comenzar pidiendo o procesando los 17 WAV de Elis de las pruebas
    anteriores.
-   No asumir que ya se decidió usar tres stems instrumentales y dos
    vocales en los consensos reales.
-   No elegir modelos, stems, cantidades o variantes por intuición sin
    contrastarlos con los documentos.
-   No implementar los seis consensos simultáneamente.
-   No delegar a CodeRabbit la definición libre de decisiones de
    arquitectura que deben derivarse de los documentos y consolidarse
    por Cris.
-   No pedir a Arena pruebas extensas antes de tener un script candidato
    y un contrato verificable.
-   No recurrir a Antigravity para rehacer investigaciones aprobadas.
-   No ejecutar audio real, pruebas de motor o C7 sin autorización
    específica.
-   No declarar un ganador basándose solo en métricas sintéticas o una
    prueba parcial.

------------------------------------------------------------------------

## 14. Plan de arranque para el nuevo proyecto

### Fase 1 --- Recuperación y lectura contractual

Cris debe recuperar y leer directamente los seis documentos aprobados y
su índice oficial. Debe comprobar si hay adendas o correcciones
posteriores que alteren el contrato. No basta con esta síntesis.

**Entregable:** matriz de requisitos por investigación, con referencias
a secciones exactas.

### Fase 2 --- Fichas de diseño de cada consenso

Preparar Inv. 1, luego Inv. 2, Inv. 3, Inv. 4, Inv. 5 y finalmente Inv.
6. Cada ficha separará requisitos, cuestiones abiertas y propuestas de
Cris.

**Entregable:** seis fichas técnicas documentales, sin implementación.

### Fase 3 --- Investigación complementaria selectiva

Solo si aparecen brechas técnicas, Cris encargará a Antigravity
investigación concreta. Cris auditará las fuentes y resolverá la
compatibilidad con los documentos aprobados.

**Entregable:** adendas o notas técnicas acotadas, si son necesarias.

### Fase 4 --- Matriz Maestra y arquitectura global

Comparar las seis familias, identificar dependencias, infraestructura
común, diferencias entre ramas y riesgos. Definir qué consensos se
implementarán primero y por qué.

**Entregable:** arquitectura documental del sistema y plan de
implementación por etapas.

### Fase 5 --- Preparación de scripts y pruebas

Tras aprobación del diseño: - CodeRabbit implementa el primer script
autorizado. - Cris audita estáticamente. - CodeRabbit realiza pruebas
sintéticas. - Cris audita los resultados. - Arena ejecuta campañas
extensas de pruebas cuando la versión esté suficientemente estable. -
Cris consolida el dictamen.

**Entregable:** script publicado, informe de auditoría y evidencia de
pruebas reproducibles.

### Fase 6 --- Evaluación con audio real

Solo después de cerrar las fases anteriores y con autorización
expresa: - preparar un conjunto de audio real diseñado específicamente
para el consenso; - verificar procedencia, alineación, canales, formato
y hashes; - ejecutar de forma controlada; - realizar escucha crítica del
usuario; - registrar resultados y limitaciones sin declarar ganadores
prematuros.

------------------------------------------------------------------------

## 15. Primera instrucción para Cris en el nuevo proyecto

Al abrir el nuevo proyecto, adjuntar este documento y dar la siguiente
instrucción:

> **Cris, continuamos SDV-SDI_SGM desde este documento de continuidad.
> Antes de proponer modelos, stems, cantidades o configuraciones,
> recupera y lee los seis documentos oficiales de investigación y el
> índice del repositorio G-mini_v2. Construye una matriz contractual que
> indique para cada investigación: entradas requeridas, ramas,
> cardinalidad, dominios/representaciones, restricciones estéreo,
> salidas, trazabilidad, pruebas y cuestiones abiertas. Distingue
> siempre lo exigido por los documentos de las propuestas nuevas.
> Después inicia el diseño documental de las fichas de los seis
> consensos en el orden Inv. 1 a Inv. 6. No implementes, publiques,
> ejecutes pruebas ni proceses audio real sin autorización específica.
> Mantén la estructura de colaboradores y la gobernanza descritas en
> este documento.**

------------------------------------------------------------------------

## 16. Estado final al trasladar el proyecto

-   Seis investigaciones con aprobación documental registrada.
-   Investigación 3: piloto corregido y validación sintética
    complementaria auditada dentro del laboratorio.
-   Ninguna de las seis líneas cuenta todavía con evaluación auditiva de
    audio real.
-   No existe aún una estructura real completa aprobada para los seis
    consensos.
-   La siguiente tarea es el diseño documental de las seis estructuras,
    no la ejecución de archivos de audio.
-   Cris dirige y coordina; CodeRabbit diseña scripts y ejecuta pruebas
    sintéticas autorizadas; Arena.ai realiza pruebas extensas;
    Antigravity apoya investigación y documentación técnica cuando Cris
    lo determine.
-   El usuario conserva la decisión final en todas las etapas.

**Fin del documento de continuidad.**
