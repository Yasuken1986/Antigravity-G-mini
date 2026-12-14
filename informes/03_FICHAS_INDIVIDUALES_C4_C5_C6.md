# Fichas Técnicas Individuales: Consensos `C4`, `C5` y `C6`

**Documento parte de:** [`INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS.md`](./INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS.md) · **Secciones cubiertas (§16):** 13 (`C4`), 14 (`C5`) y 15 (`C6`).  
**Esquema aplicado:** 15 puntos obligatorios por ficha (§11.2), comparaciones específicas (§10) y alternativas comparadas (§11.3).

---

## 13. Ficha Individual `C4` — Investigación 4: Consensos estadísticos y probabilísticos

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Modelar la estructura de covarianza o discrepancia entre estimaciones para descontar redundancia estadística y combinar pesos bajo regularización convexa o inferencia probabilística acotada, separando estrictamente el **modo calibrado** (`offline_calibrated_sigma`, con referencias limpias externas) del **modo ciego** (`blind_per_window`, únicamente con matriz de discrepancias centradas $\Omega_c$) (`I4 §1–3`; `C4-v02 §1, §5`).

### 2. Requisitos heredados de su investigación
- `[DOCUMENTED_FACT]` **Estado:** Investigación 4 aprobada documentalmente (`2026-12-09`); diseño `C4 v0.2` disponible con dictamen técnico favorable pero pendiente de aprobación final y sin selección cerrada de modelos, stems ni $K$ (`ENC §7`; `C4-v02 §20.6, §21`).
- `[DOCUMENTED_FACT]` **Cardinalidad contractual (`I4 §6.1`):** Modo calibrado (`1A`/`2C`): **`K >= 2`** con correspondencia exacta al conjunto calibrado sin fuga entre canciones. Modo ciego (`1B`/`3A`/`3B`/`4`): **`K >= 3`** obligatorio, recomendable **`K >= 4`** (`ESS_diff` $\in [1, K-1]$ sobre diferencias centradas; `3CH` exige $K\ge 3$ bajo hipótesis estricta de errores no correlacionados). Si $K < 3$ en modo ciego: suspensión o degradación determinista sujeta a resolver `CR-01.2 D-12` (`prior_weights` en `I1`).
- `[DOCUMENTED_FACT]` **Restricciones por método (`C4-v02 §6–§9`):**
  - **`1B` (Anti-redundancia ciega — candidato principal de `C4`):** minimiza $\mathbf{w}^\top \widehat{\mathbf{R}}_{\text{reg}} \mathbf{w} + \gamma_{\text{prior}} \|\mathbf{w} - \boldsymbol{\pi}\|^2$ en el simplex regularizado (`D-09` abierto sobre si $w_{\min} > 0$ o $\ge 0$).
  - **`1A` / `2C` (GLS calibrado / Predictive Stacking):** bloqueados por defecto mientras no exista dataset limpio representativo y disjunto.
  - **`2A` (Prior Bayesiano externo):** requiere prior independiente de la observación puntual; riesgo de salir de $[0,1]$ en máscaras (`C4-v02 §9.1`).
  - **`2B`:** regularización determinista hacia $\pi$ (sin varianza posterior conjugada).
  - **`3A` (`composite_em_bounded`):** $K \ge 3$ con pesos compuestos fijos $a_k$ derivados de $\Omega_{\text{reg}}$ y varianzas acotadas $[\sigma_{\min}^2, \sigma_{\max}^2]$.
  - **`3B`:** heurística iterativa regularizada separada de EM (sin ascenso monótono).
  - **`4` (3CH / Grubbs):** **exclusivamente diagnóstico secundario** (subdeterminado ante correlaciones cruzadas).
  - **`5` (Wiener posterior):** **exploratorio, fuera de ruta base** por riesgo de atenuación de colas, aire y reverberación (`Exp. D3`).

### 3. Arquitectura candidata para `branch_sdv` (Instrumental $\to$ `SDV`)
- `[RECOMMENDATION]` **Arquitectura recomendada ($K = 4$ mínimo / $K = 5$ ideal para Exp. D1, 3–4 familias):**
  1. `BS Roformer 40:81` (o `40:171` sujeto a cuota `5/día`) — familia `BS-RoFormer`.
  2. `MelBand Roformer 48:4` (`ver 2024.10`) — familia `Mel-Band RoFormer`.
  3. `SCNet 46:5` (`SCNet XL IHF`) — familia `CNN compresiva` (no-RoFormer).
  4. `MDX23C 25:7` (`8K FFT v2`) — familia `TFC-TDF-UNet` (no-RoFormer).
  5. *(Opcional $K=5$ para diagnóstico de redundancia `Exp. D1`)*: `BS PolarFormer 123:158` (`62b`, tercer RoFormer para comprobar si `1B` descuenta peso al clúster RoFormer) o `Demucs4 Vocals 2023 (27)` (4.ª familia híbrida tiempo/espectro).

### 4. Arquitectura candidata para `branch_sdi` (Vocal $\to$ `SDI`)
- `[RECOMMENDATION]` **Arquitectura recomendada ($K = 4$ / $K = 5$):**
  1. `BS Roformer 40:81` (o `40:171`) — familia `BS-RoFormer`.
  2. `Sub Roformer 146:189` — familia `Sub-RoFormer` (alta preservación vocal estándar).
  3. `SCNet 46:5` (`SCNet XL IHF`) — familia `CNN compresiva`.
  4. `MDX23C 25:7` (`8K FFT v2`) — familia `TFC-TDF-UNet`.
  5. *(Opcional $K=5$ para Exp. D1)*: `MelBand Roformer 48:4` (forma trío RoFormer `40+146+48` frente a `SCNet+MDX23C`) o `Demucs4 Vocals 2023 (27)`.

### 5. Modelos y configuraciones exactos
- `[DOCUMENTED_FACT]` Todos verificados en `algorithms.json` el `2026-12-14`: `40:81/171` (`add_opt2=2, add_opt3=0`), `48:4` (`add_opt2=2`), `123:158` (`add_opt2=2`), `146:189`, `46:5`, `25:7`, `27`.
- `[DOCUMENTED_FACT]` **Verificación sobre los dos candidatos adicionales mencionados en `ENC §7` (`C4`) y `§14 P6`:**
  - **`BS Roformer Multi (render_id=63)`:** **`DESCARTADO` de Fase 1 / `C4`** (`MVSEP-2` lo reclasifica exclusivamente a Fase 2; es modelo de 6 stems basado en arquitectura `BS Roformer SW`; origen de su salida `instrum` en API es `UNKNOWN`; usarlo en `C4` violaría la restricción de Fase 1 y además **no aportaría diversidad no-RoFormer**).
  - **`MVSep Multichannel BS (render_id=43)` (`Per-Channel`):** `43:4` (`124b`) es **de pago (`free_daily=0`)**; las variantes gratuitas (`43:0` `BS Roformer`, `43:2` `MelBand`, `43:3` `MelBand XL`) emplean redes RoFormer ya presentes en `40` y `48` (`[INFERENCE]` redundancia directa con `40:81` y `48:4`!). Por tanto se clasifica como **`NO RECOMENDADO POR AHORA`** como entrada de consenso en `C4`, reservándose únicamente para pruebas diagnósticas aisladas de comportamiento estéreo `Per-Channel` vs `Stereo Pairs` (`S5`).

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` **`branch_sdv`**: `"other"` (`40, 48, 123:158, 46, 25`) / `"instrumental"` (`27`). **`branch_sdi`**: `"vocals"` en todos.

### 7. Justificación de cada entrada (`§10 C4` y `§14 P6`)
- `[INFERENCE]` Para que el Método `1B` (anti-redundancia ciega vía $\widehat{\mathbf{R}}_{\text{reg}}$) sea estadísticamente significativo y no se reduzca a regularizar una matriz de clones, el conjunto **necesita** contrastar modelos que compartan familia frente a modelos de familias genuinamente distintas:
  - En la arquitectura de $K=4$ (`40:81 + 48:4/146:189 + 46:5 + 25:7`), `40` y `48`/`146` forman un sub-bloque RoFormer mientras `SCNet` y `MDX23C` aportan dos familias estructuralmente ortogonales (CNN compresiva y U-Net TFC-TDF).
  - En el banco $K=5$ (`3 RoFormer + SCNet + MDX23C`), `C4` dispone exactamente del escenario experimental previsto en **`Exp. D1`** (`I4 §5.2`: un bloque correlacionado de 3 modelos frente a entradas diversas) para observar si $\widehat{\mathbf{R}}_{\text{reg}}$ y `ESS_diff` detectan el agrupamiento de discrepancias y asignan pesos equilibrados sin depender de una calibración $\Sigma_e$ aún inexistente.

### 8. Cardinalidad propuesta
- `[RECOMMENDATION]` **$K=4$ base recomendada** (cumple la recomendación `K >= 4` de `I4 §6.1` y habilita `1B`, `3A`, `3B` y diagnóstico `3CH`/`NNLS`) y **$K=5$ para el Experimento D1** de redundancia. No bajar de $K=4$ en ruta principal de `C4` salvo prueba mínima controlada en $K=3$ (`40:81`, `46:5`, `25:7`).

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]` `mask_stft` (`projected_real`, `magnitude_ratio`) y `complex_stft` (con pesos reales convexos). `waveform` queda restringida a banda completa `B=1` en variantes sin Wiener ni conmutación abrupta. En `1B`, $\Omega_c$ debe regularizarse con $\delta_{lw}$ y $\sigma_{\min}^2$ antes de normalizar a $\widehat{\mathbf{R}}_{\text{reg}}$ para evitar mal condicionamiento (`max_cov_cond`) cuando dos estimaciones son casi colineales (`C4-v02 §7.2`).

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` **`strict_independent_lr` obligatorio**: matrices $\Omega_c$, regularización $\widehat{\mathbf{R}}_{\text{reg},c}$, pesos $\mathbf{w}_c^*$, `ESS_diff` y varianzas independientes para L y R (`C4-v02 §3–4`).

### 11. Diversidad y redundancia
- `[DOCUMENTED_FACT]` Con 3 familias (RoFormer + SCNet + MDX23C) y opción 4.ª (`Demucs4`), `C4` maximiza la diversidad arquitectónica disponible en MVSEP gratuito. `[DOCUMENTED_FACT]` Aun así, **el modo ciego nunca prueba independencia de errores reales ni detecta sesgo común** (`ESS_diff` $\in [1, K-1] \ne$ `ESS_err`).

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Descuento erróneo de un modelo correcto si coincide con otros mientras un modelo con bleed discrepa en solitario (la discrepancia no indica cuál tiene el error real); sobre-regularización hacia el prior uniforme si $\gamma_{\text{prior}}$ o $\delta_{lw}$ es excesivo; bombeo si cambian rápido los pesos entre ventanas (`T_win_sec`); pérdida de aire/reverberación si se activara Método 5 (Wiener).

### 13. Alternativas descartadas o comparadas (§11.3)
- **Alternativa más sencilla ($K=4$):** 2 RoFormer (`40:81`, `48:4` SDV / `146:189` SDI) + `SCNet 46:5` + `MDX23C 25:7` — suficiente para `1B` y `3A` con menor coste MVSEP que $K=5$ (`[RECOMMENDATION]`).
- **Alternativa con mayor diversidad de dominio ($K=5$):** añadir `Demucs4 Vocals 2023 (27)` (arquitectura híbrida onda/espectro, `SDR 9.04/15.35`). Riesgo: su menor SDR base puede aumentar las discrepancias $\Omega$, lo que requiere vigilar si `1B` le otorga peso excesivo por ser "diferente" (`[INFERENCE]`: ¡un modelo malo pero distinto parece menos redundante en modo ciego, por eso el prior $\pi$ en `1B` no debe ser ciegamente uniforme si la fiabilidad difiere mucho!).
- **Descartados en `C4`:** `BS Roformer Multi (63)`, `Multichannel BS 43:4` (pago), `43:0/2/3` (redundantes con `40`/`48`), modelos *Fullness* (`MVSEP-1`), y activación por defecto de `1A`/`2A`/`2C` (sin dataset limpio calibrado) o `5` (Wiener).

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Resolución de `D-09` ($w_{\min} > 0$ vs $\ge 0$), `D-12` (referente `prior_weights` en `I1`), discrepancia `2A` sobre salida de $[0,1]$, calibración de $\delta_{lw}, \sigma_{\min}^2, \gamma_{\text{prior}}, T_{\text{win\_sec}}, \text{max\_cov\_cond}$, disponibilidad real de dataset limpio para `1A`/`2C`, y evaluación auditiva frente a `C1`–`C3`.

### 15. Recomendación final de Antigravity (propuesta)
- `[RECOMMENDATION]` Configurar **`C4` en modo `blind_per_window` con Método `1B` (anti-redundancia ciega)** como ruta principal (y `3A` como contraste experimental avanzado), usando **`K=4` trifamiliar (`40:81/171`, `48:4` o `146:189`, `46:5`, `25:7`)** y banco `K=5` para `Exp. D1`, excluyendo `BS Roformer Multi (63)` y `Multichannel BS (43)` del núcleo de consenso, y manteniendo `1A/2A/2C/5` fuera de la ruta por defecto.

---

## 14. Ficha Individual `C5` — Investigación 5: Fusiones específicas para audio

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Regular la física y matemática de las representaciones de audio (`waveform`, `complex_stft`, `magnitude`+fase, `binary_vote`, `soft_mask`, `ratio`/`log_ratio`/`logit`, `multi_res_subband`) en la sustracción respecto al Mix Original, estableciendo qué dominios y transformaciones son coherentes entre sí y cuáles introducen cancelación, veto de energía o inconsistencia espectral (`I5 §1–3`; `ENC §7`). `C5` es **transversal**: no existe para inventar un nuevo estimador estadístico sino para gobernar las representaciones que alojan a `C1`–`C4` y `C6`.

### 2. Requisitos heredados de su investigación
- `[DOCUMENTED_FACT]` **Estado:** Investigación 5 aprobada documentalmente (`2026-12-09`); ficha operativa pendiente de consolidación tras `CR-01.2` (`D-05`, `D-06`, `D-07`, `D-08` y tres propuestas numéricas pendientes de aprobación humana en `LAB`: `H5-C01..C03`, `H5-N01..N05`, registradas en `CR-01.2 §8`).
- `[DOCUMENTED_FACT]` **Cardinalidad (`I5 §2.1, §6.3`):** $K=0$ suspende; $K=1$ modelo único; **`K >= 2` suficiente** para las rutas de `§2.1` sujetas a sus precondiciones (`binary_vote` es solo diagnóstico y tiene discrepancia `D-05` sobre mayoría estricta vs regla inclusiva).
- `[DOCUMENTED_FACT]` **Fórmulas y guardas críticas (`I5 §1–2, §6.2–6.3`):**
  - Error de sustracción por desfase $\Delta\phi$: $2|S|\sin(|\Delta\phi|/2)$ — un desfase $\ge 60^\circ$ ya produce error de magnitud igual al stem; en contrafase ($180^\circ$) duplica el error en la resta (`SDV = Mix − Ŝ`).
  - **Desigualdad AM-GM en `log_ratio_geom`:** $\prod r_k^{w_k} \le \sum w_k r_k$ — si **un solo modelo** predice ratio nulo/muy cercano a cero en una celda TF (p. ej., pérdida vocal en una consonante), **veta el producto completo**, destruyendo información preservada por todos los demás modelos (`I5 §1.2`).
  - **Prohibición de reconstrucción de fase sin referencia (`Griffin-Lim` / `PGHI`):** inadmisibles en `SDV-SDI` porque no garantizan referencia común de fase respecto a $X_c(t,f)$ para la sustracción lineal (`I5 §1.2`; `CR-01.2 §3`).
  - **Baja energía (`low_energy_fallback_mode`):** en cocientes por $X_c$ cuando $|X_c|^2 \le \text{floor}$, solo `"zero_output"` o `"direct_complex_blend"` — **prohibido** devolver el Mix como passthrough (`I5 §6.3`).
  - **WOLA/NOLA vs COLA:** distinguir verificación de `istft_unmodified_roundtrip_check` (sobre Mix original bajo NOLA/COLA) de la posible inconsistencia espectral tras modificar el espectrograma por máscara/ratio (`I5 §2.2, §6.3`; `CR-01.2 D-08`).

### 3. Arquitectura candidata para `branch_sdv` (Banco de contraste de representaciones)
- `[RECOMMENDATION]` Aunque `C5` regula cualquier arquitectura válida de `C1`–`C4`/`C6`, para los experimentos comparativos propios de `C5` (`I5 §5.2`) en `branch_sdv` se propone un **banco multidomain $K=4$ de 4 familias reales**:
  - `BS Roformer 40:81` (`mask`/espectral Transformer) + `SCNet 46:5` (CNN subbanda) + `MDX23C 25:7` (`TFC-TDF` `8K FFT`) + `Demucs4 Vocals 2023 (27)` (híbrido **onda + espectro**, para exponer precisamente diferencias reales de fase propia frente a modelos puramente espectrales). *(Opcional comparación `allow_resample=0`: `MDX B 23:11` `Inst_HQ_4` / `Demucs4 HT 20:0`.)*

### 4. Arquitectura candidata para `branch_sdi` (Banco de contraste de representaciones)
- `[RECOMMENDATION]` Banco multidomain $K=4$ de 4 familias reales para `SDI`:
  - `BS Roformer 40:81` + `Sub Roformer 146:189` + `SCNet 46:5` + `Demucs4 Vocals 2023 (27)` (o `MDX23C 25:7` en experimentos puramente espectrales cuando `Demucs4` introduzca demasiada diferencia de fase).

### 5. Modelos y configuraciones exactos
- `[DOCUMENTED_FACT]` `40:81` (`add_opt2=2, add_opt3=0`), `146:189`, `46:5`, `25:7`, `27` (y `23:9/11` o `20:0` con `allow_resample=0` si se requiere aislar el efecto de `allow_resample=1` en el laboratorio). Todos `Registered Free` estándar verificados el `2026-12-14`.

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` **`branch_sdv`**: `"other"` (`40, 46, 25`) + `"instrumental"` (`27`, o `"instrum"` en `23`). **`branch_sdi`**: `"vocals"` en todos.

### 7. Justificación de cada entrada y rol especial de `Reverb Removal (22)` / `Karaoke (49)` (`§10 C5` & `§14 P7`)
- `[INFERENCE]` **Por qué `C5` exige probar juntos modelos espectrales (`40, 46, 25`) e híbrido tiempo-espectro (`27`):** la literatura y la estructura física de `I5` muestran que `soft_mask_proj`, `complex_stft` y `magnitude_with_cpx_phase` se comportan distinto precisamente cuando los modelos tienen fases divergentes o resoluciones STFT diferentes (`8K FFT` de `MDX23C` vs bandas de `RoFormer` vs rama temporal de `Demucs4`). Si todos los modelos compartieran exactamente la misma fase del Mix, la diferencia crítica entre Vía A y Vía B quedaría oculta.
- `[DOCUMENTED_FACT]` **Tratamiento en `C5` de `Reverb Removal (22)` (`Grupo R`) y `Karaoke (49)` (`Grupo K`):**
  - `MVSEP-2` y `MVSEP-3` fijan que `Reverb Removal (22)` en Fase 1 opera mediante identidades algebraicas específicas (`SDV1 = M − B`, `SDV2 = M − A + D_R`) sobre salidas acopladas (`A=restored`, `B=instrum`, `D_R=noreverb/dry`).
  - Por restricción de `C5` (`I5`) e `I2`: **no es matemáticamente lícito** introducir `D_R` (seco) junto a `vocals` húmedas en `log_ratio_geom` (veto AM-GM en todas las colas de reverberación) ni en `soft_mask_proj` estándar sin transformar o aislar la ruta algebraica propia de `Grupo R`. Tampoco pueden sumarse `A` y `D_R` como estimaciones independientes (doble conteo de la misma fuente base).

### 8. Cardinalidad propuesta
- `[RECOMMENDATION]` **$K=3$ o $K=4$** por rama (suficiente para `K >= 2` de `I5` y permite comparaciones `complex_stft` vs `soft_mask_proj` vs `soft_mask_mag` vs `multi_res_subband` con control de fase).

### 9. Compatibilidad matemática y de representación (`§10 C5` & `§14 P7`)
- `[DOCUMENTED_FACT]` **Matriz de restricciones obligatorias de `C5` sobre todos los consensos:**
  1. `waveform` y `complex_stft` exigen coherencia de fase entre entradas; combinar modelos con retardo/desfase no compensado provoca cancelación $2|S|\sin(|\Delta\phi|/2)$.
  2. `soft_mask_proj` descarta cuadratura y adopta fase del Mix; `soft_mask_mag` ignora signo y contrafase (riesgo de ganancia positiva en regiones invertidas).
  3. `magnitude_with_cpx_phase` exige cascada fasor $\to$ fase Mix condicionada $\to$ fallback sin inventar fase (`Griffin-Lim`/`PGHI` prohibidos).
  4. `log_ratio_geom` y `logit_mask` exigen pisos positivos estrictos y sufren **veto de cero** (prohibidos tras `DES` en `I6 H3` y peligrosos para colas/respiraciones).
  5. `relative_stem_ratio` ($\alpha$-Wiener interno) exige **ambos stems del mismo modelo**, sin compartir denominador entre `branch_sdv` y `branch_sdi` (`CR-01.2 A-04`).
  6. `multi_res_subband` exige bancos con cruces partición de unidad / NOLA y retardo diferencial cero o compensado exactamente dentro del propio grafo de análisis/síntesis.
  7. `binary_vote` es **exclusivamente diagnóstico**, nunca salida principal de audio (`I5 §6.2`).

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` **`strict_independent_lr` obligatorio**: STFT, estimación de fase/máscara/ratio, contadores de cancelación, fallbacks de baja energía y síntesis iSTFT separados por canal (`CR-01.2 §4`).

### 11. Diversidad y redundancia
- `[INFERENCE]` En `C5`, la diversidad crítica es de **generación de fase y resolución tiempo-frecuencia** (Transformer bandas `40`/`146` + CNN subbanda `46` + U-Net TFC-TDF `25` + híbrido onda `27`), no el número bruto de checkpoints.

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Pérdida de agudos y transitorios por suma compleja incoherente; borrado de respiraciones/colas en `log_ratio_geom` por veto AM-GM; explosión numérica en baja energía del Mix (`den_eps` vs `mix_energy_floor`, `D-06` y `D-07`); inconsistencia de fase tras modificar magnitudes (`sin` garantizar reconstrucción perfecta); falsas ganancias aparentes de SDR que suenan antinaturales en escucha (`I5 §7`).

### 13. Alternativas descartadas o comparadas (§11.3)
- **Ruta más sencilla y segura (referencia transversal para `C1`–`C4`):** `soft_mask_proj` sobre STFT común NOLA (`B=1` o subbandas suaves) con fallback `zero_output` / `direct_complex_blend` en baja energía (`[RECOMMENDATION]`).
- **Ruta intermedia con fase propia:** `complex_stft` o `multi_res_subband` (usado en `H1b`) cuando los modelos acrediten coherencia de fase (`[RECOMMENDATION]`).
- **Rutas descartadas como salida principal:** `binary_vote`, reconstrucción de fase sin referencia (`Griffin-Lim`/`PGHI`), `log_ratio_geom` sin piso ni validación de veto, `unbounded_ratio_clipped` >1 sin control de sobre-sustracción, y mezcla directa de `Reverb Removal (22)` con stems wet (`[DOCUMENTED_FACT]`).

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Resolución contractual de **`D-05`** (voto), **`D-06`** (unidades amplitud vs potencia de `den_eps`), **`D-07`** (baja energía en `magnitude_with_mix_phase`), **`D-08`** (esquema de verificación STFT), dictamen humano sobre las propuestas `H5-C01..C03`/`H5-N01..N05` de `LAB`, y medición real de coherencia de fase entre `40`, `46`, `25` y `27`.

### 15. Recomendación final de Antigravity (propuesta)
- `[RECOMMENDATION]` Fijar **`soft_mask_proj` (con `NOLA` verificada y guardas de baja energía)** como representación base transversal segura para comparar `C1`–`C4`, mantener **`complex_stft`** como contraste obligatorio de fase propia y **`multi_res_subband`** como estructura habilitante para `H1` en `C6`, prohibiendo `log_ratio_geom`, `binary_vote` y `Griffin-Lim` en producción, y aislando `Reverb Removal (22)` en su propia ruta algebraica independiente.

---

## 15. Ficha Individual `C6` — Investigación 6: Consensos híbridos (exploratoria)

### 1. Objetivo y naturaleza del consenso
- `[DOCUMENTED_FACT]` Evaluar **exclusivamente de forma exploratoria** si combinar dos etapas algorítmicas de familias distintas (`I1`–`I4`) dentro de un único dominio (`I5`) supera de forma demostrable a las familias simples aisladas y a los modelos individuales mediante ablaciones obligatorias (`E1`–`E3`), manteniendo `none_single_family` como opción por defecto mientras no exista dicha evidencia (`I6 §1, §5–6`; `CR-01.2 §3`).

### 2. Requisitos heredados de su investigación
- `[DOCUMENTED_FACT]` **Estado:** Investigación 6 aprobada documentalmente (`2026-12-09`); ficha operativa por completar; **`C7: NOT_EXECUTED`** (`I6 §8`; `ENC §7`).
- `[DOCUMENTED_FACT]` **Tope estructural absoluto:** máximo **2 etapas algorítmicas + 1 dominio de representación** dentro de la lista cerrada de **tres topologías híbridas ortogonales (`I6 §1.3, §2.2`)**:
  1. **`H1` (`H1a` / `H1b`):** Multi-resolución por subbandas (`I5 multi_res_subband`, $B \le 4$ en `H1a`) combinada con pesos lineales de `I1` (`H1a`, permite `waveform` interna condicionada en bandas bajas) o con gating adaptativo de `I3` (`H1b`, solo `soft_mask_proj` o `complex_stft`). Mínimo **$K \ge 2$** (`H1` válido desde 2 entradas con sus guardas internas).
  2. **`H2`:** Macro-ventana estadística de `I4 Mod. 1B` ($\widehat{\mathbf{R}}_{\text{reg},c}$ anti-redundancia ciega como prior estructural) $\to$ gating adaptativo local de `I3 Var. 1` (softmax suave) dentro de `soft_mask_proj` o `complex_stft`. **Requiere estrictamente $K \ge 4$** (`I6 §2.1, §6.1`).
  3. **`H3`:** Selección dinámica `DES` de `I3 Var. 2` sobre $K \ge 3$ $\to$ fusión lineal `I1` (si soporte efectivo $|\mathcal{A}_c(t,f)| \le 2$) o **Huber IRLS suave** de `I2` (solo si $|\mathcal{A}_c(t,f)| \ge 3$ y escala positiva). Dominios permitidos: `soft_mask_proj`, `soft_mask_mag` o `complex_stft` (**prohíbe `log_ratio_geom`, `waveform`, `multi_res_subband`, mediana tras DES y Tukey tras DES**).
- `[DOCUMENTED_FACT]` **Reglas de admisión y anti-patrones (`I6 §1.3.C, §6.1`):** exige `source_mix_sha256`, geometría y `target_scope` homogéneo (sin exigir metadatos externos temporales/polaridad como bloqueo salvo en los controles internos de bancos de `H1`, `D-02`). Prohíbe expresamente **`AP-1`** (doble/triple supresión en cascada), **`AP-2`** (reutilización circular de evidencia), **`AP-3`** (robustez con $K=2$ o $K=3$ heterogéneo sin soporte), **`AP-4`** (pesos rápidos muestra a muestra en onda) y **`AP-5`** (acoplamiento SDV $\leftrightarrow$ SDI).

### 3. Arquitectura candidata para `branch_sdv` (diferenciada por topología `H1` / `H2` / `H3`)
- `[RECOMMENDATION]` **Conjuntos mínimos justificados por topología (todos `Registered Free` estándar sin *Fullness*):**
  - **Para `H1a`/`H1b` ($K=3$, énfasis en resolución baja/media vs alta):** `Demucs4 Vocals 2023 (27)` (ancla híbrida onda/bajas frecuencias para `H1a` si verifica retardo diferencial cero/compensado en banco bajo) + `BS Roformer 40:81` (precisión de altas frecuencias y `Bleedless`) + `SCNet 46:5` (CNN subbanda). *(En `H1b`, `MDX23C 25:7` puede sustituir a `27` para trabajar todo en `soft_mask_proj` / `complex_stft`.)*
  - **Para `H2` ($K=4$ estricto, 3 familias reales para que `I4 1B` aporte información distinta a `I3`):** `BS Roformer 40:81` + `MelBand Roformer 48:4` + `SCNet 46:5` + `MDX23C 25:7`. *(Aquí sí se justifica `K=4`: 2 RoFormer permiten que $\widehat{\mathbf{R}}_{\text{reg}}$ descuente su redundancia frente a `SCNet` y `MDX23C` antes del gating `I3`.)*
  - **Para `H3` ($K=4$, para que `DES` con $M_{\text{top}}=3 < K=4$ permita activar Huber IRLS $|\mathcal{A}_c|\ge 3$):** `BS Roformer 40:171` (o `81`) + `MelBand Roformer 48:4` + `SCNet 46:5` + `MDX23C 25:7`. *(Nota: con $K=3$, si `DES` recorta a $M<3$, cae siempre a lineal `I1` y nunca ejercita la etapa Huber de `H3` — por eso `K=4` es necesario si se quiere probar `H3` con Huber activo `[INFERENCE]`.)*

### 4. Arquitectura candidata para `branch_sdi` (diferenciada por topología `H1` / `H2` / `H3`)
- `[RECOMMENDATION]`
  - **Para `H1a`/`H1b` ($K=3$):** `Demucs4 Vocals 2023 (27)` (o `MDX23C 25:7`) + `BS Roformer 40:81` + `Sub Roformer 146:189` (protege cuerpo vocal medio/grave en `SDI`).
  - **Para `H2` ($K=4$ estricto):** `BS Roformer 40:81` + `Sub Roformer 146:189` + `SCNet 46:5` + `MDX23C 25:7`.
  - **Para `H3` ($K=4$):** `BS Roformer 40:171` (o `81`) + `Sub Roformer 146:189` + `SCNet 46:5` + `MDX23C 25:7`.

### 5. Modelos y configuraciones exactos
- `[DOCUMENTED_FACT]` Mismos identificadores verificados al `2026-12-14`: `40:81` / `40:171` (`add_opt2=2, add_opt3=0`), `48:4` (`add_opt2=2`), `146:189`, `46:5`, `25:7`, `27`. Ninguno incluye *Fullness*, Ensembles ni modos de pago.

### 6. Stems requeridos
- `[DOCUMENTED_FACT]` **`branch_sdv`**: `"other"` (`40, 48, 46, 25`) + `"instrumental"` (`27`). **`branch_sdi`**: `"vocals"` en todos.

### 7. Justificación de cada topología híbrida (`§10 C6` y `§14 P8`)
- **`H1` (`multi_res_subband` $\times$ `I1`/`I3`):** `[INFERENCE]` Es la topología con **mayor fundamento físico directo** en audio musical: las frecuencias graves/transitorios (ataques de bombo/bajo, cuerpo vocal fundamental) requieren mayor resolución temporal (`waveform` o ventana STFT corta), mientras armónicos altos, sibilancias y aire vocal exigen mayor resolución frecuencial (ventana STFT larga). Permite operar desde $K=2$–$3$, pero requiere verificar estrictamente NOLA, roundtrip y retardo diferencial cero entre bancos (`I6 §6.1`).
- **`H2` (`I4 1B` $\to$ `I3 Var. 1`):** `[INFERENCE]` Tiene justificación conceptual clara **solo cuando el conjunto contiene redundancia de familia** (p. ej., 2–3 RoFormer + 2 no-RoFormer con $K \ge 4$): `I4 1B` corrige el prior uniforme que en `I3` sobreponderaría al clúster RoFormer, pasando un prior anti-redundante a `I3` por macro-ventana antes del suavizado local. Sin diversidad real o con $K<4$, `H2` colapsa al prior uniforme y no justifica su complejidad (`I6 §2.1`).
- **`H3` (`I3 DES` $\to$ `I1` / `Huber I2`):** `[INFERENCE]` Justificable únicamente cuando se espera que en ciertos segmentos un modelo concreto falle de forma aislada *dentro* del subconjunto preseleccionado por contexto (`DES`), necesitando primero descartar modelos inapropiados al régimen y luego amortiguar un outlier residual con Huber suave (sin expulsión dura de mediana/Tukey, `AP-3`). Con $K=3$ si DES selecciona 2 modelos, ni siquiera activa Huber (`I6 §2.1`); requiere $K \ge 4$ para evaluar DES+Huber (`[INFERENCE]`).

### 8. Cardinalidad propuesta
- `[RECOMMENDATION]` **`H1`:** $K=3$ (`27`/`25:7` + `40:81` + `46:5`/`146:189`). **`H2`:** **$K=4$ obligatorio** (o $K=5$ para diagnóstico fuerte de redundancia). **`H3`:** **$K=4$** cuando se pruebe DES $M_{\text{top}}=3$ + Huber (y $K=3$ solo si se limita a rama lineal `I1`).

### 9. Compatibilidad matemática y de representación
- `[DOCUMENTED_FACT]` Estrictamente cerrada a la **matriz normativa `I6 §2.2`**:
  - `H1`: exterior `multi_res_subband`; bancos internos `soft_mask_proj` o `complex_stft` (`waveform` solo en `H1a` con $B \le 4$ y retardo diferencial nulo/compensado).
  - `H2`: exterior e interior en `soft_mask_proj` o `complex_stft`.
  - `H3`: `soft_mask_proj`, `soft_mask_mag` o `complex_stft`; excluidos `log_ratio_geom`, `waveform` y `multi_res_subband`.

### 10. Independencia estéreo
- `[DOCUMENTED_FACT]` **`strict_independent_lr` obligatorio** en `H1`, `H2` y `H3`: topología efectiva, etapas desactivadas, comprobaciones de bancos, `ESS` local de `H2` y soporte `DES`/`IRLS` de `H3` se calculan y reportan por separado en L y R (`CR-01.2 §4`).

### 11. Diversidad y redundancia
- `[INFERENCE]` `H2` exige explícitamente evitar `AP-2` (reutilizar evidencia circularmente): $\widehat{\mathbf{R}}_{\text{reg}}$ se calcula por macro-ventana de forma ciega solo para construir el prior estructural anti-redundancia hacia `I3`, nunca como "verdad terreno bayesiana". También debe evitarse mezclar `Karaoke add_opt2="1"` o `Reverb Removal add_opt2="0"` con modelos `BS Roformer 40` que puedan duplicar su etapa oculta.

### 12. Riesgos acústicos
- `[DOCUMENTED_FACT]` Artefactos en cruces de frecuencia si los filtros de bancos de `H1` no cumplen partición de unidad / NOLA o tienen desfase diferencial; oscilación de pesos si `H2` concatena variaciones rápidas de `I4` y `I3` (`AP-4`); degradación por doble supresión si se violara `AP-1`; complejidad de cómputo y calibración sin mejora auditiva demostrable sobre `C1`–`C4` simples (`I6 §4`).

### 13. Alternativas descartadas o comparadas (§11.3)
- **Alternativa más sencilla (OBLIGATORIA por contrato `I6` como línea base de entrada):** **`none_single_family`** (`C1`, `C2`, `C3` o `C4` aislados). Ninguna topología `H1`–`H3` debe pasar a producción sin superar las ablaciones **`E1`–`E3`** contra modelos individuales y familias simples aisladas (`I6 §5.2`).
- **Topologías o combinaciones prohibidas (`DESCARTADAS`):** cualquier híbrido con 3 etapas algorítmicas, uso de `log_ratio_geom`/Tukey/mediana tras `DES` (`H3`), Wiener posterior tras mediana/Tukey (`AP-1`), pesos rápidos en `waveform` (`AP-4`), o cualquier acoplamiento `SDV ↔ SDI` (`AP-5`).

### 14. Información pendiente
- `[DOCUMENTED_FACT]` / `[PENDING_EXPERIMENTAL_VALIDATION]` Definición de bancos, cruces y retardo interno en `H1`; umbrales propios de `ESS` y `max_cov_cond` en `H2` (sin copiar calibración de `I4` según `CR-01.2 §5`); inicializaciones y criterios de soporte efectivo en `H3`; y ejecución futura autorizada de las ablaciones **`E1`–`E3`** (`C7: NOT_EXECUTED`).

### 15. Recomendación final de Antigravity (propuesta)
- `[RECOMMENDATION]` Mantener **`none_single_family`** como configuración por defecto de producción hasta completar las ablaciones `E1`–`E3`. En el plan de investigación experimental futuro, priorizar en este orden: **(1) `H1b` / `H1a`** ($K=3$, `40:81` + `46:5`/`146:189` + `27`/`25:7`) por su sólido fundamento acústico multirresolución, y **(2) `H2`** ($K=4$, `40:81` + `48:4`/`146:189` + `46:5` + `25:7`) para mitigar el sesgo de clúster RoFormer en `I3`, dejando **`H3`** como tercera opción condicionada a observar fallos locales de outliers dentro de subconjuntos seleccionados.
