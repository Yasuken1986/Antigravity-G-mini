# Fichas Técnicas Individuales: Consensos `C1`, `C2` y `C3`

**Documento parte de:** [`INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS.md`](./INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS.md) · **Secciones cubiertas (§16):** 10 (`C1`), 11 (`C2`) y 12 (`C3`).  
**Esquema aplicado:** 15 puntos obligatorios por ficha (§11.2), comparaciones específicas (§10) y alternativas comparadas (§11.3).

---

## 10. Ficha Individual `C1` — Investigación 1: Promedios y ponderaciones

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Combinar estimaciones homogéneas de una misma rama mediante promedios o combinaciones lineales convexas ($w_k \ge 0, \sum w_k = 1$) para reducir varianza de errores independientes cuando exista diversidad, fijando además las dos líneas base comparables obligatorias del proyecto: **Vía B** (media aritmética sobre `mask_stft` con `projected_real`) y **Vía A** (media aritmética directa en `waveform`, `avg_wave`) (`I1 §7.1, §8.2`; `C1-CR02 §M`).

### 2. Requisitos heredados de su investigación
- `[DOCUMENTED_FACT]` **Aprobación documental y estado:** Investigación 1 aprobada documentalmente el `2026-12-09`; piloto sintético cerrado con `34 PASS` en su alcance auditado (`ENC §7`; `C1-CR02 §A`). Audio real y calidad perceptual: `NOT_EXECUTED` / `NOT_EVALUATED`.
- `[DOCUMENTED_FACT]` **Infraestructura:** manifiesto variable (`mix_original`, `inst_estimates`, `voc_estimates`), SR idéntico al Mix, 2 canales L/R exactos, longitud $N$, finitud, control de silencio inesperado, SHA-256, prohibición de remuestreo, desplazamiento temporal y posprocesado (`I1 §6.1, §6.4`).
- `[DOCUMENTED_FACT]` **Variantes admitidas (`I1 §6.2`):** `arithmetic`, `static`, `frequency_bands` (curvas solapadas $\phi_b$), `time_smooth` (límite de variación entre tramas) y `time_frequency` (tensor o factorización provistos; la generación adaptativa o probabilística libre queda remitida a `I3`/`I4`).

### 3. Arquitectura candidata para `branch_sdv` (Instrumental $\to$ `SDV = Mix − Ŝ_inst`)
- `[RECOMMENDATION]` **Arquitectura Estándar Limpia (`Registered Free`, $K=4$, 2 familias):**
  - `BS Roformer 40:81` (`ver 2025.07`, sin tope `free_daily=5`) — alternativamente `40:171` (`124b`, sujeto a cuota `free_daily=5`).
  - `MelBand Roformer 48:4` (`ver 2024.10`, reemplaza limpiamente a `48:11`).
  - `BS PolarFormer 123:158` (`62 bands`, reemplaza limpiamente a `123:163`).
  - `SCNet 46:5` (`SCNet XL IHF`, CNN compresiva subbanda no-RoFormer).
- `[INFERENCE]` Sustituir el cuarto RoFormer puro (`Sub Roformer 146:189` del `Core-4` original) por `SCNet 46:5` conserva el `K=4` de `C1` pero rompe la homogeneidad 100 % RoFormer sin recurrir a modelos de *Fullness* ni de pago.

### 4. Arquitectura candidata para `branch_sdi` (Vocal $\to$ `SDI = Mix − Ŝ_voc`)
- `[RECOMMENDATION]` **Arquitectura Estándar Limpia (`Registered Free`, $K=4$, 2 familias, diferenciada de SDV):**
  - `BS Roformer 40:81` (o `40:171` si la cuota diaria lo permite).
  - `MelBand Roformer 48:4` (`ver 2024.10`).
  - `Sub Roformer 146:189` (`SDR vocals = 12.23`, `Vocals fullness = 19.46` para sostener timbre/cuerpo vocal en SDI sin tag *Fullness*).
  - `SCNet 46:5` (`SCNet XL IHF`) o `MDX23C 25:7` (`8K FFT v2`, si en escucha futura el `Vocals bleedless = 28.31` de `46:5` introdujera residuos en `SDI`).

### 5. Modelos y configuraciones exactos (verificados en MVSEP el `2026-12-14`)
- `[DOCUMENTED_FACT]`
  - `BS Roformer`: `sep_type=40`, `add_opt1="81"` (o `"171"` con `free_daily=5`), `add_opt2="2"` (Overlap 50%), `add_opt3="0"` (*Standard*).
  - `MelBand Roformer`: `sep_type=48`, `add_opt1="4"`, `add_opt2="2"` (Overlap 50%).
  - `BS PolarFormer`: `sep_type=123`, `add_opt1="158"`, `add_opt2="2"` (Overlap 50%).
  - `Sub Roformer`: `sep_type=146`, `add_opt1="189"`.
  - `SCNet`: `sep_type=46`, `add_opt1="5"` (`SCNet XL IHF`) o `"2"` (`SCNet XL`).
  - `MDX23C`: `sep_type=25`, `add_opt1="7"` (`8K FFT v2`).
  - Formato de salida API: `output_format="1"` (WAV 16-bit nominal en Registered Free; admitiendo `float32` si ocurre promoción automática por headroom según `MVSEP-2`).

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` En **`branch_sdv`**: clave `"other"` (etiqueta `"Other"` en `40, 48, 123:158, 46, 25`) e `"instrum"` (`"Instrumental"` en `146`, si se usa `Core-4` limpio). En **`branch_sdi`**: clave `"vocals"` (`"Vocals"`) en todos los modelos seleccionados.

### 7. Justificación de cada entrada
- `[INFERENCE]` **`40:81`/`171`:** ancla de mayor `Bleedless` estándar (`49.12`/`49.85` I y `38.24`/`39.18` V) para evitar sobre-sustracción de voz en `SDV` y *hollowing* en `SDI`.
- `[INFERENCE]` **`48:4`:** partición espectral en escala Mel en lugar de bandas lineales arbitrarias.
- `[INFERENCE]` **`123:158` (en SDV):** codificación polar orientada a contexto largo con `Instrum Bleedless = 47.27` sin los stems obligatorios de *Fullness* de `123:163`.
- `[INFERENCE]` **`146:189` (en SDI):** aporta el mayor `Vocals Fullness` estándar sin etiqueta de relleno (`19.46`, frente a `16.92` en `48:4`) y alto `Vocals SDR` (`12.23`), protegiendo cuerpo vocal en la resta de `SDI`.
- `[INFERENCE]` **`46:5` (o `25:7`):** única presencia en `C1` de arquitectura **no-RoFormer** (CNN compresiva / TFC-TDF-UNet) para evitar que el promedio aritmético colapse hacia el sesgo común de una sola familia.

### 8. Cardinalidad propuesta
- `[RECOMMENDATION]` **$K=4$ por rama** (mínimo contractual de consenso `I1`: $K \ge 2$; $K \ge 3$ sugerido para `frequency_bands`). $K=4$ permite ejecutar el Experimento A (`I1 §5.2`) y el Experimento B comparando `Core-4 limpio` (4 RoFormer) frente a `3 RoFormer + SCNet` y frente a inclusión de `Demucs4 27` (onda/espectro).

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]` Todas las salidas entran como WAV estéreo al motor. En **Vía B (`mask_stft`, `projected_real`)**, la extracción por proyección colineal sobre $X_c$ y recorte $[0,1]$ neutraliza cancelaciones directas de fase entre modelos, a costa de perder cuadratura y adoptar la fase del Mix (`C1-CR02 §E`). En **Vía A (`waveform` / `complex_stft`)**, se preserva la fase propia de los stems, pero diferencias de fase entre `SCNet`/`Demucs4` y `RoFormer` pueden atenuar agudos o transitorios (`I1 §3`).
- `[PENDING_EXPERIMENTAL_VALIDATION]` La compatibilidad de fase entre `40`, `48`, `123`, `146` y `46` bajo `avg_wave` no ha sido medida en audio real del proyecto.

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` `I1` procesa señales e iSTFT por separado en L y R sin downmix, pero impone $w_{k,L}=w_{k,R}$ en el mismo punto de evaluación (`C1-CR02 §G`). `[UNKNOWN]` Se desconoce si los checkpoints MVSEP (`40, 48, 123, 146, 46`) procesan L/R independientemente dentro del modelo remoto.

### 11. Diversidad y redundancia
- `[DOCUMENTED_FACT]` Con la sustitución propuesta (`SCNet 46:5`), `C1` alcanza **2 familias arquitectónicas documentadas** (RoFormer + CNN compresiva), frente a **1 sola familia** del `Core-4` original. `[UNKNOWN]` La correlación estadística real de errores permanece sin medir.
- `[INFERENCE]` En un promedio aritmético (`w_k = 1/K = 0.25`), si 3 modelos son RoFormer y 1 es CNN, los RoFormer siguen controlando el **75 % del peso**, por lo que en `static` o `frequency_bands` podría estudiarse agrupar pesos por familia si la calibración futura lo justifica (`I1 §7.1`).

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Dilución de respiraciones, consonantes y colas minoritarias al promediar (`C1-CR02 §N`); filtrado peine en `avg_wave` por desfase entre arquitecturas distintas; coloración/inconsistencia STFT en `mask_stft`; sobreponderación de errores comunes de RoFormer; ringing si se usan pesos abruptos por banda (`frequency_bands`).

### 13. Alternativas descartadas o comparadas (§10 C1 & §11.3)
- **Alternativa más sencilla:** $K=2$ o $K=3$ (`BS 40:81` + `MelBand 48:4` + `SCNet 46:5`), que reduce coste de cuota MVSEP manteniendo 2 familias (`[RECOMMENDATION]`).
- **Alternativa histórica (`Core-4` de `MVSEP-0`):** `40:171` + `48:11` + `123:163` + `146:189` — **descartada en versión literal** por incluir `48:11` (*noisy fullness*) y `123:163` (*fullness-level-1* obligatorio); su versión saneada (`40:171` + `48:4` + `123:158` + `146:189`) sigue siendo válida como **referencia homogénea RoFormer** para el Experimento B de `I1` (`[RECOMMENDATION]`).
- **Alternativa con modelo de onda (`I1 Exp. B`):** sustituir un RoFormer por `Demucs4 Vocals 2023 (27)` para medir el impacto específico de una arquitectura híbrida temporal-espectral en `avg_wave` vs `mask_stft` (`[RECOMMENDATION]`).

### 14. Información pendiente
- `[UNKNOWN]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Calibración de pesos para `static`, curvas $\phi_b(f)$ y matriz $[\alpha_{k,b}]$ para `frequency_bands`, comportamiento real de fase en `avg_wave` entre `RoFormer` y `SCNet`/`Demucs4`, y evaluación auditiva frente a `SDV`/`SDI`.

### 15. Recomendación final de Antigravity (propuesta)
- `[RECOMMENDATION]` **No mantener `Core-4` literal** (`48:11` y `123:163` infringen `MVSEP-1`), y **recomendar para `C1` un conjunto base $K=4$ diversificado sin *Fullness*** (`40:81` o `171`, `48:4`, `123:158` en SDV / `146:189` en SDI, + `SCNet 46:5`), conservando `Core-4 limpio` (4 RoFormer) y la inclusión de `Demucs4 27` como comparadores controlados del Experimento B de `I1`.

---

## 11. Ficha Individual `C2` — Investigación 2: Consensos robustos

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Reducir la influencia de estimaciones atípicas o discrepantes mediante estimadores robustos (mediana, mediana geométrica, medias recortadas/winsorizadas, Huber IRLS y Tukey biweight IRLS) manteniendo intactas las líneas base `C1` (`avg_wave` y media aritmética en `projected_real`) y protegiendo detalles minoritarios legítimos frente a la tiranía estadística de la mayoría (`I2 §1–4`; `C2-v04 §1, §10.1`).

### 2. Requisitos heredados de su investigación
- `[DOCUMENTED_FACT]` **Discrepancia documental de estado (`CR-01.2 D-01`):** el índice oficial (`IDX`) marca `I2` como *aprobada documentalmente*, pero el texto propio de `I2` conserva *"en investigación"* / cierre pendiente. Esta ficha registra `D-01` sin resolverla unilateralmente. `C2 v0.4` consta aprobado por el propietario como diseño de referencia (`ENC §7`) con múltiples reservas abiertas (`D-03`, `D-04`, `D-08`, Weiszfeld, desempate Tukey).
- `[DOCUMENTED_FACT]` **Cardinalidad contractual (`I2 §2.1, §6.1`):** **`K = 2` rechazado** (no constituye consenso robusto). Mediana, mediana geométrica, Huber y Tukey requieren **`K >= 3`** (Tukey recomendado **`K >= 4`**). Recorte/winsorización requieren $K \ge 3$ y núcleo $K - p_{low} - p_{high} \ge 2$ (con recorte bilateral unitario $p_{low}=p_{high}=1$, mínimo **`K >= 4`**).
- `[DOCUMENTED_FACT]` **Homogeneidad (`target_scope`):** `instrumental_full` en `branch_sdv`; `full_vocal_with_reverb` en `branch_sdi`. Prohibido mezclar `Karaoke` o `De-Reverb` con estimaciones completas (`C2-v04 §2.2`).

### 3. Arquitectura candidata para `branch_sdv` (Instrumental $\to$ `SDV`)
- **Carril A — `[RECOMMENDATION]` Arquitectura Limpia Diversificada (`Registered Free`, sin *Fullness*, $K=5$, 3 familias):**
  1. `BS Roformer 40:81` (o `40:171` sujeto a cuota `5/día`) — familia `BS-RoFormer` (máx. `Bleedless`).
  2. `MelBand Roformer 48:4` (`ver 2024.10`) — familia `Mel-Band RoFormer`.
  3. `BS PolarFormer 123:158` (`62b`) — familia `PolarFormer` (contexto largo).
  4. `SCNet 46:5` (`SCNet XL IHF`) — familia `CNN compresiva` (no-RoFormer).
  5. `MDX23C 25:7` (`8K FFT v2`) — familia `TFC-TDF-UNet` (no-RoFormer).
- **Carril B — `[DOCUMENTED_FACT]` Arquitectura Histórica `Core-5` (`C2 v0.4 §3.2`, sujeta a ratificación o sustitución por Will):**
  - `40:171` + `48:(11 o 4)` + `123:163` + `146:189` + `40:142` (`HyperACE v2 instrum`).

### 4. Arquitectura candidata para `branch_sdi` (Vocal $\to$ `SDI`)
- **Carril A — `[RECOMMENDATION]` Arquitectura Limpia Diversificada (`Registered Free`, sin *Fullness*, $K=5$, 3 familias):**
  1. `BS Roformer 40:81` (o `40:171`).
  2. `MelBand Roformer 48:4` (`ver 2024.10`).
  3. `Sub Roformer 146:189` (sustituye `123:158` en SDI por mayor `Vocals Fullness` estándar `19.46` y `Vocals SDR 12.23`).
  4. `SCNet 46:5` (`SCNet XL IHF`).
  5. `MDX23C 25:7` (`8K FFT v2`).
- **Carril B — `[DOCUMENTED_FACT]` Arquitectura Histórica `Core-5` (`C2 v0.4 §3.2`):**
  - `40:171` + `48:(11 o 4)` + `123:163` + `146:189` + `40:143` (`HyperACE v2 vocals`).

### 5. Modelos y configuraciones exactos (`Carril A` recomendado)
- `[DOCUMENTED_FACT]`
  - `40:81` (o `40:171`) con `add_opt2="2", add_opt3="0"`.
  - `48:4` con `add_opt2="2"`.
  - `123:158` (solo SDV) con `add_opt2="2"`.
  - `146:189` (solo SDI).
  - `46:5` (`SCNet XL IHF`) y `25:7` (`MDX23C 8K FFT v2`).

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` En **`branch_sdv`**: `"other"` en todos los miembros del Carril A (`40, 48, 123:158, 46, 25`). En **`branch_sdi`**: `"vocals"` en todos los miembros. Homogeneidad `instrumental_full` / `full_vocal_with_reverb` verificada por alcance de modelo.

### 7. Justificación de cada entrada y crítica técnica de `Core-5` (`§10 C2` y `§14 P3`)
- `[INFERENCE]` **Por qué `Core-5` de `C2 v0.4` presenta un problema estructural doble frente a `I2` y `MVSEP-1`:**
  1. **Homogeneidad familiar (5/5 RoFormer):** En `Core-5`, las 5 entradas (`171`, `4/11`, `163`, `189`, `142/143`) pertenecen a RoFormer. Si 4 RoFormer estándar subestiman una cola vocal sutil y solo 1 la preserva, la mediana, el recorte o Tukey (`w_T = 0`) expulsarán ese detalle minoritario (`C2-R08` / `AP-3`). A la inversa, cuando `142` diverge hacia arriba en energía instrumental por su `Instrum Fullness = 37.95` (y `Bleedless = 37.97`), un estimador robusto (mediana o Huber) tenderá justamente a **rechazar o atenuar** la 5.ª entrada por alejarse del bloque de los otros 4 modelos RoFormer, anulando el propósito de haberla añadido o, peor aún, arrastrando el sesgo si `48:11` y `163` también empujan hacia *Fullness* (`[INFERENCE]`).
  2. **Violación de `MVSEP-1`:** `123:163` emite `fullness-level-1`, `48:11` es *"Max fullness, but noisy"*, y `40:142` tiene `Instrum fullness = 37.95` superior a modelos explícitamente etiquetados como `high fullness` (`40:85`, `40:172`).
- `[INFERENCE]` **Ventaja del Carril A ($K=5$ con 3 familias):** Al combinar 3 subfamilias RoFormer + `SCNet` + `MDX23C`: (a) se cumple el requisito de diversidad de perfiles de error (`§10 C2`), (b) si `SCNet` o `MDX23C` generan un pico aislado de bleed (`Vocals Bleedless = 28.31`), **Huber IRLS** o **mediana** pueden atenuarlo sin destruir el consenso, y (c) con $K=5$ la mediana tiene punto de ruptura de 2 outliers (frente a solo 1 en $K=4$) y `trimmed`/`winsorized` con $p_{low}=p_{high}=1$ conservan núcleo de tamaño $3 \ge 2$.

### 8. Cardinalidad propuesta
- `[RECOMMENDATION]` **$K=5$ en ambas ramas** para las pruebas completas de `C2` (incluyendo Tukey y recorte bilateral $p=1$), conservando subconjuntos comparativos trazables de **$K=3$** (`40:81` + `46:5` + `25:7`, 3 familias puras) y **$K=4$** (+ `48:4`) para aislar el efecto de $K$ manteniendo el método fijo (`C2-v04 §3.5`).

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]`
  - `mask_stft` (`projected_real` y `magnitude_ratio`): admite todos los estimadores escalares de `I2` (mediana, recortada, winsorizada, Huber IRLS, Tukey IRLS).
  - `complex_stft`: admite `geometric_median` (Weiszfeld regularizado con $\varepsilon_w > 0$) y `huber_complex` (escala en amplitud espectral); **`tukey_complex` permanece `NO CONFIRMADO` (`CR-01.2 D-03`)**; prohibidas medianas marginales independientes de Re e Im (`C2-v04 §4.1`).
  - `waveform`: **únicamente `median_wave`** bajo coherencia temporal y de polaridad acreditada.

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` Se recomienda iniciar con **`independent_lr`** (propuesta de Cris en `C2-v04 §6.1`) frente a `joint_lr_distance` (que comparte peso escalar IRLS usando `silent_channel_ratio` $\gamma_c$, manteniendo audio L/R separado y con piso absoluto de silencio pendiente de definir). `[UNKNOWN]` Independencia L/R interna de los modelos en MVSEP.

### 11. Diversidad y redundancia
- `[DOCUMENTED_FACT]` Carril A integra **3 arquitecturas distintas** (RoFormer, SCNet CNN, MDX23C TFC-TDF-UNet), reduciendo el riesgo de bloque monolítico RoFormer (`Core-5` solo tenía 1 arquitectura). `[UNKNOWN]` Correlación estadística real de errores sin referencia.

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Supresión de detalles minoritarios legítimos tratados como outliers (`C2-R08`: respiraciones, consonantes, sibilancias, colas); degeneración con `MAD=0` en $K=3$ (`AP-3`); pérdida de optimalidad global en Tukey no convexo y falta de regla de desempate (`C2-v04 §9.5`); fallo de acoplamiento en `joint_lr_distance` si un canal tiene detalle asimétrico; exceso de bleed si se mantuviera `40:142` o `48:11`.

### 13. Alternativas descartadas o comparadas (§11.3)
- **Alternativa más sencilla ($K=3$ trifamiliar puro):** `BS 40:81` + `SCNet 46:5` + `MDX23C 25:7` — máxima diversidad por modelo añadido (1 por familia), válido para mediana/Huber, aunque más sensible a `MAD=0` y sin margen para recorte bilateral $p=1$ (`[RECOMMENDATION]`).
- **Alternativa especializada condicionada (`Core-5` de `C2 v0.4`):** solo si Will decide conservar `Core-5` explícitamente como contraste controlado de *Fullness*; **debe descartarse `48:11` en favor de `48:4`** dentro de esa propia decisión (`C2 v0.4` dejó la elección `11` vs `4` abierta) y reevaluar `123:163` vs `123:158` (`[RECOMMENDATION]`).
- **Descartados:** `BS 40:85`, `40:172`, `Sub 146:190`, `SCNet 46:3/4/6`, `Karaoke 49`, `Reverb Removal 22`, `Ensembles 26/28/30`, `Tukey complejo` (`D-03` no confirmado).

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Decisión de Will sobre sustituir `Core-5` por Carril A limpio (y resolución definitiva `48:4` vs `11`, `163` vs `158`, `142/143`); resolución de `D-01`, `D-03`, `D-08`; regla de desempate Tukey, parada conjunta, piso absoluto de silencio, $\sigma_{\min}$, $\alpha_{\min}$, $\delta$ Huber, $c_T$ Tukey, rol exacto de $\pi_k$ en Weiszfeld y validación auditiva eliminatoria (`C2-v04 §10.1`).

### 15. Recomendación final de Antigravity (propuesta)
- `[RECOMMENDATION]` Adoptar para `C2` el **Carril A limpio ($K=5$: 3 RoFormer + `SCNet 46:5` + `MDX23C 25:7`)** con `independent_lr` inicial, contraste en `K=3` trifamiliar puro (`40:81`, `46:5`, `25:7`) y `K=4`, manteniendo `Core-5` (`C2 v0.4`) únicamente si Will autoriza explícitamente el carril con `HyperACE v2` (excluyendo en cualquier caso `48:11` y `123:163` si rige `MVSEP-1`).

---

## 12. Ficha Individual `C3` — Investigación 3: Consensos adaptativos y selección

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Adaptar pesos o seleccionar estimaciones localmente en tiempo y subbandas ($w_{k,c}(t,b)$ o $\hat{k}_c(m,b)$) a partir de descriptores de solo lectura del Mix Original ($p_{\text{perc}}$, $a_{\text{voc}}$) y penalizaciones intrínsecas ($e^{\text{proj}}, e^{\text{quad}}, e^{\text{sil}}, e^{\text{decay}}$), buscando aprovechar especializaciones locales sin asumir que el modelo más cercano al promedio es el mejor (`I3 §1–3`; `C3-v02 §1, §5`).

### 2. Requisitos heredados de su investigación
- `[DOCUMENTED_FACT]` **Estado:** Investigación 3 aprobada documentalmente (`2026-12-09`); piloto sintético cerrado con `56 PASS` acumulados y `1 FAIL` histórico de metadatos RIFF (`D06`, muestras idénticas); diseño `C3 v0.2` en revisión independiente (`C3-v02 §19–20`).
- `[DOCUMENTED_FACT]` **Cardinalidad contractual (`I3 §6.1`):** **`K >= 2`** entradas acreditadas mínimo (para `K=2` requiere acreditar complementariedad exacta del par en política piloto `V3.1`); **`K >= 3`** permite DES con subconjunto $M < K$ (con discrepancia `D-11`: `§2.1` $M < K$ vs `§6.2` `1 <= des_top_m <= K`).
- `[DOCUMENTED_FACT]` **Acreditación estricta (`I3 §6.1` / `C3-v02 §8`):** `target_scope` compatible, vínculo por `source_mix_sha256` (o sesión común solo si hash ausente), `offset=0`, `trim=0`, `lag=0`, `declared_polarity_inverted=false`.
- `[DOCUMENTED_FACT]` **Variantes admitidas (`I3 §3.3`):** (1) Mix-Driven Soft Gating (referencia inicial de Cris), (2) DES por margen / Top-M, (3) Viterbi / Histéresis por macrosegmentos, (4) Vocal-Presence Adaptive Gate (`kappa_min=1` en consenso puro; `kappa_min<1` separado como atenuación de resta en SDI). Variante 5 (predictores de habla tipo NISQA/SRMR o `argmax` por bin sin regularizar) **desaconsejada/excluida** (`CR-01.2 A-03`).

### 3. Arquitectura candidata para `branch_sdv` (Instrumental $\to$ `SDV`)
- `[RECOMMENDATION]` **Escenario recomendado (`K = 4`, 3 familias reales para diferenciación de regímenes):**
  1. `BS Roformer 40:171` (`124b Std`, `free_daily=5`) o `40:81` — perfil **alta limpieza / `Bleedless` vocal+instrum** (ideal para pasajes vocales densos donde proteger aire/voz en SDV).
  2. `MelBand Roformer 48:4` (`ver 2024.10`) — perfil **equilibrado en banda media/mel**.
  3. `SCNet 46:5` (`SCNet XL IHF`) — perfil **arquitectura convolucional compresiva** (comportamiento distinto en transitorios/densidad, a validar por `model_profiles`).
  4. `MDX23C 25:7` (`8K FFT v2`, ventana `8K`) — perfil **TFC-TDF multi-resolución** de resolución temporal-espectral diferenciada.

### 4. Arquitectura candidata para `branch_sdi` (Vocal $\to$ `SDI`)
- `[RECOMMENDATION]` **Escenario recomendado (`K = 4`, 3 familias reales):**
  1. `BS Roformer 40:171` (o `40:81`) — ancla **alto `Vocals Bleedless` (`39.18`/`38.24`)** para evitar *hollowing* en pasajes instrumentales o baja actividad vocal (`SDI`).
  2. `Sub Roformer 146:189` — ancla **mayor `Vocals Fullness` estándar (`19.46`) sin etiqueta Fullness**, candidato natural en regiones de voz plena/reverberante para evitar fantasmas vocales en `SDI`.
  3. `SCNet 46:5` (`SCNet XL IHF`) — diversidad CNN subbanda.
  4. `MDX23C 25:7` (`8K FFT v2`) — diversidad TFC-TDF-UNet.

### 5. Modelos y configuraciones exactos
- `[DOCUMENTED_FACT]` `40:171` (o `81`) `add_opt2="2", add_opt3="0"`; `48:4` `add_opt2="2"` (SDV); `146:189` (SDI); `46:5`; `25:7`. Todos verificados en `algorithms.json` el `2026-12-14` como `Registered Free` estándar sin stems *Fullness*.

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` **`branch_sdv`**: `"other"` (`40, 48, 46, 25`). **`branch_sdi`**: `"vocals"` (`40, 146, 46, 25`).

### 7. Justificación de cada entrada y comparación de escenarios `§10 C3` / `§14 P4–P5`
En cumplimiento estricto de `§10 C3`, se evalúan las cuatro posibilidades conceptuales para `C3`:

| Escenario conceptual (`§10 C3`) | Composición concreta | Valor para selector adaptativo (`C3`) | Veredicto documental |
| :--- | :--- | :--- | :--- |
| **1. `Core-4` sin especialista** | `40:171 + 48:4 + 123:158 + 146:189` ($K=4$, todo RoFormer) | Baja diversidad estructural entre candidatos: los perfiles de régimen pueden resultar casi colineales (`[INFERENCE]`). | `NO RECOMENDADO POR AHORA` frente a incluir al menos `SCNet`/`MDX23C`. |
| **2. `Core-4` + especialista moderado** | `Core-4 limpio` + `SCNet 46:5` ($K=5$) | Añade 1 familia distinta, pero mantiene 4 RoFormer redundantes (`80%` del conjunto) y carga la cuota `free_daily=5` (`[INFERENCE]`). | `CANDIDATO VÁLIDO` como contraste $K=5$ si se desea preservar comparación directa con `Core-4`. |
| **3. `Core-4` + especialista de *Fullness* controlado** | `Core-4` + `HyperACE v2 (142/143)` o `Mel 7` (`C3 v0.1 §7.2`) | Alto contraste teórico (`142` `I-Full=37.95` vs `171` `I-Bleed=49.85`), pero **choca con `MVSEP-1`**; `Mel 7/6/8` están marcados *"Max fullness, but noisy"* (`[DOCUMENTED_FACT]`); además `C3` aún carece de `model_profiles` calibrados para garantizar que $e^{sil}$/$\alpha_{pen}$ contengan el bleed de `142` (`[INFERENCE]`). | `NO RECOMENDADO POR AHORA` en base estándar; mantener fuera por defecto y solo como experimento aislado futuro si Will levanta `MVSEP-1`. |
| **4. Arquitectura más pequeña y diversa ($K=3$ o $K=4$)** | **$K=4$** (`40:81/171`, `48:4`/`146:189`, `46:5`, `25:7`) o **$K=3$** (`40:81`, `146:189`/`48:4`, `46:5`) | **¿Necesita `C3` $K=5$? NO (`[DOCUMENTED_FACT]` + `[INFERENCE]`).** `I3` opera desde $K=2$ y DES desde $K=3$. Con $K=3$ o $K=4$ de 2–3 familias distintas se obtiene más diversidad real que con $K=5$ homogéneo, menor riesgo de redundancia en el prior $\pi$ y menor consumo de cuota gratuita MVSEP. | **`RECOMMENDATION` PRINCIPAL ($K=4$ trifamiliar; $K=3$ mínima viable DES).** |

### 8. Cardinalidad propuesta
- `[RECOMMENDATION]` **$K=4$ por rama** (y validez demostrada de **$K=3$** como alternativa ligera compatible incluso con DES `M=2 < K=3`). No forzar $K=5$ ni $K=6$ sin un sexto perfil acústico genuinamente distinto y compatible (`C3-v02 §6.3`).

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]`
  - **Referencia inicial:** `mask_stft` con `projected_real` (señalada por `I3 §5.3` para el Experimento C1).
  - **Comparativa:** `complex_stft` (con acreditación estricta) y `magnitude_ratio`.
  - **`waveform`:** restringida exclusivamente a **Variante 3 (Viterbi/Histéresis en banda completa `B=1`)** con crossfade coseno alzado y verificación local de correlación de fase entre stems (`I3 §6.3`). Prohibidos los pesos suaves rápidos muestra a muestra (`AP-4`).

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` Referencia contractual obligatoria: **`independent_lr_gating`** (descriptores, puntajes, suavizado, fallbacks y pesos independientes en L y R). `shared_read_only_regime` permanece estrictamente experimental y no es equivalente (`C3-v02 §4.3`).

### 11. Diversidad y redundancia
- `[INFERENCE]` En `C3`, la diversidad útil depende tanto de los modelos elegidos como de la **calibración de `model_profiles`** (afinidades por banda y régimen transitorio/armónico/vocal). Si `model_profiles` se deja ausente ($\Phi=0$), el gating depende únicamente de las penalizaciones heurísticas ($e^{proj}, e^{quad}, e^{sil}, e^{decay}$) y del prior $\pi_k$.

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Falsos positivos/negativos del detector heurístico de actividad vocal (confusión de instrumentos melódicos con voz o pérdida de respiraciones/colas en `SDI`/`SDV`); `zipper noise` / `musical noise` si el suavizado (`temporal_ema`, `band_smooth_radius`) es insuficiente; cancelación de fase en transiciones de Viterbi/Histéresis en `waveform`; penalización errónea de un detalle minoritario por $e^{proj}$ en bins de baja energía (`C3-v02 §17`).

### 13. Alternativas descartadas o comparadas (§11.3)
- **Alternativa más sencilla (`K=3`):** `40:81` + `48:4` (SDV) / `146:189` (SDI) + `46:5` — suficiente para Soft Gating y DES `M=2`, sin consumo excesivo de cuota (`[RECOMMENDATION]`).
- **Alternativa especializada condicionada (`K=5`):** añadir `40:142` (SDV) / `40:143` (SDI) o `Sub 146:189` (SDV) solo en experimento controlado separado para contrastar si el gating `C3` logra contener el bleed de `142` (`[RECOMMENDATION]`).
- **Descartados (`MVSEP-1` / `I3 §3.3`):** `Mel 48:6, 7, 8, 11`, `Sub 146:190`, `PolarFormer 123:163`, `BS 40:172, 85`, `Karaoke 49`, `Reverb Removal 22`, y la Variante 5 (NISQA/SRMR/`argmax` sin regularizar).

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Definición de subbandas $B$, construcción empírica de `model_profiles`, resolución de `D-11` (`M_top = K` vs `< K`), calibración de $\alpha_{reg}, \alpha_{pen}, \beta$, suavizado causal vs bidireccional, umbrales `kappa_min`, y validación auditiva A/B frente a `C1` y `C2`.

### 15. Recomendación final de Antigravity (propuesta)
- `[RECOMMENDATION]` Implementar inicialmente **`C3` Variante 1 (`Mix-Driven Soft Gating`)** en `mask_stft` (`projected_real`) con `independent_lr_gating`, `kappa_min=1`, y un conjunto **$K=4$ limpio y diverso (`40:81/171`, `48:4`/`146:189`, `46:5`, `25:7`)** (o $K=3$ mínimo), dejando cualquier especialista con *Fullness* (`142/143`) fuera de la base hasta probar en experimento controlado que $\alpha_{pen}$ y $e^{sil}$ evitan el bleed.
