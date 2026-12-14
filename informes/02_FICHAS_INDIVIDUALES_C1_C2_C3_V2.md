# Fichas Técnicas Individuales: Consensos `C1`, `C2` y `C3` — Versión 2 Revisada

**Documento parte de:** [`INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS_V2.md`](./INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS_V2.md) · **Secciones cubiertas:** 10 (`C1`), 11 (`C2`) y 12 (`C3`).  
**Esquema aplicado:** 15 puntos obligatorios por ficha, trazabilidad estricta de `OWNER_DECISION` frente a `RECOMMENDATION`, y contabilidad real de ejecuciones MVSEP.

---

## 10. Ficha Individual `C1` — Investigación 1: Promedios y ponderaciones

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Combinar estimaciones homogéneas de una misma rama mediante media aritmética o combinación lineal convexa ($w_k \ge 0, \sum w_k = 1$) fijando las dos referencias base comparables obligatorias del proyecto: **Vía B** (media aritmética sobre `mask_stft` con `projected_real`) y **Vía A** (media aritmética directa en `waveform`, `avg_wave`) (`I1 §7.1, §8.2`; `C1-CR02 §M`).

### 2. Requisitos heredados y estado real de aprobación
- `[DOCUMENTED_FACT]` + `[OWNER_DECISION]` **Estado vigente:** Investigación 1 aprobada documentalmente (`9025a4e9...`); **diseño documental `C1` (`C1-CR02`) aprobado (`OWNER_DECISION`)**; **validación sintética cerrada con `34 PASS`** en su alcance auditado (`C1-CR02 §A`). Integración en motor de producción, MVSEP real y evaluación perceptual con música real: **`NOT_EXECUTED`** / **`NOT_EVALUATED`**. No se reabre `C1` por motivos cosméticos.
- `[DOCUMENTED_FACT]` **Requisitos de infraestructura (`I1 §6.1, §6.4`):** manifiesto variable (`mix_original`, `inst_estimates`, `voc_estimates`), SR idéntico al Mix, 2 canales L/R exactos, longitud $N$, finitud, control de silencio digital inesperado, `SHA-256`, prohibición de remuestreo, desplazamiento temporal y posprocesado.
- `[DOCUMENTED_FACT]` **Variantes admitidas (`I1 §6.2`):** `arithmetic`, `static`, `frequency_bands` (curvas solapadas $\phi_b$), `time_smooth` y `time_frequency` (tensor o factorización provistos; diseño adaptativo libre remitido a `I3`/`I4`).

### 3. Arquitectura de referencia (`OWNER_DECISION`) y comparación técnica para `branch_sdv` (`SDV = Mix − Ŝ_inst`)
- **`[OWNER_DECISION]` Referencia documental aprobada vigente (`Core-4`, $K=4$):**
  - `BS Roformer 40:171` (`124b`) + `MelBand Roformer 48:11/4` + `BS PolarFormer 123:163` (`124b`) + `Sub Roformer 146:189`.
  - *(Nota de tensión MVSEP `2026-12-14`: `48:11` figura como "Max fullness, but noisy", `123:163` emite obligatoriamente `*-fullness-level-1`, `40:171` tiene `free_daily=5`, y los 4 pertenecen a la familia RoFormer `[DOCUMENTED_FACT]`.)*
- **`[RECOMMENDATION]` Comparación técnica alternativa sin *Fullness* (`Registered Free`, $K=4$, 2 familias):**
  - `BS Roformer 40:81` (`ver 2025.07`, sin tope `free_daily=5`; o `40:171` c/ cuota `5/d`) + `MelBand Roformer 48:4` (`ver 2024.10`) + `BS PolarFormer 123:158` (`62b`) + **`SCNet 46:5`** (`SCNet XL IHF`, CNN compresiva no-RoFormer).
  - *(Alternativa compartida estricta sin cambiar modelos entre ramas: `40:81` + `48:4` + `46:5` + `25:7`, $K=4$ $\to$ **4** ejecuciones MVSEP totales).*

### 4. Arquitectura de referencia (`OWNER_DECISION`) y comparación técnica para `branch_sdi` (`SDI = Mix − Ŝ_voc`)
- **`[OWNER_DECISION]` Referencia documental aprobada vigente (`Core-4`, $K=4$):** mismos 4 modelos base de `Core-4` extrayendo `"vocals"`.
- **`[RECOMMENDATION]` Comparación técnica alternativa sin *Fullness* (`Registered Free`, $K=4$, 2 familias):**
  - `BS Roformer 40:81` (o `40:171`) + `MelBand Roformer 48:4` + `Sub Roformer 146:189` (sustituye `123:158` en `SDI` por su `Vocals Fullness = 19.46` y `Vocals SDR = 12.23` sin etiqueta *Fullness*) + `SCNet 46:5` *(o `MDX23C 25:7` si el `Vocals Bleedless = 28.31` de `46:5` dejara residuos)*.

### 5. Modelos, configuraciones exactas y contabilidad de ejecuciones MVSEP
- `[DOCUMENTED_FACT]` Parámetros verificados en `algorithms.json` (`2026-12-14`): `40:171/81` (`add_opt2="2", add_opt3="0"`), `48:4/11` (`add_opt2="2"`), `123:158/163` (`add_opt2="2"`), `146:189`, `46:5`, `25:7`, `output_format="1"` (WAV 16b nominal).
- `[DOCUMENTED_FACT]` **Contabilidad MVSEP por canción:**
  - `Core-4` (`OWNER_DECISION`): `4` pares únicos compartidos $\to$ **`4` ejecuciones/canción** (`1` de ellas limitada a `5/día` por `40:171`).
  - Alternativa limpia **compartida** (`40:81`, `48:4`, `46:5`, `25:7`): `4` pares únicos $\to$ **`4` ejecuciones/canción** (sin tope `5/día`).
  - Alternativa limpia **diferenciada** (`40:81`, `48:4`, `123:158` SDV / `146:189` SDI, `46:5`): `5` pares únicos $\to$ **`5` ejecuciones/canción**.

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` En **`branch_sdv`**: `"other"` (`40, 48, 123:158, 46, 25`), `"instrumental"` (`123:163`), `"instrum"` (`146`). En **`branch_sdi`**: `"vocals"` en todos.

### 7. Justificación de entradas (`Core-4` vs comparación limpia)
- `[OWNER_DECISION]` `Core-4` permanece como referencia documental histórica y contractual aprobada de `C1` (`C1-CR02`).
- `[INFERENCE]` La comparación técnica alternativa evalúa si sustituir `48:11` y `123:163` elimina el sesgo *Fullness* detectado en `MVSEP-1`/`MVSEP-LIVE` y si incluir `SCNet 46:5` (y/o `Demucs4 27` en `I1 Exp. B`) rompe la homogeneidad de familia RoFormer en el promedio aritmético (`75 %` RoFormer + `25 %` CNN si $w_k=0.25$ uniforme).

### 8. Cardinalidad
- `[DOCUMENTED_FACT]` Mínimo contractual `I1`: $K \ge 2$ ($K \ge 3$ sugerido para `frequency_bands`). Tanto `Core-4` (`OWNER_DECISION`) como la alternativa comparativa usan **$K=4$ por rama** (existiendo también variante ligera $K=3$ compartido para reducir cuota).

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]` En **Vía B (`mask_stft`, `projected_real`)**, la proyección colineal sobre $X_c$ recortada a $[0,1]$ evita cancelaciones de fase inter-modelo a costa de perder cuadratura y adoptar $\angle X_c$ (`C1-CR02 §E`). En **Vía A (`waveform` `avg_wave`)**, se preserva la fase propia pero diferencias de fase entre modelos pueden producir filtrado peine (`I1 §3`).
- `[PENDING_EXPERIMENTAL_VALIDATION]` Compatibilidad real de fase entre `40`, `48`, `123`, `146`, `46` y `27` bajo `avg_wave`.

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` Señal e iSTFT por canal L/R sin downmix, imponiendo $w_{k,L}=w_{k,R}$ en el mismo punto de evaluación (`C1-CR02 §G`). `[UNKNOWN]` Acoplamiento L/R interno dentro de los checkpoints cerrados de MVSEP.

### 11. Diversidad y redundancia (marco de 7 ejes)
- `[DOCUMENTED_FACT]` `Core-4` presenta **1 familia arquitectónica** (4 variantes RoFormer); la comparación limpia alcanza **2 familias** (RoFormer + CNN compresiva). `[UNKNOWN]` La correlación real de errores ($\Sigma_e$) permanece sin medir en ambos conjuntos; no se afirma independencia estadística por el mero cambio de familia.

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Dilución de respiraciones, consonantes y colas minoritarias (`C1-CR02 §N`); filtrado peine en `avg_wave`; inconsistencia STFT en `mask_stft`; riesgo de bleed en `Core-4` literal si se incluyen `48:11` y `123:163` (`MVSEP-1`).

### 13. Alternativas comparadas
- **`[OWNER_DECISION]` Referencia aprobada (`Core-4`):** `40:171` + `48:11/4` + `123:163` + `146:189` (se respeta intacta; no se descarta unilateralmente).
- **`[RECOMMENDATION]` Comparación limpia $K=4$ (diferenciada o compartida):** sustituye `48:11` $\to$ `48:4`, `123:163` $\to$ `123:158` e introduce `SCNet 46:5` (`+ MDX23C 25:7` si se comparte idéntico en ambas ramas).
- **`[RECOMMENDATION]` Comparación ligera $K=3$:** `40:81` + `48:4` + `46:5` (`3` ejecuciones/canción).
- **`[RECOMMENDATION]` Contraste de onda (`I1 Exp. B`):** incorporar `Demucs4 27` (`+1` ejecución) para aislar el efecto de una arquitectura híbrida onda/espectro en `avg_wave` vs `mask_stft`.

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Resolución de `CR-01.2 D-12` (`prior_weights`), calibración de `static`/`frequency_bands`, comportamiento real de fase en `avg_wave`, y eventual decisión de Will sobre contrastar `Core-4` con la alternativa limpia en fase experimental futura.

### 15. Síntesis revisada para Cris y Will
- `[OWNER_DECISION]` + `[RECOMMENDATION]` **Mantener `Core-4` (`C1-CR02`, `34 PASS`) como referencia documental aprobada de `C1` sin reabrirla ni darla por descartada.** Presentar la configuración limpia sin *Fullness* con `SCNet 46:5` (y `40:81` para evitar cuota `5/día`) estrictamente como **comparación técnica alternativa (`RECOMMENDATION`)** para análisis de Cris y eventual autorización experimental de Will.

---

## 11. Ficha Individual `C2` — Investigación 2: Consensos robustos

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Atenuar estimaciones atípicas mediante mediana, mediana geométrica, medias recortadas/winsorizadas, Huber IRLS y Tukey biweight IRLS conservando intactas las líneas base `C1` y protegiendo detalles minoritarios legítimos frente a la tiranía estadística de la mayoría (`I2 §1–4`; `C2-v04 §1, §10.1`).

### 2. Requisitos heredados y estado real de gobernanza
- `[DOCUMENTED_FACT]` + `[OWNER_DECISION]` **Estado vigente:** `I2` conserva discrepancia `CR-01.2 D-01` (`IDX` la lista aprobada vs texto propio "en investigación"). Conforme al mandato oficial §3 de esta revisión, **`C2 v0.4` (`3d5b8847...`) está aprobado documentalmente por Will (`OWNER_DECISION`)**, y **`Core-5`** es una **decisión condicionada del propietario (`OWNER_DECISION`)** con reservas abiertas sobre variantes e identificadores (`C2 v0.4 §3.2`). *(Nota de transparencia: el pie archivado de `C2 v0.4` L1721 aún conserva el texto "Estado de aprobación del usuario: PENDIENTE", que esta V2 registra como detalle histórico de archivo manteniendo la vigencia de la `OWNER_DECISION` declarada en el encargo.)*
- `[DOCUMENTED_FACT]` **Cardinalidad contractual (`I2 §2.1, §6.1`):** `K = 2` rechazado; mediana/mediana geométrica/Huber/Tukey requieren `K >= 3` (Tukey recomendado `K >= 4`); recorte/winsorización requieren $K \ge 3$ y núcleo $K - p_{low} - p_{high} \ge 2$ (`K >= 4` si $p_{low}=p_{high}=1$). Homogeneidad `target_scope` obligatoria (`I2 §6.1`).

### 3. Arquitectura `OWNER_DECISION` y comparación técnica para `branch_sdv` (`SDV = Mix − Ŝ_inst`)
- **Referencia vigente `OWNER_DECISION` (`Core-5` en `C2 v0.4 §3.2`, $K=5$):**
  - `Core-4` (`40:171` + `48:11 o 48:4` + `123:163` + `146:189`) + **`BS Roformer 40:142` (`HyperACE v2 instrum`)**.
  - *(Mantiene reservas abiertas sobre elección `48:4` vs `11`, compatibilidad de `123:163` y `40:142` bajo `MVSEP-1`.)*
- **Comparación técnica alternativa limpia (`[RECOMMENDATION]` pendiente de decisión de Will, $K=5$, 3 familias):**
  - `BS Roformer 40:81` (o `171`) + `MelBand Roformer 48:4` + `BS PolarFormer 123:158` (`62b`) + **`SCNet 46:5`** + **`MDX23C 25:7`**.

### 4. Arquitectura `OWNER_DECISION` y comparación técnica para `branch_sdi` (`SDI = Mix − Ŝ_voc`)
- **Referencia vigente `OWNER_DECISION` (`Core-5` en `C2 v0.4 §3.2`, $K=5$):**
  - `Core-4` + **`BS Roformer 40:143` (`HyperACE v2 vocals`)**.
- **Comparación técnica alternativa limpia (`[RECOMMENDATION]` pendiente de decisión de Will, $K=5$, 3 familias):**
  - `BS Roformer 40:81` (o `171`) + `MelBand Roformer 48:4` + `Sub Roformer 146:189` + **`SCNet 46:5`** + **`MDX23C 25:7`**.

### 5. Modelos, configuraciones exactas y contabilidad de ejecuciones MVSEP
- `[DOCUMENTED_FACT]` **Contabilidad MVSEP por canción (corrección clave V1 $\to$ V2):**
  - **`Core-5` (`OWNER_DECISION`):** aunque $K_{\text{sdv}}=5$ y $K_{\text{sdi}}=5$, **`40:142` (instrum) y `40:143` (vocals) son opciones `add_opt1` diferentes en `render_id=40` y exigen dos ejecuciones MVSEP separadas**, sumadas a las 4 de `Core-4` = **`6` ejecuciones reales por canción** (con tope `5/día` por `40:171`).
  - **Alternativa limpia diferenciada $K=5$:** comparte `40:81`, `48:4`, `46:5`, `25:7` y diferencia `123:158` (SDV) vs `146:189` (SDI) = **`6` ejecuciones reales por canción** (sin tope `5/día` si usa `40:81`).
  - **Alternativa limpia compartida $K=5$** (si se usaran exactamente los mismos 5 modelos en ambas ramas): **`5` ejecuciones por canción**.

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` **`branch_sdv`**: `"other"` / `"instrumental"` / `"instrum"`. **`branch_sdi`**: `"vocals"` en todos. Prohibido mezclar `Karaoke (49)` o `De-Reverb (22)` en consenso estándar (`C2-v04 §2.2`).

### 7. Análisis técnico de `Core-5` frente a la comparación limpia (sin invalidar `OWNER_DECISION`)
- `[DOCUMENTED_FACT]` En `Core-5`, los 5 miembros pertenecen a variantes **RoFormer**, `123:163` emite `*-fullness-level-1`, `48:11` tiene nota oficial *"noisy"*, y **`40:142` presenta `Instrum Fullness = 37.95` y `Instrum Bleedless = 37.97`** (`-11.88` pts de *Bleedless* respecto a `40:171`), además de mención oficial de *phase smearing* en fase 124b.
- `[INFERENCE]` Esta ficha expone dos tensiones técnicas para evaluación de Cris y Will sin sustituir la decisión de Will: (1) si los 4 RoFormer restantes coinciden y solo la 5.ª entrada (`142`) se desvía por exceso de *Fullness*, un estimador robusto como mediana o Huber tenderá precisamente a atenuarla o rechazarla; inversamente, si 3 modelos comparten sesgo RoFormer/Fullness, pueden imponerlo sobre detalles sutiles (`C2-R08`/`AP-3`); (2) sustituir `123:163` y `48:11` por `123:158` y `48:4` e introducir `SCNet 46:5` + `MDX23C 25:7` aporta **3 familias arquitectónicas** (RoFormer + CNN + U-Net TFC-TDF), cuya correlación empírica $\Sigma_e$ sigue siendo `UNKNOWN` hasta probarse.

### 8. Cardinalidad
- `[OWNER_DECISION]` $K=5$ en `C2 v0.4` (`Core-5`). La comparación alternativa conserva igualmente **$K=5$** (y subconjuntos de ablación $K=3$ y $K=4$ conforme a `C2-v04 §3.5`).

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]` `mask_stft` (`projected_real` y `magnitude_ratio`); `complex_stft` (`geometric_median` con Weiszfeld regularizado $\varepsilon_w>0$ y `huber_complex`; **`tukey_complex` `NO CONFIRMADO` (`CR-01.2 D-03`)**; prohibidas medianas marginales Re/Im); `waveform` únicamente `median_wave` con coherencia temporal y de polaridad acreditada.

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` `independent_lr` (referencia recomendada por Cris en `C2-v04 §6.1`) frente a `joint_lr_distance` (`silent_channel_ratio` $\gamma_c$, piso de silencio pendiente de definir). `[UNKNOWN]` Comportamiento interno L/R de checkpoints MVSEP.

### 11. Diversidad y redundancia (marco de 7 ejes)
- `[DOCUMENTED_FACT]` `Core-5` tiene **1 familia arquitectónica** (RoFormer); la alternativa comparativa limpia tiene **3 familias** (3 RoFormer + SCNet + MDX23C). En ambos casos, $\Sigma_e$ y `ESS_err` reales son **`UNKNOWN`**.

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Supresión de respiraciones/consonantes/colas minoritarias (`C2-R08`/`AP-3`); degeneración `MAD=0` en $K=3$; no convexidad y falta de regla de desempate en Tukey; bleed de `40:142`/`48:11` en `Core-5`; bleed residual de `SCNet` (`V-Bleed=28.31`) en alternativa limpia si Huber no lo amortigua.

### 13. Alternativas comparadas
- **`[OWNER_DECISION]` `Core-5` (`C2 v0.4`):** se mantiene como referencia documental condicionada del propietario (`6` ejecuciones/canción), señalando las reservas sobre `48:11` vs `48:4`, `123:163` y `40:142/143`.
- **`[RECOMMENDATION]` Alternativa limpia multifamilia $K=5$:** `40:81` (o `171`) + `48:4` + (`123:158` SDV / `146:189` SDI) + `SCNet 46:5` + `MDX23C 25:7`, para que Will decida si sustituye `Core-5` o ejecuta ambos en contraste controlado.
- **`[RECOMMENDATION]` Alternativa mínima trifamiliar $K=3$:** `40:81` + `46:5` + `25:7` (válida para mediana/Huber; no habilita recorte bilateral $p=1$).

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Ratificación o ajuste de Will sobre `Core-5` vs alternativa limpia (y elección `48:4` vs `48:11`, `123:158` vs `123:163`, `142/143`); resolución de `D-01`, `D-03`, `D-08`; regla de desempate Tukey, criterio conjunto de parada, piso absoluto de silencio, $\sigma_{\min}$, $\alpha_{\min}$, $\delta$, $c_T$, rol exacto de $\pi_k$ en Weiszfeld y validación auditiva.

### 15. Síntesis revisada para Cris y Will
- `[OWNER_DECISION]` + `[RECOMMENDATION]` **Respetar `C2 v0.4` y `Core-5` como `OWNER_DECISION` condicionada vigente** (`6` ejecuciones/canción), documentando con total transparencia sus tensiones con `MVSEP-1` (`40:142`, `48:11`, `123:163`) y ofreciendo el **carril limpio multifamilia ($K=5$ con `SCNet 46:5` + `MDX23C 25:7`) únicamente como comparación técnica pendiente de decisión de Will**, nunca como reemplazo aprobado.

---

## 12. Ficha Individual `C3` — Investigación 3: Consensos adaptativos y selección

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Adaptar pesos o seleccionar estimaciones localmente en tiempo y subbandas ($w_{k,c}(t,b)$ o $\hat{k}_c(m,b)$) mediante descriptores de solo lectura del `Mix Original` ($p_{\text{perc}}$, $a_{\text{voc}}$) y penalizaciones ($e^{\text{proj}}, e^{\text{quad}}, e^{\text{sil}}, e^{\text{decay}}$), sin asumir que el modelo más cercano al consenso promedio es el mejor (`I3 §1–3`; `C3-v02 §1, §5`).

### 2. Requisitos heredados y estado real de aprobación
- `[DOCUMENTED_FACT]` + `[OWNER_DECISION]` **Estado vigente:** **`I3` aprobada documentalmente (`9025a4e9...`)**; **diseño operativo `C3 v0.2` (`60b967e2...`) aprobado documentalmente (`OWNER_DECISION`)** conforme a §3 del encargo *(aunque la línea histórica L632 de `C3 v0.2` conservara la leyenda "Borrador; pendiente de revisión independiente")*. **Piloto sintético validado con `56 PASS` acumulados** (`48` iniciales + `8` complementarios) y **`1 FAIL` histórico (`D06`: diferencia de metadatos RIFF/PEAK con muestras y SHA de muestras idénticos)**. No integrado en motor principal; audio real y escucha: **`NOT_EXECUTED`**.
- `[DOCUMENTED_FACT]` **Cardinalidad y discrepancia `D-11` (`I3 §6.1`):** mínimo **`K >= 2`** entradas acreditadas (con complementariedad acreditada en política piloto `V3.1`); **`K >= 3`** habilita DES ($M < K$). Discrepancia **`D-11`** abierta (`§2.1` $M < K$ vs `§6.2` `1 <= des_top_m <= K`).
- `[DOCUMENTED_FACT]` **Acreditación estricta (`I3 §6.1`):** `target_scope` compatible, `source_mix_sha256` (o sesión común), `offset=0`, `trim=0`, `lag=0`, `declared_polarity_inverted=false`.
- `[DOCUMENTED_FACT]` **Variantes admitidas (`I3 §3.3`):** (1) *Mix-Driven Soft Gating* (referencia inicial), (2) DES por margen/Top-M, (3) Viterbi/Histéresis por macrosegmentos, (4) *Vocal-Presence Adaptive Gate* (`kappa_min=1` consenso puro; `kappa_min<1` separado como atenuación en `SDI`). Variante 5 (NISQA/SRMR/`argmax` sin regularizar) excluida (`CR-01.2 A-03`).

### 3. Arquitectura candidata para `branch_sdv` (`SDV = Mix − Ŝ_inst`)
- `[RECOMMENDATION]` **Arquitectura limpia recomendada ($K = 4$ — o $K = 3$ mínima viable — libre de `HyperACE` y sin *Fullness*, respetando la preocupación de Will por el *bleed*):**
  1. `BS Roformer 40:81` (`ver 2025.07`, `I-Bleed=49.12`) o `40:171` (`124b Std`, `I-Bleed=49.85`, cuota `free_daily=5`).
  2. `MelBand Roformer 48:4` (`ver 2024.10`, `I-Bleed=47.29`).
  3. **`SCNet 46:5`** (`SCNet XL IHF`, CNN compresiva subbanda).
  4. **`MDX23C 25:7`** (`8K FFT v2`, U-Net `TFC-TDF`; en alternativa ligera $K=3$ puede omitirse este 4.º miembro).

### 4. Arquitectura candidata para `branch_sdi` (`SDI = Mix − Ŝ_voc`)
- `[RECOMMENDATION]` **Arquitectura limpia recomendada ($K = 4$ o $K = 3$, sin `HyperACE` ni *Fullness*):**
  1. `BS Roformer 40:81` (o `40:171`) — máximo `Vocals Bleedless` estándar (`38.24` / `39.18`).
  2. `Sub Roformer 146:189` (en $K=4$ diferenciado; o `MelBand 48:4` si se prioriza banco compartido de 4 llamadas).
  3. **`SCNet 46:5`** (`SCNet XL IHF`).
  4. **`MDX23C 25:7`** (`8K FFT v2`, opcional frente a $K=3$).

### 5. Modelos, configuraciones exactas y contabilidad MVSEP
- `[DOCUMENTED_FACT]` `40:81/171` (`add_opt2="2", add_opt3="0"`), `48:4` (`add_opt2="2"`), `146:189`, `46:5`, `25:7`. Todos `Registered Free` estándar verificados el `2026-12-14` sin salidas *Fullness*.
- `[DOCUMENTED_FACT]` **Contabilidad MVSEP por canción:**
  - $K=4$ **compartido** (`40:81`, `48:4`, `46:5`, `25:7`): **`4` ejecuciones/canción**.
  - $K=4$ **diferenciado** (añadiendo `146:189` en `SDI`): **`5` ejecuciones/canción**.
  - $K=3$ **compartido** (`40:81`, `48:4`, `46:5`): **`3` ejecuciones/canción** (`4` si usa `146:189` solo en `SDI`).

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` **`branch_sdv`**: `"other"` (`40, 48, 46, 25`). **`branch_sdi`**: `"vocals"` (`40, 48/146, 46, 25`).

### 7. Justificación, preocupación por el *bleed* y no necesidad de $K=5$ / $K=6$
- `[OWNER_DECISION]` + `[DOCUMENTED_FACT]` Will mantiene preocupación explícita por el *bleed*, por lo que **no se introduce `HyperACE` (`40:142/143`) ni variantes *Fullness* (`Mel 6/7/8/11`, `Sub 190`, `123:163`) en la base de `C3`**.
- `[DOCUMENTED_FACT]` + `[INFERENCE]` **`C3` NO necesita $K=5$ ni $K=6$:** `I3 §6.1` funciona desde $K=2$ y habilita `DES` desde $K=3$ ($M<K$). Con **$K=3$ o $K=4$ de 3 familias arquitectónicas** se evita forzar $K=5$ o $K=6$ (`C3 v0.2 §6.3, §18.3`), se reduce la carga de cuota MVSEP y se elimina la redundancia de añadir un 3.er o 4.º RoFormer de perfil similar hasta que existan `model_profiles` calibrados.

| Escenario evaluado para `C3` | Modelos | `Jobs` MVSEP/canción | Evaluación técnica y compatibilidad | Veredicto |
| :--- | :--- | :---: | :--- | :--- |
| **`Core-4` sin especialista** | `40:171 + 48:4 + 123:158 + 146:189` | `4` (tope `5/d`) | 4/4 RoFormer; poca diferenciación arquitectónica para `C3` `[INFERENCE]`. | `NO RECOMENDADO POR AHORA` |
| **Propuesta $K=5$ / $K=6$ con `HyperACE` / `Fullness`** | `Core-4` + `40:142/143` / `Mel 6,7,8` (`v0.1`) | `5`–`7` | Choca con preocupación por *bleed* (`142 I-Bleed=37.97`), con `MVSEP-1` y falta de `model_profiles` validados `[DOCUMENTED_FACT]`. | **`DESCARTADO` de la base de `C3`** |
| **Propuesta limpia multifamilia ($K=4$ o $K=3$)** | `40:81/171`, `48:4`/`146:189`, `46:5`, `25:7` | **`3`–`5`** | Cumple `I3` desde $K\ge 2$ y DES desde $K\ge 3$; 3 familias reales sin *Fullness* ni `HyperACE` `[RECOMMENDATION]`. | **`RECOMMENDATION` PRINCIPAL ($K=4$ / $K=3$)** |

### 8. Cardinalidad propuesta
- `[RECOMMENDATION]` **$K=4$ por rama** (o **$K=3$ ligera**, compatible con `Soft Gating` y `DES M=2 < 3`). No forzar $K=5$ ni $K=6$.

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]` Referencia inicial de aislamiento (`I3 §5.3`): `mask_stft` (`projected_real`); comparativas admitidas: `complex_stft`, `magnitude_ratio`, y `waveform` restringida a **Variante 3 (`B=1` Viterbi/Histéresis)** con crossfade coseno alzado y verificación local de fase (`I3 §6.3`).

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` Modo normativo obligatorio: **`independent_lr_gating`** (`shared_read_only_regime` estrictamente experimental y no equivalente, `C3-v02 §4.3`).

### 11. Diversidad y redundancia (marco de 7 ejes)
- `[DOCUMENTED_FACT]` Hasta **3 familias arquitectónicas** (RoFormer + SCNet CNN + MDX23C TFC-TDF). `[INFERENCE]` Sin `model_profiles` empíricamente validados ($\Phi=0$), el enrutamiento depende únicamente de penalizaciones locales ($e^{\text{proj}}, e^{\text{quad}}, e^{\text{sil}}, e^{\text{decay}}$) y del prior $\pi_k$. $\Sigma_e$ real: `UNKNOWN`.

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Falsos positivos/negativos del detector vocal (`SDI`/`SDV`); `zipper/musical noise` si suavizado insuficiente; salto de fase en `Viterbi` `waveform`; penalización de detalles débiles por $e^{\text{proj}}$ en baja energía (`C3-v02 §17`); riesgo de *bleed* si se reintrodujera `HyperACE` o variantes *Fullness*.

### 13. Alternativas descartadas o comparadas
- **`[RECOMMENDATION]` Ligera $K=3$:** `40:81` + `48:4` (`SDV`) / `146:189` (`SDI`) + `46:5` (`3`–`4` jobs).
- **`[DOCUMENTED_FACT]` Excluidos de la base de `C3`:** `40:142/143` (*HyperACE*), `Mel 48:6, 7, 8, 11`, `Sub 146:190`, `PolarFormer 123:163`, `40:172, 85`, `Karaoke 49`, `Reverb Removal 22`, y Variante 5 (NISQA/SRMR/`argmax` sin regularizar).

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Resolución de **`D-11`** (`M_top < K` vs `<= K`), definición de subbandas $B$, construcción empírica de `model_profiles`, calibración de $\alpha_{\text{reg}}, \alpha_{\text{pen}}, \beta$, suavizado causal vs bidireccional, `kappa_min` y evaluación auditiva A/B.

### 15. Síntesis revisada para Cris y Will
- `[OWNER_DECISION]` + `[RECOMMENDATION]` Conservar **`C3 v0.2` en su estado vigente de aprobado documentalmente** (`56 PASS` + `D06`), implementar inicialmente **Variante 1 (`Mix-Driven Soft Gating`)** en `mask_stft` (`projected_real`) con `independent_lr_gating`, `kappa_min=1`, y un conjunto limpio **$K=4$ (`40:81/171`, `48:4`/`146:189`, `46:5`, `25:7`)** o **$K=3$**, manteniendo fuera `HyperACE` y toda variante *Fullness*.
