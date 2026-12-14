# Informe Técnico Comparativo y Propuesta Arquitectónica para los Seis Consensos (`C1`–`C6`) — Proyecto `SDV-SDI_SGM`

**Tipo de entregable:** Investigación comparativa estrictamente documental y propuesta arquitectónica para auditoría independiente de **Cris** y decisión final de **Will** (propietario del proyecto).  
**Fecha de corte documental y verificación en vivo de MVSEP:** `2026-12-14`.  
**Estado de ejecución del proyecto:** `DOCUMENTACIÓN_EN_REVISIÓN` · `IMPLEMENTACIÓN: NOT_IMPLEMENTED` · `PRUEBAS_MVSEP: NOT_EXECUTED` · `AUDIO_REAL: NOT_EXECUTED` · `C7: NOT_EXECUTED`.

---

## Mapa del informe modular (correspondencia con §16 del encargo)

De conformidad con la sección 16 de [`ENCARGO_ANTIGRAVITY_ARQUITECTURA_SEIS_CONSENSOS_d9b2765c.md`](../public/assets/aistudio/ENCARGO_ANTIGRAVITY_ARQUITECTURA_SEIS_CONSENSOS_d9b2765c.md), este informe se organiza en cinco archivos Markdown enlazados en orden lógico de lectura y auditoría:

| Orden | Archivo | Secciones (§16) cubiertas | Entregables (§11 / §14) incluidos |
| :--- | :--- | :--- | :--- |
| **0 (Índice)** | [`INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS.md`](./INDICE_INFORME_ARQUITECTURA_SEIS_CONSENSOS.md) *(este archivo)* | **1.** Resumen ejecutivo · **2.** Fuentes consultadas y versiones · **3.** Metodología y clasificación epistémica | Marco de auditoría, resolución documental de la tensión normativa MVSEP y guía de lectura |
| **1** | [`01_ANALISIS_TRANSVERSAL_Y_MATRIZ_MAESTRA.md`](./01_ANALISIS_TRANSVERSAL_Y_MATRIZ_MAESTRA.md) | **4.** Compatibilidad matemática · **5.** Modelos y stems · **6.** *Fullness* vs. *Bleedless* · **7.** Diversidad y correlación · **8.** Independencia estéreo · **9.** Matriz maestra C1–C6 | Análisis transversal (§9.1–§9.10) y **§11.1 Matriz maestra comparativa C1–C6** |
| **2** | [`02_FICHAS_INDIVIDUALES_C1_C2_C3.md`](./02_FICHAS_INDIVIDUALES_C1_C2_C3.md) | **10.** Ficha C1 · **11.** Ficha C2 · **12.** Ficha C3 | **§11.2 Fichas de 15 puntos** (C1–C3), comparaciones §10 y alternativas §11.3 |
| **3** | [`03_FICHAS_INDIVIDUALES_C4_C5_C6.md`](./03_FICHAS_INDIVIDUALES_C4_C5_C6.md) | **13.** Ficha C4 · **14.** Ficha C5 · **15.** Ficha C6 | **§11.2 Fichas de 15 puntos** (C4–C6), comparaciones §10 y alternativas §11.3 |
| **4** | [`04_DESCARTES_RIESGOS_ARQUITECTURA_GLOBAL_Y_CIERRE.md`](./04_DESCARTES_RIESGOS_ARQUITECTURA_GLOBAL_Y_CIERRE.md) | **16.** Descartes y alternativas · **17.** Matriz de riesgos · **18.** Arquitectura global · **19.** Decisiones pendientes y §14 · **20.** Limitaciones · **21.** Fuentes y referencias | **§11.3–§11.6**, respuestas expresas a las **13 preguntas de §14**, inventario de discrepancias (`D-01`..`D-12`) y bibliografía trazada |

---

## 1. Resumen ejecutivo

### 1.1 Alcance y postura metodológica
- `[DOCUMENTED_FACT]` Las seis investigaciones oficiales (`Investigacion_1` a `Investigacion_6`) fijan los contratos matemáticos de fusión y preservación dual (`SDV = Mix − Ŝ_inst`, `SDI = Mix − Ŝ_voc`) con ramas independientes, sin downmix mono, sin exigir `SDV + SDI = Mix` y sin autorización para ejecutar pruebas de audio, modificar motores archivados ni iniciar `C7` (`C7: NOT_EXECUTED`).
- `[DOCUMENTED_FACT]` Ninguna de las seis líneas cuenta con validación auditiva ni evaluación perceptual con música real en el estado actual del proyecto; los pilotos existentes (`C1` con 34 PASS y `C3` con 56 PASS acumulados y 1 FAIL histórico de metadata WAV `D06`) son únicamente pruebas sintéticas limitadas al código del piloto.
- `[RECOMMENDATION]` Este informe no declara ningún consenso ni modelo como ganador. Propone una arquitectura modular diferenciada por consenso y por rama (`branch_sdv` frente a `branch_sdi`) que alinea los contratos matemáticos de `I1`–`I6` con la realidad verificada del catálogo MVSEP gratuito a fecha `2026-12-14`.

### 1.2 Hallazgo central: tensión normativa entre el diseño `Core-4`/`Core-5` y la restricción MVSEP gratuita sin *Fullness*
Durante la auditoría cruzada de las fuentes se detectó una fractura normativa crítica entre dos grupos de documentos del propio proyecto —tensión que este informe documenta sin ocultarla ni alterar unilateralmente los contratos aprobados—:

1. **Bloque `C1`–`C3` / `modelos_MVSEP_410890c5.md` (`Core-4` y `Core-5`):**
   - `[DOCUMENTED_FACT]` El informe `modelos_MVSEP_410890c5.md` (elaborado sin acceso al texto completo de `Investigacion_6` y antes de la poda de planes gratuitos) propuso el conjunto `Core-4` (`BS Roformer 40:171`, `MelBand Roformer 48:11` o `48:4`, `BS PolarFormer 123:163`, `Sub Roformer 146:189`) y sugirió especialistas como `HyperACE v2` (`40:142`/`143`), `BS 172`, `Sub 190`, `BS Roformer Multi (63)` en Fase 1, `Ensemble 26:5/10` y formatos `WAV 32-bit float` / `FLAC 24-bit`.
   - `[DOCUMENTED_FACT]` El diseño operativo `C2 v0.4` incorporó `Core-5` (`Core-4` + `HyperACE v2 142/143`) por decisión condicionada del propietario, dejando constancia literal en su §3.2 de que no disponía localmente de `modelos MVSEP.md` y de que la compatibilidad e identificadores quedaban `PENDIENTE DE VERIFICACIÓN`. `C3 v0.2` (§7.2) listó igualmente `171`, `142`, `Mel 7`, `163-L1`, `190` y `Mel 6/8` como candidatos de `v0.1` pendientes de cotejo.

2. **Bloque correctivo posterior (`modelos_MVSEP_d3a21fa0.md`, `aclaracion_alcance_fase1_fase2_modelos_MVSEP.md`, `correccion_procedencia_stems_reverb_removal_karaoke.md`) y verificación en vivo MVSEP (`2026-12-14`):**
   - `[DOCUMENTED_FACT]` Los documentos correctivos restringieron la Fase 1 al nivel **Registered Free** (`output_format=1/2` WAV/FLAC 16-bit nominal, máx. 50/día, 100 MB, 10 min), prohibiendo **Ensembles** (`26, 28, 30`), opciones de pago (`Overlap=8`, `Multichannel BS 43:4`, `WAV 32f`/`FLAC 24b` de pago) y toda variante o salida etiquetada o perfilada como **Fullness**.
   - `[DOCUMENTED_FACT]` La consulta en vivo a `https://mvsep.com/api/app/algorithms`, `/en/plans`, `/en/full_api` y `/en/news` el `2026-12-14` confirma exactamente los motivos de choque con `Core-4`/`Core-5`:
     - `BS PolarFormer 123:163` (`124 bands`) **no tiene selector `add_opt3`** y su campo `output_variants` (`n=289`) **emite siempre** `vocals-fullness-level-1` e `instrumental-fullness-level-1`, quedando fuera de una lista libre de *Fullness*; en cambio, `BS PolarFormer 123:158` (`62 bands`, `n=10`) emite únicamente `{"other":"Other","vocals":"Vocals"}`.
     - `MelBand Roformer 48:11` (`becruily deux`) figura en la tabla oficial de MVSEP con la nota *"Max vocals and instrum fullness, but noisy"* (`Vocals fullness = 22.81`, `Vocals bleedless = 29.78`), mientras que `48:4` (`ver 2024.10`) es estándar limpio (`Vocals fullness = 16.92`, `Vocals bleedless = 37.78`).
     - `BS Roformer 40:142` (`HyperACE v2 instrum`) carece de la etiqueta "fullness" en `add_opt1`, pero en la tabla oficial de MVSEP presenta **`Instrum fullness = 37.95`** (superior al propio `unwa high instrum fullness 85` con `34.72` y `172` con `34.76`) y una caída de **`Instrum bleedless` a `37.97`** (frente a `49.85` en `171` y `49.12` en `81`); `40:143` (`HyperACE v2 vocals`) baja a `Vocals bleedless = 34.12` (frente a `39.18` en `171`).
     - `BS Roformer 124 bands (40:171)` muestra en la API en vivo `price_rules: free_daily = 5` (actualizado el `2026-11-19`), lo que explica y resuelve la discrepancia frente al texto antiguo de `/en/news` (`2026-10-15`, que aún decía *"temporarily available only to paid users"*): es utilizable gratuitamente en modo `add_opt3="0"` (*Standard*), pero **limitado a 5 separaciones diarias** compartidas entre todos los ensayos que lo incluyan.
     - `BS Roformer Multi (63)` pertenece **exclusivamente a Fase 2** (descomposición de `SDI`) y no debe usarse como entrada binaria de Fase 1; además el origen de su clave `instrum` en la API es `UNKNOWN`.
     - **Concentración arquitectónica:** tanto `Core-4` como `Core-5` y `Multichannel BS (43:0/2/3)` pertenecen **en un 100 % a variantes de la familia RoFormer** (band-split / mel-band / polar / sub-band transformers).

### 1.3 Propuesta sintética de resolución para Cris y Will
- `[RECOMMENDATION]` Mantener una **arquitectura de doble carril documental claramente separada**:
  1. **Base Estándar Limpia (`Registered Free`, sin *Fullness*, Fase 1):** sustituye `123:163` por `123:158` (`62b`), fija `MelBand` en `48:4` (descartando `48:11`), usa `40:171` (`add_opt3="0"`, sujeto a cuota `free_daily=5`) o `40:81` (`ver 2025.07`, sin cuota diaria especial) y `146:189` (`Sub Roformer`), e introduce **diversidad arquitectónica genuina no-RoFormer** mediante `SCNet (46:5` `SCNet XL IHF` o `46:2`), `MDX23C (25:7)` y, en rutas compatibles de banda completa o contraste temporal, `Demucs4 Vocals 2023 (27)` / `MDX B (23:9/11)`.
  2. **Carril de Contraste Condicional (`Core-5` / `C2 v0.4`):** se documenta únicamente como perfil heredado de `C2 v0.4` sujeto a que Will decida expresamente si mantiene `HyperACE v2 (142/143)` como excepción controlada de especialista o si adopta la base limpia sin *Fullness* también en `C2`.
- `[INFERENCE]` Esta separación evita violar `C2 v0.4` sin autorización y, al mismo tiempo, impide propagar por inercia modelos con *Fullness* implícita/explícita, cuotas restringidas o homogeneidad exclusivamente RoFormer a `C3`, `C4`, `C5` y `C6`.

---

## 2. Fuentes consultadas y versiones

| ID fuente | Documento / Endpoint | Ubicación / URL | Revisión / Commit / Fecha | Rol jerárquico |
| :--- | :--- | :--- | :--- | :--- |
| **ENC** | Encargo técnico oficial | `public/assets/aistudio/ENCARGO_ANTIGRAVITY_ARQUITECTURA_SEIS_CONSENSOS_d9b2765c.md` | SHA archivo local (`2026-12-14`) | Mandato y criterios de cierre |
| **IDX** | Índice oficial de investigaciones | `Yasuken1986/G-mini_v2/public/investigaciones/README.md` | Commit `9025a4e951763216c53e8af00cd30da59b5886ac` | Contrato marco (`I1`–`I6`) |
| **I1**–**I6** | Seis investigaciones oficiales (`Investigacion_1` a `Investigacion_6`) | `public/investigaciones/Investigacion_*.md` | Commit `9025a4e951763216c53e8af00cd30da59b5886ac` | **Fuente primaria normativa matemática** |
| **AUD-12** | Auditoría técnica previa Inv. 1 e Inv. 2 | `public/investigaciones/Auditoria_Tecnica_Inv1_Inv2.md` | Local en workspace | Antecedente de auditoría |
| **PLAN** | Plan de investigación de consensos | `public/assets/aistudio/Plan_Investigacion_Consensos_SDV_SDI_d52510ea.md` | Local en workspace | Principios rectores y etapas 1–8 |
| **CONT** | Documento Maestro de Continuidad | `public/assets/aistudio/SDV-SDI_SGM_DOCUMENTO_MAESTRO_CONTINUIDAD_2026-12-13_3cfc859b.md` | Corte `2026-12-13` (SHA `3cfc859b...`) | Continuidad operativa |
| **MVSEP-0** | Informe inicial de modelos MVSEP (3 bloques) | `public/assets/aistudio/modelos_MVSEP_410890c5.md` | Previo a Inv. 6 y poda Free | Referencia histórica / base inicial `Core-4` |
| **MVSEP-1** | Complemento correctivo MVSEP (Bloques 1/2 y 2/2) | `public/assets/aistudio/modelos_MVSEP_d3a21fa0.md` | Correctivo posterior | **Restricción Free, sin *Fullness*, sin Ensembles** |
| **MVSEP-2** | Aclaración alcance Fase 1 vs Fase 2, Reverb Removal, bit-depth, Per-Channel | `public/assets/aistudio/aclaracion_alcance_fase1_fase2_modelos_MVSEP.md` | Correctivo posterior | Separación Fase 1 / Fase 2 y reglas técnicas |
| **MVSEP-3** | Corrección procedencia stems Group R vs Group K y taxonomía IDs | `public/assets/aistudio/correccion_procedencia_stems_reverb_removal_karaoke.md` | Correctivo posterior | Procedencia `D_R` vs `D_K` e IDs API |
| **CR-01.2** | Matriz contractual de los seis consensos | `SDV-SDI_SGM_CODERABBIT_LAB/auditorias/continuidad/CR_01_MATRIZ_CONTRACTUAL_SEIS_CONSENSOS.md` | Commit `3b11d63b35cde3fa33298c28a8673815e3eaa919` | Registro de invariantes y discrepancias `D-01`..`D-12` |
| **C1-CR02** | Ficha técnica de Investigación 1 (`CR-02.1`) | `SDV-SDI_SGM_CODERABBIT_LAB/auditorias/continuidad/CR_02_1_FICHA_TECNICA_INVESTIGACION_1.md` | Blob `bd183d395b3188996bfe26d973bbd09b277bd558` | Diseño documental de C1 |
| **C2-v04** | Diseño operativo del Consenso 2 (`v0.4`) | `SDV-SDI_SGM_CODERABBIT_LAB/auditorias/continuidad/DISENO_OPERATIVO_CONSENSO_2_V0_4.md` | Commit `3d5b8847e55817c302f82bae2dbb89c3f7846b6c` | Diseño documental de C2 (`Core-5`) |
| **C3-v02** | Diseño operativo del Consenso 3 (`v0.2`) | `SDV-SDI_SGM_CODERABBIT_LAB/auditorias/continuidad/DISENO_OPERATIVO_CONSENSO_3_V0_2.md` | Blob `60b967e28b6e42237c09b274943320843c0d13e4` | Diseño documental de C3 |
| **C4-v02** | Diseño operativo del Consenso 4 (`v0.2`) | `SDV-SDI_SGM_CODERABBIT_LAB/auditorias/continuidad/DISENO_OPERATIVO_CONSENSO_4_V0_2.md` | Blob `51af39a747d7b8aa48ae64caf4eea6cb70ac9b68` | Diseño documental de C4 |
| **TRANSF** | Documento de transferencia técnica (`Estado_y_continuidad.txt`) | `Yasuken1986/SDV-SDI_SGM/main/Estado_y_continuidad.txt` | `2026-11-18` (leído `2026-12-14`) | Contexto Fase 1B y fórmulas Reverb Removal |
| **MVSEP-LIVE** | API pública y páginas oficiales de MVSEP (`algorithms`, `plans`, `full_api`, `faq`, `news`) | `https://mvsep.com/api/app/algorithms` y `/en/{plans,full_api,faq,news}` | Consulta directa de solo lectura `2026-12-14` | Verificación independiente de IDs, `price_rules`, `output_variants`, `allow_resample` y tablas de métricas |

---

## 3. Metodología de comparación y clasificación epistémica

1. **Jerarquía documental estricta:** `[DOCUMENTED_FACT]` Ante cualquier conflicto entre un diseño operativo (`C1`–`C4`), un listado comercial de MVSEP o una propuesta de modelos, prevalecen las investigaciones oficiales `I1`–`I6` y las reglas invariables del proyecto. Ningún modelo se introduce forzando los contratos matemáticos de `I1`–`I6`.
2. **Separación de propiedades no intercambiables (§9.2):** `[DOCUMENTED_FACT]` El análisis distingue explícitamente entre *diversidad arquitectónica documentada* (familias de redes distintas), *diversidad funcional inferida* (especialización o perfil acústico distinto), *independencia estadística medida* (correlación empírica de errores reales respecto a verdad terreno), *complementariedad acústica observada* (audición/mezclas reales) y *compatibilidad matemática demostrada* (contrato de dominio, SR, N, fase y cardinalidad).
3. **Etiquetado epistémico obligatorio (§12):** Todas las afirmaciones técnicas relevantes del informe utilizan explícitamente las cinco etiquetas normativas:
   - **`DOCUMENTED_FACT`**: hecho verificable en `I1`–`I6`, `CR-01.2`, diseños `C1`–`C4`, documentos MVSEP adjuntos o respuesta directa de los endpoints oficiales de MVSEP el `2026-12-14`.
   - **`INFERENCE`**: deducción técnica rigurosa derivada de hechos documentados (p. ej., riesgo de redundancia por linaje RoFormer compartido o impacto de *Fullness* sobre *Bleedless*).
   - **`RECOMMENDATION`**: propuesta arquitectónica o de selección de candidatos formulada en este informe para decisión de Cris y Will.
   - **`UNKNOWN`**: dato no verificable en documentación pública ni en código del proveedor (p. ej., manejo interno L/R dentro de los checkpoints cerrados de MVSEP, origen algebraico o directo de `instrum` en `BS Roformer Multi 63`, correlación real de errores entre modelos).
   - **`PENDING_EXPERIMENTAL_VALIDATION`**: toda hipótesis de mejora perceptual, estabilidad numérica real sobre música, compatibilidad de fase entre modelos concretos o calibración de parámetros (`T_win_sec`, `delta_lw`, `alpha_reg`, `kappa_min`, etc.).
4. **Prohibiciones observadas:** `[DOCUMENTED_FACT]` No se ejecutó MVSEP, no se procesó audio, no se escribieron scripts de motor ni pruebas sintéticas, no se modificó `public/investigaciones/` ni repositorios externos, y no se inventaron identificadores, métricas ni probabilidades numéricas.
