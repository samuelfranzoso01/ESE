# COMPONENTS — elenco componenti del Fencing Hit Detector

> Lista di **tutti** i componenti del progetto, con funzione e MPN.
> Contesto: `PROJECT_CONTEXT.md` · decisioni e motivazioni: `DESIGN_DECISIONS.md` · stato: `progress.md`.
> Ultimo aggiornamento: 2026-12-17 (sessione 7: verifica acquisibilità + 3 MPN corretti — vedi §8).

**Legenda colonna "Stato"**
- `definitivo` = MPN scelto e confermato (o preso da slide BOM / reference `BLE_TH_Sensor`)
- `provvisorio` = MPN d'esempio: va bene per lo schematico/BOM, da confermare in fase di BOM se si trova qualcosa di meglio in stock
- `da definire` = valore/MPN da fissare in PSpice o con i calcoli
- `DS` = datasheet presente in **`datasheets/`** (file indicato) → oppure "DS manca"

**Nota**: il progetto **non viene assemblato fisicamente** → nessun vincolo di saldabilità/semplicità di montaggio (deciso con l'utente, 2026-12-17).

**MPN** = *Manufacturer Part Number*: il codice d'ordine **esatto** del componente (es. `INA333AIDRGR`), che identifica produttore + famiglia + package + confezione. È quello che va messo nella proprietà `Manufacturer Part Number` (per il Live BOM e l'export Excel) e che si usa per cercare il componente sui distributori (Mouser, Digi-Key, RS, Farnell/Octopart).

---

## 1. Pagina `01_POWER` — USB, ricarica, LDO, batteria, misura batteria

| Ref (nome funz.) | Componente / valore | A cosa serve | Package / footprint | MPN | Stato / DS |
|---|---|---|---|---|---|
| `J1` | Molex **105164-0001** | connettore USB micro-B: alimentazione + ricarica (solo power, D+/D− portano solo ESD) | SMD + 2 slot TH | 105164-0001 | definitivo · DS `molex_1051640001_sd.pdf` |
| `U1` | **MAX1555EZK+T** | caricatore Li-Ion da USB (100 mA) / DC; pin CHG = stato carica | SOT-23-5 (Thin SOT23) | MAX1555EZK+T | definitivo · DS `MAX1555_datasheet.pdf` |
| `U2` | **TPS7A0233DBVR** | LDO 3,3 V, 200 mA, `Iq` 25 nA (fissa 3,3 V) | SOT-23-5 (DBV) | TPS7A0233DBVR | definitivo · DS `tps7a02_datasheet.pdf` |
| `J2` | JST SH **SM02B-SRSS-TB(LF)(SN)** | connettore batteria LiPo (1 = +, 2 = −) | SMD, JST SH 1,0 mm, 2 pin | SM02B-SRSS-TB(LF)(SN) | definitivo (Q1) · DS `JST_SH_connector_eSH.pdf` (catalogo famiglia) |
| `FB1` | Murata **BLM18HE152SN1** | ferrite bead che isola 3V3 → 3V3_ANA (rumore BLE e del caricatore); 1,5 kΩ @100 MHz, 500 mA, DCR 0,5 Ω | 0603 | BLM18HE152SN1**D** (suffisso di confezione: D = 180 mm, J = 330 mm, B = bulk) | definitivo (slide BOM) · verificato 2026-12-17: disponibile con suffissi D/J/B · DS `BLM18HE152SN1.pdf` |
| `Q1` | **BSS84** | P-MOS interruttore alto del partitore di misura batteria (spento = 0 leakage) | SOT-23 | BSS84 | definitivo · DS `bss84_datasheet.pdf` |
| `Q2` | **2N7002** | N-MOS che pilota il gate di Q1 da `BATT_EN` (livello 3V3) | SOT-23 | 2N7002 | definitivo · DS in `datasheets/` |
| `R_BAT1`, `R_BAT2` | 1 MΩ 1 % | partitore VBAT → 2,1 V max (ADC 0–3,3 V) | 0603 | (passivo) | valore definitivo · 2,1 µA solo quando acceso |
| `R_BAT_G` | 1 kΩ | serie al gate di Q2 | 0603 | (passivo) | provvisorio |
| `R_BAT_PD` | 100 kΩ | pull-down gate Q2 (sempre spento a reset) | 0603 | (passivo) | definitivo |
| `C_BULK_VBAT` | 10 µF / 10 V X5R | bulk sulla batteria | 0603 | (passivo) | definitivo |
| `C_LDO_IN` | 1 µF | ingresso LDO | 0603 | (passivo) | definitivo |
| `C_LDO_OUT` | 1 µF | uscita LDO (≥1 µF obbligatorio da datasheet TPS7A02) | 0603 | (passivo) | definitivo |
| `C_DEC_3V3` (xN) | 100 nF | decoupling 3V3 (uno per pin di alimentazione) | 0603 | (passivo) | definitivo |
| `D1` | ST **USBLC6-2SC6** | ESD sul connettore USB: VBUS + D+ + D− | SOT-23-6 | USBLC6-2SC6 | definitivo (aggiunta) · DS `usblc6-2_datasheet.pdf` |
| `TP` `TP_VBAT`, `TP_3V3`, `TP_3V3_ANA`, `TP_USB_VBUS`, `TP_CHG_STAT`, `TP_GND` | pad SMD 1 mm | test point | pad 1 mm | — | definitivo |

---

## 2. Pagina `02_PIEZO_AFE` — front-end del sensore piezoelettrico

| Ref (nome funz.) | Componente / valore | A cosa serve | Package / footprint | MPN | Stato / DS |
|---|---|---|---|---|---|
| `PZT1` | **PUI Audio AB2746B-LW100-R** (disco piezo Ø27 mm, con fili) — sostituisce il Murata 7BB-27-4L0 ⚠️ DISCONTINUED (ultimo ordine 31/03/2026, fine produzione 30/09/2026) | sensore piezoelettrico (il "colpo" genera un impulso ±30/±50 V) | off-board, si collega via `J3` | **AB2746B-LW100-R** | **definitivo (Q6 chiusa, confermato dall'utente)** · DS `datasheets/AB2746B-LW100-R_piezo_bender.pdf`: **f_res 4 600 ±500 Hz, R1 ≤ 250 Ω, C 16 nF ±30 % @100 Hz, V_in max 30 Vp-p, piastra Ø27,0 ±0,1 mm, elem. Ø20 ±0,4 mm, fili UL1571 AWG32 100 mm, −20…+60 °C** |
| `J3` | JST SH **SM02B-SRSS-TB(LF)(SN)** | connettore del piezo (1 = `PIEZO_P`, 2 = `PIEZO_N`) | JST SH, 1,0 mm, 2 pin | SM02B-SRSS-TB(LF)(SN) | definitivo (Q1) · DS `JST_SH_connector_eSH.pdf` |
| `R_PZ1`, `R_PZ2` | 10 kΩ 1 % | resistenze serie d'ingresso: limitano la corrente nei clamp (e nei diodi interni dell'INA333) | 0603 | (passivo) | definitivo |
| `R_BIAS1`, `R_BIAS2` | **100 kΩ 1 %** (era 1 MΩ) | polarizzano gli ingressi a `VREF_1V65` e scaricano il piezo: τ = 2·R·C0 = 3,2 ms, 95 % in 16 ms (dentro il dead time di 50 ms); con 1 MΩ erano 32 ms / 160 ms | 0603 | (passivo) | **definitivo (Q7, sess. 11)** |
| `D2`, `D3` | **BAV99** (doppio diodo serie) | clamp: pin centrale sul segnale, pin 3 → `3V3_ANA`, pin 1 → `GND` (uno per linea, 2 package) | SOT-23 | BAV99 (BAV99LT1G / BAV99,215) | definitivo · DS `bav99_datasheet.pdf` |
| `U3` | **INA333AIDRGR** | amplificatore da strumentazione, G = 2: pin 1=RG, 2=IN−, 3=IN+, 4=V−, 5=REF, 6=OUT, 7=V+, 8=RG | WSON-8 (DRG) 3×3 mm, pad termico | INA333AIDRGR | definitivo (Q2, **MPN corretto sess. 7**: `AIDRGR` bobina grande; `AIDRGT` = "available until stocks are exhausted", Arrow 20 pz) · DS `ina333_datasheet.pdf` + `ina333_stencil.fsm` |
| `RG` | 100 kΩ 1 % | resistenza di guadagno: G = 1 + 100 kΩ/RG = 2 | 0603 | (passivo) | da validare in PSpice |
| `U4` | **OPA333AIDBVR** | buffer del partitore `VREF` (zero-drift, 17 µA): evita che il carico sul pin REF dell'INA333 sbilanci la tensione | SOT-23-5 (DBV) | OPA333AIDBVR | definitivo (aggiunta) · DS `opa333_datasheet.pdf` |
| `R_VREF1`, `R_VREF2` | 1 MΩ 1 % | partitore 3V3/2 = 1,65 V (1,65 µA: i 100k/100k ne mangerebbero 16,5) | 0603 | (passivo) | definitivo |
| `R_ISO` | **1 kΩ 1 %** | R di isolamento in serie all'uscita di U4 prima di `C_VREF`: **stabilità del buffer** (senza, il modello OPA333 oscilla a ~6 kHz — PSpice §8). Il feedback di U4 resta preso sulla sua uscita (R fuori anello) | 0603 | (passivo) | **NUOVO (sess. 16, da PSpice)** |
| `C_VREF` | 100 nF | filtro sul nodo `VREF_1V65` (**dopo `R_ISO`**), il più vicino possibile al pin REF dell'INA333 | 0603 | (passivo) | definitivo (agg. sess. 16: dopo R_ISO) |
| `C_IN_DIFF` | **non montato** (Q7) | con 10 nF darebbe fc = 1/(2π·2·10 kΩ·10 nF) = 796 Hz → attenua i 4,6 kHz del piezo: escluso (eventualmente max 1 nF) | — | — | **eliminato (Q7, sess. 11)** |
| `C_IN_CM1`, `C_IN_CM2` | **100 pF C0G** | filtro di modo comune d'ingresso: fc = 159 kHz (solo EMI/RF) | 0603 | (passivo) | **definitivo (Q7, sess. 11)** |
| `R_FILT` | **1 kΩ** | R del filtro anti-alias in uscita INA333 | 0603 | (passivo) | **definitivo (Q7, sess. 11)** |
| `C_FILT` | **22 nF X7R** | C del filtro anti-alias: con 1 kΩ → **fc = 7,23 kHz** (τ 22 µs), dentro l'obiettivo 4–8 kHz (Q3) e sotto Nyquist (10 kHz) | 0603 | (passivo) | **definitivo (Q7, sess. 11)** |
| `C_DEC_U3` | 100 nF | decoupling INA333 (V+ = 3V3_ANA) | 0603 | (passivo) | definitivo |
| `TP`: `TP_PIEZO_P`, `TP_PIEZO_N`, `TP_CLAMP_P`, `TP_CLAMP_N`, `TP_AFE_P`, `TP_AFE_N`, `TP_INA_OUT`, `TP_VREF_1V65` | pad 1 mm | test point | pad 1 mm | — | definitivo |

---

## 3. Pagina `03_MCU_BLE` — CC2640R2F + radio + clock + decoupling

| Ref (nome funz.) | Componente / valore | A cosa serve | Package / footprint | MPN | Stato / DS |
|---|---|---|---|---|---|
| `U5` | **CC2640R2FRHB** | MCU ARM Cortex-M3 + radio BLE 5: acquisisce l'ADC, gestisce LED/buzzer/bottone, trasmette via BLE | VQFN-32 (RHB) 5×5 mm, 0,5 mm pitch, pad termico a GND | CC2640R2FRHB | definitivo · DS `cc2640r2f_datasheet.pdf` |
| `Y1` | **TSX-3225 24.0000MF15X-AC3** | quarzo di riferimento 24 MHz per la radio | SMD 3225, 4 pad | TSX-3225 24.0000MF15X-AC3 | definitivo · DS scheda famiglia `datasheets/Epson_TSX-3225_crystal_unit.pdf` (CL "please specify": il nostro codice è 9 pF, dentro il range CC2640 5–9 pF; load cap **interne** al chip) |
| `Y2` | **SC20S-7PF20PPM** (Seiko SC-20S) | quarzo 32,768 kHz per RTC/low-power | SMD 2012 (2,0×1,2×0,5 mm), 2 pad | SC20S-7PF20PPM | definitivo (slide BOM) · DS `datasheets/SC-20S_32k768_crystal.pdf`: ±20 ppm, **CL 7 pF**, **ESR ≤ 70 kΩ** (limite CC2640 100 kΩ ✓), C0 1,3 pF, DL 0,1 µW tip. · **servono 2 C di carico esterni ≈ 12 pF** (come nel reference BLE_TH_Sensor: C3, C4) |
| `L_DCDC` | Murata **LQM18DN100M70** 10 µH ±20 % | induttore del DC/DC interno del CC2640 (pin DCDC_SW) | 0603 (1608) | LQM18DN100M70 | **sostituisce LQM18FN100M00D (discontinued, segnalato dall'utente)**; verificato 2026-12-17: stock 46k–88k, $0,07–0,13 (TME/Avnet/Future) · DS `Murata_LQM18DN100M70_JELF243B-0086.pdf` (10 µH ±20 %, DCR 1,05 ±0,32 Ω, SRF ≥ 32 MHz, 100 mA ΔL / 300 mA ΔT) |
| `L_RF1`, `L_RF2`, `C_RF1`… | 2 nH, 15 nH, 1,2 pF, 12 pF (+ altri) | balun/filtro di antenna del front-end RF 2,4 GHz | 0402/0603 | (passivi) | **da riverificare** sul netlist `BLE_TH_Sensor` (nella reference il feed dell'antenna è su GND: errore noto) |
| `A1` | antenna PCB **AN043** (TI, 2,4 GHz Inverted-F) | antenna sul PCB (nessun componente da montare: è un disegno su rame) | traccia su layer Top, al bordo, fuori dal piano di GND | — (disegno AN043) | definitivo (Q4) · DS/app note `an043_antenna_swra117.pdf` |
| `CON1` | Samtec **FTSH-105-01-L-D-K** | header cJTAG 2×5 per programmare/debuggare l'MCU | SMD 2×5, 1,27 mm | FTSH-105-01-L-D-K | provvisorio |
| `R_NRST` | 100 kΩ | pull-up di `RESET_N` a 3V3 | 0603 | (passivo) | definitivo |
| `C_NRST` | 100 nF | filtro su `RESET_N` (come reference) | 0603 | (passivo) | definitivo |
| `C_DCOUPL` | 1 µF | condensatore del regolatore interno (pin DCOUPL) | 0603 | (passivo) | definitivo |
| `C_VDDS` (xN) | 100 nF | decoupling di VDDS/VDDS2/VDDS3/VDDR (uno per pin) | 0603 | (passivo) | definitivo |
| `C_BULK_MCU` | 10 µF | bulk sulla 3V3 del blocco MCU | 0603 | (passivo) | definitivo |
| `C_X24` (x2) | **non montati** (load cap integrate nel CC2640R2F) | load caps del quarzo 24 MHz: il datasheet CC2640R2F dice «External load capacitors are not required»; nel riferimento `BLE_TH_Sensor` non ci sono | — | (passivo) | **non montati (sess. 11)** |
| `C_X32` (x2) | **10 pF C0G** | load caps del 32,768 kHz (SC-20S, CL 7 pF): C = 2·(CL − C_stray) = 2·(7 − 2) = 10 pF (la reference usa 12 pF) | 0603 | (passivo) | **definitivo (sess. 11)** |
| `TP`: `TP_3V3_MCU`, `TP_RESET`, `TP_GND` | pad 1 mm | test point | pad 1 mm | — | definitivo |

---

## 4. Pagina `04_UI_DRIVERS` — LED, buzzer, pulsante utente

| Ref (nome funz.) | Componente / valore | A cosa serve | Package / footprint | MPN | Stato / DS |
|---|---|---|---|---|---|
| `LED1` | LED 0603 verde | LED di stato (colpo rilevato) | 0603 | Würth **150060GS75000** | provvisorio · DS in `datasheets/` |
| `R_LED` | **100 Ω** (era 150 Ω) | limitazione corrente LED verde: I = (3,3 − 3,0)/100 ≈ **3 mA** (con 150 Ω ~2 mA, con 680 Ω ~0,4 mA) | 0603 | (passivo) | **definitivo (Q7, sess. 11)** |
| `Q3` | **2N7002** | N-MOS: accende/spegne il LED da `LED_DRV` | SOT-23 | 2N7002 | definitivo · DS in `datasheets/` |
| `R_G3` | 1 kΩ | serie al gate di Q3 | 0603 | (passivo) | definitivo |
| `R_PD3` | 100 kΩ | pull-down gate di Q3 | 0603 | (passivo) | definitivo |
| `Q4` | **2N7002** | N-MOS: pilota il buzzer da `BUZ_DRV` | SOT-23 | 2N7002 | definitivo · DS in `datasheets/` |
| `R_G4` | 1 kΩ | serie al gate di Q4 | 0603 | (passivo) | definitivo |
| `R_PD4` | 100 kΩ | pull-down gate di Q4 | 0603 | (passivo) | definitivo |
| `BUZ1` | buzzer magnetico passivo 3 V (≈2,7 kHz) | feedback audio (colpo rilevato) | TH Ø12 mm, 2 pin | CUI Devices **CEM-1203(42)** | **provvisorio** (nessun MPN nei file del corso) |
| `D_FLY` | **BAT54** (SOT-23) | diodo di ricircolo in parallelo al buzzer | SOT-23 (riusa il padstack di BAV99/2N7002/BSS84) | BAT54 (es. **BAT54TA**, Diodes Inc. — o BAT54FILM ST) | definitivo (sess. 7, sostituisce il provvisorio 1N4148W SOD-123) · DS `datasheets/BAT54_datasheet.pdf` (ST): Schottky 40 V / 300 mA, VF 240 mV @0,1 mA, C 7 pF |
| `SW1` | Panasonic **EVQ-P7C01P** | pulsante utente (side-push, sul bordo): pairing/reset | SMD 3,5×2,9 mm | EVQ-P7C01P | definitivo · DS `EVQ-P7C01P_sw_lt_eng_3529s_side-1289027.pdf` |
| `R_SW` | 10 kΩ | pull-up di `BTN_USER` | 0603 | (passivo) | definitivo |
| `C_SW` | 100 nF | debounce | 0603 | (passivo) | definitivo |
| `R_SW_SER` | 100 Ω | serie tra pulsante e pin MCU (protezione) | 0603 | (passivo) | definitivo |
| `TP`: `TP_LED_DRV`, `TP_BUZ_DRV`, `TP_BTN_USER` | pad 1 mm | test point | pad 1 mm | — | definitivo |

---

## 5. Passivi e test point (riepilogo trasversale)

| Categoria | Valore / package | Dove si usa | Note |
|---|---|---|---|
| Resistenze | 0603, 1 % (tranne dove indicato) | tutte le pagine | valori: 100 Ω, 1 kΩ, 10 kΩ, 100 kΩ, 150/680 Ω, 1 MΩ, 100 kΩ (RG) |
| Condensatori | 0603 X5R/X7R (alcuni C0G: filtri d'ingresso) | tutte le pagine | 100 pF, 1 nF, 10 nF, 100 nF, 1 µF, 10 µF |
| Induttori | 0603 (L_DCDC 10 µH); RF 0402/0603 | 03_MCU_BLE | |
| Test point | pad SMD Ø1 mm (uno per net di test) | tutte le pagine | ~20 punti: VBAT, 3V3, 3V3_ANA, GND, USB_VBUS, CHG_STAT, PIEZO_P/N, CLAMP_P/N, AFE_P/N, INA_OUT, VREF_1V65, 3V3_MCU, RESET, LED_DRV, BUZ_DRV, BTN_USER |
| Vias | via 0,4/0,8 mm (drill 0,4 pad 0,8, tented) | layout | padstack del Lab 3 (`via_drill_0d4_pad_0d8_tented`) |

---

## 6. Riepilogo MPN provvisori / da definire

| `BUZ1` buzzer | nessun MPN nei file del corso | provvisorio: **Same Sky (ex CUI) CEM-1203(42)**, 3–5 V, 95 dB — verificato 2026-12-17: in stock (5 857 pz, $0,46) → va bene |
| `LED1` | MPN libero | provvisorio: Würth 150060GS75000 (0603 verde 520 nm) — verificato 2026-12-17: in stock (32 930 pz, $0,12–0,17) → va bene |
| `CON1` cJTAG | header non in BOM slide | provvisorio: Samtec FTSH-105-01-L-D-K (non verificato) |
| `D_FLY` | di ricircolo buzzer | **RISOLTO sess. 7**: BAT54 SOT-23 (riusa il padstack SOT-23) |
| `L_DCDC` | induttore DC/DC | **RISOLTO sess. 7**: LQM18DN100M70 al posto di LQM18FN100M00D (discontinued) |
| `L_RF*`, `C_RF*` | valori da reference | da riverificare sul netlist `BLE_TH_Sensor` (feed antenna su GND nella reference = errore) |
| `C_X24`, `C_X32` | load caps | da datasheet CC2640R2F |
| `R_FILT`, `C_FILT` | filtro anti-alias | da PSpice (fc 4–8 kHz, Q3) |
| `C_IN_DIFF`, `C_IN_CM*` | filtro EMI ingresso | da PSpice |
| `RG` | 100 kΩ → G=2 | da validare in PSpice |
| Passivi | MPN qualunque (es. Yageo RC0603FR-07xxxxL, Murata GRM188…) | nella BOM serve un MPN anche per i passivi |

## 7. Datasheet: presenti in `datasheets/` e mancanti (aggiornato sess. 8, 2026-12-17)

I datasheet non stanno più in `Labs\` (spostati con `_tools/organize_datasheets.py`; in `Labs\` restano solo `Lab 0`…`Lab 6` e i progetti reference `BLE_TH_Sensor`, `FullAdder`, `VIEWS`; gli asset non-PDF sono in `assets/`).
Testo ricercabile: `_extracted/datasheets/*.txt` (rigenerato con `python _tools\extract_text.py datasheets`).

**Presenti (26 file) — nessun datasheet mancante**

| File in `datasheets/` | Componente |
|---|---|
| `ina333_datasheet.pdf` | INA333 (AFE) |
| `opa333_datasheet.pdf` | OPA333 (buffer VREF) |
| `tps7a02_datasheet.pdf` | TPS7A02 (LDO 3,3 V) |
| `cc2640r2f_datasheet.pdf` | CC2640R2F (MCU + BLE) |
| `MAX1555_datasheet.pdf` + `MAX1555_*Dimension*.PDF` (4 file dim.) | MAX1555 (charger) — il doppione `MAX1555_datasheet (2).pdf` è in `backups/duplicati/` (file identico) |
| `molex_1051640001_sd.pdf` | Molex micro-USB |
| `bav99_datasheet.pdf` | BAV99 (clamp) |
| `bss84_datasheet.pdf` | BSS84 (P-MOS) |
| `2N7002.pdf` | 2N7002 (N-MOS, Nexperia) |
| `usblc6-2_datasheet.pdf` | USBLC6-2SC6 (ESD USB) |
| `EVQ-P7C01P_sw_lt_eng_3529s_side-1289027.pdf` | EVQ-P7C01P (switch) |
| `150060GS75000.pdf` | LED verde 0603 Würth (VF 3,2–3,5 V a 20 mA, λ ≈ 525 nm) |
| `CEM-1203(42).pdf` | buzzer Same Sky (3,5 V nom., 2,048 kHz, 35 mA, Ø12×8,5 mm) |
| `Murata_7BB-27-4L0_DISCONTINUED.pdf` | **piezo Ø27 Murata: DISCONTINUED** (4,6 kHz ±0,5, R1 300 Ω, C 20 nF ±30 %) |
| `BLM18HE152SN1.pdf` | ferrite 0603 (Murata, spec JENF243A) |
| `Murata_LQM18DN100M70_JELF243B-0086.pdf` | induttore DC/DC: **10 µH ±20 %, DCR 1,05 ±0,32 Ω, SRF ≥ 32 MHz, rated 100 mA (ΔL) / 300 mA (ΔT)** |
| `Epson_TSX-3225_crystal_unit.pdf` | scheda Epson famiglia **TSX-3225 / FA-238 / FA-238V** (24 MHz): CL "7 pF … ∞ (please specify)", ±10 ppm |
| `JST_SH_connector_eSH.pdf` | connettore JST SH (famiglia, catalogo) |
| `an043_antenna_swra117.pdf` | antenna PCB AN043 (TI app note) |
| `AB2746B-LW100-R_piezo_bender.pdf` | **nuovo piezo PZT1** (PUI Audio, sess. 9): f_res **4 600 ±500 Hz**, R1 ≤ **250 Ω**, C **16 nF ±30 % @100 Hz**, V_in max 30 Vp-p, piastra Ø27,0 ±0,1 mm, elem. Ø20 ±0,4 mm, fili UL1571 AWG32 (100 mm), −20…+60 °C |
| `SC-20S_32k768_crystal.pdf` | quarzo `Y2` 32,768 kHz (Seiko SC-20S): ±20 ppm, **CL 7 pF** (opzioni 4/6/7/9/12,5 pF), **ESR ≤ 70 kΩ**, C0 1,3 pF, DL 0,1 µW tip., 2,0×1,2×0,5 mm |
| `BAT54_datasheet.pdf` | `D_FLY` (STMicroelectronics): Schottky 40 V / 300 mA, VF 240 mV @ 0,1 mA, C 7 pF tip., SOT-23 singolo (BAT54FILM) |

**Tutti i datasheet sono ora presenti.** Il file arrivato come `SC20S-7PF20PPM.pdf` in sess. 8 era in realtà la scheda Epson della famiglia TSX-3225/FA-238 (24 MHz) ed è stato rinominato `Epson_TSX-3225_crystal_unit.pdf`; il vero leaflet SC-20S è `SC-20S_32k768_crystal.pdf` (sess. 9).

---

## 8. Verifica acquisibilità e dati CAD (2026-12-17, sessione 7)

> Criteri adottati (vedi `DESIGN_DECISIONS.md` §5): (1) componente **acquistabile adesso** — lifecycle attivo e stock presso un distributore autorizzato; (2) **dati ottenibili**: simbolo e footprint li creiamo noi in `FENCING_LIB.olb` / Presto (obbligo d'esame per i custom); datasheet e modello PSpice scaricati dal produttore quando esiste.
> Fonti: pagine prodotto **ti.com** (lifecycle ufficiale TI), **Octopart** per prezzi/stock (accesso del 2026-12-17).

| MPN | Vita | Stock / prezzo (Octopart, 2026-12-17) | CAD / modello | Esito |
|---|---|---|---|---|
| **INA333AIDRGR** (WSON-8 DRG) | TI: famiglia **ACTIVE**; `AIDRGT` (bobina 250) risulta *"available until stocks are exhausted"* (Arrow 20 pz) → **usare AIDRGR** (bobina grande) | $3,73; stock Mouser/DigiKey/Arrow | TI: Ultra Librarian per DRG e DGK; modello PSpice/TINA su ti.com | ✅ (MPN corretto) |
| INA333AIDGKR (VSSOP-8 DGK) | attivo, stock ampio | $4,92–6,09 (TME 610 pz) | UL | alternativa valida (non usata: Q2 = WSON-8) |
| **TPS7A0233DBVR** (SOT-23-5, 3,3 V) | TI **ACTIVE**; opzione 3,3 V e package DBV esistenti | $0,47; Mouser 19 781 pz | TI: modello PSpice `TPS7A0x CORE` (SBVM950) + UL | ✅ |
| TPS7A0215PDQNR (proposta utente) | attivo ma **1,5 V fixed, X2SON-4** | $0,77 | UL | ❌ **non usare**: tensione e package sbagliati |
| **OPA333AIDBVR** (SOT-23-5) | TI attivo | $1,43; Mouser 105 pz + altri 28 860 | UL | ✅ |
| **CC2640R2FRHB** (VQFN-32 RHB) | TI **ACTIVE** (TI segnala CC2340R2/R5 come più nuovi, ma il corso usa la famiglia CC2640) | disponibile | TI: Ultra Librarian per RHB; PSpice model presente su ti.com | ✅ |
| **MAX1555EZK+T** (SOT-23-5) | Analog Devices, venduto regolarmente | $1,60–1,96; Newark 3 014 / Mouser 215 pz | DS in `datasheets/`; nessun CAD scaricabile trovato → simbolo/footprint nostri | ✅ |
| **LQM18DN100M70** (10 µH, 0603) | Murata, in produzione | $0,07–0,13; TME 46 k, Avnet 88 k, Future 60 k | **DS in `datasheets/`** (verificare DCR e I_sat) | ✅ **sostituisce LQM18FN100M00D (discontinued)** |
| **BLM18HE152SN1** (ferrite 0603) | in produzione con suffissi di confezione D/J/B | stock ok (da $0,07) | DS in `datasheets/` | ✅ (usare `BLM18HE152SN1D`) |
| **SM02B-SRSS-TB(LF)(SN)** (JST SH 2p) | JST attivo | $0,14–0,40; TME 15 k, DigiKey/Mouser/LCSC | DS in `datasheets/` | ✅ |
| **TSX-3225 24.0000MF15X-AC3** | Epson attivo, 24 MHz ±10 ppm, **CL = 9 pF** | $0,12–0,49; Verical 14 970 | DS in `datasheets/` | ✅ (annotare CL 9 pF per il calcolo delle load cap) |
| **SC20S-7PF20PPM** | Seiko/Epson, 32,768 kHz ±20 ppm, **CL 7 pF**, 2,0×1,2 mm | $0,42–0,64; Verical 3 661 | DS in `datasheets/` | ✅ |
| **EVQ-P7C01P** | Panasonic, 2,2 N, side-push | $0,07–0,17; Future/TME/altri 39 k | DS in `datasheets/` | ✅ |
| **CEM-1203(42)** (buzzer) | Same Sky (ex CUI), 3–5 V, 95 dB | $0,46; Master 5 857 pz | DS in `datasheets/` | ✅ |
| CMI-1210-5-95T (proposta utente) | Same Sky, 3–7 V, 98 dB | $0,98; Master 650 pz | DS in `datasheets/` | ✅ alternativa valida (più cara) |
| **150060GS75000** (LED 0603 verde) | Würth, 520 nm | $0,12–0,17; Newark 32 930 pz | DS in `datasheets/` | ✅ |
| ~~7BB-27-4L0~~ → **AB2746B-LW100-R** (piezo Ø27) | Murata 7BB-27-4L0 ⚠️ **DISCONTINUED** (dal DS: ultimo ordine 31/03/2026, fine produzione 30/09/2026) → **sostituto confermato dall'utente (Q6 chiusa, sess. 9): PUI Audio AB2746B-LW100-R** | $0,61–0,85; stock Sager; DS `datasheets/AB2746B-LW100-R_piezo_bender.pdf` (4 600 ±500 Hz, R1 ≤ 250 Ω, C 16 nF ±30 %, 30 Vp-p max, Ø27,0 mm, fili 100 mm); nessun CAD (off-board) | ✅ **definitivo** |
| **BAV99 / BSS84 / 2N7002 / USBLC6-2SC6 / BAT54** | commodity, tutti attivi e in stock | $0,02–0,30 | DS di tutti in `datasheets/` | ✅ |
| Molex 105164-0001, 0603 passivi | già usati nei Lab | — | DS in `datasheets/` | ✅ |

**Note operative sul punto (2) — "come si ottengono i dati senza le librerie built-in"**
- In Capture le cartelle `SamacSys`, `Ultra Librarian`, `SnapMagic` sono **vuote** (il download automatico passa dal cloud che abbiamo disattivato: `ConnectToCloudOnAppLaunch=False`) → `Place Component` online **non è utilizzabile**. Solo `PSpice` contiene modelli generici (R, C, L, D, sorgenti…): sufficiente per la simulazione del front-end.
- Quindi: **simboli** → tutti in `FENCING_LIB.olb` (`New Part`, `New Part From Spreadsheet` per CC2640R2F); **footprint** → tutti in `workspace\libraries\footprints` (obbligo di Parte 4 per INA333, MAX1555, Molex, EVQ-P7, CC2640, 0603, vias; noi aggiungiamo SOT-23, SOT-23-5, 3225, 2012, JST SH, LED 0603, buzzer, header). I dati necessari vengono dai **datasheet**.
- I link **SnapEDA** dell'utente restano utili come **controprova** di pinout/quote (SnapEDA fornisce `.olb` Capture e `.dra/.psm` Allegro, ma il download richiede account e non è indispensabile).


