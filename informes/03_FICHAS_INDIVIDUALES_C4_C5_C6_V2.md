# Fichas Técnicas Individuales: Consensos `C4`, `C5` y `C6` — Versión 2 Revisada

**Documento parte de:** [`INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS_V2.md`](./INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS_V2.md) · **Secciones cubiertas:** 13 (`C4`), 14 (`C5`) y 15 (`C6`).  
**Esquema aplicado:** 15 puntos obligatorios por ficha, trazabilidad exacta a `I4`–`I6` y `CR-01.2`, y contabilidad real de ejecuciones MVSEP.

---

## 13. Ficha Individual `C4` — Investigación 4: Consensos estadísticos y probabilísticos

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Modelar la estructura de covarianza o discrepancia entre estimaciones para descontar redundancia estadística y combinar pesos bajo regularización convexa o inferencia probabilística acotada, separando estrictamente el **modo calibrado** (`offline_calibrated_sigma`, con referencias limpias externas) del **modo ciego** (`blind_per_window`, únicamente con matriz de discrepancias centradas $\Omega_c$) (`I4 §1–3`; `C4-v02 §1, §5`).

### 2. Requisitos heredados y estado real de aprobación
- `[DOCUMENTED_FACT]` **Estado vigente:** **`I4` aprobada documentalmente (`9025a4e9...`)**. El diseño operativo **`C4 v0.2` (`51af39a7...`) cuenta con revisión técnica favorable de Cris** (nota editorial menor: pie de texto `v0.1` en L531 del archivo), pero **su aprobación final por Will sigue `PENDIENTE`** (`C4-v02 §21`).
- `[DOCUMENTED_FACT]` **Cuestiones abiertas en `C4 v0.2` (`CR-01.2` y `§19–20`):** política de `w_min` (**`D-09`**: `w_min > 0` vs `>= w_min >= 0` vs `[0, 1/K]`), referente `prior_weights` en `I1` (**`D-12`**), salida del rango `[0,1]` en posterior `2A`, casos degenerados (`zero_discrepancy_consensus`, `near_zero_discrepancy`, varianza marginal degenerada) y ausencia de selección cerrada de modelos, stems y $K$ (`C4-v02 §20.6`).
- `[DOCUMENTED_FACT]` **Cardinalidad contractual (`I4 §6.1`):** modo calibrado (`1A`/`2C`): **`K >= 2`** con correspondencia exacta al conjunto calibrado sin fuga entre canciones; modo ciego (`1B`/`3A`/`3B`/`4`): **`K >= 3`** obligatorio, recomendable **`K >= 4`** (`ESS_diff` $\in [1, K-1]$ sobre diferencias centradas; `3CH` exige $K\ge 3$ bajo hipótesis no verificada de errores no correlacionados). Si $K<3$ en modo ciego: suspensión o degradación determinista sujeta a `D-12`.
- `[DOCUMENTED_FACT]` **Restricciones por método (`C4-v02 §6–§9`):** `1B` (anti-redundancia ciega vía $\widehat{\mathbf{R}}_{\text{reg}}$) es la propuesta candidata principal de Cris; `1A`/`2C` bloqueados sin dataset limpio disjunto; `2A` requiere prior externo y vigilar salida de `[0,1]`; `2B` determinista hacia $\pi$; `3A` (`composite_em_bounded`) requiere $K\ge 3$ con pesos $a_k$ fijos desde $\Omega_{\text{reg}}$; `3B` separado de EM; `4` (`3CH`/Grubbs) solo diagnóstico secundario; **`5` (Wiener posterior) fuera de ruta base (`Exp. D3`)**.

### 3. Arquitectura candidata para `branch_sdv` (`SDV = Mix − Ŝ_inst`)
- `[RECOMMENDATION]` **Arquitectura limpia recomendada ($K = 4$ mínimo recomendado / $K = 5$ para `Exp. D1`):**
  1. `BS Roformer 40:81` (o `40:171` c/ `free_daily=5`) — familia `BS-RoFormer`.
  2. `MelBand Roformer 48:4` (`ver 2024.10`) — familia `Mel-Band RoFormer`.
  3. **`SCNet 46:5`** (`SCNet XL IHF`) — familia `CNN compresiva subbanda`.
  4. **`MDX23C 25:7`** (`8K FFT v2`) — familia `U-Net TFC-TDF`.
  5. *(Opcional $K=5$ para diagnóstico de redundancia `Exp. D1`)*: `BS PolarFormer 123:158` (`62b`) o `Demucs4 Vocals 2023 (27)`.

### 4. Arquitectura candidata para `branch_sdi` (`SDI = Mix − Ŝ_voc`)
- `[RECOMMENDATION]` **Arquitectura limpia recomendada ($K = 4$ / $K = 5$):**
  1. `BS Roformer 40:81` (o `40:171`) — familia `BS-RoFormer`.
  2. `Sub Roformer 146:189` *(o `MelBand 48:4` si se comparte idéntico conjunto $K=4$ entre ramas)* — familia `Sub-RoFormer`.
  3. **`SCNet 46:5`** (`SCNet XL IHF`).
  4. **`MDX23C 25:7`** (`8K FFT v2`).
  5. *(Opcional $K=5$ para `Exp. D1`)*: `MelBand Roformer 48:4` (complementando a `40+146`) o `Demucs4 Vocals 2023 (27)`.

### 5. Modelos, configuraciones exactas, evaluación de `63` / `43` y contabilidad MVSEP
- `[DOCUMENTED_FACT]` Candidatos verificados en `algorithms.json` (`2026-12-14`) en `Registered Free` estándar sin *Fullness*: `40:81/171` (`add_opt2=2, add_opt3=0`), `48:4` (`add_opt2=2`), `123:158` (`add_opt2=2`), `146:189`, `46:5`, `25:7`, `27`.
- `[DOCUMENTED_FACT]` **Evaluación de candidatos adicionales en `C4`:**
  - **`BS Roformer Multi (render_id=63, 6 stems)`:** **`DESCARTADO` de `C4` / Fase 1** (`MVSEP-2` lo asigna exclusivamente a **Fase 2**, utiliza arquitectura BS Roformer SW de la misma familia RoFormer y el origen de `"instrum"` en `algorithms.json` es `UNKNOWN`).
  - **`MVSep Multichannel BS (render_id=43)` (`Per-Channel`):** `43:4` (`124b`) es **de pago (`free_daily=0`)**; `43:0, 2, 3` usan redes `BS Roformer`, `MelBand` y `MelBand XL` ya presentes en `40` y `48`. Por ello queda **`NO RECOMENDADO POR AHORA`** para `C4`, reservándose únicamente como sonda diagnóstica estéreo (`S5`).
- `[DOCUMENTED_FACT]` **Contabilidad MVSEP por canción:**
  - $K=4$ **compartido** (`40:81`, `48:4`, `46:5`, `25:7`): **`4` ejecuciones/canción**.
  - $K=4$ **diferenciado** (`48:4` SDV / `146:189` SDI): **`5` ejecuciones/canción**.
  - $K=5$ **`Exp. D1`** (`40:81`, `48:4`, `123:158` SDV / `146:189` SDI, `46:5`, `25:7`): **`6` ejecuciones/canción** (`5` si comparte idénticos 5 modelos; `+1` si añade `Demucs4 27`).

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` **`branch_sdv`**: `"other"` (`40, 48, 123:158, 46, 25`) / `"instrumental"` (`27`). **`branch_sdi`**: `"vocals"` en todos.

### 7. Justificación de cada entrada (marco de 7 ejes)
- `[INFERENCE]` Para someter a prueba el Método `1B` (anti-redundancia ciega basada en $\widehat{\mathbf{R}}_{\text{reg}}$), es técnicamente razonable combinar modelos de familias arquitectónicas distintas (`BS/Mel/Sub RoFormer` + `SCNet CNN` + `MDX23C TFC-TDF`, y opcionalmente `Demucs4 27`).
- `[DOCUMENTED_FACT]` + `[UNKNOWN]` No obstante, la diversidad arquitectónica **no demuestra** independencia estadística real de errores ($\Sigma_e$, `UNKNOWN`). Como prueba `I4 §3.2`, en modo ciego `ESS_diff` $\in [1, K-1]$ mide únicamente dispersión entre desviaciones centradas en $\Omega_c$ (ciega a cualquier sesgo paralelo a $\mathbf{1}$), por lo que si el conjunto `K=5` (`Exp. D1`) muestra o no agrupamiento en $\widehat{\mathbf{R}}_{\text{reg}}$ es **`PENDING_EXPERIMENTAL_VALIDATION`**.

### 8. Cardinalidad propuesta
- `[RECOMMENDATION]` **$K=4$** como configuración base recomendada (`I4 §6.1` exige $K\ge 3$ y recomienda $K\ge 4$ en ciego) y **$K=5$** para el experimento de redundancia `Exp. D1`.

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]` `mask_stft` (`projected_real`, `magnitude_ratio`), `complex_stft` (pesos reales convexos) y `waveform` (`B=1` sin Wiener). En `1B`, $\Omega_c$ debe regularizarse mediante Ledoit-Wolf ($\delta_{lw}$) y piso $\sigma_{\min}^2$ antes de normalizar a $\widehat{\mathbf{R}}_{\text{reg}}$ (`C4-v02 §7.2`).

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` **`strict_independent_lr` obligatorio**: covarianzas $\Omega_c$, regularización $\widehat{\mathbf{R}}_{\text{reg},c}$, pesos $\mathbf{w}_c^*$, `ESS_diff` y varianzas independientes en L y R (`C4-v02 §3–4`).

### 11. Diversidad y redundancia
- `[DOCUMENTED_FACT]` 3 familias arquitectónicas en $K=4$ (hasta 4 con `Demucs4 27`), cumpliendo diversidad arquitectónica verificable en MVSEP gratuito, pero **`ESS_diff` $\ne$ `ESS_err`** y $\Sigma_e$ **`UNKNOWN`**.

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Sesgo común inobservable en modo ciego; descuento de un modelo correcto cuando otro discrepa por bleed solitario; sobre-regularización hacia $\boldsymbol{\pi}$ si $\gamma_{\text{prior}}$ o $\delta_{lw}$ es excesivo; bombeo por cambio rápido de pesos entre ventanas `T_win_sec`; pérdida de aire/reverb si se activara Método 5 (`Wiener`).

### 13. Alternativas descartadas o comparadas
- **`[RECOMMENDATION]` Base $K=4$ compartida (`4` jobs):** `40:81`, `48:4`, `46:5`, `25:7`.
- **`[RECOMMENDATION]` Contraste $K=5$ con `Demucs4 27`:** aporta rama híbrida onda/espectro (`SDR 9.04/15.35`), pero si el prior $\boldsymbol{\pi}$ fuera uniforme, un modelo de menor SDR podría recibir peso excesivo en `1B` por discrepar del resto (`[INFERENCE]`).
- **`[DOCUMENTED_FACT]` Descartados / excluidos de ruta base `C4`:** `BS Roformer Multi (63)`, `Multichannel BS 43:4` (pago) y `43:0/2/3` (redundantes con `40/48`), variantes *Fullness* (`MVSEP-1`), activación por defecto de `1A`/`2A`/`2C` sin dataset limpio calibrado, y Método `5` (Wiener).

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` **Aprobación final de Will sobre `C4 v0.2`**; resolución de **`D-09`** (`w_min`), **`D-12`** (`prior_weights`), salida de `[0,1]` en `2A`, casos degenerados, calibración de $\delta_{lw}, \sigma_{\min}^2, \gamma_{\text{prior}}, T_{\text{win\_sec}}, \text{max\_cov\_cond}$, dataset limpio para `1A`/`2C`, y evaluación auditiva.

### 15. Síntesis revisada para Cris y Will
- `[DOCUMENTED_FACT]` + `[RECOMMENDATION]` Mantener **`C4 v0.2` con revisión técnica favorable de Cris y aprobación final de Will pendiente**, recomendando **`blind_per_window` Método `1B`** con **`K=4` limpio trifamiliar (`40:81/171`, `48:4`/`146:189`, `46:5`, `25:7`)** y banco `K=5` para `Exp. D1`, excluyendo `63` y `43` del núcleo de consenso.

---

## 14. Ficha Individual `C5` — Investigación 5: Fusiones específicas para audio

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Regular la física y matemática de las representaciones de audio (`waveform`, `complex_stft`, `magnitude_with_mix_phase`, `magnitude_with_cpx_phase`, `soft_mask_proj`, `soft_mask_mag`, `unbounded_ratio_clipped`, `log_ratio_geom`, `logit_mask`, `binary_vote` solo diagnóstico, `multi_res_subband`) aplicadas a `SDV_c = Mix_c − Ŝ_inst,c` y `SDI_c = Mix_c − Ŝ_voc,c` (`I5 §1–3, §6.2`). `C5` es **transversal** y gobierna el dominio de `C1`–`C4` y `C6`.

### 2. Requisitos heredados, lectura exacta de `I5` y adenda pendiente (correcciones clave V1 $\to$ V2)
- `[DOCUMENTED_FACT]` **Estado vigente:** **`I5` aprobada documentalmente (`9025a4e9...`)**; ficha operativa pendiente de consolidación; discrepancias **`D-05`**, **`D-06`**, **`D-07`**, **`D-08`** abiertas (`CR-01.2`). Además, las tres propuestas numéricas de `LAB` (`PROPUESTA`, `SEGUNDA_REVISION`, `TERCERA_REVISION`: **`H5-C01..C03` y `H5-N01..N05`**, commit `17f99066...` en `CR-01.2 §8`) tienen **aprobación humana `PENDIENTE` y NO forman parte del contrato normativo vigente**.
- `[DOCUMENTED_FACT]` **Lectura exacta de `I5` (corrigiendo errores de V1):**
  1. **`log_ratio_geom` en `C5` vs `C6`:** En `I5 §4.1–4.2` y `§7.1` se demuestra la desigualdad AM-GM ($\prod r_k^{w_k} \le \sum w_k r_k$: un cero veta el producto y arriesga borrar consonantes/colas en `SDV`), pero **`I5 §5.3.2` (L270) NO prohíbe `log_ratio_geom` en `C5`**; al contrario, **propone expresamente su *"Exploración acotada de ratios / log-ratios con piso en `branch_sdi` vs. `branch_sdv`"*** para evaluar si suprime bleed residual en `SDI` sin dañar aire en `SDV`. *(La prohibición estricta de `log_ratio_geom` pertenece únicamente a **`I6 §2.2` dentro de `H1`/`H2`/`H3`**.)*
  2. **`binary_vote` y reconstrucción ciega de fase (`Griffin-Lim` / `PGHI`):** `I5 §5.3` (L272) los **desaconseja conceptualmente como ruta principal** (*no es una prohibición universal de ejecución diagnóstica en `C5`*). `binary_vote` se admite en `I5 §6.2` **exclusivamente como referencia diagnóstica** (sujeto a `D-05`), y la reconstrucción ciega sin referencia a $X_c$ se desaconseja por perder el marco de fase común necesario en `Mix − Ŝ`.
  3. **`Demucs4 / HTDemucs`:** `I5 §5.3.3` (L271) **propone explícitamente contrastar `Demucs/HTDemucs` junto a `RoFormer/SCNet`** mediante fusión multi-resolución frente a STFT única, señalando como riesgo físico (no como veto al modelo) la cancelación por desfase $2|S|\sin(|\Delta\phi|/2)$ en suma directa de onda/STFT complejo.
  4. **Distinción estricta `NOLA` vs `COLA` vs $\delta_{\text{STFT}}$ (`I5 §6.2` L285–286; `D-08`):** Para reconstruir la STFT original **sin modificar** ($X_c = \mathcal{S}(x_c)$) bajo síntesis normalizada **WOLA**, **basta cumplir `NOLA`** (denominador $> 0$ en todo el soporte) con `istft_unmodified_roundtrip_check == true`; **`COLA`** solo es exigible en síntesis directa sin normalización y no debe imponerse universalmente. Por separado, tras **modificar** la STFT ($\widehat{S}_c$), $\widehat{S}_c \notin \operatorname{Im}(\mathcal{S})$ en general, por lo que $\delta_{\text{STFT}}(c)$ mide esa inconsistencia como diagnóstico protegido por `stft_global_norm_floor`.
  5. **Baja energía (`low_energy_fallback_mode`, `I5 §6.2–6.3`):** cuando $|X_c(t,f)|^2 \le E_{\text{floor}}$, solo `"zero_output"` o `"direct_complex_blend"` — **prohibido** el *passthrough* del `Mix Original`. En `"magnitude_with_cpx_phase"` se aplica la cascada determinista de 3 pasos con `phase_cancel_eps` y `unreliable_phase_fallback_mode`.
- `[DOCUMENTED_FACT]` **Cardinalidad (`I5 §2.1, §6.3`):** $K=0$ suspende; $K=1$ modelo único; **`K >= 2`** suficiente para las vías de `§2.1`.

### 3. Arquitectura candidata para `branch_sdv` (Banco de contraste de representaciones)
- `[RECOMMENDATION]` Banco multidomain $K=4$ (4 familias arquitectónicas para contrastar fase propia vs espectral según `I5 §5.3.1, §5.3.3`):
  - `BS Roformer 40:81` + `SCNet 46:5` + `MDX23C 25:7` + **`Demucs4 Vocals 2023 (27)`** *(y contraste `allow_resample=0`: `MDX B 23:11` / `Demucs4 HT 20:0`)*.

### 4. Arquitectura candidata para `branch_sdi` (Banco de contraste de representaciones)
- `[RECOMMENDATION]` Banco multidomain $K=4$ compartido o con `Sub Roformer 146:189`:
  - `BS Roformer 40:81` + `SCNet 46:5` + `MDX23C 25:7` (o `Sub 146:189`) + **`Demucs4 Vocals 2023 (27)`**.

### 5. Modelos, configuraciones exactas y contabilidad MVSEP
- `[DOCUMENTED_FACT]` `40:81` (`opt2=2, opt3=0`), `146:189`, `46:5`, `25:7`, `27` (más `23:9/11` o `20:0` para pruebas `allow_resample=0`). Todos `Registered Free` verificados el `2026-12-14`.
- `[DOCUMENTED_FACT]` **Contabilidad MVSEP:** **`4` ejecuciones/canción** si ambas ramas comparten `40:81 + 46:5 + 25:7 + 27` (`+1` si añade `146:189` solo en `SDI`).

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` **`branch_sdv`**: `"other"` (`40, 46, 25`) + `"instrumental"` (`27`, o `"instrum"` en `23`). **`branch_sdi`**: `"vocals"` en todos.

### 7. Justificación del banco `C5` y procedencia exacta de `Grupo R (22)` / `Grupo K (49)`
- `[INFERENCE]` Contrastar modelos puramente espectrales (`40`, `46`, `25`) frente a un híbrido onda+espectro (`Demucs4 27`, según `I5 §5.3.3`) es indispensable para medir empíricamente $\bar{\rho}_{\text{cancel}}$, $\delta_{\text{STFT}}$ y diferencias reales entre `waveform`, `complex_stft`, `soft_mask_proj`, `soft_mask_mag` y `multi_res_subband`.
- `[DOCUMENTED_FACT]` **Aclaración estricta de fuentes sobre `Reverb Removal (22)` (`Grupo R`) y `Karaoke (49)` (`Grupo K`):** Las identidades algebraicas específicas de `Grupo R` en Fase 1 (`SDV1 = M − B`, `SDV2 = M − A + D_R` sobre `A=restored`, `B=instrum`, `D_R=noreverb/dry`) y la procedencia diferenciada `D_R` vs `D_K` **no proceden del texto de `Investigacion_5`**, sino de **`MVSEP-2`**, **`MVSEP-3`** y **`TRANSF`** (`Proyecto SDV-SDI_SGM — Estado y continuidad.txt`). Dicha separación sí es plenamente coherente con el invariante `target_scope` homogéneo de `I2 §6.1` y los riesgos de mezcla de `I5` (veto AM-GM sobre `D_R` seco en `log_ratio_geom` y doble conteo si se mezclan `A` y `D_R`).

### 8. Cardinalidad propuesta
- `[RECOMMENDATION]` **$K=3$ o $K=4$** por rama (cumple $K\ge 2$ de `I5`).

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]` Resumen de restricciones de `I5 §6.2–6.3`: (1) `waveform`/`complex_stft` requieren coherencia de fase ($2|S|\sin(|\Delta\phi|/2)$); (2) `soft_mask_proj` pierde cuadratura y adopta $\angle X_c$, mientras `soft_mask_mag` ignora contrafase; (3) `magnitude_with_cpx_phase` aplica cascada de 3 pasos sin síntesis ciega; (4) `log_ratio_geom` y `logit_mask` sufren veto AM-GM y se dejan únicamente para **exploración acotada con piso** en `§5.3.2` (prohibidos en `I6 §2.2`); (5) `relative_stem_ratio` exige ambos stems del mismo modelo sin cruzar ramas (`CR-01.2 A-04`); (6) `multi_res_subband` exige partición de unidad, NOLA y retardo diferencial cero/compensado; (7) `binary_vote` solo referencia diagnóstica.

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` **`strict_independent_lr` obligatorio**: STFT, evaluación de fase/máscara/ratio, `delta_stft`, `rho_cancel_mean`, contadores de fallback e iSTFT separados por canal (`I5 §6.2–6.3`).

### 11. Diversidad y redundancia (marco de 7 ejes)
- `[DOCUMENTED_FACT]` El banco propuesto reúne **4 familias arquitectónicas** (RoFormer + CNN + U-Net TFC-TDF + Híbrido onda) para someter a prueba precisamente diferencias de fase y resolución tiempo-frecuencia (`I5 §5.3.3`). $\Sigma_e$: `UNKNOWN`.

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Cancelación de agudos/transitorios en suma compleja o en onda mal alineada; *comb filtering*; borrado de respiraciones/colas si `log_ratio_geom` usa piso insuficiente; divergencia en $|X_c|\to 0$; inconsistencia STFT tras modificar magnitudes; falsa mejora de SDR incompatible con audición natural (`I5 §7.1`).

### 13. Alternativas comparadas
- **`[RECOMMENDATION]` Contraste base (`I5 §5.3.1`):** `soft_mask_proj` (NOLA verificada, fallback sin passthrough) vs `soft_mask_mag` vs `complex_stft` vs `waveform`.
- **`[DOCUMENTED_FACT]` Exploración acotada (`I5 §5.3.2`–`3`):** `log_ratio_geom` con piso alto en `SDI` vs `SDV` y `multi_res_subband` con `Demucs4 27`.
- **`[DOCUMENTED_FACT]` Desaconsejados como ruta principal (`I5 §5.3`):** `binary_vote` como salida de audio y `Griffin-Lim`/`PGHI` sin referencia a $X_c$. Ruta `Grupo R (22)` de `MVSEP-2/3` aislada en su propia formulación algebraica.

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Resolución contractual de **`D-05`**, **`D-06`** (unidades amplitud vs potencia en `den_eps`), **`D-07`** (guarda en `magnitude_with_mix_phase`), **`D-08`** (`NOLA` vs `COLA`), **aprobación humana pendiente de la adenda `LAB` (`H5-C01..C03`, `H5-N01..N05`)**, redacción de ficha operativa `C5`, y medición experimental de fase entre `40, 46, 25, 27`.

### 15. Síntesis revisada para Cris y Will
- `[DOCUMENTED_FACT]` + `[RECOMMENDATION]` Mantener **`I5` como marco normativo transversal vigente** (sin incorporar aún `H5-C01..N05` hasta aprobación humana), adoptar **`soft_mask_proj` (con verificación `NOLA` de `X_c`)** como dominio comparativo seguro por defecto frente a **`complex_stft`** y **`multi_res_subband`**, mantener `log_ratio_geom` con piso únicamente como **exploración acotada (`I5 §5.3.2`, nunca en `I6`)**, `binary_vote` solo diagnóstico, y `Grupo R (22)` en su ruta separada de `MVSEP-2/3`.

---

## 15. Ficha Individual `C6` — Investigación 6: Consensos híbridos (exploratoria)

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Evaluar **exclusivamente como línea exploratoria** si combinar como máximo **2 etapas algorítmicas + 1 dominio de representación** dentro de tres topologías cerradas (`H1`, `H2`, `H3`) aporta mejora demostrable mediante ablaciones obligatorias **`E1`–`E3`** frente a modelos individuales y familias simples aisladas (`I1`–`I4`). Mientras no exista esa evidencia, **`none_single_family` es obligatorio por defecto (`I6 §1, §5–6`)**.

### 2. Requisitos heredados y estado real
- `[DOCUMENTED_FACT]` **Estado vigente:** **`I6` aprobada documentalmente (`9025a4e9...`)**; ficha operativa de `C6` aún pendiente de redactar; **`E1`–`E3` `NOT_EXECUTED`**; **`C7: NOT_EXECUTED`**. Ninguna topología híbrida cuenta con superioridad demostrada ni está autorizada en producción.
- `[DOCUMENTED_FACT]` **Matriz normativa cerrada (`I6 §2.2` y `§3.2`):**
  1. **`H1` (`H1a` / `H1b`):** exterior `multi_res_subband`; `H1a` combina bancos con pesos lineales `I1` (permite `waveform` interna condicionada en $B \le 4$ con retardo diferencial nulo/compensado y cruces NOLA); `H1b` combina bancos STFT con gating `I3` (solo `soft_mask_proj` o `complex_stft`). Mínimo **$K \ge 2$** (`I6 §2.1, §6.1`).
  2. **`H2`:** macro-ventana estadística de `I4 Mod. 1B` ($\widehat{\mathbf{R}}_{\text{reg},c}$ anti-redundancia ciega como prior estructural) $\to$ gating adaptativo local de `I3 Var. 1` en `soft_mask_proj` o `complex_stft`. **Requiere estrictamente $K \ge 4$** (`I6 §2.1, §6.1`).
  3. **`H3` (`I3 Var. 2 DES` $\to$ `I1` o `Huber I2`):** exige **$K \ge 3$**, dominios exclusivamente `soft_mask_proj`, `soft_mask_mag` o `complex_stft` (**prohíbe `log_ratio_geom`, `waveform`, `multi_res_subband`, mediana tras DES y Tukey tras DES**). En `H3`, `I6 §3.2` (L263–277) distingue rigurosamente tres mecanismos secuenciales:
     - **(a) Subconjunto competente DES ($\mathcal{C}_c(t,b)$):** modelos elegibles por margen/Top-M antes del suavizado temporal.
     - **(b) Soporte efectivo post-suavizado ($\mathcal{A}_c(t,f) = \{k : p_{k,c}(t,f) > 0\}$):** resultante tras el suavizado temporal del vector DES y su **proyección posterior sobre $\mathcal{C}_c(t,b(f))$** (poniendo a cero cualquier peso arrastrado de un modelo excluido en el instante actual). La cardinalidad $|\mathcal{A}_c(t,f)|$ decide la ruta: **Caso A lineal** (`I1`) si $|\mathcal{A}_c|\le 2$; **Caso B Huber IRLS** (`huber_within_des`) si $|\mathcal{A}_c|\ge 3$.
     - **(c) Pesos IRLS de Huber ($w_{k,c}^{(H)}$):** aplicados **únicamente dentro de $\mathcal{A}_c(t,f)$** ponderados por los pesos base fijos $p_{k,c}(t,f)$, con escala robusta protegida $\hat{\sigma}_c(t,f) = \max(\hat{\sigma}_{0,c}, \sigma_{\min,c})$:
       $$w_{k,c}^{(H)}(u_{k,c}^{(r)}) = \min\!\left(1,\ \frac{\delta}{\max(u_{k,c}^{(r)},\ \text{den\_eps})}\right) > 0$$
       (estrictamente positivos, no redescendentes), aceptando la estimación final $\tilde\theta_c$ solo si cumple mejora estricta del objetivo $J_H^{\text{des}}(\tilde\theta_c) < J_H^{\text{des}}(\theta_c^{(0)})$ (de lo contrario retorna deterministamente a $\theta_c^{(0)}$).
- `[DOCUMENTED_FACT]` **Admisión y anti-patrones (`I6 §1.3.C, §6.1`):** exige `source_mix_sha256`, geometría y `target_scope` homogéneo (sin bloquear por metadatos externos temporales/polaridad salvo en bancos internos de `H1`, `D-02`). Prohíbe **`AP-1`** (doble/triple supresión), **`AP-2`** (reutilización circular), **`AP-3`** (robustez con soporte heterogéneo insuficiente), **`AP-4`** (pesos rápidos en onda) y **`AP-5`** (acoplamiento `SDV ↔ SDI`).

### 3. Arquitectura candidata exploratoria para `branch_sdv` (por topología)
- `[RECOMMENDATION]` (Solo para ablaciones futuras autorizadas `E1`–`E3` en `Registered Free` sin *Fullness*):
  - **Para `H1a`/`H1b` ($K=3$):** `Demucs4 Vocals 2023 (27)` *(en `H1a` sujeto a verificar retardo diferencial cero; o `MDX23C 25:7` en `H1b`)* + `BS Roformer 40:81` + `SCNet 46:5`.
  - **Para `H2` ($K=4$ estricto):** `BS Roformer 40:81` + `MelBand Roformer 48:4` + `SCNet 46:5` + `MDX23C 25:7`.
  - **Para `H3` ($K=4$ para poder ejercitar DES $M_{\text{top}}=3$ + Huber $|\mathcal{A}_c|\ge 3$):** `BS Roformer 40:81` (o `171`) + `MelBand Roformer 48:4` + `SCNet 46:5` + `MDX23C 25:7`. *(Con $K=3$, si DES recorta a $M<3$ modelos, $|\mathcal{A}_c|\le 2$ cae siempre a Caso A lineal `I1` y no ejercita Huber `I2` `[INFERENCE]`.)*

### 4. Arquitectura candidata exploratoria para `branch_sdi` (por topología)
- `[RECOMMENDATION]`
  - **Para `H1a`/`H1b` ($K=3$):** `Demucs4 27` (o `MDX23C 25:7`) + `BS Roformer 40:81` + `Sub Roformer 146:189` (o `SCNet 46:5`).
  - **Para `H2` ($K=4$ estricto) y `H3` ($K=4$):** `BS Roformer 40:81` + `Sub Roformer 146:189` *(o `48:4` si comparte banco con `SDV`)* + `SCNet 46:5` + `MDX23C 25:7`.

### 5. Modelos, configuraciones exactas y contabilidad MVSEP
- `[DOCUMENTED_FACT]` `40:81/171` (`opt2=2, opt3=0`), `48:4` (`opt2=2`), `146:189`, `46:5`, `25:7`, `27`.
- `[DOCUMENTED_FACT]` **Contabilidad MVSEP por canción:**
  - `H1` ($K=3$): **`3` ejecuciones** si comparte (`27`, `40:81`, `46:5`), **`4`** si diferencia `146:189` en `SDI`.
  - `H2` / `H3` ($K=4$): **`4` ejecuciones** si comparte (`40:81`, `48:4`, `46:5`, `25:7`), **`5`** si diferencia `146:189` en `SDI`.

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` **`branch_sdv`**: `"other"` (`40, 48, 46, 25`) + `"instrumental"` (`27`). **`branch_sdi`**: `"vocals"` en todos.

### 7. Evaluación conceptual de las tres hipótesis exploratorias (sin declarar superioridad)
- `[INFERENCE]` **`H1` (`multi_res_subband` $\times$ `I1`/`I3`):** explora la hipótesis de compromiso tiempo-frecuencia (ventanas cortas o dominio temporal en graves/transitorios vs ventanas largas en armónicos/sibilancias). No cuenta con ventaja demostrada frente a STFT única (`I6 §5.1`, *Forecast Combination Puzzle*) y exige verificar NOLA, roundtrip y retardo diferencial cero entre bancos.
- `[INFERENCE]` **`H2` (`I4 1B` $\to$ `I3 Var. 1`):** explora si descontar la redundancia empírica entre modelos antes del suavizado local `I3` corrige el sesgo de un clúster homogéneo en conjuntos con $K\ge 4$ mixtos; si falta diversidad o $K<4$, no justifica su coste cuadrático/QP ni el riesgo `AP-2`/`AP-4`.
- `[INFERENCE]` **`H3` (`I3 DES` $\to$ `I1` / `Huber I2`):** explora si filtrar primero por competencia contextual ($\mathcal{C}_c$) y luego amortiguar discrepancias residuales dentro de $\mathcal{A}_c$ supera a `DES` puro o `Huber` puro, asumiendo el riesgo explícito de **doble castigo a detalles débiles** (`I6 §4.1`).

### 8. Cardinalidad propuesta
- `[RECOMMENDATION]` **`H1`:** $K=3$ (`I6` mínimo $K\ge 2$). **`H2`:** **$K=4$ obligatorio** (`I6 §6.1`). **`H3`:** **$K=4$** para ablación con Huber activo (mínimo contractual $K\ge 3$).

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]` Estrictamente cerrada a `I6 §2.2`: `H1` (`multi_res_subband`, `waveform` solo interno en `H1a` $B\le 4$); `H2` (`soft_mask_proj`/`complex_stft`); `H3` (`soft_mask_proj`/`soft_mask_mag`/`complex_stft`; excluye `log_ratio_geom`, `waveform`, `multi_res_subband`).

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` **`strict_independent_lr` obligatorio** en `H1`, `H2` y `H3` (`I6 §6.2`).

### 11. Diversidad y redundancia (marco de 7 ejes)
- `[INFERENCE]` En `H2`, evitar `AP-2` exige calcular $\widehat{\mathbf{R}}_{\text{reg}}$ por macro-ventana como prior estructural anti-redundancia separado del suavizado contextual; evitar también `Karaoke opt2="1"` o `Reverb Removal opt2="0"` junto a `BS 40`. $\Sigma_e$ real: `UNKNOWN`.

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Doble o triple castigo a respiraciones/consonantes/colas (`I6 §4.1`); saltos de soporte $|\mathcal{A}_c|$ entre 2 y 3 en `H3` o de macro-ventana en `H2` (`AP-4`); explosión paramétrica y sobreajuste (*Forecast Combination Puzzle* compuesto); inconsistencia $\delta_{\text{STFT}}$ y coloración en cruces de `H1`; efecto caja negra (`I6 §4`).

### 13. Alternativas comparadas
- **`[DOCUMENTED_FACT]` Opción obligatoria por defecto (`none_single_family`):** usar `C1`, `C2`, `C3` o `C4` simples hasta que `E1`–`E3` demuestren ganancia real sin violar `AP-1..AP-5`.
- **`[DOCUMENTED_FACT]` Combinaciones prohibidas (`DESCARTADAS`):** $\ge 3$ etapas algorítmicas, `log_ratio_geom`/Tukey/mediana tras `DES` (`H3`), `AP-1` (`tukey + wiener`), `AP-4`, `AP-5`.

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Ficha operativa formal de `C6`; definición de bancos y cruces `H1`; umbrales propios `ESS` y `max_cov_cond` de `H2` (sin importar los de `I4` según `CR-01.2 §5`); criterios de inicialización `H3`; y ejecución futura autorizada de **`E1`–`E3`** (`C7: NOT_EXECUTED`).

### 15. Síntesis revisada para Cris y Will
- `[DOCUMENTED_FACT]` + `[RECOMMENDATION]` Mantener **`none_single_family` como política obligatoria por defecto**. Documentar **`H1`, `H2` y `H3` únicamente como hipótesis exploratorias comparables sin prioridad jerárquica demostrada** hasta ejecutar las ablaciones `E1`–`E3` con sus conjuntos mínimos (`H1` $K=3$, `H2` $K=4$ estricto, `H3` $K=4$) una vez que exista autorización expresa (`C7`).
