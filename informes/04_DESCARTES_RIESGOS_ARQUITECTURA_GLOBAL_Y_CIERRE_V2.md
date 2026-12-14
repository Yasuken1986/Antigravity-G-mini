# Modelos Descartados, Riesgos, Arquitectura Global y Cierre Documental (`C1`–`C6`) — Versión 2 Revisada

**Documento parte de:** [`INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS_V2.md`](./INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS_V2.md) · **Secciones cubiertas:** 16, 17, 18, 19, 20 y 21.  
**Fecha de corte documental y verificación en vivo MVSEP:** `2026-12-14`.  
**Estado de ejecución:** `SEGUNDA_REVISIÓN_DOCUMENTAL` · `PRUEBAS_MVSEP: NOT_EXECUTED` · `AUDIO_REAL: NOT_EXECUTED` · `C7: NOT_EXECUTED`.

---

## 16. Modelos descartados y comparación global de alternativas

### 16.1 Clasificación formal de modelos, variantes y configuraciones

> **Criterio normativo V2:** Se distinguen cuatro estados operativos de catálogo (**`DESCARTADO`**, **`NO RECOMENDADO POR AHORA`**, **`PENDIENTE DE VERIFICACIÓN`**, **`CANDIDATO VÁLIDO`**) cruzados explícitamente con la categoría de gobernanza **`OWNER_DECISION`** cuando Will ya adoptó una referencia documental aprobada (`Core-4` en `C1`; `Core-5` condicionado en `C2 v0.4`).  
> **Nota de trazabilidad sobre familias no-RoFormer (`DOCUMENTED_FACT`):** `MVSEP-0` y `MVSEP-1` excluyeron provisionalmente a `Demucs`, `MDX23C` y `SCNet` por una pauta de trabajo previa; sin embargo, `I1`–`I6`, `CR-01.2` y el encargo vigente no prohíben esas familias, cuya inclusión es imprescindible para introducir diversidad arquitectónica no-RoFormer en Fase 1.

| Modelo / Variante / Configuración (`render_id:opt`) | Estado técnico / gobernanza | Motivo exacto y categoría epistémica | Evidencia y fuente (`2026-12-14`) |
| :--- | :--- | :--- | :--- |
| **Paquete `Core-4` (`40:171` + `48:11/4` + `123:163` + `146:189`)** | **`OWNER_DECISION`** en `C1` (`C1-CR02`) · **`NO RECOMENDADO POR AHORA`** como base limpia en `C3`–`C6` | **Referencia documental aprobada de `C1` (`34 PASS` sintéticos).** Se mantiene intacta sin reabrir `C1` cosméticamente. Para líneas no cerradas o comparaciones limpias se documentan sus choques con `MVSEP-1` (`48:11` *noisy*, `123:163` `fullness-level-1`), cuota `40:171` (`free_daily=5`) y homogeneidad 4/4 RoFormer (`4` jobs MVSEP/canción). | `ENC §3`, `C1-CR02`, `MVSEP-1`, `MVSEP-LIVE` `[OWNER_DECISION]` + `[DOCUMENTED_FACT]` |
| **Paquete `Core-5` (`C2 v0.4`: `Core-4` + `40:142/143`)** | **`OWNER_DECISION` condicionada** en `C2 v0.4` · **`NO RECOMENDADO POR AHORA`** como extrapolación a `C3`–`C6` | **Decisión condicionada vigente de Will en `C2 v0.4`** (reservas abiertas de compatibilidad/variantes en `C2 v0.4 §3.2`). Consume **`6` jobs MVSEP/canción** (`142` y `143` separados), incluye `48:11`/`123:163`, `40:142` registra `I-Full=37.95 / I-Bleed=37.97` y 5/5 son RoFormer. Se conserva como referencia `C2` contrastada con alternativa limpia multifamilia pendiente de Will. | `ENC §3`, `C2-v04 §3.2`, `MVSEP-1`, `MVSEP-LIVE` `[OWNER_DECISION]` + `[DOCUMENTED_FACT]` |
| **`BS Roformer 40:171` (`124b ver. 2026.07`, `opt2="2"`, `opt3="0"`)** | **`CANDIDATO VÁLIDO`** *(con cuota)* | Máxima referencia estándar limpia (`V-Bleed=39.18`, `I-Bleed=49.85`), con **`free_daily: 5`** en `price_rules` (`2026-11-19`) frente a la noticia antigua `2026-10-15`. | `MVSEP-LIVE`, `MVSEP-1` `[DOCUMENTED_FACT]` |
| **`BS Roformer 40:81` (`ver 2025.07`, `opt2="2"`, `opt3="0"`)** | **`CANDIDATO VÁLIDO`** | Ancla BS-RoFormer sin restricción `free_daily=5` (`V-SDR 11.89`, `I-SDR 18.20`, `I-Bleed 49.12`). | `MVSEP-LIVE`, `MVSEP-1` `[DOCUMENTED_FACT]` |
| **`BS Roformer 40:29 / 5 / 4 / 3` (`2024.02`–`2024.08`)** | **`NO RECOMENDADO POR AHORA`** | Versiones previas del mismo árbol BS Roformer que `40:81`/`171` con menor SDR/`Bleedless` (`[INFERENCE]` riesgo de pseudoreplicación). | `MVSEP-LIVE`, `MVSEP-1 §5` `[DOCUMENTED_FACT]` + `[INFERENCE]` |
| **`BS Roformer 40:171` con `add_opt3="1"` (*Include fullness stems*)** | **`DESCARTADO`** | Emite `Level 1/2/3 Fullness` (`Level 3 V-Bleed=23.17`); prohibido por `MVSEP-1`. | `MVSEP-1 §0.3`, `MVSEP-LIVE` `[DOCUMENTED_FACT]` |
| **`BS Roformer 40:85` (`unwa high instrum fullness`) y `40:172` (`becruily high instrum fullness 124b` / *fullness duality*)** | **`DESCARTADO`** | Variantes explícitas *high instrum fullness* (`I-Bleed` `40.43` / `44.29`); además `40:172` tiene `free_daily=5`. | `MVSEP-1 §4`, `MVSEP-LIVE` `[DOCUMENTED_FACT]` |
| **`BS Roformer 40:142` (`HyperACE v2 instrum`) y `40:143` (`vocals`)** | **`OWNER_DECISION` condicional en `Core-5` (`C2`)** · **`DESCARTADO` de base `C3`** · **`NO RECOMENDADO`** en estándar limpio | `142` carece de tag "fullness" en `add_opt1`, pero registra `I-Full=37.95` y `I-Bleed=37.97` (`-11.88` vs `171`) y nota de *phase smearing* en fase 124b; `143` baja `V-Bleed` a `34.12`. Excluido de `C3` por preocupación de Will sobre el *bleed*. | `ENC §3`, `MVSEP-LIVE`, `MVSEP-1` `[OWNER_DECISION]` + `[DOCUMENTED_FACT]` |
| **`MelBand Roformer 48:4` (`ver 2024.10`, `opt2="2"`)** | **`CANDIDATO VÁLIDO`** | Representante limpio estándar en escala perceptual Mel (`V-Bleed=37.78`, `I-Bleed=47.29`). Secundarias limpias: `48:2, 1, 0`. | `MVSEP-LIVE`, `MVSEP-1` `[DOCUMENTED_FACT]` |
| **`MelBand Roformer 48:11` (`becruily deux`) y `48:3, 5..10, 12`** | **`DESCARTADO`** *(en estándar limpio; `48:11` listado en `Core-4`/`Core-5` histórico)* | Etiquetadas en MVSEP como *Max / High Fullness* y *"but noisy"* (`48:11`: `V-Full=22.81`, `V-Bleed=29.78`). | `MVSEP-LIVE`, `MVSEP-1 §1.1, §4` `[DOCUMENTED_FACT]` |
| **`BS PolarFormer 123:158` (`62 bands`, `opt2="2"`)** | **`CANDIDATO VÁLIDO`** | Emite únicamente `{"other":"Other","vocals":"Vocals"}` (`n=10`) con embeddings polares `PoPE` sin stems *Fullness*. | `MVSEP-LIVE`, `MVSEP-1 §1.1` `[DOCUMENTED_FACT]` |
| **`BS PolarFormer 123:163` (`124 bands`)** | **`DESCARTADO`** *(en estándar limpio; presente en `Core-4`/`Core-5` histórico)* | Sin `add_opt3`; `output_variants` (`n=289`) emite siempre `vocals-fullness-level-1` e `instrumental-fullness-level-1`. | `MVSEP-LIVE`, `MVSEP-1 §1.1` `[DOCUMENTED_FACT]` |
| **`Sub Roformer 146:189` (`Standard`)** | **`CANDIDATO VÁLIDO`** | Alto `V-Full=19.46` y `V-L1Freq=41.46` sin tag *Fullness*; especialmente útil en `SDI` (`146:190` `DESCARTADO` por *high fullness*). | `MVSEP-LIVE`, `MVSEP-1` `[DOCUMENTED_FACT]` |
| **`SCNet 46:5` (`SCNet XL IHF`) y `46:2` (`SCNet XL`)** | **`CANDIDATO VÁLIDO`** | **Diversidad arquitectónica no-RoFormer (CNN compresiva subbanda).** `46:5` supera a `46:2` en `SDR` (`11.11/17.41`) y `Bleedless` (`28.31 V / 40.37 I`). (`46:3,4,6` `DESCARTADOS` por Fullness; `46:0,1` `NO RECOMENDADOS`). | `MVSEP-LIVE` `[DOCUMENTED_FACT]` |
| **`MDX23C 25:7` (`8K FFT v2`, `SDR 10.36/16.66`)** | **`CANDIDATO VÁLIDO`** | **Diversidad arquitectónica no-RoFormer (U-Net `TFC-TDF` multi-escala `8K FFT`).** `Fullness`/`Bleedless` oficiales `UNKNOWN`. (`25:4..0` `NO RECOMENDADOS`). | `MVSEP-LIVE` `[DOCUMENTED_FACT]` |
| **`MDX B 23:11` (`Inst_HQ_4`) y `23:9` (`Voc_FT`)** | **`NO RECOMENDADO POR AHORA`** *(reservado `C5`)* | Menor `SDR` (`9.71 I` / `9.64 V`); interés específico por **`allow_resample=0`** en diagnóstico `C5`. | `MVSEP-LIVE` `[DOCUMENTED_FACT]` |
| **`Demucs4 Vocals 2023 (27)`** *(y `Demucs4 HT 20:0`)* | **`CANDIDATO VÁLIDO`** *(selectivo `C1 Exp.B`, `C4`, `C5`, `C6 H1`)* | **Único modelo binario híbrido Onda + Espectrograma** (`SDR 9.04/15.35`); clave para pruebas de coherencia de fase (`I5 §5.3.3`) y `H1a`. `20:0` (`allow_resample=0`) reservado a `C5`. | `MVSEP-LIVE`, `I5 §5.3.3` `[DOCUMENTED_FACT]` |
| **`UVR VR (9)`** | **`DESCARTADO`** | Arquitectura CNN/LSTM heredada de menor fidelidad y mayor riesgo de artefactos metálicos `[INFERENCE]`. | `MVSEP-LIVE` `[DOCUMENTED_FACT]` + `[INFERENCE]` |
| **`BS Roformer Multi (render_id=63, 6 stems)`** | **`DESCARTADO`** *(de Fase 1 y `C4`)* | `MVSEP-2` lo asigna exclusivamente a **Fase 2** (`SDI`); usa BS Roformer SW (sin diversidad no-RoFormer) y origen de `"instrum"` es `UNKNOWN`. | `MVSEP-2`, `MVSEP-3`, `MVSEP-LIVE` `[DOCUMENTED_FACT]` |
| **`MVSep Multichannel BS 43:0,2,3` (`43:4` pago)** | **`NO RECOMENDADO POR AHORA`** *(solo sonda `S5`)* | `43:4` es de pago (`free_daily=0`); `43:0,2,3` replican redes `BS`/`MelBand` ya cubiertas en `40` y `48`. Uso limitado a sonda `Per-Channel` (`S5`). | `MVSEP-LIVE`, `MVSEP-1` `[DOCUMENTED_FACT]` |
| **`Reverb Removal (22)` (`opt1 ∈ {5,6,7,9}, opt2="0"`)** | **`NO RECOMENDADO POR AHORA`** *(solo ruta `Grupo R`)* | `MVSEP-2/3` definen ruta algebraica propia (`M−B`, `M−A+D_R`). Mezclar `D_R` o `A` con stems *wet* en `I1`–`I4` rompe `target_scope` (`I2 §6.1`) y produce doble conteo. | `MVSEP-2`, `MVSEP-3`, `I2 §6.1` `[DOCUMENTED_FACT]` |
| **`MVSep Karaoke (49)` (`49:9` Fullness; `49:8` `5/día`)** | **`DESCARTADO`** *(de consenso vocal/instrum general)* | `vocals-lead` omite coros; `add_opt2="1"` ejecuta pre-extractor interno `UNKNOWN` (riesgo de colinealidad oculta con `40`). | `MVSEP-2`, `MVSEP-3`, `MVSEP-LIVE` `[DOCUMENTED_FACT]` |
| **`Clean Inverted Vocals (140)`, `DeEffect (138)`, `Crowd (34)`, `Phantom Centre (55)`, `Mega 53-stem (126)`, `35` inactivo** | **`DESCARTADO`** | Incompatibilidad lineal/fase (`140`), alteración `target_scope` (`138`), no vocal/instrum (`34`), acoplamiento L/R `M/S` (`55`), opacidad (`126`), inactivo (`35`). | `MVSEP-0`, `MVSEP-1`, `MVSEP-LIVE` `[DOCUMENTED_FACT]` |
| **`Ensembles (26, 28, 30)`, `Overlap=8` (`opt2="8"`), `WAV 32f`/`FLAC 24b` (`format=4/5`)** | **`DESCARTADO`** *(línea base gratuita)* | Exclusivos de pago (`price_coefficient=2,4,6`, `free_daily=0`, `1.5x–2.0x`) u opacidad / envolventes no lineales. | `MVSEP-1`, `MVSEP-LIVE` `[DOCUMENTED_FACT]` |

---

### 16.2 Comparación global de alternativas arquitectónicas (con contabilidad real de ejecuciones)

| Dimensión comparativa | Opción 1 — **Arquitectura Global Recomendada (Estándar Limpio Multifamilia + Respeto a `OWNER_DECISION`)** | Opción 2 — **Alternativa Más Sencilla (Banco mínimo compartido sin diferenciación entre ramas)** | Opción 3 — **Alternativa con Especialistas y Carriles Condicionales** |
| :--- | :--- | :--- | :--- |
| **Composición central** | Respeta **`Core-4` (`C1`)** y **`Core-5` (`C2 v0.4`)** como `OWNER_DECISION` vigentes, y propone para comparación limpia (`C1/C2`) y base (`C3`–`C6`): **`40:81`** (o `171` c/ cuota `5/d`), **`48:4`**, **`SCNet 46:5`**, **`MDX23C 25:7`** (`K=4` compartido = **`4` jobs/canción**), diferenciando **`146:189`** en `SDI` (**`5` jobs**) y **`123:158`** en `SDV` para $K=5$ (**`6` jobs**). `+1` job si añade `Demucs4 27` en `C5`/`H1`. | **Banco único estrictamente idéntico en `SDV` y `SDI`:** `K=3` (**`3` jobs/canción**: `40:81` + `48:4` + `46:5`) o `K=4` (**`4` jobs/canción**: + `MDX23C 25:7`) para `C1`, `C2`, `C3` (y `C4` en `K=4`), manteniendo `C6` en `none_single_family`. | Opción 1 más ejecución paralela de **`Core-5` (`40:142/143`, `6` jobs/canción)**, `40:171` fijo (`free_daily=5`), ruta algebraica separada **`Reverb Removal (22)`** (`+1` job) en `C5`, y ablaciones **`H1`–`H3`** de `C6`. |
| **Qué se gana** | 1. Respeta íntegramente `OWNER_DECISION` de Will (`Core-4`/`Core-5`/`C3 v0.2`).<br>2. Aporta **3–4 familias arquitectónicas** verificables sin *Fullness* en las rutas limpias.<br>3. Contabilidad exacta de cuota (`4` jobs compartidos, `5`–`6` diferenciados). `[DOCUMENTED_FACT]` + `[INFERENCE]` | 1. **Mínimo consumo MVSEP sin tope `5/día`:** **`3` jobs/canción** ($\le 16$ canciones/día en tope web `50/día`) o **`4` jobs/canción** ($\le 12$ canciones/día).<br>2. Cero divergencia de modelos entre ramas.<br>3. Mínima complejidad paramétrica. `[DOCUMENTED_FACT]` + `[INFERENCE]` | 1. Contraste directo `Core-5` (`40:142/143`) vs limpio multifamilia.<br>2. Cobertura explícita de reverberación persistente (`Grupo R`).<br>3. Evaluación experimental completa de `H1`–`H3` en futuras ablaciones `E1`–`E3`. `[INFERENCE]` |
| **Qué se sacrifica** | 1. Diferenciar `123:158` (`SDV`) y `146:189` (`SDI`) sube de `4` a `5`–`6` jobs/canción.<br>2. Correlación $\Sigma_e$ entre familias sigue `UNKNOWN` hasta pruebas reales. `[DOCUMENTED_FACT]` + `[UNKNOWN]` | 1. Con `K=3` no hay recorte bilateral `p=1` en `C2`, ni `K>=4` recomendado en `C4` ni `H2` en `C6`.<br>2. Renuncia en `SDI` a la preservación específica de `Sub 146:189`. `[DOCUMENTED_FACT]` + `[INFERENCE]` | 1. Choque `40:142` (`I-Full=37.95, I-Bleed=37.97`) y `48:11`/`123:163` con `MVSEP-1`.<br>2. Cuota crítica `40:171` (`free_daily=5`, máx. `5` canciones nuevas/día).<br>3. Alta carga de hiperparámetros (`C3/C4/C6`). `[DOCUMENTED_FACT]` |
| **Veredicto** | **`RECOMMENDATION` PRINCIPAL** (respeta `OWNER_DECISION` y separa con rigor la alternativa limpia). | **`RECOMMENDATION` como línea base piloto mínima de bajo consumo** (`4` jobs compartido habilita hasta `C4` y `H2/H3`). | **`NO RECOMENDADO POR AHORA` como defecto** (solo contraste experimental acotado si Will lo autoriza en `C7`). |

---

## 17. Matriz de riesgos consolidada (`15` riesgos)

| # | Riesgo | Probabilidad cualitativa | Impacto potencial (`SDV` / `SDI`) | Evidencia disponible | Medida preventiva propuesta | Estado epistémico |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Modelos redundantes en arquitectura** (`Core-4`/`Core-5` 100 % RoFormer o apilar `40:3..81` / `43:0..3`) | **Alta** a nivel arquitectónico si solo se usa RoFormer `[DOCUMENTED_FACT]` | **Alto:** menor diversidad de mecanismos de error, riesgo de mayoría homogénea en `C2` (`AP-3`) y gasto de cuota MVSEP `[INFERENCE]` | `MVSEP-LIVE` confirma paradigma RoFormer compartido en `40, 48, 123, 146, 43` `[DOCUMENTED_FACT]` | Mantener diversidad de **$\ge 2$–$3$ familias** (`RoFormer + SCNet + MDX23C`) en rutas limpias y comparaciones técnicas. | `DOCUMENTED_FACT` + `INFERENCE` |
| **2** | **Errores correlacionados ($\Sigma_e$ no diagonal)** por datasets o paradigma compartido | **Desconocida (`UNKNOWN`)** sin medición sobre verdad terreno `[UNKNOWN]` | **Alto:** ni `C2` ni `C4 1B` ciego detectan un sesgo paralelo a $\mathbf{1}$ (`ESS_diff` $\ne$ `ESS_err`), replicándolo en `SDV`/`SDI` `[DOCUMENTED_FACT]` | `I4 §3.2`, `C4-v02 §7.2` (ninguna $\Sigma_e$ medida en MVSEP) `[DOCUMENTED_FACT]` | No asumir independencia estadística por cambio de familia; mantener `1A/2C` bloqueados sin dataset limpio disjunto. | `DOCUMENTED_FACT` + `UNKNOWN` |
| **3** | **Exceso de *Fullness* con bleed** (`48:11`, `123:163`, `40:172/85`, `40:142`, `146:190`, `opt3=1`) | **Alta** en variantes *"noisy"* o `40:142` (`I-Full=37.95, I-Bleed=37.97`) `[DOCUMENTED_FACT]` | **Alto y asimétrico:** en `SDV` recorta voz/aire; en `SDI` perfora instrumentos (*hollowing*) `[INFERENCE]` | Tablas `MVSEP-LIVE` (`faq`: *Fullness* y *Bleedless* contrapuestos) `[DOCUMENTED_FACT]` | Aplicar **`MVSEP-1`** en bases limpias (`C3`–`C6`), respetando preocupación de Will por el *bleed* y reservando `Core-5` solo a su `OWNER_DECISION` condicionada en `C2`. | `DOCUMENTED_FACT` + `INFERENCE` |
| **4** | **Limpieza excesiva y pérdida de textura** (sobre-ponderar `Bleedless` o activar Wiener `C4 Mod. 5`) | **Media** en pasajes suaves o densos `[INFERENCE]` | **Alto:** voz clínica en `SDV` y fantasmas vocales residuales en `SDI` `[INFERENCE]` | `MVSEP faq`; `C4-v02 §9.1` deja Método 5 fuera de ruta base `[DOCUMENTED_FACT]` | Equilibrar `40:81/171` con `146:189` (`V-Full=19.46` sin tag *Fullness*) y `48:4`; mantener Wiener `I4 Mod. 5` fuera de ruta base. | `DOCUMENTED_FACT` + `INFERENCE` |
| **5** | **Pérdida de respiraciones o consonantes** (promedio `C1`, expulsión `C2` o veto AM-GM `log_ratio_geom`) | **Media-Alta** en `Tukey` duro o `log_ratio_geom` sin piso alto `[INFERENCE]` | **Muy Alto en `SDV`** (mutila intimidad vocal) y residuos en **`SDI`** `[DOCUMENTED_FACT]` | `I2 §4` (`C2-R08`), `I5 §1.2, §5.3.2` (veto AM-GM vs exploración acotada c/ piso alto) `[DOCUMENTED_FACT]` | Limitar `log_ratio_geom` a exploración acotada en `C5 §5.3.2` (prohibido en `I6 §2.2`); preferir `Huber` suave a `Tukey` duro en `C2`; audición obligatoria futura. | `DOCUMENTED_FACT` + `INFERENCE` |
| **6** | **Pérdida de coros y armonías** (mezcla indebida con `MVSep Karaoke 49`) | **Media** en polifonía; **Alta** si entra `vocals-lead` `[DOCUMENTED_FACT]` | **Alto:** coros restados en `SDV` o retenidos dentro de `SDI` `[INFERENCE]` | `MVSEP-2`, `MVSEP-3`, `I2 §6.1` (`target_scope` homogéneo) `[DOCUMENTED_FACT]` | Exigir `target_scope` homogéneo (`full_vocal_with_reverb` / `instrumental_full`) y **`DESCARTAR` `Karaoke (49)`** de consensos estándar. | `DOCUMENTED_FACT` + `INFERENCE` |
| **7** | **Alteración de reverberación y colas espaciales** (`Reverb Removal 22` / `DeEffect 138` o `e^decay`) | **Alta** si se mezclan `D_R`/`dry` con stems húmedos; **Desconocida** en base `[DOCUMENTED_FACT]`/`[UNKNOWN]` | **Alto:** pérdida 3D en `SDV` o cola fantasma en `SDI` `[INFERENCE]` | `MVSEP-2`, `MVSEP-3`, `I2 §6.1`, `I3 §3.3` `[DOCUMENTED_FACT]` | Aislar `Grupo R (22)` en su ruta algebraica específica (`MVSEP-2/3`) fuera de votaciones estándar `I1`–`I4`. | `DOCUMENTED_FACT` + `INFERENCE` |
| **8** | **Incompatibilidad de fase o representación** (`Demucs4` + espectrales en `avg_wave`/`complex_stft`, inconsistencia STFT) | **Media-Alta** al combinar onda+espectro en dominio temporal/complejo `[INFERENCE]` | **Alto:** cancelación $2\|S\|\sin(\|\Delta\phi\|/2)$, efecto peine y pérdida de agudos `[DOCUMENTED_FACT]` | `I5 §1.2–2.2, §5.3.3`; `I1 §3`; `MVSEP` Home (*phase smearing* `40:142`) `[DOCUMENTED_FACT]` | Usar **`soft_mask_proj`** (verificando **`NOLA`** en `X_c` original según `I5 §6.2`) como base segura; exigir coherencia de fase antes de `avg_wave`/`complex_stft`. | `DOCUMENTED_FACT` + `INFERENCE` |
| **9** | **Diferencias de `SR` y flag `allow_resample=1`** en servidor MVSEP | **Media** si entrada $\ne 44.1\,\text{kHz}$; **Desconocida** en API (`resample_choice` no doc.) `[DOCUMENTED_FACT]`/`[UNKNOWN]` | **Crítico (bloqueante):** invalida `Mix − Ŝ` e invariante de no remuestreo `[DOCUMENTED_FACT]` | `MVSEP-LIVE`: `allow_resample=1` en `40,48,123,146,46,25,27`; `I1 §6.1` `[DOCUMENTED_FACT]` | Usar `Mix Original` `44.1 kHz` nativo y ejecutar preflight estricto de `SR` y $N$ exactos al descargar (sin auto-remuestrear). | `DOCUMENTED_FACT` + `UNKNOWN` |
| **10** | **Desalineación temporal o recorte de longitud $N$** | **Desconocida** sobre MVSEP real `[UNKNOWN]` | **Crítico:** filtrado peine y rechazo contractual en `I1`–`I6` `[DOCUMENTED_FACT]` | Piloto `C3` (`1 FAIL histórico D06` cabecera RIFF, muestras idénticas); `I1/I3 §6.1` `[DOCUMENTED_FACT]` | Verificación estricta de $N$ y `source_mix_sha256`; NCC solo diagnóstico (prohibida autoalineación silenciosa, `D-02`). | `DOCUMENTED_FACT` + `UNKNOWN` |
| **11** | **Acoplamiento estéreo L/R no deseado** (en checkpoints MVSEP o configuración de motor) | **Desconocida** dentro de MVSEP `[UNKNOWN]`; **Media** si se activa acoplamiento sin reserva `[INFERENCE]` | **Alto:** distorsión de imagen estéreo y fuga L↔R `[DOCUMENTED_FACT]` | `CR-01.2 D-04`; solo `43` expone `Per-Channel`; internos `40..27` `UNKNOWN` `[DOCUMENTED_FACT]` | Fijar `independent_lr` / `strict_independent_lr` en motor local y auditar `S5` en fase futura autorizada. | `DOCUMENTED_FACT` + `UNKNOWN` |
| **12** | **Agotamiento de cuota MVSEP (`free_daily=5` / `50/día` / `API Limited`)** | **Alta** si se ancla todo en `40:171` o se subestiman jobs reales (`6` en `Core-5`) `[DOCUMENTED_FACT]` | **Medio-Alto:** interrupción de lote o caída por debajo de $K$ mínimo (`D-10`) `[DOCUMENTED_FACT]` | `MVSEP-LIVE` (`40:171/172` y `49:8/9`: `free_daily=5`; web `50/día`; API `Limited` con límite numérico `UNKNOWN`) `[DOCUMENTED_FACT]` | Usar `40:81` como ancla sin `free_daily=5`, aplicar tabla real de jobs (§4.2) y compartir modelos duales cuando proceda. | `DOCUMENTED_FACT` + `UNKNOWN` |
| **13** | **Complejidad innecesaria** (activar `C6 H1–H3`, `C4 1A/2C/5` o forzar `K=5/6` en `C3`) | **Alta** si se salta `none_single_family` o se ignora `C3 K<=4` `[INFERENCE]` | **Medio-Alto:** explosión paramétrica y sobreajuste sin ganancia demostrada `[DOCUMENTED_FACT]` | `I6 §1, §5.2`; `ENC §3`; `C3 v0.2` `[DOCUMENTED_FACT]` | Mantener `none_single_family` en `C6` hasta `E1`–`E3`; `C3` en $K=3$–$4$; `C4 1A/2C/5` fuera de ruta base. | `DOCUMENTED_FACT` + `RECOMMENDATION` |
| **14** | **Promoción no documentada de bit-depth (`16b` $\to$ `32f` $>0\,\text{dBFS}$)** | **Media** (`OBSERVED_BEHAVIOR` en `MVSEP-2`) `[DOCUMENTED_FACT]` | **Bajo-Medio:** rechazo falso por tipo WAV o clipping si se trunca `[INFERENCE]` | `MVSEP-2`; `I1 §6.1` admite `float32`/`int24`/`int16` `[DOCUMENTED_FACT]` | Validar `SR`, canales, $N$ y finitud aceptando `int16` y `float32` sin reconversión oculta. | `DOCUMENTED_FACT` + `INFERENCE` |
| **15** | **Procedencia ambigua (`63 _instrum`, `49 opt2=1`, `22 opt2=0`)** | **Alta** si se introducen en consensos binarios estándar `[DOCUMENTED_FACT]` | **Alto:** doble conteo algebraico o duplicación oculta de `BS 40` `[INFERENCE]` | `MVSEP-1`, `MVSEP-2`, `MVSEP-3` `[DOCUMENTED_FACT]` | Excluir `63` de Fase 1, descartar `49` de consenso general y aislar `22` en ruta `Grupo R`. | `DOCUMENTED_FACT` + `INFERENCE` |

---

## 18. Arquitectura global recomendada (revisada V2)

> **Estado:** `RECOMMENDATION` estructurada para adjudicación técnica de **Cris** y resolución final de **Will**. Respeta íntegramente `OWNER_DECISION` vigentes y no autoriza ejecución ni implementación (`C7: NOT_EXECUTED`).

1. **¿Qué elementos de infraestructura pueden ser compartidos?**  
   - `[RECOMMENDATION]` (a) Capa de acreditación base `I1 §6.1` (`44.1 kHz`, 2 ch, $N$ exacto, finitud, silencio inesperado, `SHA-256`, cero remuestreo/autoalineación); (b) motor espectral/temporal `I5` (`STFT/iSTFT` con verificación **`NOLA`** de roundtrip original `X_c`, proyección `soft_mask_proj`, fallbacks de baja energía sin passthrough, y cálculo `SDV_c`, `SDI_c`, `R_c`); (c) ejecución física por bucle independiente de canal $c \in \{L, R\}$.

2. **¿Qué elementos deben permanecer específicos por consenso?**  
   - `[DOCUMENTED_FACT]` Perfiles de admisión (`D-02`: metadatos temporales externos bloqueantes en `I3`–`I5` vs `source_mix_sha256`+geometría+`target_scope` en `I6`), política de acoplamiento de pesos/decisiones L/R (`D-04`), núcleos matemáticos propios (`I1`–`I6`), topologías cerradas `H1`–`H3` + ablaciones `E1`–`E3` (`C6`), y políticas de suspensión/degradación (`D-10`, `D-12`).

3. **¿Qué modelos podrían reutilizarse sin generar redundancia excesiva?**  
   - `[RECOMMENDATION]` Un **núcleo compartido estricto de `K=4` (`4` ejecuciones MVSEP reales por canción)** en `Registered Free` sin *Fullness* (`BS Roformer 40:81`, `MelBand Roformer 48:4`, `SCNet 46:5`, `MDX23C 25:7`) cubre 3 familias arquitectónicas distintas sin cuota `free_daily=5`. `[INFERENCE]` Que pertenezcan a 3 familias distintas sugiere menor redundancia arquitectónica frente a 4 RoFormers, aunque la correlación estadística real $\Sigma_e$ permanece **`UNKNOWN`** hasta medirse. *(Si en `SDI` se sustituye `48:4` por `Sub 146:189`, las ejecuciones suben a **`5`** por canción, no `4`.)*

4. **¿Qué modelos deberían reservarse para una investigación o escenario concreto?**  
   - `[RECOMMENDATION]` / `[OWNER_DECISION]`
     - **`40:142/143` (`HyperACE v2`):** reservado exclusivamente al carril **`OWNER_DECISION` condicionada `Core-5` (`C2 v0.4`)**; excluido de `C3` y base limpia.
     - **`Sub Roformer 146:189`:** reservado en `Core-4`/`Core-5` (`OWNER_DECISION`) y preferente en **`branch_sdi`** de rutas limpias diferenciadas (`V-Full=19.46` sin tag *Fullness*).
     - **`BS PolarFormer 123:158` (`62b`):** reservado a **`branch_sdv`** en comparaciones $K=4/5$ limpias que busquen 3.er representante RoFormer sin *Fullness*.
     - **`Demucs4 27` (`20:0` / `MDX B 23:11`):** reservados a **`C1 Exp. B`**, **`C5`** (estrés de fase y contraste `allow_resample=0`) y **`C6 H1a/H1b`**.
     - **`Multichannel BS 43:0/2/3`:** exclusivo para sonda L/R (`S5`). **`Reverb Removal (22)`:** exclusivo de ruta algebraica `Grupo R` (`MVSEP-2/3`). **`BS Multi (63)`:** exclusivo de **Fase 2** (`SDI`).

5. **¿Qué diferencias estructurales deben existir entre `branch_sdv` y `branch_sdi`?**  
   - `[DOCUMENTED_FACT]` + `[INFERENCE]` `SDV = Mix − Ŝ_inst` prioriza guías instrumentales de máximo `Instrum Bleedless` para no mutilar voz/aire/reverb (`40:81/171`, `48:4`, `123:158`, `SCNet`, `MDX23C`), mientras `SDI = Mix − Ŝ_voc` prioriza equilibrio entre `Vocals Bleedless` y `Vocals Fullness` para evitar fantasmas vocales y *hollowing* (`40:81/171`, `146:189`, vigilancia sobre `SCNet 46:5` `V-Bleed=28.31`, habilitación exclusiva de `Vocal Gate` en `C3 Var. 4` y puente exclusivo hacia Fase 2).

6. **¿Qué restricciones de `C5` deben condicionar transversalmente las demás arquitecturas?**  
   - `[DOCUMENTED_FACT]` Verificación **`NOLA`** de roundtrip original (`X_c`) distinta de `COLA` directa y de $\delta_{\text{STFT}}$ (`D-08`); **`soft_mask_proj`** como referencia comparativa segura; prohibición de passthrough del `Mix` en baja energía; alerta de desfase $2|S|\sin(|\Delta\phi|/2)$ en `waveform`/`complex_stft`; `binary_vote` estrictamente diagnóstico; `log_ratio_geom` limitado a exploración acotada con piso en `I5 §5.3.2` y prohibido dentro de `I6 §2.2`; y aislamiento de `Grupo R (22)` (`MVSEP-2/3`).

7. **¿Qué función específica cumple `C6` frente a las cinco familias anteriores?**  
   - `[DOCUMENTED_FACT]` Marco **estrictamente exploratorio** (`máx. 2 etapas + 1 dominio` en `H1`/`H2`/`H3`) sometido a ablaciones obligatorias **`E1`–`E3`** contra `I1`–`I4` aislados y modelos individuales. Mientras `E1`–`E3` no demuestren ganancia real sin `AP-1`–`AP-5`, **`none_single_family` es obligatorio por defecto**.

8. **¿Qué arquitectura resulta más sencilla sin sacrificar requisitos importantes?**  
   - `[RECOMMENDATION]` Banco **estrictamente compartido** de `K=4` (`40:81`, `48:4`, `SCNet 46:5`, `MDX23C 25:7` = **`4` ejecuciones MVSEP reales por canción**, sin tope `5/día`) en `soft_mask_proj` (`NOLA` verificada) con `independent_lr`/`strict_independent_lr`, que habilita comparaciones de `C1`, `C2`, `C3`, `C4` (`1B`, $K\ge 4$) y `C6 H2/H3`; añadiendo `Demucs4 27` (`+1` job) se cubren `I1 Exp. B`, `C5` y `C6 H1`. *(Respetando en todo caso `Core-4` en `C1` y `Core-5` en `C2 v0.4` mientras sigan vigentes como `OWNER_DECISION`.)*

---

## 19. Decisiones pendientes y resolución expresa de las 13 preguntas (§14)

### 19.1 Respuestas expresas a las 13 preguntas obligatorias (revisadas V2)

1. **¿Qué modelos y stems son más adecuados para cada rama de cada consenso?**  
   - `[OWNER_DECISION]` + `[RECOMMENDATION]` En **`C1`** se respeta **`Core-4`** (`OWNER_DECISION`) y en **`C2`** se respeta **`Core-5`** (`OWNER_DECISION` condicionada). En las comparaciones técnicas limpias (`C1`/`C2`) y propuestas para **`C3`–`C6`**: **`branch_sdv`** (`"other"`/`"instrumental"`) con núcleo `40:81` (o `171` c/ `5/d`) + `48:4` + `SCNet 46:5` + `MDX23C 25:7` (más `123:158` en $K=5$ SDV, y `27` en `C5`/`H1`); **`branch_sdi`** (`"vocals"`) diferenciando `Sub 146:189` (`5`–`6` jobs) o compartiendo `48:4` (`4` jobs).

2. **¿Es razonable mantener `Core-4` en `C1`?**  
   - `[OWNER_DECISION]` + `[DOCUMENTED_FACT]` + `[RECOMMENDATION]` **`Core-4` es la referencia documental aprobada vigente de `C1` (`C1-CR02`, `34 PASS`) y se mantiene sin reabrir `C1` por razones cosméticas.** Técnicamente, se documenta para Cris y Will que `48:11` (*noisy fullness*) y `123:163` (`fullness-level-1`) chocan con la regla posterior `MVSEP-1` y que los 4 modelos son RoFormer; por ello se presenta la alternativa limpia (`40:81` + `48:4` + `123:158`/`146:189` + `SCNet 46:5`) únicamente como **comparación experimental opcional**, no como anulación de `C1`.

3. **¿La quinta entrada de `Core-5` en `C2` aporta diversidad suficiente y está justificada?**  
   - `[OWNER_DECISION]` + `[INFERENCE]` **`C2 v0.4` (`Core-5` con `HyperACE v2 40:142/143`) es una `OWNER_DECISION` condicionada de Will que esta revisión respeta.** Desde el punto de vista estrictamente técnico, se señalan dos limitaciones documentadas para consideración de Cris y Will: (a) **5/5 entradas pertenecen a la familia RoFormer** (sin diversidad arquitectónica no-RoFormer), (b) **`40:142` registra `I-Full=37.95` e `I-Bleed=37.97`** (mayor plenitud que variantes descartadas en `MVSEP-1` y nota de *phase smearing*), y (c) al requerir ejecuciones separadas para `142` y `143`, `Core-5` consume **`6` jobs MVSEP/canción**. Se ofrece la alternativa limpia multifamilia ($K=5$ con `SCNet 46:5` + `MDX23C 25:7`) como **comparación técnica pendiente de decisión de Will**.

4. **¿`C3` necesita realmente cinco entradas o puede funcionar con menos?**  
   - `[OWNER_DECISION]` + `[DOCUMENTED_FACT]` **No necesita $K=5$ ni $K=6$; funciona plenamente con $K=3$ o $K=4$.** `C3 v0.2` está **aprobado documentalmente** (`56 PASS` + `D06`, `D-11` abierta); `I3 §6.1` exige mínimo $K\ge 2$ y habilita `DES` desde $K\ge 3$ ($M<K$). Con $K=3$ o $K=4$ de 3 familias (`40:81`, `48:4`/`146:189`, `46:5`, `25:7`) se evita forzar $K=5/6$ y se ahorra cuota MVSEP.

5. **¿Qué tipo de especialización aporta valor a `C3` sin aumentar excesivamente el bleed?**  
   - `[OWNER_DECISION]` + `[RECOMMENDATION]` Respetando la **preocupación explícita de Will por el *bleed***, **no se introducen `HyperACE` (`40:142/143`) ni variantes *Fullness* en la base de `C3`**. Aporta valor limpio la combinación de arquitecturas diferenciadas (`BS 40:81/171` + `Mel 48:4` / `Sub 146:189` + `SCNet 46:5` + `MDX23C 25:7`) junto a futuros `model_profiles` calibrados (`PENDING_EXPERIMENTAL_VALIDATION`).

6. **¿Qué arquitectura de modelos resulta razonable para `C4` y qué candidatos adicionales merecen consideración?**  
   - `[DOCUMENTED_FACT]` + `[RECOMMENDATION]` Recordando que `C4 v0.2` tiene **revisión técnica favorable de Cris y aprobación final de Will pendiente**, resulta razonable un conjunto **$K=4$ limpio trifamiliar (`40:81`, `48:4`/`146:189`, `46:5`, `25:7`)** (o $K=5$ para `Exp. D1`) con Método `1B`. Se descarta `BS Multi (63)` (Fase 2, BS Roformer SW, `instrum` `UNKNOWN`), se deja `Multichannel BS (43)` solo como sonda `S5` (`43:4` de pago; `43:0/2/3` duplican `40/48`), y merecen consideración **`SCNet 46:5`**, **`MDX23C 25:7`** y **`Demucs4 27`** (diversidad arquitectónica documentada; $\Sigma_e$ `UNKNOWN`).

7. **¿Qué restricciones de `C5` obligan a separar o transformar determinadas representaciones?**  
   - `[DOCUMENTED_FACT]` `I5` regula: (1) coherencia de fase en `waveform`/`complex_stft` ($2|S|\sin(|\Delta\phi|/2)$); (2) pérdida de cuadratura en `soft_mask_proj` vs paso de contrafase en `soft_mask_mag`; (3) veto AM-GM en `log_ratio_geom` (cuya exploración acotada con piso alto en `SDI` vs `SDV` sí propone `I5 §5.3.2`, estando prohibido solo en `I6 §2.2`); (4) desaconsejo como ruta principal de `binary_vote` (solo diagnóstico en `§6.2`) y reconstrucción ciega de fase (`Griffin-Lim`/`PGHI`); (5) verificación **`NOLA`** de roundtrip original distinta de `COLA` directa y de $\delta_{\text{STFT}}$ (`§6.2`, `D-08`); (6) fallbacks de baja energía sin passthrough de Mix (`D-06`/`D-07`); y (7) aislamiento de `Reverb Removal (22)` en ruta algebraica `Grupo R` conforme a **`MVSEP-2`/`MVSEP-3`/`TRANSF`**.

8. **¿Qué combinaciones híbridas de `C6` tienen una justificación real frente a métodos más simples?**  
   - `[DOCUMENTED_FACT]` + `[INFERENCE]` **Ninguna tiene mejora demostrada aún** (`none_single_family` obligatorio por defecto; `E1`–`E3` y `C7: NOT_EXECUTED`). Como hipótesis exploratorias ordenadas por su alcance en `I6`: **`H1`** ($K\ge 2$, rec. 3, multi-resolución temporal/frecuencial condicionada a NOLA y retardo diferencial nulo), **`H2`** ($K\ge 4$ estricto, anti-redundancia `I4 1B` $\to$ gating `I3` en conjuntos mixtos), y **`H3`** ($K\ge 3$, rec. $K=4$ para Huber $|\mathcal{A}_c|\ge 3$ dentro de soporte efectivo post-suavizado y proyección sobre $\mathcal{C}_c$, vigilando riesgo de doble castigo `AP-1`).

9. **¿Qué modelos podrían reutilizarse en varios consensos sin introducir redundancia innecesaria?**  
   - `[RECOMMENDATION]` + `[INFERENCE]` **`BS 40:81`** (o `171` c/ `5/día`), **`MelBand 48:4`**, **`SCNet 46:5`** y **`MDX23C 25:7`** (`4` ejecuciones compartidas/canción; `5` si se añade `Sub 146:189` específico en `SDI`). Se infiere menor redundancia arquitectónica por cubrir familias distintas (`RoFormer`, `CNN`, `U-Net`), manteniendo su correlación estadística real $\Sigma_e$ como **`UNKNOWN`**.

10. **¿Qué modelos deberían permanecer exclusivos de un consenso (o etapa)?**  
    - `[OWNER_DECISION]` / `[RECOMMENDATION]` `HyperACE v2 (40:142/143)` exclusivo de `Core-5` (`C2 v0.4` `OWNER_DECISION`); `BS Multi (63)` exclusivo de Fase 2; `Reverb Removal (22)` exclusivo de `Grupo R`; `Multichannel BS 43:0/2/3` exclusivo de sonda `S5`; `Demucs4 27` (y `20:0`/`MDX B 23:11`) exclusivos de pruebas onda/fase/`allow_resample=0` (`C1 Exp. B`, `C5`, `C6 H1`).

11. **¿Qué diferencias de arquitectura deben existir entre `SDV` y `SDI`?**  
    - `[DOCUMENTED_FACT]` + `[RECOMMENDATION]` **`SDV`** (`Mix − Ŝ_inst`) prioriza alto `Instrum Bleedless` para proteger voz/aire/reverb; **`SDI`** (`Mix − Ŝ_voc`) equilibra `Vocals Bleedless` y `Vocals Fullness` (`Sub 146:189`), vigila el `V-Bleed=28.31` de `SCNet`, habilita en exclusiva `Vocal Gate` (`C3 Var. 4`) y alimenta a Fase 2 (`63`).

12. **¿Qué información falta para convertir las recomendaciones en decisiones documentales aprobables?**  
    - `[DOCUMENTED_FACT]` (1) **Decisión final de Will sobre `C4 v0.2`** (ya con revisión técnica favorable de Cris); (2) **consolidación de fichas operativas de `C5` y `C6`**; (3) **cierre de discrepancias `CR-01.2` (`D-01`..`D-12`)** y **aprobación humana de la adenda `LAB` de `I5` (`H5-C01..C03`, `H5-N01..N05`)**; y (4) **ratificación o ajuste por Will** sobre conservar `Core-4`/`Core-5` únicamente como línea histórica/condicional o autorizar la inclusión paralela de la alternativa limpia multifamilia (`SCNet`/`MDX23C`/`Demucs4`). *(Nota V2: `C1`, `C2 v0.4` y `C3 v0.2` ya están aprobados documentalmente.)*

13. **¿Qué aspectos no pueden resolverse sin pruebas experimentales y deben permanecer abiertos (`PENDING_EXPERIMENTAL_VALIDATION`)?**  
    - `[PENDING_EXPERIMENTAL_VALIDATION]` Calidad perceptual real (`SDV`/`SDI` sobre respiraciones, consonantes, sibilancias, coros, reverb, espacialidad); correlación real de errores ($\Sigma_e$, `ESS_err`); compatibilidad real de fase (`avg_wave`, `complex_stft`, `H1`); comportamiento real de MVSEP API (`allow_resample=1`, promoción `16b` $\to$ `32f`, límite numérico de `"API Access: Limited"`, independencia L/R `S5`); calibración de hiperparámetros (`C3`, `C4`, `C5`, `C6`) y ablaciones `E1`–`E3`.

---

### 19.2 Inventario consolidado de discrepancias abiertas (`CR-01.2`)

| ID | Materia | Conflicto registrado (`DOCUMENTED_FACT`) | Decisión requerida |
| :--- | :--- | :--- | :--- |
| **`D-01`** | Estado `I2` | `IDX` y `I3/I4/I6` tratan `I2` como aprobada; texto propio conserva *"en investigación"*. | Confirmar cierre formal de `I2`. |
| **`D-02`** | Admisión `I3`–`I5` vs `I6` | `I3`–`I5` bloquean por metadatos externos temporales/polaridad; `I6` exige `source_mix_sha256`+geometría+`target_scope`. | Fijar perfiles de admisión por ruta. |
| **`D-03`** | `I2` Tukey complejo | `I2 §2.2` lo menciona; `I2 §6.2` lista solo mediana geométrica y Huber complejo. | Confirmar alcance de `tukey_complex`. |
| **`D-04`** | Política L/R | `w_{k,L}=w_{k,R}` (`I1`), `independent_lr` vs `joint` (`I2`), experimental (`I3`), `strict_independent_lr` (`I4`–`I6`). | Separar pesos estáticos de acoplamiento estadístico. |
| **`D-05`** | `I5` voto binario | Bordes $\tau=1$ / $\tau \le \min w_k$ si $w_k=0$ y empates en `binary_vote` diagnóstico. | Fijar dominio/normalización (`H5-C03` en `LAB` pendiente). |
| **`D-06`** | `I5` `den_eps` | Declarado en amplitud (`§6.2`), sumado a $|X|^2$ en ratio complejo. | Aprobar separación amplitud/potencia (`H5-C01` en `LAB` pendiente). |
| **`D-07`** | `I5` `magnitude_with_mix_phase` | Asigna $\angle X_c$ directamente sin guarda equivalente de baja energía. | Precisar diagnóstico/guarda (`H5-C02` en `LAB` pendiente). |
| **`D-08`** | Reconstrucción STFT | **`NOLA`** (WOLA sobre `X_c`) vs **`COLA`** (directa) vs $\delta_{\text{STFT}}$ tras modificar TF (`I5 §6.2`). | Fijar verificación uniforme por ruta. |
| **`D-09`** | `I4` modo y `w_min` | `cov_anti_redundancy` vs `cov_gls_simplex`; `w_min > 0` vs `>= 0` vs `[0, 1/K]`. | Fijar correspondencia y si `0` está permitido. |
| **`D-10`** | Suspensión/degradación | Cada línea define sus propios artefactos y degradaciones si cae $K$ o falla admisión. | Definir reporte cuando una rama suspende y otra sigue. |
| **`D-11`** | `I3` DES Top-M | `§2.1` $M < K$ vs `§6.2` `1 <= des_top_m <= K` (`C3 v0.2` abierto). | Decidir si `M_top = K` desactiva DES o restringir a `< K`. |
| **`D-12`** | `I4` degradación a `I1` | `I4 §6.1` cita `prior_weights` de `I1`; `I1 §6.2` define `weighting_scheme` + `weights`. | Definir equivalencia o suspensión determinista. |
| **`LAB-I5`** | Adenda numérica `I5` | Propuestas `H5-C01..C03`, `H5-N01..N05` (`CR-01.2 §8`). | Aprobación humana explícita pendiente. |

---

## 20. Limitaciones

1. `[DOCUMENTED_FACT]` **`C7: NOT_EXECUTED`:** Cero ejecución MVSEP, cero audio procesado, cero escuchas reales.
2. `[UNKNOWN]` **Caja negra MVSEP:** Se desconocen acoplamiento L/R interno de checkpoints, regla exacta de `allow_resample=1`, umbral de promoción `16b` $\to$ `32f`, límite numérico exacto de `"API Access: Limited"` en `/en/plans`, origen de `"instrum"` en `63` y pre-extractor interno de `49 opt2="1"`.
3. `[UNKNOWN]` **Dimensiones acústicas finas:** MVSEP no publica métricas separadas de respiraciones, consonantes, sibilancias, coros, reverb o espacialidad (ni publica `Fullness`/`Bleedless`/`L1Freq` para `MDX23C`, `MDX B` y `Demucs4`).

---

## 21. Fuentes y referencias verificadas (enlaces corregidos HTTP `200`)

### 21.1 Investigaciones oficiales (`Yasuken1986/G-mini_v2`, commit `9025a4e951763216c53e8af00cd30da59b5886ac`)
- `README.md`: https://github.com/Yasuken1986/G-mini_v2/blob/9025a4e951763216c53e8af00cd30da59b5886ac/public/investigaciones/README.md
- `Investigacion_1_Promedios_y_Ponderaciones.md`: https://github.com/Yasuken1986/G-mini_v2/blob/9025a4e951763216c53e8af00cd30da59b5886ac/public/investigaciones/Investigacion_1_Promedios_y_Ponderaciones.md
- `Investigacion_2_Consensos_Robustos.md`: https://github.com/Yasuken1986/G-mini_v2/blob/9025a4e951763216c53e8af00cd30da59b5886ac/public/investigaciones/Investigacion_2_Consensos_Robustos.md
- `Investigacion_3_Consensos_Adaptativos_y_Seleccion.md`: https://github.com/Yasuken1986/G-mini_v2/blob/9025a4e951763216c53e8af00cd30da59b5886ac/public/investigaciones/Investigacion_3_Consensos_Adaptativos_y_Seleccion.md
- `Investigacion_4_Consensos_Estadisticos_y_Probabilisticos.md`: https://github.com/Yasuken1986/G-mini_v2/blob/9025a4e951763216c53e8af00cd30da59b5886ac/public/investigaciones/Investigacion_4_Consensos_Estadisticos_y_Probabilisticos.md
- `Investigacion_5_Fusiones_Especificas_para_Audio.md`: https://github.com/Yasuken1986/G-mini_v2/blob/9025a4e951763216c53e8af00cd30da59b5886ac/public/investigaciones/Investigacion_5_Fusiones_Especificas_para_Audio.md
- `Investigacion_6_Consensos_Hibridos.md`: https://github.com/Yasuken1986/G-mini_v2/blob/9025a4e951763216c53e8af00cd30da59b5886ac/public/investigaciones/Investigacion_6_Consensos_Hibridos.md

### 21.2 Matriz contractual, diseños operativos y transferencia (`SDV-SDI_SGM_CODERABBIT_LAB` y `SDV-SDI_SGM`)
- **`CR-01.2`:** https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/3b11d63b35cde3fa33298c28a8673815e3eaa919/auditorias/continuidad/CR_01_MATRIZ_CONTRACTUAL_SEIS_CONSENSOS.md
- **`C1` (`CR-02.1`):** https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/bd183d395b3188996bfe26d973bbd09b277bd558/auditorias/continuidad/CR_02_1_FICHA_TECNICA_INVESTIGACION_1.md
- **`C2` (`v0.4`, enlace corregido con `Ñ`):** https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/3d5b8847e55817c302f82bae2dbb89c3f7846b6c/auditorias/continuidad/DISE%C3%91O_OPERATIVO_CONSENSO_2_V0_4.md
- **`C3` (`v0.2`):** https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/60b967e28b6e42237c09b274943320843c0d13e4/auditorias/continuidad/DISENO_OPERATIVO_CONSENSO_3_V0_2.md
- **`C4` (`v0.2`):** https://github.com/Yasuken1986/SDV-SDI_SGM_CODERABBIT_LAB/blob/51af39a747d7b8aa48ae64caf4eea6cb70ac9b68/auditorias/continuidad/DISENO_OPERATIVO_CONSENSO_4_V0_2.md
- **Adenda numérica `I5` pendiente en `LAB` (`CR-01.2 §8`):** commit `17f9906686970f0b47df3161fa9a2edc7e6f8522` (`PROPUESTA`, `SEGUNDA_REVISION`, `TERCERA_REVISION`).
- **Documento de transferencia (`TRANSF`, enlace corregido):** https://github.com/Yasuken1986/SDV-SDI_SGM/blob/main/Proyecto%20SDV-SDI_SGM%20%E2%80%94%20Estado%20y%20continuidad.txt

### 21.3 Informe V1 conservado, documentos locales y MVSEP en vivo
- **Informe V1 intacto:** https://github.com/Yasuken1986/Antigravity-G-mini/blob/0cf932fcd5d3902f45d38d2cdca17ff75008f797/informes/INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS.md
- **Complementos locales:** `public/assets/aistudio/` (`CONT`, `PLAN`, `MVSEP-0..3`, `ENC`).
- **MVSEP en vivo (`2026-12-14`):** `https://mvsep.com/api/app/algorithms`, `/en/plans`, `/en/full_api`, `/en/faq`, `/en/news`, `/api/app/demo?algorithm_id=63`.

---

**Cierre documental V2:** Los seis documentos V2 (`INDICE..._V2.md`, `01..._V2.md`, `02..._V2.md`, `03..._V2.md`, `04..._V2.md` y `MATRIZ_CAMBIOS_Y_HALLAZGOS_V1_V2.md`) quedan preparados localmente en `/informes/` sin sobrescribir V1 ni repositorios externos, a la espera de la **sincronización manual de Will con GitHub** para que **Cris** pueda recuperar el nuevo commit definitivo y emitir su adjudicación técnica.
