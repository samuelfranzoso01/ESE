# PROJECT CONTEXT — Electronic Fencing Hit Detector (ESE, Politecnico di Torino)

> File di contesto generale. **Leggilo per primo in ogni nuova chat.**
> Stato puntuale del lavoro: vedi `progress.md`.
> Ultimo aggiornamento: 2026-12-17.

---

## 1. Cos'è il progetto

| Voce | Dato |
|---|---|
| Corso | Electronic Systems Engineering (01NOKOQ) — Prof. Vincenzo Randazzo (DET / Neuronica Lab, PoliTo) |
| Project catalogue | **n. 36 — "Electronic Fencing Hit Detector"** |
| Team | Gersi Arapi (s337081), Gerald Murthi (s343454), **Samuel Franzoso (s349352 — io)** |
| Descrizione ufficiale (`Fencing hit detector.txt`) | Un piccolo bersaglio di scherma che conta gli impatti. Un sensore piezoelettrico (o di forza) genera un impulso condizionato e acquisito dal **TI CC2640**. Il firmware applica un **dead time** breve per non contare più volte lo stesso colpo e classifica l'intensità relativa. LED + buzzer confermano ogni colpo valido. Via **BLE** l'app mostra conteggio e intensità. La PCB deve includere protezione d'ingresso per i picchi di tensione del piezo, condizionamento, driver di uscita e test point. Il montaggio meccanico deve proteggere l'elettronica dall'impatto diretto. |
| Presentazione dei colleghi | `Fencing_Hit_Detector_Presentation.pptx` (18 slide; **base utile ma non affidabile al 100%**, vedi §6) |
| Il mio ruolo (Gemini) | `MiaParte.md` → **Parti 1–4**: setup workspace, dimensionamento + simulazione PSpice, schematico multi-pagina + BOM + DRC, padstack/footprint/netlist. Poi hand-off ai colleghi per la **Parte 5** (PCB layout, Gerber, Eurocircuits). |

**Regole d'esame non negoziabili (slide 01_Intro / 07_Project):**
- **Solo Cadence OrCAD** (Capture CIS, PSpice, OrCAD X Presto/Allegro). Progetti con altri software → **rifiutati automaticamente**.
- Consegna completa su "elaborati" **almeno 10 giorni prima** dello scritto di teoria; progetto valido fino a settembre 2026; max 3 studenti per team.
- Punteggio progetto (max 16): Presentation 2 · Report 4–5 · Schematics & BOM 3 · PCB + Manufacturer Report 5 · Movie (max 5') 2. (Slide 07: 2/5/7/2; slide 01: 2/4/3/5/2.)
- Scritto di teoria max 14 punti (min 6).
- Il professore può chiedere **interviste/delucidazioni** sul progetto.
- Scadenze tipiche (slide anno precedente, da riconfermare): lista progetti 23/11, richiesta 01/12, presentazione PPT 10/12, consegna finale 19/01 (sessione 29/01).

---

## 2. Il mio perimetro di lavoro (Parti 1–4, da `MiaParte.md`)

Devo produrre **tutto il progetto OrCAD fino al netlist**, così i colleghi possono fare `PCB → New Layout` e partire con la Parte 5.

**Parte 1 — Setup workspace e igiene file**
- Cartella `C:\ORCAD_LABORATORIES` senza spazi/caratteri speciali (`? " @ ! ( ) ~ & = % > * # [ ] <` vietati in percorsi, file, librerie, net).
- Capture CIS: `Options → Extended Preferences → Cloud` → Workspace = `C:\ORCAD_LABORATORIES`, Apply/OK, chiudi e riapri → crea `workspace\libraries\symbols`, `footprints`, `projects`.
- `Options → Design Template → Title Block`: template **TitleBlock3**, titolo `FencingHitDetector`, PoliTo + indirizzo, nomi team, Revision 1.
- `Options → Preferences → Miscellaneous`: spuntato **Automatically reference placed parts**.
- Nuovo progetto `FencingHitDetector`, **Enable PSpice Simulation**, blank project → tasto destro sul `.dsn` → **Add to Workspace** → chiudi e riapri il `.opj` da `workspace\projects`.
- Libreria locale: `.dsn` → `File → New → Library` → `Save As` in `workspace\libraries\symbols\FENCING_LIB.olb`.
- Presto: `Edit → Preferences → Library → Directories & Paths`: `...\workspace\libraries\footprints` **prima voce** per `.PSM` e `.PAD`; creare `workspace\libraries\STEP`.
- Backup a fine sessione: zip dell'intero workspace, nome `YYYY_MM_DD_01_workspace.zip`.

**Parte 2 — Dimensionamento circuitale e simulazione**
- Recuperare/congelare i datasheet dei componenti scelti.
- Correggere i 4 punti critici della bozza (vedi §6).
- Simulazione **PSpice** in Capture: front-end piezo (generatore impulsivo ±30/±50 V in serie a 20 nF → 10 kΩ → clamp BAV99 → filtro RC → amplificatore) → **Transient**: verificare clamping in 0–3,3 V e segnale utile in ≈0,1–3,2 V senza saturare; salvare i grafici per il report.

**Parte 3 — Schematico multi-pagina, BOM e DRC (Capture CIS)**
- Rinominare `SCHEMATIC1` → `FENCING_HIT_DETECTOR`; pagine `01_POWER`, `02_PIEZO_AFE`, `03_MCU_BLE`, `04_UI_DRIVERS`.
- Componenti con **MPN esatto** (SamacSys/Ultra Librarian/SnapMagic via `Place Component`); parti custom in `FENCING_LIB.olb` (`New Part`, `New Part From Spreadsheet` per il MCU; Homogeneous/Power; Bidirectional se in dubbio).
- Off-Page Connectors + Power Pins (`3V3`, `3V3_ANA`, `VBAT`, `GND`), **Net Alias esplicito su OGNI net**, tutti i Test Point, note di testo (formule + vincoli layout).
- Comandi obbligatori: **Annotate** (Update entire design + Unconditional reference update + Update Occurrences), **Cross Reference** (entire design + Use Occurrences), **Live BOM** (0 Unmatched, tutti Active/Low Risk; export Excel con `{Manufacturer Part Number}` in Property String), **Capture DRC** (Online DRC On, Run on design, Use Occurrences).

**Parte 4 — Padstack, footprint e netlist (OrCAD X Presto)**
- Per i componenti da `Place Component`: verifica footprint/padstack vs datasheet. Per i custom (`INA333`, `MAX1555`, `Molex 105164-0001`, `EVQ-P7C01P`, `CC2640R2FRHB`, passivi 0603, vias): creazione completa.
- Unità **mm** sempre, griglia `.500/2.50` poi `100/250 µm`.
- **Padstack Editor** (non Add Pad Wizard: bug sul drill): Begin layer > pin; `SOLDERMASK_TOP` = pad +0,05/0,1; `PASTEMASK_TOP` = pad −0,05 (o Flash Symbol `ina333_stencil.fsm` sui thermal pad); `FILMMASK_TOP` = Begin layer; via `via_drill_0d4_pad_0d8_tented` (0,4/0,8). Nomi verbosi (es. `smd_rectangle_0d55_1d3.pad`).
- Footprint `.dra`/`.psm`: rettangolo unfilled del corpo **nominale** centrato in (0,0) su `Assembly_Top` e `Silkscreen_Top`; padstack alle coordinate esatte del datasheet (Add Mode: Array in µm per i pin in fila); cerchio pieno Ø≈0,6 mm su Silkscreen per **pin 1**; **RefDes** su Silkscreen + Assembly; modello 3D `.stp` in `...\STEP`; **Help → Diagnostics → DB Check** (Update all DRC + Check shape outlines) con zero errori.
- Chiusura: `Edit Object Properties` sul `.dsn` → **PCB Footprint** compilato per ogni istanza → DRC Capture = 0 errori → **Tools → Create Netlist** (cartella `allegro`) → zip workspace ai colleghi.

---

## 3. Architettura e specifiche di sistema (dalla presentazione dei colleghi)

**Blocchi:** Piezo (Ø27 mm) → Protezione ingresso (R serie, clamp, bleed) → Condizionamento (INA333, Vref 1,65 V, RC) → CC2640R2F (ADC 12 bit + comparatore LP + Sensor Controller + BLE 5) → LED driver (N-MOSFET) / Buzzer driver (MOSFET + diodo) / Switch (EVQ-P7, reset-pair) / Test point + cJTAG / Micro-USB (Molex 105164) / Charger MAX1555 / LiPo 3,7 V 150 mAh / LDO TPS7A02 3,3 V.

**Specifiche tecniche dichiarate (slide 4):**

| Parametro | Valore target |
|---|---|
| Sensore d'impatto | Disco piezoceramico Ø 27 mm incollato dietro la piastra (autogenerante, no bias) |
| Protezione ingresso | Picchi di decine di V limitati a 0–3,3 V prima dell'amplificatore |
| Acquisizione | ADC CC2640 12 bit, burst ≥ 20 kS/s dopo il trigger |
| Wake-up | Comparatore low-power del Sensor Controller; CPU in standby tra i colpi |
| Dead time | 50 ms default, configurabile 20–200 ms da app |
| Classi intensità | 3 (light/medium/strong), soglie T1/T2 calibrate da app |
| Conferma colpo | LED flash 200 ms + pattern buzzer per classe |
| Wireless | BLE 5 (GATT notifications: count, peak, class; T1/T2 e dead time RW; battery level) |
| Alimentazione | LiPo 3,7 V 150 mAh, ricarica USB MAX1555, LDO 3,3 V |
| PCB | 2-layer FR-4 1,6 mm, ≈50×40 mm, test point su ogni net chiave, antenna al bordo con keep-out, cJTAG 2×5 1,27 mm |

**Classificazione firmware (slide 13):** IDLE → TRIGGER (comparatore) → CAPTURE (burst ADC ≈2 ms, trova il picco) → CLASSIFY (peak vs T1/T2) → CONFIRM (count++, LED, buzzer, BLE notify) → DEAD TIME 50 ms.

**Alternative scartate (slide 7–8):** FSR 402 (bias continuo, satura, deriva, usura) e ADXL375 (richiede accoppiamento rigido al bersaglio, ODR, costo).

**Consumo dichiarato (slide 15):** in uso 0,68 mA medi → ≈220 h (≈110 sessioni da 2 h); idle 72 µA → ≈87 giorni. Assunzioni: 150 mAh senza derating, 1 colpo ogni 10 s, ~10 µC/connection event, ~15 µC/advertising event. **Da ricalcolare/verificare** nel report.

**Costo stimato (slide 17):** ≈ €33 per prototipo (silicio MCU+AFE+charger+LDO ≈ €9; PCB 8; batteria 5,5; housing 4).

**Componenti scelti / da usare (presentazione + slide BOM del corso):**

| Funzione | Componente | Note |
|---|---|---|
| Piezo | **Murata 7BB-27-4L0** (Ø27 mm, 20 nF, ~4 kHz) | slide 6 dice "4,6 kHz" → **sess. 7: la scheda Murata/Octopart dà 4,1–5,1 kHz → conferma ~4,6 kHz** (resta da scaricare il datasheet per C e Vmax) |
| AFE | **INA333** (zero-drift, 50 µA, 1,8–5,5 V, rail-to-rail out, G = 1 + 100 kΩ/RG) | pacchetti: VSSOP-8 (DGK) e **WSON-8 (DRG)** con pad termico. I padstack dei lab (`0,28×0,95` + thermal `2,40×1,45` + `ina333_stencil.fsm`) sono per il **WSON-8** → decidere MPN (es. INA333AIDRGR) |
| Vref buffer | **MCP6001** o **OPA333** (rail-to-rail, low power, unity gain) | aggiunto da me (non è nella presentazione) per pilotare `REF` di INA333 a bassa impedenza |
| Clamp | **BAV99** (doppio diodo SOT-23) + ESD al connettore sensore | + serie 10 kΩ per lead |
| MCU | **TI CC2640R2FRHB** — VQFN-32, 5×5 mm, 0,5 mm pitch, pad termico a GND | 128 KB flash, 12-bit ADC 200 kS/s, 8-ch mux, 1,1 µA standby, BLE 5.1 (+5 dBm, −97 dBm), 15 DIO |
| Cristalli | 24 MHz **TSX-3225 24.0000MF15X-AC3** + 32.768 kHz **SC20S-7PF20PPM** | da slide 10_BOM |
| RF | balun/front-end RF e antenna chip (bordo, keep-out) | prendere dal progetto di riferimento `BLE_TH_Sensor` (**contiene errori da correggere**) |
| Caricatore | **MAX1555** (SOT-23-5, Li+ 1 cella, da USB, thermal limiting, pin CHG) | slide 10_BOM cita anche MCP73831 come alternativa |
| LDO | **TPS7A02** 3,3 V fixed, 25 nA IQ, 200 mA, SOT-23-5 (DBV) | dropout 270 mV max @200 mA (verificato su ti.com); C_out ≥ 1 µF; ha pin EN |
| Batteria | LiPo 3,7 V 150 mAh protetta, connettore 2 pin | **incoerenza**: presentazione dice JST-PH, slide BOM dice JST **SH** `SM02B-SRSS-TB(LF)(SN)` → decidere |
| USB | **Molex 105164-0001** micro-USB B | padstack lab: slot 1,30×0,60 mm, pad 2,10×1,40 mm (TH/slot) |
| Switch | **Panasonic EVQ-P7C01P** side-push | debounce fw, ESD sulla linea |
| LED | LED 0603 high-efficiency ≈10 mA | driver N-MOSFET SOT-23 (GPIO CC2640 max ~4 mA) |
| Buzzer | buzzer magnetico 3 V ≈2,7 kHz | N-MOSFET low-side + diodo flyback, PWM da GP timer |
| Passivi | 0603 SMD | slide BOM: ferrite **BLM18HE152SN1D**, induttore 10 µH **LQM18DN100M70** (sess. 7: sostituisce LQM18FN100M00D, discontinued; DC-DC interno CC2640), 2 nH / 15 nH per RF |
| Debug | header cJTAG 2×5 1,27 mm **Samtec FTSH-105-01-L-D-K** | da slide 10_BOM |

---

## 4. Catena di segnale e piano di dimensionamento (da validare in PSpice / con Cline)

> **Nota (sessione 2)**: questo §4 è il piano iniziale. Le **scelte dei componenti definitive** (MPN, package, valori, aggiunte) sono in **`DESIGN_DECISIONS.md`**: buffer VREF = OPA333AIDBVR, partitore VREF 1M/1M, INA333AIDRGR (WSON-8), TPS7A0233DBVR, JST-SH, 2N7002 ecc. Verifica acquistabilità/CAD: `DESIGN_DECISIONS.md` §5 e `components.md` §8.

### 4.1 Front-end piezoelettrico — pagina `02_PIEZO_AFE`
1. Connettore sensore 2 pin (scudo a GND) → ESD → **R serie 10 kΩ per lead** (limita la corrente di picco).
2. **Bias/bleed 1 MΩ** da ciascun lead verso `VREF` (=1,65 V): polarizza l'ingresso e scarica la carica; taglio alto-passivo con C_piezo 16 nF e 2×1 MΩ: **τ = 32 ms, f_hp ≈ 5 Hz** (corretto in sess. 10: era scritto "8 mHz") → non altera l'impulso; 5τ ≈ 160 ms (vedi Q7).
3. **Clamp BAV99** verso 3V3 e GND: limita a circa [−0,6 V ; 3,9 V]; poi **filtro RC passa-basso** (target presentazione fc ≈ 2 kHz) → **attenzione**: il piezo risuona a ~4 kHz, fc 2 kHz attenua la fondamentale; campionamento ≥20 kS/s ⇒ Nyquist 10 kHz. Valutare fc 4–8 kHz e giustificare la scelta in simulazione.
4. **INA333**: G = 1 + 100 kΩ/RG → RG = 100 kΩ dà G = 2 (footprint per tuning). Alimentato da `3V3_ANA`/GND, **REF (pin 5) pilotato da un buffer rail-to-rail (MCP6001/OPA333)** con partitore 100 kΩ/100 kΩ da 3V3 + 100 nF vicino al pin: `VREF` = 1,65 V a bassa impedenza.
   Output swing reale INA333: (V−)+0,05 V … (V+)−0,05 V ⇒ con Vref 1,65 V e G=2 satura a ~[0,05; 3,25] V (coerente con "segnale utile 0,1–3,2 V").
5. Output INA333 → **ADC** (burst ≥20 kS/s) + **comparatore low-power** (wake-up) + `TP_ADC`. Test point previsti: `TP_PIEZO` (raw), `TP_CLAMP` (dopo protezione), `TP_ADC` (uscita INA333), `TP_VREF`.

Numeri da calcolare con script Python (Parte 2): corrente di picco nel clamp (Vpk/10 kΩ: 50 V→5 mA, 30 V→3 mA), durata/energia impulso, fc filtri (1/(2πRC)), tempo di recupero del bias dopo il clamp, banda INA333 a G=2, rumore, tensione massima sull'ingresso INA333 dopo clamp. **→ CALCOLATI in sess. 10: `scripts/afe_design.py`, risultati in `DESIGN_DECISIONS.md` §7.1** (valori esatti: clamp 2,59/4,59 mA a 30/50 V → 4,6 mA non 5; banda G=2 ≈ 97 kHz; bias τ = 32 ms).

### 4.2 Power — pagina `01_POWER`
- **USB micro-B (Molex 105164-0001) 5 V** → **MAX1555** (ingresso USB) → nodo `VBAT` = LiPo 3,7 V 150 mAh (connettore 2 pin). Pin **CHG** open-drain → GPIO `CHG_STAT` (+ LED di stato, con pull-up alla tensione corretta).
- `VBAT` → **TPS7A02 3,3 V** (VIN, EN, C_in 1 µF + 100 nF, C_out ≥1 µF + 10 µF bulk) → `3V3` → **ferrite BLM18HE152SN1** → `3V3_ANA` per il front-end analogico. 100 nF per ogni pin di supply degli IC.
- **Misure batteria**: partitore **switched high-side** (P-MOSFET + N-MOSFET pilotato da GPIO `BATT_EN`) → `BATT_SENSE` verso un ADC; così non consuma nulla a interruttore spento. Test point `VBAT`, `3V3`, `GND`.

### 4.3 MCU + BLE — pagina `03_MCU_BLE`
- **CC2640R2FRHB** (VQFN-32 5×5 mm): VDDS/VDDS2/VDDS3, VDDR, GND + **pad termico a GND**, `DCOUPL` (1 µF), `nRESET`, **24 MHz** (XTAL + load caps) e **32.768 kHz** (XTAL + load caps), front-end RF (balun + antenna chip con keep-out), eventuale **L 10 µH** per DC-DC interno (verificare datasheet + `BLE_TH_Sensor`), header **cJTAG 2×5** (TCK/TMS), decoupling per pin.
- Assegnazione DIO da fissare (bozza): 1 ADC (INA_OUT), 1 comparatore LP (INA_OUT), 1 `LED_DRV`, 1 `BUZ_DRV`, 1 `BTN_USER`, 1 `CHG_STAT`, 1 `BATT_SENSE`, 1 `BATT_EN`, ~9 DIO liberi/test.

### 4.4 Driver e UI — pagina `04_UI_DRIVERS`
- **LED** 0603: `3V3` → R_LED (≈120 Ω per ~10 mA) → LED → drain N-MOSFET SOT-23; gate da GPIO con R serie e **pull-down 100 kΩ**; `LED_DRV` a test point. (GPIO CC2640: max ~4 mA ⇒ serve il MOSFET.)
- **Buzzer** magnetico 3 V ≈2,7 kHz: `3V3` → buzzer → drain N-MOSFET; **diodo flyback** in parallelo al buzzer; gate come sopra; PWM da GP timer; `BUZ_DRV` a test point.
- **Switch EVQ-P7C01P** su `BTN_USER` (reset conteggio / pairing): pull-up, RC antirimbalzo, ESD.

### 4.5 Nomi net/pagine (convenzione da mantenere)
Pagine: `01_POWER`, `02_PIEZO_AFE`, `03_MCU_BLE`, `04_UI_DRIVERS` (dentro `FENCING_HIT_DETECTOR`).
Power: `VBAT`, `3V3`, `3V3_ANA`, `GND`.
Segnale: `PIEZO_P`, `PIEZO_N`, `PIEZO_CLAMP_P/N`, `AFE_FILT_P/N`, `INA_OUT`, `VREF_1V65`, `ADC_PIEZO`, `CMP_PIEZO`.
Controllo: `CHG_STAT`, `BATT_SENSE`, `BATT_EN`, `LED_DRV`, `BUZ_DRV`, `BTN_USER`.
RF/clock: `X24M_N`, `X24M_P`, `X32K_Q1`, `X32K_Q2`, `RF_P`, `RF_N`, `ANT`, `DCOUPL`, `NRESET`, `TCK`, `TMS`.
Test point: `TP_PIEZO`, `TP_CLAMP`, `TP_ADC`, `TP_VREF`, `TP_VBAT`, `TP_3V3`, `TP_GND`, `TP_LED_DRV`, `TP_BUZ_DRV`.
**Regola:** ogni net deve avere un net alias esplicito (nessun nome automatico tipo `N00520`).

---

## 5. Flusso di lavoro: fase → lab/slide → deliverable

| Fase | Dove è spiegato | Deliverable / criterio di accettazione |
|---|---|---|
| **P1 Setup** | Lab 1 (p.7–16), Lab 2 (p.10–20) | `C:\ORCAD_LABORATORIES` creato; workspace configurato e riaperto; TitleBlock3 compilato; progetto `FencingHitDetector` con PSpice in workspace; `FENCING_LIB.olb`; Presto paths `.PSM/.PAD`; zip `YYYY_MM_DD_01_workspace.zip` |
| **P2 Dimensionamento + PSpice** | MiaParte §Parte 2, Presentazione slide 10–11, Teoria (ADC/filtri) | `scripts/` con calcoli Python (RG, fc, bias, correnti clamp, budget energia) documentati; schematico PSpice del front-end; grafici transient (clamp 0–3,3 V, uscita 0,1–3,2 V) salvati per il report; scelte motivate |
| **P3 Schematico + BOM + DRC** | Lab 1 (tutto), Lab 2 (off-page, power pin, testi), Slides 08, 09, 10, 16 | 4 pagine + title block; ogni net con alias; off-page + power pin; test point; note; Annotate (sequenziale); Cross-ref; **Live BOM con 0 Unmatched** + export Excel con `{Manufacturer Part Number}`; Capture DRC 0 errori (a fine P4) |
| **P4 Padstack/Footprint/Netlist** | Lab 3, Lab 4, Lab 2 | Tutti i `.pad` con nomi verbosi; tutti i `.dra`/`.psm` con DB Check pulito, Assembly+Silkscreen+RefDes+pin1+3D dove possibile; `PCB Footprint` compilato su ogni istanza; DRC Capture 0 errori; `Create Netlist` OK (cartella `allegro`); workspace zippato per i colleghi |
| **P5 PCB + Gerber (colleghi)** | Lab 5, Lab 6, Slides 05, 06, 11, 14, 15 | Layout 50×40 mm, ground plane, DRC Allegro/Eurocircuits, gerber + drill, report Eurocircuits |
| **Report** | Slides 09 (+ 08, 10) | 17 sezioni; mie parti: 5 (equazioni), 6 (simulazioni), 8 (schematici), 10 (BOM e costi), 11 (layout, con i colleghi) |
| **Presentazione + movie** | Slides 01, Presentazione esistente | Da aggiornare con dati reali (vedi §6) + movie ≤5' del CAD |

---

## 6. Punti critici / imprecisioni da correggere

### 6.1 Le 4 correzioni richieste da Gemini (`MiaParte.md`)
1. **Vref**: aggiungere un op-amp rail-to-rail low-power (es. **MCP6001** o **OPA333**) come buffer unitario per generare `VREF = 1,65 V` a bassa impedenza verso il pin **REF** dell'INA333 (la presentazione non lo prevede).
2. **Dimensionamento**: RG dell'INA333 (G = 1 + 100 kΩ/RG ⇒ RG = 100 kΩ per G = 2), filtro passa-basso RC (fc ≈ 2 kHz) e resistenze bias/bleed da 1 MΩ.
3. **Alimentazione/protezione**: sostituire lo **Zener 3,6 V** sulla rail (a 3,3 V perde troppa corrente → rovina il budget da 72 µA) con **TVS/clamp a bassissimo leakage** o shunt dedicato; usare un **P-MOSFET high-side pilotato da N-MOSFET** per il partitore di misura batteria (`VBAT` fino a 4,2 V).
4. **RF**: verificare rete RF/balun e quarzi (24 MHz + 32.768 kHz) sul datasheet CC2640R2F e sul progetto `BLE_TH_Sensor`.

### 6.2 Incoerenze / punti da verificare emersi dall'analisi dei file
- **Piezo 7BB-27-4L0**: la slide 6 dice "resonance ≈ 4,6 kHz"; il codice "27-4" indica **4 kHz** → **confermato sess. 7 (scheda Murata/Octopart: 4,1–5,1 kHz)**; resta da scaricare il datasheet per C e Vmax (condiziona la scelta di fc).
- **Filtro RC fc ≈ 2 kHz vs risonanza ≈ 4 kHz**: attenuerebbe la fondamentale del piezo. Da verificare in PSpice; possibile fc 4–8 kHz (sempre < Nyquist 10 kHz per 20 kS/s).
- **Zener 3,6 V**: leakage incompatibile con l'idle a 72 µA → TVS 3,3 V low-leakage o clamp dedicato. Il clamp BAV99 verso rail con R serie 10 kΩ è accettabile solo se la rail 3V3 regge il transitorio (verificare in simulazione).
- **Connettore batteria**: presentazione "JST-PH 2 pin" vs slide BOM "JST **SH** `SM02B-SRSS-TB(LF)(SN)`" → decidere (cambia footprint e BOM).
- **Pacchetto INA333**: WSON-8 (DRG, con pad termico: è quello dei padstack/stencil dei lab) vs VSSOP-8 (DGK) → decidere l'MPN (es. INA333AIDRGR).
- **MAX1555**: pin **CHG** è open-drain → serve pull-up; verificare pinout e corrente di carica da USB sul datasheet; collegare il LED di stato con la logica corretta.
- **TPS7A02**: pin EN da collegare; C_out ≥ 1 µF (verificato su ti.com); dropout 270 mV max @200 mA ⇒ con LiPo in scarica la regolazione tiene finché VBAT > ~3,4–3,6 V a carichi bassi (da commentare nel report).
- **Componenti mancanti nella presentazione e da aggiungere allo schematico**: `DCOUPL` 1 µF, decoupling 100 nF per ogni pin di supply, bulk 10 µF, ferrite `3V3_ANA`, load caps dei quarzi, balun + antenna, induttore 10 µH del DC-DC interno, pull-up su `NRESET`, header cJTAG, connettore piezo, ESD (USB, connettore sensore, switch), pull-down sui gate dei MOSFET, R_LED, R serie gate, tutti i test point.
- **"Both pulse polarities inside 0,1–3,2 V"**: da verificare in PSpice con G = 2 (uscita satura a ≈0,05–3,25 V).
- **Pinout CC2640R2FRHB**: la slide 9 dichiara 15 DIO (di cui 9 spare) → confermare sul datasheet TI (pin 1..32 + pad termico) prima di creare il simbolo.
- La presentazione **non mostra** né il buffer Vref né lo schema del partitore switched: vanno disegnati.

---

## 7. Regole e checklist operative (dai Lab 1–6)

**Lab 1 (Capture: schematico, annotate, cross-ref, BOM, DRC, netlist)** — `Place Component` (provider SamacSys/Ultra Librarian/SnapMagic + PSpice; richiede internet), `W` per wire, `Ctrl+R` ruota, net alias (`N`); `Tools → Annotate` (Update entire design + Unconditional reference update + Update Occurrences se gerarchico); `Tools → Cross References` (entire design + Use Occurrences); `Tools → Bill of Materials` (process entire design, use occurrences) / **Live BOM** (associa MPN reali, BOM Health: 0 unmatched); `PCB → Design Rule Checks` (run on design, use occurrences, online DRC on); `Tools → Create Netlist` (crea la cartella `allegro`). Errore tipico: `PCB Footprint` vuoto o inesistente su un'istanza (primitive vs instance).

**Lab 2 (libreria locale, simboli, off-page, power pin, testi)** — `Add to Workspace` del `.dsn`; `File → New → Library` → `FENCING_LIB.olb`; backup zip `YYYY_MM_DD_01_workspace.zip`; `New Part`: nome numerico, **Homogeneous** (parti identiche nello stesso package; anche i singoli R/C/L) vs Heterogeneous; pin con nome+numero univoci, `Shape → Short`, `Type → Bidirectional` se in dubbio, `Type → Power` per alimentazioni; `New Part From Spreadsheet` per MCU (Excel-like); `New Symbol` per off-page/power custom; **net alias su ogni net**; molti commenti/testi utili sullo schematico.

**Lab 3 (Padstack, OrCAD X Presto)** — unità **mm** con 4 decimali; `File → New → Footprint`; griglie `.500/2.50` → `100/250 µm`; `Edit → Preferences → Library → Directories & Paths`: `.PSM` e `.PAD` → `...\workspace\libraries\footprints` in prima posizione; **Padstack Editor** (NON Add Pad Wizard: bug su drill/tented); SMD → Begin layer, Soldermask > pad (+0,05/+0,1), Pastemask < pad (−0,05), Filmmask = Begin, niente End layer; TH → foro/slot + pad; via `via_drill_0d4_pad_0d8_tented`; nomi verbosi; regole produttore: Eurocircuits (pattern class 6 / drill class C).
Esempi lab: INA333 pin = rounded rect 0,28×0,95 r0,14; solder 0,42×1,09; paste 0,23×0,90; thermal 2,40×1,45, solder 2,50×1,55, paste via Flash `ina333_stencil.fsm`. MAX1555: `smd_rectangle_0d55_1d3` (wizard: 0,55×1,30; solder +0,05; paste −0,05). Molex 1051640001: `slot_dr_1d30_0d60_pad_2d10_1d40_molex_1051640001` (slot TH 1,30×0,60; pad 2,10×1,40; solder +0,1).

**Lab 4 (Footprint)** — `File → New → Footprint`; extents; mm; `Assembly_Top` = rettangolo unfilled del corpo **nominale centrato in (0,0)** (es. MAX1555: 1,6×2,9 mm); idem su `Silkscreen_Top` (Location X=0 Y=0); padstack con `Add Pin using Search` (Type Electrical; Add Mode Single Pin o **Array** in µm; coordinate relative al centro; poi correggere X/Y nelle Properties); cerchio pieno Ø 0,6 mm su Silkscreen per **pin 1** (fuori dal corpo); **Add RefDes** (`U*`, `R*`, `C*`, `J*`, text size 3, sia Silkscreen sia Assembly); **Help → Diagnostics → DB Check** (Update all DRC + Check shape outlines) → zero errori nel Session Log; 3D `.stp` in `...\workspace\libraries\STEP` + trasformazioni allineate; `File → Save As` `.dra`/`.psm`.
Checklist footprint: perimetro Assembly_Top · perimetro Silkscreen_Top · padstack · RefDes su Assembly e Silkscreen · pin 1 · DB check.

**Lab 5 (PCB — contesto per la Parte 5 dei colleghi)** — netlist → `PCB → New Layout` (apre Allegro: Setup → Design Parameters → Text → Photo Width 0,1) → aprire il `.brd` in Presto; Place components, ratnest, Add Connect (Assisted: Hug/Shove/Smoothing, X per rimuovere), via con doppio click, resize Design Outline (Components/Conductor keep-in si adattano), silkscreen (Add Text/Shape/Line), fanout; **DRC Allegro ≠ DRC Capture** (Presto = vincoli produttore, es. spacing SMD Pin 0,15 mm); constraint manager.

**Lab 6 (Gerber — contesto per la Parte 5)** — ground plane su BOTTOM assegnato a GND (antenna fuori dal piano), eliminare isole (Shape Island); `Manufacturing → Export to Manufacturing`: NC Drill + Fabrication Gerber RS274X, mm, 2.5, film size > outline; aggiungere manualmente i gerber TOP/BOTTOM copper con Design Outline, silkscreen/soldermask/pastemask/assembly; caricare su Eurocircuits "Analyse my data" → PCB Visualizer → ordine/stencil.

**Pitfall dai tips&tricks (slide 16)** — leggere i datasheet (geometrie, package esplicito nello schematico, layout example); attenzione a top/bottom view; 3D (switch sul bordo, connettori); grouping dei bypass in schematico ma ognuno riferito al proprio pin; bulk (>4 µF, uno per sorgente) vs bypass (10–100 nF, uno per pin); star ground; niente vias nei pad; via non tentati come TP; non usare le via standard di Allegro (soldermask enorme); non mettere paste mask sulle via; documentare tutto (silkscreen, assembly, note su schematico); niente forme isolate/dangling.

---

## 8. Ambiente di lavoro (verificato sulla macchina, 2026-12-17)

| Voce | Stato |
|---|---|
| Cadence installato | `C:\Cadence\OrCADX_26.1` (bin: `Capture.exe`, `orcadx.exe`, `allegro.exe`, ...) — **versione 26.1**, mentre i lab citano OrCAD X **23.1**: alcuni nomi di menu possono differire leggermente. **Presto**: nello Start Menu 26.1 NON c'è una voce "Presto": si usa *Cadence OrCAD X and Allegro X 26.1 → `OrCAD X PCB Editor 26.1`* = `orcadx.exe` (conferma in `doc\orcadx\orcadx.tgf`: "used by OrCAD X Presto"). "OrCAD Capture CIS 26.1" = Capture |
| `ORCAD_LABORATORIES` | **creato** il 2026-12-17 dentro il progetto (`ESE Project\ORCAD_LABORATORIES\workspace\libraries\{symbols,footprints,STEP}` + `workspace\projects`), con junction `C:\ORCAD_LABORATORIES` → stessa cartella (path senza spazi per Capture). `ina333_stencil.fsm` in `footprints\`, `SOT23-5.stp` in `STEP\` |
| Design Template | impostato in `Capture.ini` (`%APPDATA%\SPB_Data\cdssetup\OrCAD_Capture\26.1.0\Capture.ini`): TitleBlock3, Title=FencingHitDetector, Organization=Politecnico di Torino, Address1=Corso Castelfidardo 39, Address2=10129 Torino - Italy, Revision=1. Script: `_tools\set_capture_template.py`. Backup in `backups\` |
| Workspace cloud Capture | **RISOLTO (sess. 4)**: il workspace locale è `ESE Project\ORCAD_LABORATORIES` (= `C:\ORCAD_LABORATORIES` via junction), salvato in `%APPDATA%\SPB_Data\cdssetup\cdns_internal_workspacedb\settings.ini` (`DM_FILE_WATCHER_FOLDER`) e in `Capture.ini`. **La sincronizzazione cloud NON serve e non funziona** (token JWT scaduto → 401; il login usa un browser incorporato che va in loop sul captcha Cloudflare, cache in `%LOCALAPPDATA%\cadence\orcadx\26.10\QtWebEngine`): per non vederlo all'avvio è stato messo `ConnectToCloudOnAppLaunch=False` in `Capture.ini` (backup `backups\Capture.ini_before_nocloud.bak`). Conseguenza: `View → Workspace → File Manager` e `Add to Workspace` sono da **non** usare; il progetto si apre/salva normalmente in locale. **Mai** digitare nel campo Cloud workspace path con spazi o con nomi diversi da `C:\ORCAD_LABORATORIES`: Capture creerebbe cartelle nuove altrove (è successo, rimediato con `_tools\fix_workspace_layout.py`) |
| Progetto OrCAD | **creato e operativo**: `C:\ORCAD_LABORATORIES\workspace\projects\fencinghitdetector\fencinghitdetector.opj` + `FENCINGHITDETECTOR.DSN` (TitleBlock3 compilato: FencingHitDetector / Politecnico di Torino / Corso Castelfidardo 39 / 10129 Torino - Italy), PSpice abilitato, schematic `SCHEMATIC1` con pagina `PAGE1` (da rinominare in `FENCING_HIT_DETECTOR` e `01_POWER`…); libreria `FENCING_LIB.olb` creata e già linkata nel `.opj` (`Design Resources → Library`) |
| Configurazione Cadence | `%APPDATA%\SPB_Data\cdssetup\OrCAD_Capture\26.1.0\Capture.ini` (Capture), `%APPDATA%\SPB_Data\cdssetup\workspace` (workspace di default), `C:\Users\Samuel\pcbenv` vuota; gli script OrCAD non erano mai stati usati su questo PC se non per la parte PSpice (`C:\Users\Samuel\cdssetup\OrCAD_PSpice\26.1.0\PSpice.ini`) |
| Python | 3.14.8 (`C:\Users\Samuel\AppData\Local\Programs\Python\Python314\python.exe`); installati `pypdf 7.4.1`, `python-pptx`, `pdfplumber` |
| Script utility | `_tools\extract_text.py` → estrae testo da tutti i PDF/PPTX in `_extracted\` (stessa struttura). Uso: `python _tools/extract_text.py [filtro_nome_o_cartella]` (es. `datasheets`). `_tools/organize_datasheets.py` → riordino di `Labs/` (`--dry-run`) |
| Materiale del corso | **`Labs\`** (dopo il riordino di sess. 8): `Lab 0`…`Lab 6` (versioni 2026), reference `BLE_TH_Sensor` (`.dsn`, netlist, gerber), `FullAdder`, `VIEWS`. **`datasheets\`**: 26 datasheet dei componenti (i 7 della sess. 5 + gli 8 della sess. 8 + i 3 della sess. 9; elenco in `components.md` §7, testo in `_extracted\datasheets\`). **`assets\`**: `ina333_stencil.fsm`, `SOT23-5.stp`, png. **Datasheet mancanti**: nessuno (sess. 9: aggiunti `AB2746B-LW100-R_piezo_bender.pdf` (piezo PZT1 confermato, Q6 chiusa), `SC-20S_32k768_crystal.pdf`, `BAT54_datasheet.pdf` → **26 datasheet**). ⚠️ **7BB-27-4L0 è DISCONTINUED**, sostituito da AB2746B-LW100-R. **Le librerie built-in SamacSys/Ultra Librarian/SnapMagic di Capture sono VUOTE** (cloud disattivato): simboli/footprint li creiamo noi, serve solo internet per i datasheet e per i modelli PSpice (ti.com) |
| Altro | Excel/LibreOffice per la BOM, app BLE per i test (firmware dei colleghi) |

---

## 9. Mappa dei file del progetto

```
ESE Project/
├─ Fencing hit detector.txt               # descrizione ufficiale (4 righe)
├─ MiaParte.md                            # spiegazione Gemini del mio lavoro (Parti 1–4)
├─ Fencing_Hit_Detector_Presentation.pptx # presentazione dei colleghi (18 slide)
├─ .clinerules                             # regole automatiche per ogni chat (leggi prima di tutto)
├─ PROJECT_CONTEXT.md                     # QUESTO file (contesto generale)
├─ progress.md                            # stato puntuale del lavoro (+ log sessioni §6)
├─ DESIGN_DECISIONS.md                    # scelte componenti Parti 2–3 + domande aperte (B1/B2/Q1–Q5)
├─ components.md                           # elenco COMPLETO componenti: funzione, package, MPN, stato, datasheet §7
├─ ORCAD_LABORATORIES/                    # WORKSPACE OrCAD (junction C:\ORCAD_LABORATORIES)
│  └─ workspace/libraries/{symbols,footprints,STEP} + workspace/projects
├─ backups/                               # backup Capture.ini (bak_20261217, ..._pretemplate), zip workspace, duplicati/
├─ datasheets/                            # (sess. 8) 23 datasheet dei componenti; testo in _extracted/datasheets/
├─ assets/                                # (sess. 8) ina333_stencil.fsm, SOT23-5.stp, EC-classification-*.png
├─ Labs/                                  # SOLO Lab 0–6 + reference BLE_TH_Sensor, FullAdder, VIEWS (i datasheet sono in datasheets/)
├─ Slides/                                # 16 PDF delle lezioni + Teoria.pdf (raccolta, 779 pag.)
├─ _tools/extract_text.py                 # script di estrazione testo (pypdf/python-pptx), filtro su path: `python _tools/extract_text.py datasheets`
├─ _tools/set_capture_template.py         # imposta il Design Template in Capture.ini (--restore per tornare indietro)
├─ _tools/organize_datasheets.py          # (sess. 8) Labs/ → datasheets/ + assets/ (+ backup duplicati); --dry-run
├─ _tools/capture_client.py + tcl/        # bridge Tcl di Capture (--status, --file, comandi)
├─ scripts/afe_design.py                  # (sess. 10-11) calcoli AFE: piezo, clamp, INA333, filtri, VREF, ADC, rumore, modello piezo
├─ scripts/power_budget.py                # (sess. 10-11) bilancio corrente/durata batteria 150 mAh + tabella R_LED
├─ scripts/calcola_tutto.py               # (sess. 11) genera CALCOLI.md catturando l'output dei due script
├─ CALCOLI.md                             # (sess. 11) REPORT dei calcoli con spiegazioni — rigenerare con `python scripts\calcola_tutto.py`
├─ work/pspice/                           # (sess. 11) modelli SPICE: INA333 (SBOM382), OPAx333 (SBOC084/SBOM166), TPS7A0x (SBVM950), BAV99 Nexperia
├─ work/cad/README.md                     # (sess. 12) elenco link provider (UL/SnapEDA/SamacSys) + dove mettere gli zip scaricati
├─ _tools/ul_download.py                  # (sess. 12) flusso UL embedded (bloccato dal reCAPTCHA → riferimento)
└─ _extracted/                            # testo estratto (stessa struttura: Labs/, Slides/, datasheets/) per ricerche/grep
```

**Cosa contiene ogni lab/slide (per ritrovarli in fretta):**

> **Nomi/versioni file 2026 in `Labs/`**: `Lab 0 ESE rel 1.0 - Cadence Download.pdf` (installazione OrCAD X, 13 pp.), `Lab 1 ESE rel. 1.5_2026.pdf` (62 pp.; esiste anche `_2025_LED`), `Lab 2 ESE rel 1.5.pdf` (79 pp.; esiste `_2025_LED`), `Lab 3 ESE.pdf` (91 pp.; esiste `_2025_LED`), `Lab 4 ESE.pdf` (69 pp., Presto) + `Lab 4 ESE  - Allegro.pdf` (95 pp., variante Allegro), `Lab 5 ESE.pdf` (81 pp.), `Lab 6 ESE.pdf` (52 pp.). La numerazione dei file `_extracted/` segue questi nomi.

| File | Contenuto |
|---|---|
| Lab 1 (62 pp.) | Capture: setup progetto, place component, wire, net alias, reference/annotate, cross reference, BOM, Live BOM, DRC, netlist |
| Lab 2 (72 pp.) | Workspace, libreria locale `.olb`, backup, New Part (MAX1555), New Part From Spreadsheet, Homogeneous (LM324), off-page connector, power pin, net alias/commenti |
| Lab 3 (91 pp.) | Presto: setup, padstack editor (INA333 pin + thermal + stencil fsm), MAX1555 (Add Pad Wizard), Molex 1051640001 (slot TH), vias, checklist, esercizio EVQ-P7C01P |
| Lab 4 (69 pp.) | Presto: footprint MAX1555 passo-passo, Assembly/Silkscreen, padstack placement (Array), pin 1, RefDes, DB check, 3D, save; esercizi MAX1555/INA333/0603 |
| Lab 5 (84 pp.) | Presto: netlist → New Layout → Allegro text size → place, ratnest, Add Connect, vias, resize outline, silkscreen, fanout, DRC/constraint manager, progetto BLE_TH_Sensor |
| Lab 6 (52 pp.) | Presto: ground plane, gerber RS274X, NC drill, artwork films, Eurocircuits analyze/ordine |
| Slides 01 Intro | Corso, esame, punteggi, scadenze, regole (solo Cadence) |
| Slides 02 Design Fundamentals | Metodologia, requisiti cliente |
| Slides 03 Embedded Systems | Teoria embedded (CPU, memoria, periferiche, power) — generica |
| Slides 04 Peripherals & Interfaces | ADC/DAC, PWM, UART/SPI/I2C, wireless (BLE) — generica |
| Slides 05 PCB | Cos'è una PCB, stackup, processo produttivo, Gerber, standard |
| Slides 06 PCB design | Footprint, padstack, solder/paste mask, silkscreen |
| Slides 07 Project | Esempio progetto reale (T/H sensor), selezione componenti, batterie, LDO/buck, LED, switch, BOM |
| Slides 08 Schematics | Regole per schematici leggibili, multi-sheet, etichette |
| Slides 09 Design Documentation | I 17 capitoli del report tecnico |
| Slides 10 BOM | Campi della BOM + esempi MPN (CC2640, quarzi, connettori, MAX1555, switch, induttori, passivi) |
| Slides 11 Signal Integrity | Teoria SI (riflessioni, EMC, ecc.) |
| Slides 12–13 Media (part1/2) | Riferimenti, video, antenna, packaging |
| Slides 14 Ground planes | PDN, decoupling, ferrite, star ground, regole 3W |
| Slides 15 Packaging | Tipi di package IC |
| Slides 16 PcbTipsAndTricks | Errori comuni, decoupling, antenna feed CC2640, documentazione, vias, componenti scaricati |
| Slides Teoria.pdf | Raccolta di tutte le slide (779 pagine) |

---

## 10. Convenzioni per le nuove chat

- **Regole operative**: file **`.clinerules`** (root) — letto automaticamente da Cline a ogni chat.
- Lingua: italiano con termini tecnici inglesi.
- **Prima di rispondere**: leggere `.clinerules` → `progress.md` (stato puntuale) → questo file (contesto generale) → `DESIGN_DECISIONS.md` → `components.md`.
- Non modificare i file originali (`MiaParte.md`, PDF, PPTX). File prodotti da noi: `.clinerules`, `PROJECT_CONTEXT.md`, `progress.md`, `DESIGN_DECISIONS.md`, `components.md`, `datasheets/`, `assets/`, `_tools/`, `_extracted/`, `backups/`, `ORCAD_LABORATORIES/`, eventuali `scripts/` e `work/`.
- Quando si cita una fonte usare il formato: `Lab 3 p.30`, `Slides/07_Project p.19`, `Presentazione slide 10`.
- Ogni valore numerico critico (dimensionamenti, correnti, fc, BOM) va **verificato su datasheet** e annotato in `progress.md` (decisione + fonte).
- Nomi in OrCAD: mai spazi/caratteri speciali; net alias sempre espliciti; pagine `01_POWER`, `02_PIEZO_AFE`, `03_MCU_BLE`, `04_UI_DRIVERS`; progetto `FencingHitDetector`; libreria `FENCING_LIB.olb`.
- Backup workspace: `YYYY_MM_DD_01_workspace.zip`.
- Automazione Capture: bridge Tcl `ORCAD_LABORATORIES\tools\capture_bridge.tcl` + `_tools\capture_client.py` (vedi `progress.md` §5b).

**Decisioni già prese dall'utente (non riaprirle)**: JST-SH; INA333 WSON-8; fc filtro decisa in PSpice da me; antenna PCB AN043; i passi GUI li automatizza l'agente (fallback: istruzioni passo-passo); nessun criterio di saldabilità (progetto senza realizzazione fisica); **criterio acquistabilità + CAD (sess. 7): tutti gli MPN devono essere active / in stock, con codice d'ordine completo di suffisso (INA333AIDRGR, LQM18DN100M70, BLM18HE152SN1D, BAT54); simboli e footprint li creiamo noi, le librerie built-in di Capture sono vuote**.

**Decisioni ancora da prendere/chiarire con i colleghi:**
1. Chi fa firmware + app BLE, chi fa report e movie? Suddivisione del report (io: sezioni schematico, calcoli, simulazioni, BOM).
2. Conferma lista componenti/MPN finali (soprattutto RF/balun/antenna e buzzer).
3. Chi materialmente crea/gestisce il workspace OrCAD e con quale licenza/PC.
