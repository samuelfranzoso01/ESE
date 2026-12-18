# DESIGN DECISIONS — scelte di progetto e punti aperti

> Registro delle decisioni di design (Parti 2–3). Contesto: `PROJECT_CONTEXT.md`. Stato: `progress.md`. Elenco componenti: `components.md`.
> Ultimo aggiornamento: 2026-12-18 (v8, sessione 12: §8 provenienza dei CAD — CIS vuoto, UL TI bloccato da captcha, SnapEDA/SamacSys con account; elenco in `work\cad\README.md`).

Legenda: **[OK]** deciso e motivato · **[?]** da confermare con i colleghi · **[BLOCCA]** serve un dato/file che non ho.

---

## 1. Regole di scelta adottate

1. Dove il corso fornisce un componente (slide 10_BOM o reference `BLE_TH_Sensor`), si usa quello.
2. Passivi **0603** (formato standard dei Lab; Lab 4 crea il padstack 0603 come esercizio).
3. Preferiti IC **zero-drift / micropower** (coerenti con il budget 72 µA dell'idle).
4. Un solo tipo di connettore 2 pin (JST SH) per piezo e batteria: una sola footprint in libreria.
5. Ogni aggiunta rispetto alla presentazione dei colleghi va segnata nel report (vedi §3).
6. **Il progetto NON viene realizzato fisicamente** → nessun criterio di saldabilità / facilità di montaggio (deciso con l'utente, 2026-12-17). Si ottimizza solo per correttezza elettrica, coerenza con i datasheet e pulizia di schematico/BOM.
7. **Acquistabilità (regola aggiunta sess. 7, richiesta dall'utente)**: ogni MPN deve essere **Active / in produzione** e con stock presso un distributore autorizzato (Mouser, DigiKey, TME, Future, Farnell, Arrow), usando il **codice d'ordine completo di suffisso di confezione** (es. `INA333AIDRGR`, non `AIDRGT`; `BLM18HE152SN1D`). Niente NRND/EOL/"available until stocks are exhausted".
8. **Dati ottenibili senza le librerie built-in**: le cartelle `SamacSys`/`Ultra Librarian`/`SnapMagic` di Capture sono vuote (cloud disattivato) → **simboli in `FENCING_LIB.olb` e footprint in Presto li creiamo noi** dai datasheet (obbligo d'esame per i custom); il modello PSpice si scarica da ti.com se esiste; i datasheet di tutti i componenti vanno scaricati in `Labs\`. SnapEDA serve solo come controprova.

---

## 2. Lista componenti proposta

### 2.1 Pagina `01_POWER` (USB → ricarica → LDO → batteria)

| Ref | Funzione | MPN | Package | Note |
|---|---|---|---|---|
| J1 | USB micro-B | **Molex 105164-0001** | SMD + slot TH | datasheet in `Labs\molex_1051640001_sd.pdf`; pin: 1 VBUS, 2 D−, 3 D+, 4 ID, 5 GND |
| U1 | caricatore Li+ | **MAX1555EZK+T** | SOT-23-5 (Thin SOT23) | datasheet in `Labs\MAX1555_datasheet.pdf`; pin 1=USB, 2=GND, 3=BAT, 4=CHG (open-drain), 5=DC. Da USB: 100 mA max |
| U2 | LDO 3,3 V | **TPS7A0233DBVR** | SOT-23-5 (DBV) | 25 nA Iq, 200 mA, dropout 270 mV max @200 mA, C_out ≥ 1 µF; pin EN → VBAT (sempre acceso) |
| J2 | connettore batteria | **JST SH SM02B-SRSS-TB(LF)(SN)** | SMD 1,0 mm pitch | da slide 10_BOM (la presentazione diceva JST-PH → vince la slide) **[?]** |
| FB1 | ferrite 3V3 → 3V3_ANA | **BLM18HE152SN1** | 0603 | come reference `BLE_TH_Sensor` e slide BOM |
| Q1 | P-MOS high-side partitore VBAT | **BSS84** (o SI2301) | SOT-23 | aggiunta mia (misura batteria) |
| Q2 | N-MOS pilotaggio Q1 | **2N7002** | SOT-23 | gate da GPIO `BATT_EN`, pull-down 100 kΩ |
| R-div | partitore batteria | 1 MΩ + 1 MΩ 1 % | 0603 | VBAT/2 = 2,1 V max @4,2 V (ADC 0–3,3 V); 2,1 µA solo da acceso |
| C | 1 µF (LDO in/out), 10 µF bulk, 100 nF | X5R/X7R 0603 | | 100 nF per ogni pin di alimentazione |
| TP | test point | pad SMD 1 mm | | VBAT, 3V3, GND, USB_VBUS, CHG_STAT |

### 2.2 Pagina `02_PIEZO_AFE`

| Ref | Funzione | MPN | Package | Note |
|---|---|---|---|---|
| PIEZO | disco piezoceramico Ø27 | **PUI Audio AB2746B-LW100-R** (confermato dall'utente, Q6 chiusa) — sostituisce il Murata 7BB-27-4L0 ⚠️ DISCONTINUED (last order 31/03/2026, end of production 30/09/2026) | — (off-board, si collega con fili a `J3`, UL1571 AWG32 100 mm, rosso +, nero −) | specs AB2746B: **f_res 4 600 ±500 Hz, R1 ≤ 250 Ω, C 16 nF ±30 % @100 Hz, V_in max 30 Vp-p, piastra Ø27,0 ±0,1 mm, elem. Ø20 ±0,4 mm, −20…+60 °C** |
| J3 | connettore sensore | JST SH SM02B-SRSS-TB (stesso di J2) | SMD | pin 1 = PIEZO_P, pin 2 = PIEZO_N; scudo a GND |
| R1, R2 | serie ingresso | 10 kΩ 1 % | 0603 | limitano la corrente nei clamp e nei diodi interni dell'INA333 |
| R3, R4 | bias/bleed verso VREF | **100 kΩ 1 %** (era 1 MΩ) | 0603 | polarizzano gli ingressi a 1,65 V e scaricano il piezo. **Q7 chiusa (sess. 11)**: τ = 2·R·C0 = 3,2 ms, 95 % in 16 ms (dentro il dead time di 50 ms); con 1 MΩ erano 32 ms / 160 ms |
| D1, D2 | clamp | **BAV99** (BAV99LT1G o BAV99,215) | SOT-23 | doppio diodo: GND e 3V3_ANA. **[BLOCCA]** manca il datasheet (pinout + capacità) |
| U3 | strumentazione | **INA333AIDRGR** (WSON-8, DRG 3×3 mm) | WSON-8 | verificato su ti.com: 1=RG, 2=IN−, 3=IN+, 4=V−, 5=REF, 6=OUT, 7=V+, 8=RG; 50 µA; ingressi clampati ai rail (limite 10 mA). **Sess. 7**: il codice `AIDRGT` è segnalato "available until stocks are exhausted" → si ordina `AIDRGR` |
| RG | resistenza guadagno | 100 kΩ 1 % | 0603 | G = 1 + 100 kΩ/RG = 2 (da validare in PSpice) |
| U4 | buffer VREF | **OPA333AIDBVR** | SOT-23-5 (DBV) | 17 µA, zero-drift, rail-to-rail I/O, 1,8–5,5 V (verificato su ti.com). **Aggiunta mia** |
| R5, R6 | partitore VREF | 1 MΩ + 1 MΩ 1 % | 0603 | 3V3/2 = 1,65 V, consumo 1,65 µA (con 100k/100k sarebbero 16,5 µA) |
| C5 | filtro VREF | 100 nF | 0603 | il più vicino possibile al pin REF dell'INA333 |
| C6, C7 | filtro EMI ingresso | **2×100 pF C0G** verso GND (uno per lead) | 0603 | **Q7 chiusa (sess. 11)**: fc = 1/(2π·10 kΩ·100 pF) = 159 kHz (solo EMI/RF). **Il 10 nF differenziale NON si monta**: con 2×10 kΩ darebbe fc = 796 Hz e attenua i 4,6 kHz del piezo |
| R7, C8 | RC anti-alias in uscita INA333 | **1 kΩ + 22 nF** | 0603 | **Q7 chiusa (sess. 11)**: fc = 7,23 kHz (τ 22 µs), dentro il target 4–8 kHz (Q3) e sotto Nyquist (10 kHz a 20 kS/s); 3ª armonica ×0,46 |
| TP | test point | pads | | TP_PIEZO, TP_CLAMP, TP_ADC, TP_VREF |

### 2.3 Pagina `03_MCU_BLE`

| Ref | Funzione | MPN | Package | Note |
|---|---|---|---|---|
| U5 | MCU + BLE | **CC2640R2FRHB** | VQFN-32 RHB 5×5 mm, 0,5 mm pitch, pad termico a GND | **[BLOCCA]** manca il datasheet CC2640R2F (pinout da confermare) |
| Y1 | 24 MHz | **TSX-3225 24.0000MF15X-AC3** | SMD 3225, 4 pad | **nessun C esterno**: load cap integrate nel CC2640R2F (datasheet: «External load capacitors are not required»); nel reference niente C sul 24 MHz |
| Y2 | 32,768 kHz | **SC20S-7PF20PPM** | SMD 2012, 2 pad | la reference usa FC-135R; slide BOM dà questa. **C_X32 = 2×10 pF** (sess. 11): C = 2·(CL − C_stray) = 2·(7 − 2) pF |
| L3 | induttore DC/DC interno | **LQM18DN100M70** (10 µH ±20 %) | 0603 | **sess. 7**: sostituisce LQM18FN100M00D (discontinued su Murata); stock 46k–88k; da verificare DCR/I_sat sul datasheet |
| L1, L2, C-RF | front-end RF | 2 nH, 15 nH, 1,2 pF, 12 pF (valori reference) | 0402/0603 | **[?]** da riverificare: nella reference il feed dell'antenna finisce su GND (errore) |
| A1 | antenna | antenna PCB **AN043** (TI App Note / reference) | footprint | al bordo, fuori dal piano di massa; **[?]** confermare con chi fa il layout |
| CON1 | header cJTAG | Samtec **FTSH-105-01-L-D-K** (2×5, 1,27 mm) | SMD | la reference usa FTSH-105-01-F-DV; **[?]** confermare |
| R | nRESET | 100 kΩ pull-up a 3V3 (+ 100 nF su RESET_N come reference) | 0603 | reference: R1 100 k + C13 |
| C | DCOUPL 1 µF; 100 nF su VDDS/VDDS2/VDDS3/VDDR; 10 µF bulk; **2×10 pF sul 32 kHz** (niente C sul 24 MHz) | | 0603 | + 1,2 pF RF |

### 2.4 Pagina `04_UI_DRIVERS`

| Ref | Funzione | MPN | Package | Note |
|---|---|---|---|---|
| LED1 | LED stato colpo | LED 0603 verde alta efficienza (es. Lite-On LTST-C150GKT) | 0603 | **[?]** MPN libero, da scegliere in stock |
| R_LED | limitazione LED | **100 Ω** (era 150 Ω) | 0603 | **Q7 chiusa (sess. 11)**: LED verde Würth, VF ≈ 3,0 V a bassa corrente → I = (3,3−3,0)/100 ≈ **3 mA**; con 150 Ω ~2 mA, con 680 Ω ~0,4 mA |
| Q3 | driver LED | 2N7002 | SOT-23 | gate da GPIO `LED_DRV`, R serie 1 kΩ + pulldown 100 kΩ |
| Q4 | driver buzzer | 2N7002 | SOT-23 | gate da GPIO `BUZ_DRV`, R serie 1 kΩ + pulldown 100 kΩ |
| D3 | diodo flyback buzzer | **BAT54** (SOT-23) | SOT-23 | in parallelo al buzzer; **sess. 7**: scelto BAT54 SOT-23 per riusare il padstack SOT-23 (BAV99/2N7002/BSS84) invece dell'1N4148W SOD-123 |
| BUZ1 | buzzer magnetico 3 V ≈2,7 kHz | **[BLOCCA]** nessun MPN nella presentazione: da scegliere (SMD 9×9 mm o TH 12 mm) | | serve footprint + disponibilità |
| SW1 | switch utente | **EVQ-P7C01P** (Panasonic, side-push) | SMD 3,5×2,9 mm | datasheet in Labs; pull-up 10 kΩ + RC 100 nF + 100 Ω; sul bordo |
| TP | test point | pads | | TP_LED_DRV, TP_BUZ_DRV |

### 2.5 Segnali chiave (convenzione nomi)
`PIEZO_P/N` → `PIEZO_CLAMP_P/N` → `AFE_FILT_P/N` → `INA_OUT` → ADC + comparatore. Bias `VREF_1V65`. Power: `VBAT`, `3V3`, `3V3_ANA`, `GND`. Controllo: `LED_DRV`, `BUZ_DRV`, `BTN_USER`, `CHG_STAT`, `BATT_SENSE`, `BATT_EN`.

---

## 3. Perché (e cosa cambia rispetto alla presentazione dei colleghi)

| Scelta | Motivazione |
|---|---|
| INA333 **AIDRGT** (WSON-8 DRG) | è il package degli esercizi dei lab (padstack 0,28×0,95 + thermal 2,40×1,45 + `ina333_stencil.fsm`); 3×3 mm; MSL-2 |
| **OPA333** come buffer VREF | 17 µA (vs ~100 µA del MCP6001), zero-drift come INA333, rail-to-rail I/O, 1,8–5,5 V; SOT-23-5 DBV come MAX1555/TPS7A02 (riuso un solo padstack SOT-23-5) |
| Partitore VREF **1 MΩ/1 MΩ** | con 100k/100k si mangerebbero 16,5 µA dei 72 µA di idle; con 1 MΩ sono 1,65 µA. Serve il buffer (impedenza 500 kΩ) → per questo l'OPA333 |
| **TPS7A0233DBVR** | 25 nA Iq, 200 mA, dropout max 270 mV a 200 mA: con LiPo (3,7 V nominale, 3,0–4,2 V) regola bene (limite VBAT ≈ 3,3 + 0,27 ≈ 3,6 V a carico pieno; a carico basso molto meno). C_out ≥ 1 µF obbligatorio da datasheet |
| **MAX1555** | già nei lab (Lab 2: simbolo) e nelle slide BOM; 100 mA da USB, thermal limiting, pin CHG per la diagnostica. Pin DC (5) non usato: collegare a GND come da typical application |
| **JST SH** per batteria | slide 10_BOM (`SM02B-SRSS-TB(LF)(SN)`), più compatto del JST-PH; stesso connettore per il piezo |
| **Q1/Q2 + partitore 1 M/1 M** (misura batteria) | misura VBAT (0–4,2 V) senza scaricare la batteria a interruttore spento; 2,1 µA solo durante la misura. *Non presente nella presentazione* |
| **2N7002** (x3: LED, buzzer, BATT_EN) | un solo MOSFET in BOM, Vgs(th) compatibile 3,3 V, Id 300 mA, SOT-23 |

**Aggiunte rispetto alla presentazione dei colleghi (da dire nel report):**
1. buffer VREF (OPA333) + partitore 1 M/1 M al posto del partitore 100 k/100 k (Già chiesto da Gemini);
2. partitore di misura batteria switched (P-MOS + N-MOS);
3. ESD sul connettore USB (D+/D−/VBUS), sul piezo e sullo switch (TVS low-leakage);
4. collo di bottiglia USB: MAX1555 regola la carica da USB (100 mA) — ok per LiPo 150 mAh (≈1C);
5. induttore DC/DC interno CC2640 10 µH (**LQM18DN100M70**, sess. 7: il vecchio LQM18FN100M00D è discontinued) + relative decoupling.

---

## 4. Domande per l'utente / punti bloccanti — aggiornato 2026-12-17 (sessione 7)

Tutte le domande Q sono state **confermate dall'utente**. Elenco completo dei componenti: `components.md`.

**B1 — Datasheet → [RISOLTO, sess. 9: tutti presenti]**
- Tutti i 26 file sono in **`datasheets/`** (sess. 8: riordino da `Labs\`; sess. 9: aggiunti `AB2746B-LW100-R_piezo_bender.pdf`, `SC-20S_32k768_crystal.pdf`, `BAT54_datasheet.pdf`). Testo in `_extracted/datasheets/`. Elenco completo in `components.md` §7.
- ⚠️ Il file caricato come `SC20S-7PF20PPM.pdf` era in realtà la scheda Epson della famiglia TSX-3225/FA-238 (24 MHz) → rinominato `Epson_TSX-3225_crystal_unit.pdf`; il vero leaflet SC-20S è arrivato in sess. 9.

**B2 — Buzzer → [RISOLTO con provvisorio]**
- MPN provvisorio: **Same Sky (ex CUI) CEM-1203(42)** (magnetico passivo, TH Ø12 mm, 3–5 V, 95 dB) — **verificato sess. 7: in stock (5 857 pz, $0,46)**. Alternativa: CMI-1210-5-95T ($0,98).

**Q1 — JST SH** → ✅ confermato: `SM02B-SRSS-TB(LF)(SN)` per batteria e piezo.
**Q2 — INA333 WSON-8** → ✅ confermato: **`INA333AIDRGR`** (sess. 7: il codice `AIDRGT` è in esaurimento → si ordina `AIDRGR`).
**Q3 — fc del filtro** → ✅ la decido io in PSpice (base: 4–8 kHz).
**Q4 — antenna** → ✅ antenna PCB AN043.
**Q5 — chi esegue i passi GUI in OrCAD** → ✅ deciso: **li automatizza l'agente** con un bridge Tcl/MCP dentro Capture (vedi `progress.md` §5b); dove non è possibile, passo-passo all'utente.

---

## 5. Verifica acquistabilità + dati CAD (sessione 7, 2026-12-17)

**Domanda dell'utente**: i componenti sono (1) acquistabili adesso e (2) hanno dati scaricabili per Capture/OrCAD (le librerie built-in — CIS ODBC, SamacSys, Ultra Librarian, SnapMagic — sono vuote)?
**Risposta**: sì, con **3 correzioni** e una regola operativa nuova (regole 7–8 in §1). Tabella completa con stock/prezzi: `components.md` §8.

| # | Modifica | Motivo (verificato 2026-12-17) |
|---|---|---|
| D7.1 | `L_DCDC`: LQM18FN100M00D → **LQM18DN100M70** | il vecchio è **discontinued** su Murata (segnalazione utente); il nuovo 10 µH 20 % 0603 è in stock (46k–88k, $0,07–0,13) |
| D7.2 | `U3`: INA333AIDRGT → **INA333AIDRGR** | stessa package WSON-8 (DRG), ma il codice `...T` è segnalato "available until stocks are exhausted" e Arrow ne ha 20 pz; `...R` (bobina grande) è regolarmente in stock |
| D7.3 | `D_FLY`: 1N4148W → **BAT54** (SOT-23) | riusa il padstack SOT-23 già previsto per BAV99/2N7002/BSS84 |
| D7.4 | `FB1`: usare il codice **BLM18HE152SN1D** (suffisso di confezione) | il numero base esiste solo con suffisso D/J/B |

**Confermati dopo verifica** (nessuna modifica): piezo 7BB-27-4L0 (in produzione; descrizione 4,1–5,1 kHz → la slide 6 "4,6 kHz" è coerente), JST SM02B-SRSS-TB(LF)(SN), MAX1555EZK+T, TPS7A0233DBVR, OPA333AIDBVR, CC2640R2FRHB (TI ACTIVE), TSX-3225 24.0000MF15X-AC3 (CL **9 pF**), SC20S-7PF20PPM (CL 7 pF), EVQ-P7C01P, LED Würth 150060GS75000, buzzer Same Sky CEM-1203(42), BAV99, BSS84, 2N7002, USBLC6-2SC6, Molex 105164-0001.

**Proposte dell'utente non adottate** (motivo):
- `TPS7A0215PDQNR` → 1,5 V fixed in X2SON-4: sbagliati tensione (serve 3,3 V) e package (serve SOT-23-5 DBV).
- `INA333AIDGKRG4` → VSSOP-8 (DGK): sarebbe valido come alternativa, ma Q2 = WSON-8 (padstack + stencil dei lab) e il VSSOP costa di più; resta l'alternativa se il WSON-8 non si trovasse.
- `C3E-24.000-12-1530-X-R` (Aker) → il quarzo del corso/reference è l'Epson TSX-3225 24.0000MF15X-AC3, in stock (CL 9 pF); si tiene l'Epson.
- `FDC6420C` (N+P dual) → 3× 2N7002 + 1× BSS84 (SOT-23) bastano, sono in stock e riusano un solo padstack; FDC6420C è più caro e richiede un suo footprint.
- `WP7113ID` (LED THT) → si tiene il Würth 0603 SMD (stesso footprint dei passivi 0603).
- `RCLAMP0502A.TCT` → l'ESD USB è già il USBLC6-2SC6; il clamp del piezo resta il BAV99.
- `SMA CONNECTOR` → l'antenna è PCB (AN043, Q4): nessun SMA.
- `JS17855` piezo generico (JSumo) → non adottato: in sess. 8 il Murata 7BB-27-4L0 è risultato discontinued; si è scelto il **PUI Audio AB2746B-LW100-R** (stessa classe: Ø27 mm, 4,6 kHz, con fili, con datasheet).
- `CMI-1210-5-95T` → alternativa valida al CEM-1203(42) (3–7 V, 98 dB) ma più caro e meno guarnito: si tiene `CEM-1203(42)`.
- Confermati uguali ai nostri: CC2640R2FRHBR, MAX1555EZK+T, 1051640001, BAT54TA, passivi.

**Come si ottengono i dati CAD senza librerie built-in**: vedi `components.md` §8 (note operative) — tutto creato da noi in `FENCING_LIB.olb` e in Presto; modello PSpice solo dove disponibile su ti.com (`TPS7A0x CORE`, INA333/OPA333); i datasheet mancanti restano da scaricare (lista `components.md` §7, ora con LQM18DN100M70 al posto del vecchio induttore, + 2N7002 e BAT54).

**Aggiunta sess. 8 (dopo la lettura dei datasheet)**

| # | Modifica | Motivo |
|---|---|---|
| D7.5 | **Piezo**: Murata 7BB-27-4L0 → proposta **PUI Audio AB2746B** | il datasheet Murata porta in testa **"Discontinued"** (Last Time Order Due **31/03/2026**, End of Production **30/09/2026**). Octopart non lo segnalava: l'ho scoperto solo aprendo il PDF. L'AB2746B (27 mm, 4,1–5,1 kHz, con fili) è in stock, $0,61–0,85 |

**Q6 — sostituto del piezo → ✅ CHIUSA (sess. 9, l'utente conferma AB2746B)**: il piezo `PZT1` è il **PUI Audio AB2746B-LW100-R** (datasheet `datasheets/AB2746B-LW100-R_piezo_bender.pdf`): f_res **4 600 ±500 Hz**, R1 **≤ 250 Ω**, C **16 nF ±30 % @100 Hz**, V_in max 30 Vp-p, piastra Ø27,0 ±0,1 mm, elemento Ø20 ±0,4 mm, fili UL1571 AWG32 da 100 mm, −20…+60 °C.

---

## 6. Dati chiave letti dai datasheet (sess. 8, 2026-12-17)

> Testo ricercabile in `_extracted/datasheets/*.txt`. Questi numeri alimentano Step 3 (calcoli) e Step 4 (PSpice).

| Voce | Valore | Fonte |
|---|---|---|
| Piezo Ø27 **AB2746B-LW100-R** (PUI Audio, attivo) | f_res **4 600 ±500 Hz**, R1 **≤ 250 Ω**, **C = 16 nF ±30 % @100 Hz**, **V_in max 30 Vp-p**, piastra Ø27,0 ±0,1 mm, elem. Ø20 ±0,4 mm, fili UL1571 AWG32 100 mm, −20…+60 °C | `datasheets/AB2746B-LW100-R_piezo_bender.pdf` |
| (confronto) Murata 7BB-27-4L0 precedente | f_res 4,6 kHz ±0,5 kHz, R1 300 Ω, C 20 nF ±30 % @1 kHz, piastra 27 mm, elem. 19,7 mm — **discontinued** | `datasheets/Murata_7BB-27-4L0_DISCONTINUED.pdf` |
| Induttore DC/DC (LQM18DN100M70L) | **10 µH ±20 %**, **DCR 1,05 ±0,32 Ω**, **SRF ≥ 32 MHz**, rated **100 mA** (base ΔL) / **300 mA** (base ΔT) | `datasheets/Murata_LQM18DN100M70_JELF243B-0086.pdf` cap. 3 |
| CC2640R2F DC/DC | serve **10 µH** ("optional inductor, only needed for DCDC operation") | `datasheets/cc2640r2f_datasheet.pdf` Fig. 10-1 (p. 43) |
| CC2640R2F XOSC_HF (24 MHz) | CL **5–9 pF**; nota (3): *"Adjustable load capacitance is integrated into the device. External load capacitors are not required"* → **niente C_X24 esterni** (coerente col reference BLE_TH_Sensor, che non li ha) | `cc2640r2f_datasheet.pdf` §8.14 (p. 23–24) |
| CC2640R2F XOSC_LF (32,768 kHz) | **CL 6–12 pF**, **ESR 30–100 kΩ**, tolleranza ±500 ppm → SC-20S (CL 7 pF, ESR ≤ 70 kΩ, ±20 ppm) **ok**; nel reference BLE_TH_Sensor ci sono **C3, C4 = 12 pF** esterni su `X32K_Q1`/`X32K_Q2` → prevedere 2 C di carico ≈ 12 pF (di cui 1–2 pF di capacità parassita) | `cc2640r2f_datasheet.pdf` §8.15 (p. 24); `Labs/BLE_TH_Sensor/BLE_Sensor.BOM` |
| Quarzo 32,768 kHz SC-20S (SC20S-7PF20PPM) | **±20 ppm**, **CL 7 pF** (opzioni 4/6/7/9/12,5), **ESR ≤ 70 kΩ**, C0 1,3 pF, DL 0,1 µW tip. (1 µW max), turnover 25 ±5 °C, β −0,030 ppm/°C², ageing ±3 ppm/anno, −40…+85 °C, 2,0×1,2×0,5 mm | `datasheets/SC-20S_32k768_crystal.pdf` |
| BAT54 (diodo flyback) | Schottky **40 V / 300 mA** (IFSM 1,25 A), **VF 240 mV @ 0,1 mA**, **C 7 pF tip.**, SOT-23 single (a catalogo: `BAT54FILM` ST; `BAT54TA` Diodes) | `datasheets/BAT54_datasheet.pdf` |
| LED verde 0603 (150060GS75000) | **VF = 3,2–3,5 V @ 20 mA**, λ_dom ≈ 525 nm, IF max 30 mA | `datasheets/150060GS75000.pdf` |
| Buzzer (CEM-1203(42)) | V rated **3,5 V** (3,0–5,0 V), **2 048 Hz**, **35 mA** @ rated, bobina 42 Ω, Ø12×8,5 mm, TH | `datasheets/CEM-1203(42).pdf` |
| 2N7002 (Nexperia) | N-MOS 60 V / 300 mA, V_GS(th) bassa (logic level), R_DS(on) specificato a V_GS = 10 V (vedere figures per 3,3 V) | `datasheets/2N7002.pdf` |
| Quarzo 24 MHz (famiglia TSX-3225) | CL "7 pF … ∞, please specify" (il nostro codice è a **9 pF**), ±10 ppm | `datasheets/Epson_TSX-3225_crystal_unit.pdf` |

**Conseguenza pratica per il LED**: con VF 3,2–3,5 V e rail 3,3 V il margine è piccolissimo → i 10 mA previsti non si ottengono; da ricalcolare R_LED (es. 2 mA con VF ≈ 2,8–3,0 V a bassa corrente) **oppure** scegliere un LED con VF ≈ 2 V (rosso/giallo). Da risolvere in Step 3.

---

## 7. Risultati dei calcoli — Step 3 (sess. 10, aggiornati sess. 11)

Script: **`scripts/afe_design.py`** (front-end) e **`scripts/power_budget.py`** (batteria); il **report completo e spiegato** è **`CALCOLI.md`** (generato da `python scripts\calcola_tutto.py` — i numeri qui sotto sono quelli aggiornati dopo le scelte di Q7).
Comandi: `python scripts\afe_design.py` · `python scripts\power_budget.py` · `python scripts\calcola_tutto.py`.

### 7.1 Front-end (AFE)

| Voce | Risultato | Nota |
|---|---|---|
| Piezo a f_res | `Z_th = R1 ∥ C0` = **248 Ω** (C0 = 16 nF → 2 162 Ω a 4,6 kHz) | il partitore con R_PZ 10 kΩ dà **V_in/V_th = 0,976** → il 10 kΩ **non attenua** a risonanza |
| Clamp a 30 V / 50 V | **I = 2,59 / 4,59 mA**, VF_BAV99 = 0,77 / 0,805 V, V_clamp = **4,07 / 4,10 V** | margine: BAV99 IF 215 mA → ×83 / ×47; INA333 (10 mA) → ×3,9 / ×2,2 ✔ |
| Energia impulso | ½·C·V² = **7,2 µJ** (30 V) / **20 µJ** (50 V) → a 1 colpo/s: 20 µW medi | R_PZ 0603: picco 67 / 211 mW per ~160 µs (impulso, ok) |
| Scarica del piezo (bias) | R3+R4 = **200 kΩ** su C0 16 nF → **τ = 3,2 ms**, f_hp = 49,7 Hz, 5τ = **16 ms** (95 %) | **Q7 chiusa: 100 kΩ** (dentro il dead time di 50 ms); con 1 MΩ erano 32 ms / 160 ms |
| C in ingresso | 100 pF per lead → fc = 159 kHz (ok, solo EMI/RF). **10 nF differenziale → fc = 796 Hz: da NON mettere** | al massimo 1 nF (7,96 kHz) |
| INA333 G | RG = 100 kΩ → **G = 2,00**; banda stimata **~97 kHz** (150 kHz a G=1, 35 kHz a G=10) | slew 0,16 V/µs → 19 µs per 3 V; overload recovery 75 µs |
| Swing uscita INA333 | 0,05–3,25 V → **Vdiff fondo scala ±0,80 V** | oltre satura (il clamp arriva a ±4 V) |
| Filtro uscita | **R7 = 1 kΩ + C8 = 22 nF → fc = 7,23 kHz** (τ 22 µs, settle 12 bit 183 µs; 3ª armonica ×0,46) | **SCELTA (Q7)**: dentro il target 4–8 kHz (Q3); Nyquist 10 kHz > fc ✔ |
| VREF | 1 MΩ/1 MΩ = 1,65 V, 1,65 µA, R_Th 500 kΩ; errore IB 100 µV, V_os 20 µV in uscita; carico pin REF 5,5 µA | ⚠️ C5 100 nF: verificare la stabilità in PSpice (R_iso 47–100 Ω se serve) |
| ADC | LSB **806 µV** (VDDS) / 1 050 µV (ref 4,3 V); burst 2 ms @20 kS/s = **40 campioni** = 8,7 periodi | Nyquist 10 kHz ok |
| Rumore bias | 2×**100 kΩ**: 58 nV/√Hz → in uscita **12,3 µV rms** (0,02 LSB); con 1 MΩ: 182 nV/√Hz → 38,8 µV rms | |
| Modello piezo per PSpice | C0 **16 nF** ∥ (Rm **250 Ω** – Lm **7,48 H** – Cm **160 pF**), f_res 4 600 Hz, Qm 865 | sorgente impulsiva in serie al ramo motorio, Vpk 30 V (medio) / 50 V (forte) |

### 7.2 Power budget

| Voce | Risultato |
|---|---|
| Idle (3V3) | **80 µA tip / 113 µA max** = INA333 50 + OPA333 17 + VREF 1,65 + MCU standby 1,3 + BLE 10 (10 µC/1 s) (+ LDO 25 nA) |
| Idle dalla batteria | 71 µA tip → **≈ 88 giorni** (la slide: 72 µA → 87 giorni ✔); caso max 101 µA → 62 giorni |
| Carica per colpo (LED verde 100 Ω ≈ 3 mA) | MCU capture 6 µC + BLE notify 10 µC + LED 600 µC + buzzer 3 300 µC = **3,9 mC** |
| In uso, 1 colpo/10 s | con LED 100 Ω: 0,47 mA sul 3V3 → **421 µA dalla batteria → 357 h**; con LED 10 mA (slide): 0,61 mA → 275 h (la slide dice 0,68 mA → 220 h: conservativa ✔) |
| Ricarica | 150 mAh / 100 mA = **1,5 h**; energia 0,56 Wh |

### 7.3 Q7 — CHIUSA (sess. 11, deciso dall'utente + calcoli)

| Punto | Scelta | Motivazione |
|---|---|---|
| R3, R4 (bias) | **100 kΩ** | τ = 3,2 ms → 95 % in 16 ms, dentro il dead time di 50 ms; rumore ×3 più basso; consumo statico nullo |
| LED | resta il **verde Würth 150060GS75000**, **R_LED = 100 Ω** | I = (3,3 − 3,0)/100 ≈ 3 mA: visibile e sicuro (con 150 Ω ~2 mA; 680 Ω ~0,4 mA; il rosso non si usa) |
| C ingresso | **2×100 pF** verso GND, **niente 10 nF diff.** | 159 kHz (solo EMI); il 10 nF darebbe 796 Hz |
| Filtro uscita | **1 kΩ + 22 nF** | fc 7,23 kHz |
| C5 (VREF) | 100 nF (R_iso 47–100 Ω solo se serve in PSpice) | stabilità da verificare |
| C quarzi | **2×10 pF sul 32 kHz**, nessun C sul 24 MHz | CL = 7 pF (SC-20S), C_stray ≈ 2 pF; load cap del 24 MHz interne al CC2640 |

---

## 8. Provenienza dei simboli/footprint (CAD) — sess. 12

Regola decisa con l'utente: **usare i CAD dei provider quando esistono** (non ricrearli a mano se scaricabili);
io creo solo ciò che non si trova.

| Fonte | Esito |
|---|---|
| CIS di Capture (CIS ODBC, SamacSys, Ultra Librarian, SnapMagic) | **non usabile**: configurazione locale = `BENCHACC.DBC` di esempio, `Number of Configured Libraries = 0`; il cloud Cadence è disattivato |
| Ultra Librarian (pagine embedded TI, gratuite senza account) | pagine presenti per **INA333AIDRGR, OPA333AIDBVR, TPS7A02 DBV (mostra la 1,2 V, stesso pinout), CC2640R2FRHBR** → download manuale dal browser (reCAPTCHA) |
| SnapEDA (SnapMagic) | pagine presenti per i nostri MPN principali → **account gratuito** |
| SamacSys (Component Search Engine) | pagine presenti → **registrazione gratuita** |
| Librerie Cadence built-in | `Discrete.olb`/`Misc.olb` contengono BAV99 e BAT54 (solo simbolo); nessun nostro IC |

Elenco link, formati da scegliere e **cartella di destinazione (`work\cad\`)** in `work\cad\README.md`.
**Nota d'esame**: footprint di INA333, MAX1555, Molex 105164-0001, EVQ-P7C01P, CC2640R2F e dei passivi 0603
vanno comunque **disegnati da noi in Presto** → dal pacchetto scaricato si usa il **simbolo** (`.OLB`) e il pinout.

**Sess. 14**: arrivati 13 pacchetti SnapEDA (OrCAD/Allegro 17) → riordinati e verificati in `work\cad\<MPN>\` (OLB + `.dra/.psm/.pad` + `.edf`). Mancano: INA333AIDRGR, OPA333AIDBVR, TPS7A0233DBVR (i file UL erano solo messaggi di testo), CC2640R2FRHB (opzione: estrazione dal reference `BLE_TH_SENSOR.DSN`), SC20S-7PF20PPM (lo creo io). TSX-3225 scaricato è la variante 25 MHz (stesso package). Manifest in `work\cad\README.md`.

### Sessione 15 — simboli creati e librerie
- **Creati in `FENCING_LIB.OLB`** (via Tcl DBO, `_tools\tcl\build_symbols.tcl`): `TPS7A0233DBVR` (SOT-23-5 DBV: 1 IN/2 GND/3 EN/4 NC/5 OUT; footprint `sot23-5_dbv`) e `SC20S-7PF20PPM` (2 pin; footprint `xtal_2012`). Verificati rileggendo il file salvato.
- **Nomi footprint scelti per l'esame**: `sot23-5_dbv` (vale per MAX1555, TPS7A02, OPA333 — stesso DBV), `ina333_wson8`, `molex_1051640001`, `evq_p7c01p`, `cc2640_rhb32`, `xtal_2012`; R/C 0603 = `smdres`/`smdcap` dei lab; SOT-23 = `smsot23123` dei lab.
- **Librerie separate**: i 16 `.olb` SnapEDA restano librerie a sé (in `workspace\libraries\symbols`), non fuse in FENCING_LIB (CopyCell/CopyPackageAll non funzionano via Tcl). Vanno aggiunte al progetto da GUI. *(Superato in sess. 17: ora tutte fuse in `FENCING_LIB.OLB`, 18 part; vedi sotto.)*
- **Footprint SnapEDA ammessi** copiati in `workspace\libraries\footprints` (ferrite, induttore, USBLC6, JST SH, buzzer, header, quarzo 3225).

### Sessione 16 - Step 4: simulazione PSpice del front-end (fatta in batch)
- **PSpice 26.1 in batch**: `C:\\Cadence\\OrCADX_26.1\\tools\\bin\\psp_cmd.exe file.cir` (genera .out con le tabelle `.PRINT TRAN` se si usa la sintassi `V([NODO])`; i nomi di nodo senza parentesi quadre danno errore). Parsing con `work\\pspice\\sim\\parse_out.py`, grafici con `report_afe.py`.
- **Netlist**: `work\\pspice\\sim\\gen_afe_cir.py` (pagina 02 completa con modelli TI INA333/OPA333, BAV99 Nexperia, modello piezo). Serve `.TRAN ... UIC` con alimentazione a rampa (bias point OPA333 non converge con la rete ad alta impedenza).
- **Scoperta/decisione**: l OPA333 con C_VREF 100 nF diretto OSCILLA a ~6,1 kHz (anche il solo buffer). Sweep R_iso: 100/220 ohm instabili; 470/1k/2.2k stabili; 10k troppo lento. -> **NUOVO COMPONENTE R_ISO = 1 kOhm** tra uscita U4 e nodo VREF_1V65 (C_VREF dopo R_ISO; feedback di U4 sulla sua uscita).
- **Risultati** (colpi 30 V e 50 V di picco ai capi piezo, calibrazione della sorgente 24,78 V / 41,67 V): clamp +3,79 V / -0,49 V; I(R_PZ) max 1,28 mA / 2,29 mA; V(INAOUT) 0,46..3,28 V (30 V) e 0,07..3,28 V (50 V) -> INA333 satura durante il burst, uscita sempre nei rail; VREF 1,650 V (max 1,655); recupero bias dentro +-50 mV 15,7 ms dopo il colpo (20,1 ms a +-16,5 mV) -> dentro il dead time 50 ms. Rapporto filtro (coda) ~0,71 vs 0,844 teorico.
- **Modello piezo rivisto**: Qm = 30 (Cm 4,613 nF, Lm 0,2595 H) al posto di Cm = C0/100 (Qm 865 -> built-up 60 ms irreale). Aggiornati `scripts\\afe_design.py`, `CALCOLI.md` (§2.9 e nuovo **§8**), `components.md` (R_ISO), `scripts\\calcola_tutto.py` (incorpora `risultati_afe.txt`).
- File: `work\\pspice\\sim\\` (gen_afe_cir.py, parse_out.py, report_afe.py, afe_30V.cir/.csv, afe_50V.cir/.csv, fig_*.png, risultati_afe.txt).
- **Prossimo**: Step 5 - schematico (con R_ISO!), poi Step 6 - footprint/netlist.

### Sessione 17 — fusione librerie in una sola
- `FENCING_LIB.OLB` ora contiene **18 part** (2 nostri + 16 SnapEDA) con celle/package/pin: i 16 copiati con `CopyPackageAll` (che copia anche cell e part). Le 16 librerie singole sono in `backups\olb_singole\`; il progetto apre solo FENCING_LIB (risolto anche il doppione da junction). Script: `_tools\tcl\merge_all_in_one.tcl`.
