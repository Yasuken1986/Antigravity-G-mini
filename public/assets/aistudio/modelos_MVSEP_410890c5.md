# INFORME TÉCNICO DOCUMENTAL — BLOQUE 1/3
## Modelos y estructura de stems de MVSEP para SDV-SDI_SGM

**Estado experimental:** `C7: NOT_EXECUTED` (investigación exclusivamente documental; sin ejecución de modelos, sin procesamiento de audio, sin pruebas perceptuales ni modificación de repositorios o motores).  
**Taxonomía epistémica utilizada:**
- `DOCUMENTED_FACT`: Verificado directamente en el catálogo oficial en vivo de MVSEP (`https://mvsep.com/api/app/algorithms`), documentación de API (`https://mvsep.com/en/full_api`), FAQ/Noticias oficiales (`https://mvsep.com/en/faq`, `https://mvsep.com/en/news`, `https://mvsep.com/en`) o documentos públicos del repositorio `SDV-SDI_SGM` (`Proyecto SDV-SDI_SGM — Estado y continuidad.txt`, `SDV-SDI_FASE_1B_ENTREGA/CONSENSUS_VALIDATION.md`, `REPORT.md`).
- `INFERENCE`: Deducción técnica derivada de hechos documentados.
- `RECOMMENDATION`: Propuesta arquitectónica de entradas condicionada a validación empírica futura.
- `PENDING_EXPERIMENTAL_VALIDATION`: Cualquier afirmación de desempeño perceptual, comportamiento L/R real en canciones comerciales o convergencia numérica de consensos con stems reales.
- `UNKNOWN`: Dato no publicado en la documentación oficial consultada o no localizado en el repositorio accesible.

---

## 1. Inventario de modelos candidatos (con exclusión estricta de Demucs, MDX23C y SCNet)

### 1.1 Política de exclusión verificada en el catálogo MVSEP
`DOCUMENTED_FACT` (fuente: `https://mvsep.com/api/app/algorithms` y `https://mvsep.com/en/full_api`):
1. **Excluidos completamente como candidatos iniciales:**
   - **Demucs** (todas las variantes: HTDemucs4, `demucs4ht_ft`, `demucs4_6s`, `demucs3_mmi`, DrumSep/LarsNet en modo default con Demucs4).
   - **MDX23C** (todas las variantes, incluyendo `MDX23C` vocal/instrum y sub-opciones MDX23C dentro de algoritmos compuestos).
   - **SCNet** (todas las variantes: `SCNet`, `SCNet XL`, `SCNet XL IHF`, `SCNet Masked`).
2. **Trampas de exclusión detectadas dentro de algoritmos compuestos y Ensembles de MVSEP (`DOCUMENTED_FACT`):**
   - `Ensemble (vocals, instrum)` (`sep_type=26`, DB `id=27`):
     - Opciones `1, 2, 3, 4, 6, 7`: **EXCLUIDAS** (incluyen `MDX23C`, `Demucs4`, `SCNet XL` o `SCNet XL IHF`).
     - Opciones `8` (*High Vocal Fullness*, `2025-06-29`) y `9` (*High Instrumental Fullness*, `2025-06-29`): **NO ADMITIDAS como seguras (`UNKNOWN`)** porque ni `/api/app/algorithms` ni `https://mvsep.com/quality_checker/entry/8482` y `8483` enumeran sus modelos internos, y la versión contemporánea `7` (`2025.06`) sí incluye `SCNet XL IHF`.
     - **Únicas opciones de `sep_type=26` documentadas sin familias prohibidas:**
       - `add_opt2="5"`: `Mel Roformer and BS Roformer` (`SDR Vocals 11.50`, `SDR Instrum 17.81`).
       - `add_opt2="10"`: `BS Roformer 124 bands and Sub Roformer` (`SDR Vocals 12.48`).
   - `Ensemble (vocals, instrum, bass, drums, other)` (`sep_type=28`, DB `id=22`): **EXCLUIDO EN TODAS SUS VERSIONES (`1..12`)**; documenta uso explícito de `demucs4ht_ft`, `demucs4_ht`, `demucs4_6s`, `demucs3_mmi`, `MDX23C` y `SCNet XL`.
   - `Ensemble All-In` (`sep_type=30`, DB `id=32`): **EXCLUIDO EN TODAS SUS VERSIONES (`1..12`)**; hereda el núcleo de `sep_type=28` (incluyendo Demucs/MDX23C/SCNet).
   - `Mega 53-stem Model` (`sep_type=126`, DB `id=124`): **`UNKNOWN`** respecto a submodelos internos (no declara arquitectura en catálogo/noticias) -> **excluido como candidato inicial** por principio precautorio.
   - Sub-opciones individuales prohibidas dentro de algoritmos mixtos:
     - `MVSep Multichannel BS` (`sep_type=43`): **EXCLUIR `add_opt1="1"` (`MDX23C`)**; admitidas `0, 2, 3, 4`.
     - `MVSep Karaoke` (`sep_type=49`): **EXCLUIR `add_opt1="4"` (`SCNet XL IHF`)**; admitidas `0..3` y `5..9`.
     - `Reverb Removal` (`sep_type=22`): **EXCLUIR `add_opt1="0"` (`MDX-B`) y `"8"` (`MDX23C`)**; admitidas `1..7, 9`.
     - `MVSep Crowd removal` (`sep_type=34`): **EXCLUIR `add_opt1="8"`, `"9"` (`MDX23C`) y `"1"` (`Ensemble MDX23C + Mel Roformer`)**; admitidas `0, 2`.
     - `MVSep Male/Female separation` (`sep_type=57`): **EXCLUIR `add_opt1="1"` (`SCNet XL`)**; admitidas `0, 2, 3`.
     - `MVSep SATB Choir` (`sep_type=111`): **EXCLUIR `add_opt1="2"` (`SCNet Masked`)**; admitida `3`.
     - `Phantom Centre extraction` (`sep_type=55`): **EXCLUIR `add_opt1="0"` y `"2"` (`MDX23C`)**; además `add_opt1="1"` (`BSRoformer`) acopla L/R por definición de centro fantasma (ver §1.3 y §2).
   - Algoritmo obsoleto/inactivo: `MVSep MelBand Roformer (vocals, instrum)` (`sep_type=35`, DB `id=34`) figura con `is_active=0` en `/api/app/algorithms` -> **NO USAR** (sustituido por `sep_type=48`, DB `id=47`).

---

### 1.2 Candidatos primarios vocal/instrumental (arquitecturas Roformer admitidas)

| Familia / Algoritmo MVSEP | `sep_type` (API) / `id` (DB) | Variantes admitidas (`add_opt1`) | Opciones clave (`add_opt2`, `add_opt3`) | Rol principal en SDV-SDI_SGM |
|---|---|---|---|---|
| **BS Roformer (vocals, instrumental)** | `40` / `39` | `3` (ver 2024.02), `4` (viperx), `5` (ver 2024.04), `29` (ver 2024.08), `81` (ver 2025.07, default), `85` (unwa high instrum fullness), `142` (unwa HyperACE v2 instrum), `143` (unwa HyperACE v2 vocals), `171` (124 bands, ver 2026.07), `172` (becruily high instrum fullness 124 bands / fullness duality) | `add_opt2` Overlap: `2` (50%, default), `8` (87.5%, costo 2x). `add_opt3` Set of stems (solo visible en `171`): `0` (Standard), `1` (Include fullness stems: Level 1/2/3). | Núcleo de separación lineal por bandas (62/124 bandas) con variantes de alta plenitud (`fullness`) y alta contención de sangrado (`HyperACE v2`, `124 bands`). |
| **MelBand Roformer (vocals, instrumental)** | `48` / `47` | **Estándar/equilibrados:** `0` (Kimberley Jensen), `1` (ver 2024.08), `2` (Bas Curtiz), `4` (ver 2024.10, default), `11` (becruily deux), `12` (gabox v10 flowers). **Alta plenitud instrumental:** `3` (unwa Instrum v1), `5` (unwa Instrum v1e), `9` (unwa Instrum v1e plus), `7` (becruily instrum high fullness), `10` (gabox Instrum v7). **Alta plenitud vocal:** `6` (unwa big beta v5e), `8` (becruily vocals high fullness). | `add_opt2` Overlap: `2` (50%, default), `8` (87.5%, costo 1.5x). | Diversidad perceptual en escala Mel (compresión de bandas orientada al oído); crítico para evitar errores correlacionados con BS Roformer lineal y aportar perfiles *high fullness*. |
| **BS PolarFormer (vocals, instrumental)** | `123` / `121` | `158` (BS PolarFormer 62 bands), `163` (BS PolarFormer 124 bands, default) | `add_opt2` Overlap: `2` (50%), `8` (87.5%, costo 1.5x, **oculto/no disponible** para `163`). `163` emite además `vocals-fullness-level-1` e `instrumental-fullness-level-1`. | Diversidad posicional/contextual: reemplaza RoPE por embeddings polares (**PoPE**) para contextos temporales largos (chunks amplios). |
| **Sub Roformer (vocals, instrumental)** | `146` / `143` | `189` (Sub Roformer, default), `190` (Sub Roformer high fullness by becruily) | Sin selector de overlap documentado en `/api/app/algorithms`. | Diversidad de representación tiempo-subbanda (*SubRoformer: Subband Time-Domain Representation* + RoFormer residual); aporta estimación con distinta dinámica temporal/transitoria frente a STFT Roformer puro. |
| **MVSep Multichannel BS (vocals, instrumental)** | `43` / `42` | **Solo admitidas:** `0` (BS Roformer), `2` (MelBand Roformer), `3` (MelBand Roformer XL), `4` (BS Roformer 124 bands). *(Excluir `1`: MDX23C)*. | `add_opt2` Processing Mode: `0` (**Per-Channel**), `1` (**Stereo Pairs**, default). | **Único algoritmo MVSEP con bandera explícita `Per-Channel`** (`add_opt2=0`) y conservación declarada de número de canales y Sample Rate original sin transformación. |

---

### 1.3 Candidatos multistem, ensembles filtrados y auxiliares especializados

| Categoría | Algoritmo MVSEP (`sep_type` / `id`) | Variantes admitidas | Stems emitidos y relevancia para SDV / SDI | Restricciones / Advertencias |
|---|---|---|---|---|
| **Multistem nativo (6 stems)** | `BS Roformer Multi` (`63` / `61`, modelo SW) | Única versión (sin `add_opt*`) | `vocals`, `bass`, `drums`, `guitar`, `piano`, `other`, más `instrum` en `outputs`. | Permite contrastar la consistencia entre `instrumental` directo y la suma/envolvente de 5 stems instrumentales (`bass+drums+guitar+piano+other`), útil para consensos específicos de audio e híbridos (`allow_resample=1`). |
| **Ensemble filtrado + intermedios** | `Ensemble (vocals, instrum)` (`26` / `27`) | **Solo `add_opt2="5"`** (*Mel + BS Roformer*) y **`add_opt2="10"`** (*BS Roformer 124b + Sub Roformer*). | Con `add_opt1="1"` (*Include intermediate results and max_fft, min_fft*): entrega resultados individuales de cada submodelo + envolventes espectrales `max_fft`/`min_fft` + mezcla final. | **PROHIBIDO** usar `add_opt2` ∈ `{1,2,3,4,6,7}` (contienen MDX23C/Demucs/SCNet) y `add_opt2` ∈ `{8,9}` (`UNKNOWN`, no verificables). `max_fft`/`min_fft` no sustituyen stems coherentes en fase. |
| **Descomposición Lead/Back vocal** | `MVSep Karaoke (lead/back vocals)` (`49` / `48`) | `0..3` (MelBand Roformer), `5..9` (BS Roformer, incl. `8` 124b MVSep Team y `9` 124b becruily High Fullness). *(Excluir `4`: SCNet XL IHF)*. | `add_opt2="0"` (*Use as is*) o `"1"` (*Extract vocals first*): `vocals-lead`, `vocals-back`, `instrum-only`, `back-instrum`. | Útil en **SDI** (y en diagnósticos de *backing vocals* confundidos con sintetizadores/coros) cuando una guía vocal principal omite coros o cuando se requiere separar `lead` vs `back`. |
| **Dereverberación (ya contemplada en `SDV-SDI_SGM`)** | `Reverb Removal (noreverb)` (`22` / `23`) | `1..7, 9` (MelRoformer / BSRoformer de `anvuew`, `Sucial v2`, `MVSep Team 2026.07`). *(Excluir `0`: MDX-B y `8`: MDX23C)*. | `noreverb`, `reverb` (`add_opt2`: `0` Extract vocals first, `1` Use as is). | `Estado y continuidad.txt` (§3) ya define `SDV1/SDV2/SDI1/SDI2` con Reverb Removal (`Sucial`, `anvuew v2`). Según noticia oficial `2025-11`/`2026-10`, `DeReverb room by anvuew` opera en mono procesando canales independientemente; `MVSep Team 2026.07 BSRoformer` es universal para cualquier stem. |
| **Auxiliares vocales / restauración (uso acotado)** | `Clean Inverted Vocals` (`140` / `137`) | `179` (MelBand Roformer, becruily), `180` (BS Roformer, gilliaan) | `vocals` (*Clean vocals*), `other`. Diseñado para limpiar acapellas tras inversión de fase (`M - instrum_oficial`). | **NO usar como guía primaria de consenso en SDI** porque re-sintetiza/limpia artefactos (no preserva relación lineal con `M`). Útil únicamente como referencia diagnóstica post-sustracción o validación auxiliar. |
| **Auxiliares de escena / coro / género** | `MVSep Crowd removal` (`34`/`33`, opts `0,2`), `MVSep Choir` (`112`/`109`), `MVSep SATB Choir` (`111`/`110`, opt `3` BS Roformer), `MVSep Male/Female` (`57`/`56`, opts `0,2,3`), `DeEffect vocals by gilliaan` (`138`/`135`), `BandIt Plus` (`36`/`35`), `BandIt v2` (`45`/`44`) | Variantes Roformer / BandIt según columna anterior | Aislar público en directos (`crowd`), coros (`choir`/`SATB`), voz seca sin delay/dobles (`DeEffect`) o speech/music/sfx (`BandIt`). | **Solo escenarios específicos** (ej. grabaciones en vivo con aplausos, coros polifónicos o diálogos). BandIt v2 (`allow_resample=0`) es modelo cinematográfico, no estándar de separación musical vocal/instrum. |
| **Incompatibles con `PER_CHANNEL_ONLY`** | `Phantom Centre extraction` (`55`/`54`, opt `1` BSRoformer) | Solo `1` es Roformer (`0,2` son MDX23C). | `center`, `wide`. | **Incompatible con procesamiento L/R independiente** por construcción psicoacústica (depende de correlación intercanal L=R). Excluido de guías de entrada L/R. |
# INFORME TÉCNICO DOCUMENTAL — BLOQUE 2/3
## Tabla comparativa, compatibilidad con los 6 consensos e implicaciones de H1a/H1b/H2/H3

---

## 2. Tabla comparativa de características y variantes (solo candidatos admitidos)

> **Nota sobre métricas MVSEP (`DOCUMENTED_FACT`, `mvsep.com/en/faq`):**  
> - **Fullness** `[0, 100]`: mide preservación de contenido de la fuente objetivo en espectrograma Mel en dB (penaliza diferencias negativas / armónicos perdidos).  
> - **Bleedless** `[0, 100]`: penaliza diferencias positivas (sangrado de otras fuentes o artefactos añadidos).  
> - **Trade-off documentado:** Fullness y Bleedless suelen comportarse como objetivos contrapuestos durante el entrenamiento; aumentar *fullness* tiende a reducir *bleedless* (mayor riesgo de ruido/bleed).  
> - **Multisong dataset**: todas las métricas numéricas citadas abajo provienen de las tablas oficiales de MVSEP (`DOCUMENTED_FACT`), **no equivalen** a calidad perceptual ni validan uso en `SDV-SDI_SGM` (`PENDING_EXPERIMENTAL_VALIDATION`).

| Algoritmo / Variante (`sep_type` + `add_opt1`) | Bandas / Arquitectura | Fullness / Perfil | Overlap soportado | Tipo de salida instrumental / vocal | `allow_resample` en API/UI | Procesamiento L/R documentado |
|---|---|---|---|---|---|---|
| **BS Roformer `81`** (ver 2025.07) | 62 bandas (RoPE) | Equilibrado (V full `17.23`, bleed `38.24` / I full `27.82`, bleed `49.12`) | `2` (50%), `8` (87.5%) | Directo dual (`vocals`, `other`/instrum) | `1` (permite `0,1,2` en selector web) | Estéreo estándar (`UNKNOWN` si acopla pesos L/R internamente; esperar acoplamiento salvo L/R separados o Multichannel) |
| **BS Roformer `171`** (124 bands, ver 2026.07) | **124 bandas** (RoPE) | Estándar (`18.11`/`39.18` V; `29.12`/`49.85` I) + **`add_opt3=1` emite Level 1/2/3 Fullness** (V full hasta `26.47`, bleed cae a `23.17`; L1 I full `30.99`, bleed `41.47`) | `2` (50%), `8` (87.5%, +0.06 SDR, costo 2x) | Directo dual + hasta 3 niveles de *fullness* vocal y L1 instrum | `1` | Estéreo estándar (`5 free_daily`, costo 1x con overlap 50%) |
| **BS Roformer `172`** (becruily high instrum fullness 124b / *fullness duality*) | **124 bandas** (RoPE) | Alta plenitud dual (V full `21.38`, bleed `36.30` / I full `34.76`, bleed `44.29`) | `2` (50%), `8` (87.5%) | Directo dual orientado a *fullness* | `1` | Estéreo estándar (`5 free_daily`) |
| **BS Roformer `85` / `142` / `143`** (`unwa high instrum fullness` / `HyperACE v2 instrum` / `HyperACE v2 vocals`) | BS Roformer + ajuste HyperACE v2 / high fullness | `85`: I full `34.72` (bleed `40.43`). `142`: I full `37.95` (bleed `37.97`). `143`: V full `19.07`, I bleed `45.48`. | `2` (50%), `8` (87.5%) | Directo dual especializado por rama | `1` | Estéreo estándar |
| **MelBand Roformer `4`** (ver 2024.10) y **`11`** (`becruily deux`) | Bandas escala **Mel** (RoPE) | Equilibrados (`11`: SDR V `11.35`, I `17.66`; `4`: SDR V `11.28`, I `17.59`) | `2` (50%), `8` (87.5%, 1.5x) | Directo dual (`vocals`, `other`) | `1` | Estéreo estándar |
| **MelBand Roformer `3, 5, 9, 7, 10`** (`unwa Instrum v1/v1e/v1e+`, `becruily instrum HF`, `gabox v7`) | Bandas escala **Mel** | **Max Instrum Fullness** (documentado en MVSEP como *"Max instrum fullness, but noisy"*; ej. `7`: I full `33.93`, bleed `40.55`, V bleed `30.15`) | `2` (50%), `8` (87.5%) | Directo dual con énfasis de cuerpo instrumental | `1` | Estéreo estándar |
| **MelBand Roformer `6, 8`** (`unwa big beta v5e`, `becruily vocals HF`) | Bandas escala **Mel** | **Max Vocals Fullness** (documentado *"noisy"*; ej. `8`: V full `20.72`, V bleed `31.25`, I full `28.28`) | `2` (50%), `8` (87.5%) | Directo dual con énfasis de cuerpo vocal | `1` | Estéreo estándar |
| **BS PolarFormer `158` / `163`** (62b / 124b) | 62 o **124 bandas** con **PoPE** (embeddings polares) | `163` Standard (`17.18`/`39.26` V; `28.12`/`49.06` I) + **emite automáticamente `fullness-level-1`** (`20.94`/`32.37` V; `30.08`/`44.74` I) | `158`: `2` y `8`. **`163`: solo `2` (50%)** (`8` oculto en UI/API). | Directo dual + *Fullness Level 1* incluido por defecto en `163` | `1` | Estéreo estándar |
| **Sub Roformer `189` / `190`** (standard / becruily HF) | **Subbanda en dominio temporal + RoFormer residual** | `189`: V full `19.46`/`35.98`, I full `29.99`/`47.61`, **L1Freq `41.46`/`41.90`**. `190`: **V full `25.37`/`30.54`, I full `37.65`/`40.72`**. | No expuesto (`UNKNOWN` si fijo al 50%) | Directo dual (`vocals`, `instrum`) | `1` | Estéreo estándar |
| **BS Roformer Multi (`63`)** | BS Roformer SW (6 stems) | Equilibrado multistem (`11.30` V, `17.50` I, `14.62` bass, `14.11` drums, `9.05` guitar, `7.83` piano, `8.71` other) | Sin selector | 6 stems individuales + `instrum` directo | `1` | Estéreo estándar |
| **MVSep Multichannel BS (`43`)** (`0,2,3,4`) | BS / MelBand / MelBand XL / BS 124b | Mismas familias sin opciones extra de fullness | Sin selector de overlap | Directo dual (`vocals`, `other`) | `1` en JSON, pero **noticia/descripción oficial afirma mantener Sample Rate y nº de canales originales** | **`add_opt2="0"` (`Per-Channel`)** vs `add_opt2="1"` (`Stereo Pairs`, default). *Único explícito Per-Channel.* |
| **Ensemble `26`** (`add_opt2="5"` o `"10"`, `add_opt1="1"`) | `5`: Mel+BS; `10`: BS 124b + Sub Roformer | Combinación + resultados intermedios de cada submodelo + `max_fft`, `min_fft` | No configurable | Consenso MVSEP + **stems intermedios individuales** + máscaras `max_fft`/`min_fft` | `1` | Estéreo estándar |
| **Preset `Instrumental (vocal subtraction)` (`preset_id=3`)** | Sustracción por inversión de polaridad (`M - vocals`) | Conserva fase y transitorios del Mix original fuera de la máscara vocal | Depende del algoritmo base del preset | **Instrumental por sustracción** | Depende del preset | Depende del algoritmo base |

### 2.1 Comparativa crítica: Instrumental directo vs. Instrumental por sustracción vs. Ensembles/Intermedios
`DOCUMENTED_FACT` + `INFERENCE`:
1. **Instrumental directo** (salidas `other`/`instrum` de BS Roformer, MelBand Roformer, BS PolarFormer, Sub Roformer):
   - *Ventaja:* Estimación independiente de `I` con máscara/espectrograma propio; evita transferir directamente errores de fase o cortes vocales hacia `I`.
   - *Riesgo:* En modelos con alto *bleedless*, suele sacrificar armónicos altos, colas de reverb o cuerpo del instrumental (*lower fullness*).
2. **Instrumental por sustracción (`I_sub = M − V`, `preset_id=3` en MVSEP y ecuación base `SDV = M − instrumental` / `SDI = M − vocal` en `SDV-SDI_SGM`):**
   - *Ventaja (`DOCUMENTED_FACT`, MVSEP):* Preserva la fase exacta de `M` y transitorios más limpios cuando `V` es exacto.
   - *Riesgo crítico para consensos (`INFERENCE` + Regla 11 de `Estado y continuidad.txt`):* `I_sub` **no es una estimación independiente** de `V` (su error es exactamente `−ε_V`). Si un consenso usa simultáneamente `V_k` y `M − V_k` como si fueran dos fuentes independientes, introduce **redundancia algebraica artificial** (`ρ = −1` / `1` sobre el error). Además, en modelos *noisy/high-fullness* vocal, todo el exceso que entró en `V` crea huecos espectrales en `I_sub`, mientras que en modelos conservadores el residuo vocal no capturado pasa íntegro a `I_sub`.
3. **Ensembles MVSEP y resultados intermedios (`sep_type=26`, `add_opt1="1"`):**
   - *Uso válido:* Obtener simultáneamente en una sola llamada los stems individuales de `BS Roformer 124b` y `Sub Roformer` (`add_opt2="10"`), o `Mel` y `BS` (`add_opt2="5"`), más las envolventes `max_fft`/`min_fft`.
   - *Riesgo:* Si se introduce el stem promediado del Ensemble *junto con* sus propios modelos constituyentes dentro de `SDV-SDI_SGM`, se produce **doble conteo y correlación espuria**. Y `max_fft`/`min_fft` (noticias MVSEP `2024-01-13`) filtran magnitudes extremas (*min_mag/max_mag*), por lo que **no deben tratarse como stems musicales naturales en promedios**, sino solo como cotas diagnósticas o guías auxiliares experimentales.

### 2.2 Formatos, frecuencia de muestreo y procesamiento estéreo (`Per-Channel` vs `Stereo Pairs`)
`DOCUMENTED_FACT` (`mvsep.com/en/full_api`, `mvsep.com/en`, `mvsep.com/en/news`):
- **Formatos de salida API (`output_format`):** `0` = mp3 320k, `1` = wav 16-bit, `2` = flac 16-bit, `3` = m4a, `4` = **wav 32-bit**, `5` = **flac 24-bit** (default API=`0`, obligatorio anularlo usando **`4` o `5`** para respetar no-degradación en `SDV-SDI_SGM`).
- **Remuestreo (`Resample (input is not 44.1 kHz)` en web):** `0` = downsample a 44.1 kHz y salida 44.1 kHz; `1` = downsample a 44.1 kHz y upsample a tasa original (sin reconstruir >22 kHz); `2` = *Keep original sample rate — no resampling* (*As Is*, con advertencia oficial de calidad impredecible si el modelo espera 44.1 kHz). **Brecha de API (`UNKNOWN`):** `full_api` documenta `sep_type`, `add_opt1..3`, `output_format`, pero **no documenta el parámetro `resample_choice` para `/api/separation/create`**. En consecuencia, para cumplir la prohibición de remuestreo automático de `SDV-SDI_SGM`, las entradas enviadas a MVSEP deben estar ya en **44.1 kHz nativo** (o usar `MVSep Multichannel BS`, donde MVSEP documenta conservación exacta de Sample Rate y canales).
- **Límite técnico gratuito (`Estado y continuidad.txt` §2):** 100 MB por archivo en MVSEP gratuito (relevante para WAV 32-bit estéreo largo; FLAC 24-bit `output_format=5` mantiene compresión sin pérdidas).
- **Procesamiento estéreo (`Per-Channel` vs `Stereo Pairs`):** En `MVSep Multichannel BS` (`sep_type=43`), `add_opt2="1"` (`Stereo Pairs`, default) agrupa canales en pares estéreo preservando pistas de paneo/imagen conjunta, mientras `add_opt2="0"` (`Per-Channel`) procesa cada canal de forma independiente sin mezclar información entre canales. En el resto de modelos (`40, 48, 123, 146, 63`), el servidor espera entrada estéreo emparejada y **no existe documentación oficial** que garantice independencia de pesos/tensores entre L y R (`UNKNOWN`); además, enviar archivos mono individuales podría activar duplicación mono→estéreo en el wrapper de inferencia (`UNKNOWN`).

---

## 3. Matriz de compatibilidad con los seis consensos y consideraciones de H1a, H1b, H2 y H3

### 3.1 Estado documental de los consensos e Investigación 6 en `SDV-SDI_SGM`
- **`DOCUMENTED_FACT` en `SDV-SDI_SGM` (`CONSENSUS_VALIDATION.md`, `REPORT.md`, `Estado y continuidad.txt`):**
  - Los motores auditados implementan `weighted_mean`/`mean`, `median`, `median_ri` (solo `v3`), `confidence_weighted_mean` (mediante acuerdo *leave-one-out* por elemento `c_k = 1 − mean_{j≠k}|m_k − m_j|`, piso `CONFIDENCE_WEIGHT_FLOOR = 1e-6`, exponente `β`), y órdenes `magnitudes_first`, `masks_first`, `hybrid_asymmetric` (solo `EVO`).
  - Se demostró que con **`K = 2`**, `weighted_mean`, `median` y `confidence_weighted_mean` **colapsan por identidad algebraica (9/9 configuraciones)**; con **`K ≥ 3`** aparecen diferencias de hasta `0.3333` ante *outliers*, mayoría degradada o inversión de polaridad, atenuándose al crecer `K` (`0.1429` en `K=7`).
  - En `hardened` y `EVO`, `magnitudes_first` anulaba `--consensus` (`max|Δ| = 0.0` exacto).
- **`UNKNOWN` respecto a Investigación 6 (`H1a`, `H1b`, `H2`, `H3`):**
  - En la inspección completa de `arielwilliam1986-source/SDV-SDI_SGM` (ramas `main` y `auditoria-6g1-propuesta`) y `SDV-SDI_SGM_CODERABBIT_LAB`, **no existen documentos titulados `Investigación 6` ni definiciones de `H1a`, `H1b`, `H2`, `H3` asociadas a los seis consensos** (en el contexto de este proyecto solo consta `H2` como etiqueta de ciclo de vida de recursos en `AT-01`, no de `Investigación 6`).
  - Por rigor estricto, **no se inventan ni infieren parámetros ocultos de `H1a/H1b/H2/H3`**; toda referencia a dichos requisitos se marca como **`UNKNOWN (fuente no disponible en repositorio público)`** y el análisis se alinea con las invariantes confirmadas del proyecto (`PER_CHANNEL_ONLY`, `44.1 kHz` exacto, prohibición de downmix mono, prohibición de pesos compartidos L/R, prohibición de normalidad/polaridad forzada y número variable `K` por método).

### 3.2 Matriz de compatibilidad por familia de consenso

| Familia de consenso (aprobada documentalmente) | Requisitos matemáticos / de señal | `K` mínimo / recomendado | Familias MVSEP más compatibles (`INFERENCE` / `RECOMMENDATION`) | Riesgos / incompatibilidades específicas | Dependencia de `H1a, H1b, H2, H3` (Inv. 6) |
|---|---|---|---|---|---|
| **1. Promedios y ponderaciones** (`mean`, `weighted_mean`, combinaciones lineales/complejas de magnitudes o máscaras) | Baja varianza de error entre guías, ausencia de *outliers* graves, calibración homogénea de escala y fase estable respecto a `M`. | Mínimo `K = 3` (evitar colapso `K=2`); recomendado **`K = 4`** con diversidad arquitectónica real. | Núcleo balanceado cross-arquitectura: `BS Roformer 124b (171 Std)` + `MelBand Roformer (4 u 11)` + `BS PolarFormer 124b (163 Std)` + `Sub Roformer (189)`. | **Alta sensibilidad a *outliers* y a variantes *noisy high-fullness*** (el bleed positivo se promedia linealmente dentro del consenso) y a guías altamente correlacionadas (`ρ≈0.95` de misma familia). | `UNKNOWN` (reglas específicas de ponderación o cotas de `H1a..H3` no disponibles en repo). |
| **2. Consensos robustos** (`median`, `median_ri`, medias recortadas/Huber, LOO `c_k` con corte estricto) | **`K` impar ≥ 3** (obligatorio para que la mediana difiera de la media y tolere fallos); independencia de modos de fallo para impedir "mayoría degradada". | Mínimo `K = 3` (tolera 1 outlier); recomendado **`K = 5` (impar)** (tolera hasta 2 outliers). | Base de 4 arquitecturas distintas (`BS 124b 171`, `Mel 11 o 4`, `PolarFormer 163`, `Sub 189`) + **1 quinto miembro de perfil complementario** (`BS HyperACE v2` o `BS 172 fullness duality` / `Mel 7/8`). | Si se meten 3 variantes casi idénticas de `MelBand` y 2 distintas, las 3 variantes correlacionadas dominan la mediana ("mayoría degradada"). **Prohibido mezclar `I_directo` con `I_sub`** como votos independientes. | `UNKNOWN` (umbrales de rechazo de outliers de `H1a..H3` no disponibles en repo). |
| **3. Consensos adaptativos y selección** (`confidence_weighted_mean`, gating por bin/banda, `hybrid_asymmetric`, selección local por acuerdo/SNR) | Guías con **especialización espectral/temporal complementaria** (una guía con alta *fullness* + una con alta *bleedless* + contexto largo + dominio subbanda) para que el selector elija localmente la mejor hipótesis sin pérdida de energía. | Mínimo `K = 3`; recomendado **`K = 5` o `6`**. | Base de 4 familias + pares especializados de trade-off: `BS 171` (Std + `Level 1 Fullness`), `BS 142/143` (`HyperACE v2`), `Mel 11` + `Mel 7` (SDV) / `Mel 6 o 8` (SDI), `PolarFormer 163` (Std + L1), `Sub 189/190`. | Si todas las guías tienen el mismo sesgo (todas conservadoras o todas ruidosas), la selección adaptativa no tiene dónde elegir. Requiere preservación exacta de nivel (`gain=1.0`, sin normalización). | `UNKNOWN` (criterios de activación adaptativa de `H1a..H3` no disponibles en repo). |
| **4. Consensos estadísticos y probabilísticos** (estimación de varianza/dispersión `std(masks)`, `conf = clip(1-2·dis, 0, 1)`, EM/MAP/ponderación inversa a varianza) | Supuesto de **baja correlación de error inter-modelo** entre estimadores; suficiente tamaño muestral `K` para estimar dispersión estable por bin T-F sin colapso de varianza. | Mínimo `K = 4`; recomendado **`K = 5` a `6`** de **arquitecturas realmente distintas**. | 1 representante estricto por familia matemática: `BS Roformer 124b (171)` + `MelBand Roformer (4 u 11)` + `BS PolarFormer 124b (163)` + `Sub Roformer (189)` + `BS Roformer Multi (63, instrum/vocals)` (+ `BS HyperACE v2` o `MVSep Multichannel BS 43 Per-Channel`). | **Fallo grave por pseudoreplicación:** usar varios checkpoints del mismo entrenamiento (ej. `BS 29 + 81 + 171`) infla artificialmente `conf` porque `dis → 0` donde comparten error sistemático. | `UNKNOWN` (supuestos probabilísticos concretos de `H1a..H3` no disponibles en repo). |
| **5. Fusiones específicas para audio** (`magnitudes_first`/`masks_first`/`median_ri`, fusión multibanda/subbanda, consistencia residual, `Reverb Removal`, `Karaoke` lead/back) | Diversidad de **representación tiempo-frecuencia** (bandas lineales 124b vs escala Mel vs subbanda temporal vs PoPE), coherencia de fase con `M` y separación de subcomponentes acústicos (reverb, coros/back vocals, stems instrumentales). | Variable por sub-regla: **`K = 4` a `7`** (4 base + 1 a 3 guías acústicas/estructurales). | `BS 124b (171)` + `MelBand (11/4)` + `PolarFormer (163)` + `Sub Roformer (189)` + **`BS Roformer Multi SW (63)`** (validación estructural 5 stems vs `instrum`) + **`MVSep Karaoke (49)`** (solo para SDI / desambiguación lead-back) + **`Reverb Removal (22)`** (solo flujos con reverb, según `Estado y continuidad.txt` §3). | **Incompatibilidad si se mezclan stems en distinto estado de reverberación** (`noreverb` con `wet` sin modelar `C/reverb` por separado — Regla 8 de `Estado y continuidad.txt`: *"No sumar el agregado C a sus propios subcomponentes"*). | `UNKNOWN` (`H1a..H3` podrían regir restricciones acústicas o de fase; no verificable sin Inv. 6). |
| **6. Consensos híbridos** (combinación en cascada o por regiones T-F: p.ej., robusto + adaptativo + fusión específica de audio, o `hybrid_asymmetric`) | Arquitectura modular escalonada: núcleo estable de baja correlación + especialistas de extremos *fullness/bleedless* + referencias estructurales (`Multi`/`Karaoke`), con **número variable de entradas por etapa**. | Mínimo `K = 5`; recomendado **`K = 6` a `7`** estructurados en capas (4 núcleo + 2–3 especialistas). | Núcleo común (`BS 124b 171`, `Mel 11`, `PolarFormer 163`, `Sub 189`) + Capa especialista por rama (ej. `BS 172 fullness duality`, `BS HyperACE v2`, `BS Multi 63` o `Multichannel BS 43 Per-Channel`). | Complejidad de calibración si cada sub-etapa asume la misma `K`; el diseño debe pasar subconjuntos tipados (`core`, `fullness_aug`, `structural`) en lugar de una lista plana indiferenciada. | `UNKNOWN` (`H1a..H3` probablemente definen acoplamientos híbridos o reglas de paso; pendiente de confirmación documental). |
# INFORME TÉCNICO DOCUMENTAL — BLOQUE 3/3
## Propuestas de entrada para SDV y SDI, estructura común/específica, limitaciones y recomendación final

---

## 4. Propuesta de entradas para SDV (rama vocal: `SDV = M − instrumental`)

> **Aclaración crítica de polaridad (`DOCUMENTED_FACT`, `Estado y continuidad.txt` §3):**  
> En `SDV-SDI_SGM`, **`SDV = M − instrumental`** extrae la señal **vocal** a partir del Mix original `M` utilizando **estimaciones/guías instrumentales (`G_I`)** (y en arquitecturas duales `[V, I]` tipo MQR, la precisión del componente instrumental gobierna directamente la preservación vocal al restar o enmascarar). Por ello, las entradas candidatas para `SDV` son **estimaciones instrumentales** optimizadas para **no arrastrar contenido vocal ni amputar armónicos vocales al restarse de `M`**.

### 4.1 Criterio de diseño para guías instrumentales hacia SDV
- Priorizar alto **Instrum Bleedless** (minimizar voz residual dentro de la guía instrumental, ya que cualquier voz en `G_I` se resta de `M` y mutila la intimidad/armónicos de `SDV`) equilibrado con **Instrum Fullness** controlado en especialistas para los consensos adaptativos/híbridos.
- **No mezclar** un stem `instrum` generado por sustracción (`preset_id=3`) junto con el `vocals` del mismo modelo como si fueran fuentes independientes.

### 4.2 Candidatos instrumentales propuestos para SDV (`RECOMMENDATION`)

| Nivel / Rol | Modelo MVSEP (`sep_type` / `add_opt1` / `add_opt2` / `add_opt3`) | Justificación técnica documental (`DOCUMENTED_FACT` + `INFERENCE`) | Consensos que alimenta |
|---|---|---|---|
| **Núcleo 1 (Lineal alta resolución)** | **BS Roformer `124 bands` (`40` / `add_opt1="171"` / `add_opt2="2"` / `add_opt3="0"`)** — stem `other` (Instrumental) | Máximo *Instrum Bleedless* (`49.85`) y *L1Freq* (`42.11`) documentados en familia BS Roformer standard; baja intrusión vocal en la guía instrumental. | Todos (1, 2, 3, 4, 5, 6) |
| **Núcleo 2 (Escala Mel equilibrada)** | **MelBand Roformer `becruily deux` (`48` / `add_opt1="11"`)** o **`ver 2024.10` (`48` / `add_opt1="4"`)**, `add_opt2="2"` — stem `other` | Representación perceptual en bandas Mel; aporta decorrelación espectral frente a BS Roformer lineal de 124 bandas. | Todos (1, 2, 3, 4, 5, 6) |
| **Núcleo 3 (Contexto largo PoPE)** | **BS PolarFormer `124 bands` (`123` / `add_opt1="163"`)** — stem `instrumental` estándar | Embeddings polares (PoPE) para ventanas largas; muy alto *Instrum Bleedless* (`49.06`) con menor sensibilidad a bordes de chunk en fraseos vocales largos. | Todos (1, 2, 3, 4, 5, 6) |
| **Núcleo 4 (Subbanda temporal)** | **Sub Roformer (`146` / `add_opt1="189"`)** — stem `instrum` | Descomposición en subbandas en dominio temporal + RoFormer residual; aporta diversidad tiempo-transitoria y *Instrum Bleedless* `47.61` / *L1Freq* `41.90`. | Todos (1, 2, 3, 4, 5, 6) |
| **Especialista A (Alta plenitud instrumental controlada)** | **BS Roformer `HyperACE v2 instrum` (`40` / `add_opt1="142"`)** o **`becruily high instrum fullness 124b` (`40` / `add_opt1="172"`)** o **`BS PolarFormer 163 fullness-level-1`** | Aporta mayor *Instrum Fullness* (`37.95` en `142`; `34.76` en `172`; `30.08` en `163-L1`). Permite que consensos adaptativos/híbridos recuperen cuerpo instrumental en pasajes sin voz sin contaminar el promedio global. | 2 (si `K=5`), 3, 5, 6 *(evitar en Promedios simples si sube bleed vocal)* |
| **Especialista B (Alta plenitud Mel — solo gating adaptativo)** | **MelBand Roformer `unwa Instrum v1e plus` (`48` / `9`)** o **`becruily instrum high fullness` (`48` / `7`)** | MVSEP advierte explícitamente *"Max instrum fullness, but noisy"*. Útil **únicamente** bajo ponderación por confianza/adaptativa o *benchmarking* de fronteras, **no** en promedios fijos. | 3, 6 *(opcional acotado)* |
| **Especialista C (Estructural multistem)** | **BS Roformer Multi SW (`63`)** — stem `instrum` directo o verificación contra suma `(bass+drums+guitar+piano+other)` | Permite verificar consistencia por instrumentos en fusiones de audio (5) e híbridos (6). | 4 (como alternativa estructural), 5, 6 |
| **Especialista D (L/R estricto por canal)** | **MVSep Multichannel BS (`43` / `add_opt1="4"` BS 124b o `"2"` MelBand / `add_opt2="0"` `Per-Channel`)** | **Imprescindible** como sonda/entrada de contraste para verificar la regla `PER_CHANNEL_ONLY` frente a versiones estéreo acopladas. | 4, 5, 6 (y auditoría `Per-Channel` de todo el pipeline) |
| **Auxiliar condicional (Reverb)** | **Reverb Removal (`22`, solo opciones Mel/BS Roformer `1..7, 9`)** | Solo para el protocolo específico `SDV1 = M − B` / `SDV2 = M − A + D` (`Estado y continuidad.txt` §3), nunca mezclado sin etiqueta en el consenso convencional. | 5, 6 (solo flujo Reverb) |

---

## 5. Propuesta de entradas para SDI (rama instrumental: `SDI = M − vocal`)

> **Aclaración crítica de polaridad (`DOCUMENTED_FACT`, `Estado y continuidad.txt` §3):**  
> En `SDV-SDI_SGM`, **`SDI = M − vocal`** construye la rama **instrumental** (entrada inmutable del Motor 2 posterior) restando **estimaciones vocales (`G_V`)** del Mix `M`. Un déficit de *Vocals Fullness* en `G_V` deja fantasmas de voz y sibilancias dentro de `SDI`; un exceso de bleed instrumental dentro de `G_V` perfora la caja, guitarras, pianos y ambiente de `SDI`.

### 5.1 Criterio de diseño para guías vocales hacia SDI
- El equilibrio crítico para `SDI` es **preservación de armónicos/aire vocal + colas de voz (`Vocals Fullness` y `L1Freq`)** con **bajo sangrado instrumental hacia la guía vocal (`Vocals Bleedless`)**, evitando que transitorios instrumentales (caja, hi-hat, ataques de guitarra/piano) se filtren en `G_V` y desaparezcan de `SDI`.
- En canciones con coros densos o *ad-libs*, los modelos de karaoke (`lead/back`) ayudan a distinguir si una textura armónica es respaldo vocal o sintetizador/cuerda.

### 5.2 Candidatos vocales propuestos para SDI (`RECOMMENDATION`)

| Nivel / Rol | Modelo MVSEP (`sep_type` / `add_opt1` / `add_opt2` / `add_opt3`) | Justificación técnica documental (`DOCUMENTED_FACT` + `INFERENCE`) | Consensos que alimenta |
|---|---|---|---|
| **Núcleo 1 (Lineal 124 bandas)** | **BS Roformer `124 bands` (`40` / `add_opt1="171"` / `add_opt2="2"` / `add_opt3="0"`)** — stem `vocals` | Alta limpieza vocal (*Vocals Bleedless* `39.18`, *L1Freq* `41.37`); protege transitorios instrumentales de `SDI` frente a sobre-extracción. | Todos (1, 2, 3, 4, 5, 6) |
| **Núcleo 2 (Escala Mel equilibrada)** | **MelBand Roformer `becruily deux` (`48` / `add_opt1="11"`)** o **`ver 2024.10` (`48` / `add_opt1="4"`)**, `add_opt2="2"` — stem `vocals` | Diversidad espectral en bandas Mel en la zona de formantes vocales; evita sesgo sistemático de partición lineal. | Todos (1, 2, 3, 4, 5, 6) |
| **Núcleo 3 (Contexto largo PoPE)** | **BS PolarFormer `124 bands` (`123` / `add_opt1="163"`)** — stem `vocals` estándar | Máximo *Vocals Bleedless* entre los 4 núcleos (`39.26`) con embeddings polares para notas sostenidas y vibratos largos. | Todos (1, 2, 3, 4, 5, 6) |
| **Núcleo 4 (Subbanda temporal)** | **Sub Roformer (`146` / `add_opt1="189"`)** — stem `vocals` | Mayor *Vocals L1Freq* (`41.46`) y *Vocals Fullness* (`19.46`) entre modelos base estándar, manteniendo subbanda temporal distinta a STFT puro. | Todos (1, 2, 3, 4, 5, 6) |
| **Especialista A (Plenitud vocal moderada/dual)** | **BS Roformer `HyperACE v2 vocals` (`40` / `143`)** o **`BS PolarFormer 163 vocals-fullness-level-1`** o **`BS 171` con `add_opt3="1"` (`Level 1`)** | Elevan *Vocals Fullness* (`19.07` en `143`, `20.94` en `163-L1`, `20.41` en `171-L1`) sin caer en degradación extrema de bleed (`32.37–36.12`), ayudando a capturar colas y respiración vocal en `SDI`. | 2 (`K=5`), 3, 5, 6 |
| **Especialista B (Alta plenitud vocal — solo adaptativo/híbrido)** | **Sub Roformer `high fullness` (`146` / `190`)** o **MelBand `unwa big beta v5e` (`48` / `6`)** / **`becruily vocals HF` (`48` / `8`)** | `190` alcanza *Vocals Fullness* `25.37` y *L1Freq* `41.93` (bleedless `30.54`). Permite recuperar residuos vocales suaves en regiones sin transitorios instrumentales cuando el consenso pondera/filtra desacuerdos. | 3, 6 *(excluir de Promedios simples)* |
| **Especialista C (Lead + Back vocals)** | **MVSep Karaoke (`49` / `add_opt1="8"` BS 124b MVSep Team o `"9"` becruily HF, `add_opt2="1"` Extract vocals first)** | Entrega `vocals-lead` + `vocals-back` por separado; útil en fusiones de audio (5) e híbridos (6) cuando coros armónicos confunden a los extractores binarios. *(Excluir `add_opt1="4"` SCNet).* | 5, 6 |
| **Especialista D (L/R estricto por canal)** | **MVSep Multichannel BS (`43` / `add_opt1="4"` o `"2"`, `add_opt2="0"` `Per-Channel`)** — stem `vocals` | Referencia obligatoria de extracción independiente canal por canal (`PER_CHANNEL_ONLY`) para el Motor 2 (preservación estéreo de `SDI`). | 4, 5, 6 (y auditoría `Per-Channel`) |
| **Auxiliar condicional (Reverb / DeEffect)** | **Reverb Removal (`22`, opts Roformer `1..7, 9`)** / **DeEffect vocals (`138`)** | Solo para el esquema `SDI1 = M − E` / `SDI2 = M − C − D` (`Estado y continuidad.txt` §3), separando explícitamente `D` (voz seca) y `C` (reverb) sin mezclarlos con guías *wet* en un mismo promedio. | 5, 6 (solo flujo Reverb) |
| **Solo referencia diagnóstica (NO input)** | **Clean Inverted Vocals (`140`: `179` Mel / `180` BS)** | **No alimentar al consenso SDI**: altera la señal residual tras inversión; usar únicamente como referencia de comparación en pruebas futuras si se evalúa limpieza post-inversión. | Ninguno (solo diagnóstico) |

---

## 6. Estructura común y configuraciones específicas

### 6.1 Diseño escalonado: Núcleo Común (`Core-4`) + Capas Específicas (`Variable K`)
No todos los consensos deben recibir ni los mismos stems ni la misma cantidad `K`:

1. **Capa Base Común (`Core-4`, `K = 4`):**
   - `BS Roformer 124 bands` (`sep_type=40`, `add_opt1="171"`, `add_opt2="2"`, `add_opt3="0"`)
   - `MelBand Roformer` (`sep_type=48`, `add_opt1="11"` `becruily deux` o `"4"` `ver 2024.10`, `add_opt2="2"`)
   - `BS PolarFormer 124 bands` (`sep_type=123`, `add_opt1="163"`) — salida estándar
   - `Sub Roformer` (`sep_type=146`, `add_opt1="189"`)
   - *Por qué esta estructura común:* Garantiza **4 fuentes distintas de diversidad matemática/acústica** en solo 4 ejecuciones: (a) split lineal de alta resolución (124b RoPE), (b) partición perceptual Mel, (c) embeddings polares de contexto largo (PoPE), y (d) subbandas en dominio temporal + residual. Evita el error crítico de apilar 4 variantes de `BS Roformer`.
   - *Nota de eficiencia API:* `Ensemble (sep_type=26, add_opt2="10", add_opt1="1")` genera en un único trabajo los intermedios de `BS Roformer 124 bands` y `Sub Roformer`; sin embargo, debe validarse antes que sus checkpoints intermedios coincidan con `171` y `189` y descartar el promedio del propio ensemble si se busca control total de consenso dentro de `SDV-SDI_SGM`.

2. **Configuraciones específicas por consenso (`K` variable):**
   - **Consenso 1 (Promedios y ponderaciones) → `K = 4` (`Core-4` puro):** No añadir variantes *noisy high-fullness* ni `Level 2/3` para evitar que el bleed aditivo degrade la media.
   - **Consenso 2 (Consensos robustos) → `K = 5` (impar):** `Core-4` + 1 especialista equilibrado de línea distinta (`HyperACE v2 instrum 142` en SDV; `HyperACE v2 vocals 143` o `BS PolarFormer 163 fullness-level-1` en SDI). Nunca `K=2` (colapso algebraico probado en `CONSENSUS_VALIDATION.md`) ni `K` par si la implementación no desempata asimétricamente.
   - **Consenso 3 (Adaptativos y selección) → `K = 5–6`:** `Core-4` + par de contraste *Fullness vs Bleedless* (`171 Level 1` / `142` / `Mel 7` en SDV; `163-L1` / `190` / `Mel 6 o 8` en SDI). Aquí la diversidad de sesgo *Fullness/Bleedless* es un activo, porque el algoritmo pondera o conmuta localmente por bin T-F.
   - **Consenso 4 (Estadísticos y probabilísticos) → `K = 5` (`Core-4` + `BS Roformer Multi 63` o `MVSep Multichannel BS 43 Per-Channel`):** Maximiza independencia estadística de residuos; prohíbe duplicar modelos hermanos del mismo árbol de pesos.
   - **Consenso 5 (Fusiones específicas para audio) → `K = 5–7`:** `Core-4` + `BS Roformer Multi SW (63)` (coherencia de 5 stems instrumentales) + condicionales de dominio: `MVSep Karaoke (49)` para `SDI` con coros, y `Reverb Removal (22)` únicamente bajo el modelo algebraico `SDV1/SDV2/SDI1/SDI2`.
   - **Consenso 6 (Híbridos) → `K = 6–7` en 3 sub-grupos tipados:** Sub-grupo estadístico/robusto (`Core-4` + `HyperACE v2`), sub-grupo de recuperación de cuerpo (`fullness-level-1` o `Sub Roformer 190`) y sub-grupo de verificación (`BS Multi 63` / `Multichannel BS 43 Per-Channel`).

3. **Invariante transversal de formato y canal (`DOCUMENTED_FACT` + `RECOMMENDATION`):**
   - Toda petición API debe forzar `output_format="5"` (FLAC 24-bit) o `"4"` (WAV 32-bit); prohibido default `0` (MP3).
   - Mix `M` en **44.1 kHz nativo** para impedir remuestreo oculto en MVSEP (`allow_resample=1`).
   - En el motor `SDV-SDI_SGM`: modo estricto `PER_CHANNEL_ONLY` (calcular `c_k`, `dis`, `conf`, máscaras y residuos independientemente sobre `L` y `R`, sin downmix mono ni pesos compartidos entre canales).

---

## 7. Limitaciones, incertidumbres y aspectos no verificables documentalmente

1. **Comportamiento interno L/R de los modelos estándar de MVSEP (`UNKNOWN`):**
   - Salvo `MVSep Multichannel BS` (`sep_type=43`, `add_opt2="0" Per-Channel`), MVSEP no documenta en `/api/app/algorithms`, `/en/full_api` ni `/en/news` si `BS Roformer (40)`, `MelBand (48)`, `BS PolarFormer (123)`, `Sub Roformer (146)` o `BS Multi (63)` mezclan información entre los canales L y R en sus capas de atención/convolución o si aceptan audio mono 1-canal sin duplicarlo internamente.
   - Asimismo, para `MVSep Multichannel BS` en modo `Per-Channel`, está documentado que procesa canales independientemente y preserva canales y Sample Rate, pero no está publicado si el *wrapper* aplica pesos idénticos congelados por canal o cómo resuelve los bordes de chunk por canal (`UNKNOWN`).
2. **Parámetro `resample_choice` en la API HTTP (`UNKNOWN`):**
   - El selector web `resample_choice` (`0, 1, 2`) aparece en `https://mvsep.com/en`, pero **no figura en la documentación oficial de `/api/separation/create`** (`https://mvsep.com/en/full_api`). Sin pruebas reales con archivos >44.1 kHz, no puede garantizarse documentalmente cómo procesa la API entradas distintas de 44.1 kHz cuando `allow_resample=1`.
3. **Submodelos exactos de variantes específicas de Ensembles y auxiliares (`UNKNOWN`):**
   - En `Ensemble (vocals, instrum)` (`sep_type=26`), `add_opt2="8"` (*High Vocal Fullness*) y `"9"` (*High Instrumental Fullness*) carecen de lista pública de submodelos en el catálogo; por fecha (`2025-06-29`) existe riesgo de contener `SCNet XL IHF`.
   - `Mega 53-stem Model` (`sep_type=126`), `DeNoise` (`47`) y `MVSep Choir` (`112`) no publican la arquitectura completa de todos sus submodelos.
   - En `sep_type=26` con `add_opt1="1"` (*Include intermediate results and max_fft, min_fft*), la documentación pública explica que `min_mag`/`max_mag` filtran sangrado, pero no detalla fase exacta, escalado ni correspondencia con cada modelo interno del conjunto `add_opt2="10"`.
4. **`Investigación 6` (`H1a, H1b, H2, H3`) y especificación exacta de los 6 consensos (`UNKNOWN`):**
   - No se hallaron archivos de `Investigación 6` ni definiciones de `H1a, H1b, H2, H3` en las ramas públicas inspeccionadas de `SDV-SDI_SGM` o `SDV-SDI_SGM_CODERABBIT_LAB`. Las restricciones de compatibilidad específicas derivadas de `H1a..H3` quedan abiertas hasta que dicha documentación esté disponible.
5. **Ausencia total de validación perceptual y con música real (`PENDING_EXPERIMENTAL_VALIDATION`):**
   - Los puntajes *SDR / Bleedless / Fullness / L1Freq* de MVSEP provienen de *Multisong* / *Synth* / *MUSDB18* externos y **no predicen** preservación tímbrica, intimidad vocal, imagen estéreo ni comportamiento tras `SDV = M − I` y `SDI = M − V` bajo los 6 consensos. Además, MVSEP limita usuarios gratuitos a 100 MB/archivo y modelos 124b (`171, 172` y Karaoke `8, 9`) a `5 free_daily` (o créditos para overlap `87.5%`).

---

## 8. Recomendación técnica final

1. **Adoptar la arquitectura de entradas escalonada (`Core-4` + especialistas por rama/consenso)** exclusivamente sobre familias Roformer verificadas (`BS Roformer 124b 171`, `MelBand Roformer 11/4`, `BS PolarFormer 124b 163`, `Sub Roformer 189`), manteniendo fuera **Demucs, MDX23C y SCNet** (incluidas todas las opciones contaminadas de `Ensemble 26`, `28`, `30`, `Multichannel 43:1`, `Karaoke 49:4`, `Reverb 22:0,8`, `Crowd 34:1,8,9`, `Male/Female 57:1`, `SATB 111:2`) y excluyendo `8/9` de `Ensemble 26` y `Mega 53-stem` por incertidumbre (`UNKNOWN`).
2. **Separar estrictamente las entradas por polaridad del proyecto:**
   - **SDV (`M − I`)** ← **guías instrumentales** encabezadas por el `Core-4` + especialistas de contención/cuerpo instrumental (`BS 142 HyperACE v2 instrum`, `BS 172 fullness duality`, `BS Multi 63` y `Multichannel BS 43 Per-Channel`), evitando guías vocales sustractivas como entradas independientes.
   - **SDI (`M − V`)** ← **guías vocales** encabezadas por el `Core-4` + especialistas de preservación vocal (`BS 143 HyperACE v2 vocals`, `PolarFormer 163-L1`, `Sub Roformer 190`, `Karaoke 49` lead/back), resguardando los transitorios de los instrumentos para el Motor 2.
3. **Imponer invariantes de pre-ingesta y canal:** Mix a **44.1 kHz** nativo, descarga en **FLAC 24-bit (`output_format=5`) o WAV 32-bit (`output_format=4`)**, y ejecución comparativa obligatoria con **`MVSep Multichannel BS` en `add_opt2="0"` (`Per-Channel`)** para auditar el impacto real de acoplamiento L/R antes de fijar entradas definitivas.
4. **Compuerta siguiente (aún no autorizada ni ejecutada — `C7: NOT_EXECUTED`):** Antes de diseñar o modificar el motor definitivo, (a) incorporar el texto de `Investigación 6 (H1a, H1b, H2, H3)` para verificar si impone cotas adicionales a las configuraciones aquí propuestas, y (b) ejecutar la validación experimental controlada (`S5 per_channel real`, calibración de `K` variable y evaluación auditiva sobre música real) conforme a la Fase 1B pendiente en `Estado y continuidad.txt`.

---

### Fuentes verificables principales
- Catálogo vivo oficial MVSEP: `https://mvsep.com/api/app/algorithms`
- Documentación API oficial MVSEP: `https://mvsep.com/en/full_api`
- Formulario web y selector de remuestreo/presets MVSEP: `https://mvsep.com/en`
- FAQ oficial MVSEP (*Fullness*, *Bleedless*, *Overlap*): `https://mvsep.com/en/faq`
- Noticias técnicas MVSEP (2024–2026: *PolarFormer*, *124 bands*, *Multichannel BS*, *DeReverb*, *Clean Inverted Vocals*, *intermediate results*): `https://mvsep.com/en/news`
- Quality Checker MVSEP (*Ensembles 2025.06*): `https://mvsep.com/quality_checker/entry/8479`, `https://mvsep.com/quality_checker/entry/8482`, `https://mvsep.com/quality_checker/entry/8483`
- Repositorio `SDV-SDI_SGM`:
  - `https://raw.githubusercontent.com/arielwilliam1986-source/SDV-SDI_SGM/main/Proyecto%20SDV-SDI_SGM%20%E2%80%94%20Estado%20y%20continuidad.txt`
  - `https://raw.githubusercontent.com/arielwilliam1986-source/SDV-SDI_SGM/main/SDV-SDI_FASE_1B_ENTREGA/CONSENSUS_VALIDATION.md`
  - `https://raw.githubusercontent.com/arielwilliam1986-source/SDV-SDI_SGM/main/SDV-SDI_FASE_1B_ENTREGA/REPORT.md`