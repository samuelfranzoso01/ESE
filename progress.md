# PROGRESS — Fencing Hit Detector (diario di lavoro)

> Stato puntuale del lavoro. Contesto generale: `PROJECT_CONTEXT.md`.
> Ultimo aggiornamento: **2026-12-18** (sessione 18).
> **In ogni chat nuova: leggi `.clinerules` → poi questo file → poi `PROJECT_CONTEXT.md`.**

---

## 0. Stato in una riga

**PARTE 1 — fatta.** Workspace locale in `ESE Project\ORCAD_LABORATORIES` (= `C:\ORCAD_LABORATORIES` via junction), progetto `fencinghitdetector.opj` che si apre regolarmente (design `SCHEMATIC1`, 1 pagina `PAGE1`, 0 componenti), libreria `FENCING_LIB.olb` creata e agganciata. **Login cloud non serve** (`ConnectToCloudOnAppLaunch=False`). **Bridge Tcl ATTIVO in Capture** (verificato: legge il design via DBO). Resta da fare a mano: i path `.PSM`/`.PAD` in **OrCAD X PCB Editor** e lo zip di backup. **Sess. 7: verificata l'acquistabilità di tutti i componenti** (Octopart/ti.com): 3 MPN corretti (`INA333AIDRGR`, `LQM18DN100M70`, `BAT54`), tutti gli altri confermati active/in stock. **Sess. 8: workspace riordinato** (datasheet → `datasheets/`, asset → `assets/`, doppioni → `backups/duplicati/`, solo Lab e reference in `Labs/`); **21 datasheet su 23 presenti**; ⚠️ **il piezo Murata 7BB-27-4L0 è DISCONTINUED** → serve il sostituto (**Q6**, proposto PUI Audio AB2746B); mancano i datasheet di SC20S (il file caricato è in realtà la scheda TSX-3225), BAT54 e AB2746B. **Sess. 9: Q6 chiusa (piezo AB2746B-LW100-R), 26 datasheet (nessuno mancante), punto 7 (path PSM/PAD in OrCAD X PCB Editor) spiegato e fatto dall'utente.** **Sess. 10: Step 3 fatto** — `scripts/afe_design.py` + `scripts/power_budget.py` (risultati in `DESIGN_DECISIONS.md` §7; proposte: filtro uscita 1 kΩ + 22 nF = 7,23 kHz, **niente** 10 nF differenziale in ingresso; Q7 su R_BIAS e LED). **Sess. 11: Q7 CHIUSA** — R_BIAS = **100 kΩ** (τ 3,2 ms), LED **verde** con R_LED = **100 Ω** (~3 mA), C ingresso **2×100 pF** (niente 10 nF diff.), filtro uscita **1 kΩ + 22 nF**, C_X32 **2×10 pF**, niente C sul 24 MHz. Report unico dei calcoli: **`CALCOLI.md`** (generato da `scripts\calcola_tutto.py`). Modelli SPICE scaricati in `work/pspice/`: INA333, OPAx333, TPS7A0x, BAV99. **Sess. 12: CAD dai provider** — CIS di Capture vuoto (0 librerie); Ultra Librarian TI embedded trovato per INA333AIDRGR / OPA333AIDBVR / TPS7A02 DBV / CC2640R2FRHBR ma **bloccato da reCAPTCHA** (download a mano); SnapEDA/SamacSys = account gratuito. Elenco link + dove mettere gli zip: **`work\cad\README.md`**. **Sess. 14: 13 pacchetti SnapEDA (OrCAD 17) riordinati e verificati in `work\cad\`** (OLB + footprint + pin ok); i 3 file UL erano messaggi di testo, mancano INA333AIDRGR / OPA333AIDBVR / TPS7A0233DBVR / CC2640R2FRHB / SC-20S. **Sess. 15: simboli** — `FENCING_LIB.OLB` contiene `TPS7A0233DBVR` e `SC20S-7PF20PPM` creati via Tcl DBO; i 16 `.olb` SnapEDA sono in `workspace\libraries\symbols` (da aggiungere al progetto da GUI); 7 footprint SnapEDA consentiti copiati in `workspace\libraries\footprints`. **Sess. 16: Step 4 FATTO** — PSpice in batch (`psp_cmd.exe`), netlist+grafici in `work\pspice\sim\`; risultati in `CALCOLI.md` §8; **nuovo componente `R_ISO` 1 kΩ** (stabilità buffer VREF); piezo con Qm=30. **Sess. 17: libreria UNICA** — `FENCING_LIB.OLB` con 18 part (2 nostri + 16 SnapEDA), rimosso il doppione da junction; le 16 OLB singole in `backups\olb_singole\`. **Sess. 18: repo git** — cartella `git\` = clone del progetto pronto per GitHub (`README.md` con indice, docs, datasheet, scripts, _tools, ORCAD_LABORATORIES, work/pspice/sim; esclusi Labs/Slides/backups). **Prossimo**: Step 5 (schematico), Step 6 (footprint/netlist).

---

## 1. Cosa è stato fatto

- [x] Letto `Fencing hit detector.txt`, `MiaParte.md`, `Fencing_Hit_Detector_Presentation.pptx` (18 slide).
- [x] Letto il testo di tutti i 6 Lab (1–6) e delle slide 01–16 (+ `Teoria.pdf` = raccolta delle slide, 779 pag.).
- [x] Creato `_tools/extract_text.py` (pypdf + python-pptx) e la cartella `_extracted/` con il testo di tutti i PDF/PPTX → permette ricerche veloci senza rileggere i PDF.
- [x] Creato `PROJECT_CONTEXT.md` (contesto generale per le nuove chat).
- [x] Verificato l'ambiente: Cadence **OrCAD X 26.1** in `C:\Cadence\OrCADX_26.1`; `C:\ORCAD_LABORATORIES` assente; `pcbenv` vuota; `cdssetup` con solo `OrCAD_PSpice\26.1.0\PSpice.ini`; Python 3.14.8 + `pypdf 7.4.1`, `python-pptx`, `pdfplumber`.
- [x] Verifiche veloci su datasheet (web):
  - **INA333**: pacchetti **WSON-8 (DRG) 3×3 mm** (con pad termico) e **VSSOP-8 (DGK) 3×4,9 mm**; 1,8–5,5 V; Iq 50 µA; output swing ±0,05 V dai rail; input common-mode (V−)+0,1 … (V+)−0,1; GBW 0,15 MHz a G=1; gain 1…1000; Ib 200 pA max.
  - **TPS7A02**: 200 mA, Iq 25 nA, **3,3 V fixed disponibile**, dropout **270 mV max @200 mA**, pacchetti SOT-23-5 (DBV), X2SON (DQN), DSBGA (YCH); C_out ≥ 1 µF; pin EN.
  - (Non verificati: Murata 7BB-27-4L0 → risonanza 4 kHz?, MAX1555 pinout/corrente, CC2640R2FRHB pinout, MCP6001/OPA333.)

**Dettaglio sessione 2 (2026-12-17) — Parte 1 automatizzata + scelte Parte 3:**
- [x] Riscaricate/riestratte le versioni 2026 dei Lab (`Lab 0`, `Lab 1 .._2026`, `Lab 2 rel 1.5`, `Lab 4 .. Allegro`), più datasheet (INA333, MAX1555 x2, EVQ-P7C01P, Molex), `ina333_stencil.fsm`, `SOT23-5.stp`, project `BLE_TH_Sensor`, `FullAdder`, `VIEWS`.
- [x] Creata la struttura `ESE Project\ORCAD_LABORATORIES\workspace\libraries\{symbols,footprints,STEP}` + `workspace\projects` + `backups\`.
- [x] Copiati `ina333_stencil.fsm` → `workspace\libraries\footprints\` (come da Lab 3 p.54) e `SOT23-5.stp` → `workspace\libraries\STEP\`.
- [x] Creata la junction `C:\ORCAD_LABORATORIES` → `ESE Project\ORCAD_LABORATORIES` (così il path di configurazione di Capture non ha spazi; i file restano nella cartella di progetto come richiesto).
- [x] Scritto `_tools\set_capture_template.py` e applicato il Design Template in `Capture.ini` (`backups\Capture.ini.bak_20261217`, `..._pretemplate`): TitleBlock3, Title=FencingHitDetector, Organization=Politecnico di Torino, Address1=Corso Castelfidardo 39, Address2=10129 Torino - Italy, Revision=1. Verificato `AutoReference....=True` (auto-reference). Nessun processo OrCAD attivo durante la scrittura.
- [x] Verificato `Capture.ini` non guasto, backup in `backups\`.
- [x] Letto il netlist `BLE_TH_Sensor\allegro\pstxnet.dat/pstchip.dat` → pinout della reference CC2650-32 (stesso footprint RHB) e rete RF; notato errore:nella reference il feed dell'antenna è su GND.
- [x] Verificato su ti.com: TPS7A0233DBVR = SOT-23-5 DBV, 3.3 V; OPA333AIDBVR = SOT-23-5 DBV 17 µA; INA333AIDRGT = WSON-8 DRG (sess. 7: si ordina `AIDRGR`, il `...T` è in esaurimento).
- [x] Scritto `DESIGN_DECISIONS.md` (lista componenti proposta, motivazioni, domande Q1–Q5, blocchi B1–B2).
- [x] Ripuliti 3 file `_extracted` obsoleti (lab con nomi vecchi) e i file temporanei di registro.
- [!] **Dati NON presenti in Labs** (B1 di `DESIGN_DECISIONS.md`): CC2640R2F, TPS7A02, OPA333, BAV99, BSS84, USBLC6-2, AN043 → **scaricati sess. 5**. Restano: Murata 7BB-27-4L0, BLM18HE152SN1, **LQM18DN100M70**, Epson TSX-3225 24.0000MF15X-AC3, SC20S-7PF20PPM, JST SH, buzzer, LED, 2N7002, BAT54 (tabella `components.md` §7).

**Dettaglio sessione 7 (2026-12-17) — verifica acquistabilità + dati CAD (richiesta utente):**
- [x] ti.com: **INA333 ACTIVE** (DRG + DGK, CAD Ultra Librarian), **TPS7A02 ACTIVE** (SOT-23 DBV, 3,3 V disponibile, modello PSpice `TPS7A0x CORE` SBVM950), **CC2640R2F ACTIVE** (RHB, Ultra Librarian).
- [x] Octopart (prezzi/stock al 2026-12-17): MAX1555EZK+T ($1,60; Newark 3 014), OPA333AIDBVR, TPS7A0233DBVR ($0,47; Mouser 19 781), **LQM18DN100M70** ($0,07–0,13; 46k–88k), BLM18HE152SN1D/J/B, SM02B-SRSS-TB(LF)(SN) (TME 15k), **TSX-3225 24.0000MF15X-AC3 (CL = 9 pF)**, SC20S-7PF20PPM (CL 7 pF), EVQ-P7C01P, CEM-1203(42) (5 857 pz), CMI-1210-5-95T, 150060GS75000 (32 930 pz), 7BB-27-4L0 (**4,1–5,1 kHz** → conferma la slide 6), INA333AIDGKR / AIDRGR / **AIDRGT (in esaurimento, Arrow 20 pz)**.
- [x] **3 correzioni**: `L_DCDC` → **LQM18DN100M70** (LQM18FN100M00D discontinued); `U3` → **INA333AIDRGR**; `D_FLY` → **BAT54** SOT-23 (riusa il padstack SOT-23). `FB1` → codice d'ordine **BLM18HE152SN1D**.
- [x] Proposte utente non adottate e motivi: `DESIGN_DECISIONS.md` §5 (TPS7A0215PDQNR = 1,5 V X2SON ✗; INA333AIDGKRG4 = VSSOP ✗ vs WSON; FDC6420C, WP7113ID, RCLAMP0502A, SMA, JS17855, C3E-24MHz, CMI-1210 → alternative non necessarie).
- [x] Aggiunte: regole 7–8 in `DESIGN_DECISIONS.md` §1; nuovo §5; `components.md` §8 (tabella verifiche + note "come si ottengono i CAD senza librerie built-in").
- [x] Confermato che in Capture le cartelle SamacSys/Ultra Librarian/SnapMagic sono **vuote** (cloud disattivato) → simboli e footprint li creiamo noi; solo `PSpice` ha modelli generici.

**Dettaglio sessione 8 (2026-12-17) — riordino file + lettura datasheet appena caricati:**
- [x] L'utente ha caricato 8 datasheet in `Labs\`: `150060GS75000`, `2N7002`, `7BB-27-4L0`, `BLM18HE152SN1`, `CEM-1203(42)`, `eSH` (JST SH), `JELF243B-0086` (Murata = LQM18DN_70), `SC20S-7PF20PPM`.
- [x] Creata `_tools/organize_datasheets.py` (con `--dry-run`) ed eseguita: **23 datasheet → `datasheets/`**, **3 asset → `assets/`** (`ina333_stencil.fsm`, `SOT23-5.stp`, `EC-classification-ENGLISH-200316.png`), **doppione identico** `MAX1555_datasheet (2).pdf` (stesso SHA256) → `backups/duplicati/`. In `Labs\` restano solo i Lab 0–6 e i reference (BLE_TH_Sensor, FullAdder, VIEWS).
- [x] Rinominati i file dai nomi criptici: `JELF243B-0086.pdf` → `Murata_LQM18DN100M70_JELF243B-0086.pdf`; `eSH.pdf` → `JST_SH_connector_eSH.pdf`; `SC20S-7PF20PPM.pdf` → `Epson_TSX-3225_crystal_unit.pdf`; `7BB-27-4L0.pdf` → `Murata_7BB-27-4L0_DISCONTINUED.pdf`.
- [x] `extract_text.py` ora accetta il filtro sul path relativo (`python _tools\extract_text.py datasheets`); estratti i 23 datasheet in `_extracted/datasheets/` e rimossi i vecchi `.txt` spostati.
- [x] ⚠️ **PIEZO DISCONTINUED**: il datasheet 7BB-27-4L0 riporta "Discontinued, Last Time Order Due 31/03/2026, End of Production 30/09/2026". Proposto **PUI Audio AB2746B** (27 mm, 4,1–5,1 kHz, fili, ~$0,60, in stock). → **Q6** in `DESIGN_DECISIONS.md` §5.
- [x] `SC20S-7PF20PPM.pdf` NON contiene la scheda SC20S (0 occorrenze, 0 dati 32,768 kHz): è la scheda Epson della famiglia TSX-3225/FA-238 (24 MHz) → **manca ancora il datasheet SC20S**, più BAT54 e AB2746B.
- [x] Numeri letti dai datasheet (in `DESIGN_DECISIONS.md` §6): piezo 4,6 kHz ±0,5 / R1 300 Ω / C 20 nF ±30 %; induttore 10 µH ±20 % / DCR 1,05±0,32 Ω / SRF 32 MHz / 100 mA (ΔL), 300 mA (ΔT); CC2640 DC/DC = 10 µH, load caps 24 MHz interne; LED VF 3,2–3,5 V @20 mA → **R_LED da ricalcolare** con 3,3 V; buzzer 3,5 V nom / 2 048 Hz / 35 mA.

---

## 2. Decisioni prese

| # | Decisione | Note |
|---|---|---|
| D1 | File di contesto: `PROJECT_CONTEXT.md` + `progress.md` nella root; originali intatti; helper in `_tools/`, testi estratti in `_extracted/` | — |
| D2 | Lingua di lavoro: italiano con termini tecnici inglesi | — |
| D3 | Nomi OrCAD fissati: progetto `FencingHitDetector`, schematic `FENCING_HIT_DETECTOR`, pagine `01_POWER`, `02_PIEZO_AFE`, `03_MCU_BLE`, `04_UI_DRIVERS`, libreria `FENCING_LIB.olb` | da `MiaParte.md` |
| D4 | Workspace OrCAD in `ESE Project\ORCAD_LABORATORIES` + junction `C:\ORCAD_LABORATORIES` (path senza spazi per Capture) | richiesta utente: cartella dentro il progetto |
| D5 | Design Template impostato via `_tools\set_capture_template.py` su `Capture.ini` (TitleBlock3, titolo, PoliTo, indirizzo, Rev 1) | GUI equivalente, backup in `backups\` |
| D6 | Scelte componenti Parte 3 registrate in `DESIGN_DECISIONS.md` (INA333 WSON-8, OPA333 buffer VREF, TPS7A0233DBVR, JST-SH, 2N7002, ...) | confermate (Q1–Q5) |
| D7 | **Criterio acquistabilità + CAD** (sess. 7): MPN active + in stock, codice d'ordine con suffisso di confezione; simboli/footprint creati da noi, datasheet in `Labs\` | corregge 3 MPN: INA333AIDRGR, LQM18DN100M70, BAT54 — dettagli `DESIGN_DECISIONS.md` §5 |

---

## 3. Decisioni aperte → vedi `DESIGN_DECISIONS.md` §4

- **Q1–Q5: tutte CONFERMATE dall'utente** (2026-12-17): JST SH; INA333 WSON-8; fc filtro la decido io in PSpice; antenna PCB AN043; **i passi GUI li automatizza l'agente** via bridge Tcl/MCP (fallback: passo-passo all'utente).
- **B1 (datasheet)**: scaricati **7** in `Labs\` (CC2640R2F, TPS7A02, OPA333, BAV99, BSS84, USBLC6-2, AN043) con `_tools\fetch_datasheets.py`. **Restano** (siti bloccati 403/DNS): **2N7002, BAT54, JST SH, Murata 7BB-27-4L0 / BLM18HE152SN1 / LQM18DN100M70, Epson TSX-3225, SC20S-7PF20PPM, LED Würth, buzzer CEM-1203(42)** → li scarica l'utente (tabella in `components.md` §7).
- **Acquistabilità (sess. 7)**: verificata → `components.md` §8 (tabella) e `DESIGN_DECISIONS.md` §5. Tutti i componenti sono active/in stock con gli MPN corretti.
- **B2 (buzzer)**: risolto con provvisorio **CUI Devices CEM-1203(42)**.
- **Elenco componenti completo**: `components.md` (creato sessione 5).
- **Ruoli (da chiedere ai colleghi)**: firmware + app BLE, report, movie.

---

## 4. Prossimi passi (in ordine)

### Step 1 — PARTE 1: setup workspace
**Già fatto (da me, fuori dalla GUI):**
- [x] Struttura `ESE Project\ORCAD_LABORATORIES\workspace\libraries\{symbols,footprints,STEP}` + `workspace\projects`.
- [x] Junction `C:\ORCAD_LABORATORIES` → `ESE Project\ORCAD_LABORATORIES` (path senza spazi).
- [x] `ina333_stencil.fsm` copiato in `workspace\libraries\footprints\`, `SOT23-5.stp` in `workspace\libraries\STEP\`.
- [x] Design Template in `Capture.ini`: TitleBlock3 + Title + Organization + Address + Revision (`_tools\set_capture_template.py`, backup in `backups\`).
- [x] Auto-reference: già attivo (`AutoReference....=True` in `Capture.ini`).
- [x] Backup del `Capture.ini` originale in `backups\`.

**Stato dopo la sessione 3 (incidente "workspace sbagliato") — da fare, in ordine:**

1. [x] **Chiudere Capture** (`File → Exit`). Fatto (utente, 2026-12-17).
2. [x] Lanciare `python _tools\fix_workspace_layout.py` (opzionale prima `--dry-run`): fonde `Desktop\eseproject\orcad_laboratories` → `ESE Project\ORCAD_LABORATORIES`, cancella il duplicato e `C:\tmp\fencing`, riscrive i path in `fencinghitdetector.opj`, `Capture.ini`, `spinfo.ini`, `cdns_internal_workspacedb\settings.ini` → `C:\ORCAD_LABORATORIES`. **Eseguito, EXIT=0.** Verificato: junction OK, `projects\fencinghitdetector\` contiene DSN+OPJ+DBK+png+PSpiceFiles; `footprints\` 46 file (default + ina333_stencil.fsm); `symbols\TEMPLATES.OLB`; `Template.json`; `eseproject` e `C:\tmp\fencing` spariti; 0 residui `eseproject` in Capture.ini/spinfo; unico residuo = log `cdns_internal_workspacedb\DMSynclog_...txt` (innocuo).
3. [x] Aprire **Capture CIS** → `Options → Extended Preferences → Cloud` → Workspace = `C:\ORCAD_LABORATORIES` (verificato: `DM_FILE_WATCHER_FOLDER=C:\ORCAD_LABORATORIES` in settings.ini e `File1` in Capture.ini).
4. [x] `File → Open → Project` → `C:\ORCAD_LABORATORIES\workspace\projects\fencinghitdetector\fencinghitdetector.opj`: **il progetto si apre** (l'utente ha lavorato dentro; `.opj` salvato il 21:13).
5. [~] `View → Workspace → File Manager`: **richiede il login cloud → SALTA** (vedi nota login qui sotto). Non serve a nulla per il nostro lavoro: il workspace è solo una cartella locale.
6. [x] Dal `.dsn`: `File → New → Library` → salvata come `C:\ORCAD_LABORATORIES\workspace\libraries\symbols\FENCING_LIB.olb` (esiste, 5 632 byte, 21:07) ed è già registrata in `fencinghitdetector.opj` → `Design Resources / Library`.
7. [ ] In **OrCAD X PCB Editor 26.1** (= OrCAD X Presto; Start Menu → *Cadence OrCAD X and Allegro X 26.1* → `OrCAD X PCB Editor 26.1`, exe `C:\Cadence\OrCADX_26.1\tools\bin\orcadx.exe`): `Edit → Preferences → Libraries → Directories & Paths` → `C:\ORCAD_LABORATORIES\workspace\libraries\footprints` come **prima** voce per `.PSM` e per `.PAD`.
8. [ ] (facoltativo) zip di backup del workspace → `backups\YYYY_MM_DD_01_workspace.zip`.

**Nota login cloud (diagnosi sessione 4)** — il popup di login serve solo alla sincronizzazione cloud del workspace (`https://pcb.cadence.com`, DM = Design Management: `cdns_internal_workspacedb\`). Log: `downloadinprogress.txt` → `{"statusCode":401,"message":"JSON Web Token is empty. Try to log in again."}` = token scaduto; il login usa un browser incorporato (QtWebEngine, cache in `%LOCALAPPDATA%\cadence\orcadx\26.10\QtWebEngine`) che resta in loop sul captcha Cloudflare → non risolvibile da fuori. **Soluzione: non usare il cloud** — in `Capture.ini` (con Capture CHIUSO) `ConnectToCloudOnAppLaunch=True` → `False` (fatto, backup `backups\Capture.ini_before_nocloud.bak`; equivalente GUI: checkbox in `Options → Extended Preferences`, variabile `mConnectToCloudFlag`). Si può anche non aprire il File Manager. Il progetto si edita e si salva normalmente in locale.

**Lezione imparata**: nel campo Cloud workspace scrivere SOLO `C:\ORCAD_LABORATORIES` (la junction). Se si digita un path diverso (es. `C:\Users\Samuel\Desktop\ESEProject\...`) Capture crea cartelle nuove dove non si vuole. `C:\tmp` non serve più: il progetto vive nel workspace.

### Step 2 — PARTE 2a: congelare componenti e datasheet
- [x] Scaricare dal portale del corso: `BLE_TH_Sensor`, `ina333_stencil.fsm`, `SOT23-5.stp` (fatto, sess. 2).
- [x] Datasheet: **26 file in `datasheets/`** (sess. 9: aggiunti AB2746B-LW100-R, SC-20S, BAT54) — **nessuno mancante**; `_extracted/datasheets/` aggiornato. Elenco in `components.md` §7.
- [x] **Q6 chiusa** (sess. 9): piezo `PZT1` = **PUI Audio AB2746B-LW100-R** (f_res 4 600 ±500 Hz, R1 ≤ 250 Ω, C 16 nF ±30 % @100 Hz, 30 Vp-p max, piastra Ø27,0 mm, fili 100 mm).
- [x] Tabella MPN → package → fornitore → prezzo → lifecycle: `components.md` §8 (verifica del 2026-12-17) + §6.

### Step 3 — PARTE 2b: calcoli di dimensionamento (script Python in `scripts/`)
- [x] `scripts/afe_design.py` (**fatto, sess. 10; aggiornato sess. 11**): Z_th piezo 248 Ω (10 kΩ ⇒ 0,976 a f_res); clamp 2,59/4,59 mA a 30/50 V, V_clamp 4,07/4,10 V, 7,2/20 µJ; bias **100 kΩ → τ = 3,2 ms (5τ 16 ms)**; 10 nF diff da NON mettere (fc 796 Hz); INA333 G=2, ~97 kHz, swing 0,05–3,25 V (Vdiff ±0,80 V); filtro **1 kΩ + 22 nF (7,23 kHz)**; VREF errori 100/20 µV; ADC 806 µV/LSB, 40 campioni/burst; rumore bias 12,3 µVrms; **modello piezo per PSpice: C0 16 nF ∥ (250 Ω – 7,48 H – 160 pF)**. → `DESIGN_DECISIONS.md` §7.1
- [x] `scripts/power_budget.py` (**fatto, sess. 10; aggiornato sess. 11**): idle 80 µA sul 3V3 (71 µA dalla batteria → 88 giorni; slide 72 µA/87 gg ✔); per colpo **3,9 mC** (LED verde 3 mA); in uso 0,47 mA → **357 h** (LED 10 mA → 275 h; slide 0,68 mA/220 h conservativa ✔); ricarica 1,5 h; tabella R_LED. → `DESIGN_DECISIONS.md` §7.2
- [x] **`CALCOLI.md`** (sess. 11): report leggibile con tutti i risultati e le spiegazioni, generato da **`scripts/calcola_tutto.py`** (rieseguibile: cattura l'output dei due script).
- [ ] `scripts/bom_check.py` (eventuale): genera CSV pinout/MPN.
- [x] **Q7 CHIUSA** (sess. 11): R_BIAS 100 kΩ, LED verde con R_LED 100 Ω, C ingresso 2×100 pF, filtro uscita 1 kΩ + 22 nF, C_X32 2×10 pF, nessun C sul 24 MHz.

### Step 4 — PARTE 2c: simulazione PSpice del front-end
- [x] **Modelli SPICE scaricati** in `work/pspice/` (sess. 11): INA333 (`SBOM382`), OPAx333 (`SBOC084`), OPAx333 TINA (`SBOM166`), TPS7A0x (`SBVM950`), BAV99 Nexperia (`BAV99_nexperia_spice.txt`). Elenco e nomi dei `.SUBCKT` in `CALCOLI.md` §7.
- [ ] Schematico di simulazione dedicato: modello piezo **C0 16 nF ∥ (Rm 250 Ω – Lm 7,48 H – Cm 160 pF) + sorgente impulsiva** → 10 kΩ → BAV99 verso rail → RC 1 kΩ/22 nF → INA333 (G=2, REF 1,65 V, buffer OPA333) → carico ADC (≈10 kΩ/100 pF).
- [ ] Analisi Transient; salvare grafici: nodo clamp (dentro 0–3,3 V), uscita INA333 (0,1–3,2 V), risposta a impatti di intensità diversa (light/medium/strong per definire T1/T2 indicativi).
- [ ] Salvare risultati in `work/simulazioni/` (da creare) + note per il report.

### Step 5 — PARTE 3: schematico multi-pagina, BOM, DRC (Capture)
- [ ] Rinominare `SCHEMATIC1` → `FENCING_HIT_DETECTOR`; creare le 4 pagine.
- [ ] Inserire i componenti (prima i simboli con MPN da provider; poi custom in `FENCING_LIB.olb`, incluso il CC2640 con `New Part From Spreadsheet`).
- [ ] Cablare con net alias su ogni net, off-page connector, power pin (`3V3`, `3V3_ANA`, `VBAT`, `GND`), test point, note e titoli di blocco.
- [ ] `Tools → Annotate` (unconditional, update occurrences) → `Cross References` → `Live BOM` (0 Unmatched) → export BOM Excel con `{Manufacturer Part Number}` → `PCB → DRC`.

### Step 6 — PARTE 4: padstack, footprint, netlist (Presto)
- [ ] Padstack: 0603 (R/C), SOT-23-5 (MAX1555, TPS7A02, MCP6001), SOT-23 (BAV99, MOSFET), WSON-8 INA333 (+ thermal + stencil fsm), VQFN-32 RHB (+ thermal), slot Molex, JST, EVQ-P7, quarzi, LED 0603, buzzer, antenna, header cJTAG 2×5, test point, via 0,4/0,8.
- [ ] Footprint per ciascuno + DB Check + 3D dove disponibile.
- [ ] `Edit Object Properties` → `PCB Footprint` su ogni istanza → DRC Capture 0 errori → `Create Netlist` → zip finale per i colleghi.

---

## 5. Comandi / percorsi utili

```powershell
# estrarre di nuovo il testo dai PDF/PPTX (tutti o filtrati per nome)
python _tools\extract_text.py
python _tools\extract_text.py Lab 3

# cercare nel testo estratto (esempio)
Select-String -Path '_extracted\Labs\Lab 3 ESE.txt' -Pattern 'INA333'

# OrCAD
C:\Cadence\OrCADX_26.1\tools\bin\Capture.exe
C:\Cadence\OrCADX_26.1\tools\bin\orcadx.exe
```

Workspace OrCAD (creato, si lavora solo da qui — `C:\ORCAD_LABORATORIES` è la junction verso `ESE Project\ORCAD_LABORATORIES`):
`C:\ORCAD_LABORATORIES\workspace\{libraries\symbols, libraries\footprints, libraries\STEP, projects}`.
Progetto: `C:\ORCAD_LABORATORIES\workspace\projects\fencinghitdetector\fencinghitdetector.opj`.
Script di sistemazione: `python _tools\fix_workspace_layout.py [--dry-run]` (da lanciare con Capture CHIUSO).

---

## 5b. Automazione / pilotaggio OrCAD (ricerca sessione 4, da riprendere se serve)

- **Capture ha un'API Tcl ufficiale** (DBO): `View → Command Window` dentro Capture; la cartella `C:\Cadence\OrCADX_26.1\tools\capture\tclscripts\` (sottocartelle `capAutoLoad`, `capDB`, …) è piena di esempi; doc in `doc\scap_tcl_comms`, `doc\cap_ug`. Inoltre è registrato il ProgID COM `Capture.Application` (+ `OrCAD.Capture.*`).
- **Allegro PCB Editor**: SKILL (`tools\capture\skill`, `tools\bin\allegro_sendcmd.exe`, `allegro -batch`).
- **Presto** (orcadx.exe): nessuna API scripting documentata trovata → per footprint/padstack si usa la GUI o gli script SKILL di Allegro.
- **MCP esistenti (ricerca GitHub)**: `wbz2006/orcad-mcp` (Python, 14 tool, bridge TCP 5177 + agente Tcl in capAutoLoad, testato Capture 16.6), `BlessingQ/orcad-mcp` (`uvx orcad-mcp`, bridge TCP 47800 con token, read/edit/draw/BOM/netlist PADS, `run_tcl`, testato 16.5), `boooomkoko/boomflow-cadence-mcp` (binario Go, bridge Tcl/DBO per Capture + SKILL per Allegro, dichiara 16.6→24.1+/25.1). Nessuno dichiara 26.1 → da verificare.
- **Nostra strada più semplice se decidiamo di pilotare**: un bridge Tcl minimale (file `.tcl` caricato in Capture con `source` dal Command Window, in ascolto su 127.0.0.1) + client Python in `_tools\` lanciato da me con `run_commands`. Non serve il protocollo MCP. Rischi: crash di Capture su oggetti NULL (documentato), API 8.4 vs 8.6.
- **FATTO (sessione 5)**: bridge implementato: `ESE Project\ORCAD_LABORATORIES\tools\capture_bridge.tcl` (namespace `::fencebridge`, TCP `127.0.0.1:47800`, protocollo `<nbyte>\n<script>` → `<nbyte>\nOK:...|ERR:...`); client `_tools\capture_client.py` (`python _tools\capture_client.py "expr 1+1"`, `--status`, `--file`); autoload installato in `C:\Cadence\OrCADX_26.1\tools\capture\tclscripts\capAutoLoad\capFenceBridgeInit.tcl` (parte da solo al prossimo avvio di Capture). Per attivarlo SUBITO: in Capture `View → Command Window` → `source C:/ORCAD_LABORATORIES/tools/capture_bridge.tcl`.
- **FUNZIONANTE (sessione 6)**: due bug corretti: (1) `proc start {{port 47800}}` confliggeva con `variable port` → rinominato parametro in `p_port`; (2) off-by-one nel taglio del payload (perdeva l'ultimo char: `statu`, `expr 1+`) → `startIdx = lenIdx[1] + 2`. Testato prima in `tclsh.exe` (`_tools\tcl\_test_server.tcl`), poi in Capture: `--status` → `OK:listening on 127.0.0.1:47800`; `_tools\tcl\test_bridge.tcl` → `design=SCHEMATIC1`; nuovo `_tools\tcl\probe_design.tcl` (sola lettura) → `design=SCHEMATIC1 | name=C:\ORCAD_LABORATORIES\WORKSPACE\PROJECTS\FENCINGHITDETECTOR\FENCINGHITDETECTOR.DSN | page 'PAGE1' parts=0 | schematic 'SCHEMATIC1' pages=1 total_inst=0`. **Nota API DBO**: `$::DboSession_s_pDboSession GetActiveDesign` → `NewViewsIter $st $::IterDefs_SCHEMATICS` → `DboViewToDboSchematic` → `NewPagesIter` / `NewPartInstsIter`; proprietà con `GetEffectivePropStringValue` (esempi: `tclscripts\capAutoLoad\capAssociatePSpiceModel.tcl`, `tclscripts\capDB\capShortNet.tcl`).
- Autoload `capFenceBridgeInit.tcl` installato ma **non ancora verificato dopo un riavvio di Capture** (finora il bridge è stato caricato a mano): al prossimo riavvio di Capture controllare `--status`; se non risponde, rifare `source C:/ORCAD_LABORATORIES/tools/capture_bridge.tcl` dal Command Window.

---

## 6. Log sessioni

### Sessione 1 — 2026-12-17
- Analisi completa dei materiali; estrazione testo; verifica ambiente; creazione `PROJECT_CONTEXT.md` e `progress.md`.
- Nessuna modifica ai file originali.
- Prossimo passo concordato con l'utente: partire dalla Parte 1 (setup workspace) e poi congelare i datasheet.

### Sessione 2 — 2026-12-17
- Parte 1 automatizzata: workspace, junction, assets, Design Template, backup. Dettagli in §1.
- Scelte Parte 3 v1 in `DESIGN_DECISIONS.md` (con B1/B2/Q1–Q5 per l'utente).
- Prossimo: l'utente fa le 4 mosse GUI (Step 1), poi io procedo con Step 2/3 (datasheet + calcoli Python) e Step 4 (PSpice).

### Sessione 3 — 2026-12-17 (diagnosi "il progetto non è in projects" + fix)
- L'utente aveva seguito i passi: progetto creato in `C:\tmp\fencing` (`FencingHitDetector.opj`, `FENCINGHITDETECTOR.DSN`, `FencingHitDetector-PSpiceFiles`) e poi `Add to Workspace`. Però in `ESE Project\ORCAD_LABORATORIES\workspace\projects` non c'era nulla.
- **Causa**: in `Options → Extended Preferences → Cloud` il Workspace è stato impostato a `C:\Users\Samuel\Desktop\ESEProject\ORCAD_LABORATORIES` (senza spazio / nome diverso) → Capture ha creato NUOVE cartelle `C:\Users\Samuel\Desktop\eseproject\orcad_laboratories\` con dentro tutto il workspace: `cdns_internal_workspacedb\`, `shared_ws\`, `workspace\{libraries (default footprints + TEMPLATES.OLB), log, projects\fencinghitdetector, upload, Template.json}`. `Add to Workspace` ha funzionato (copiato in `...eseproject...\workspace\projects\fencinghitdetector`), ma nel workspace sbagliato.
- Verificato che il DSN creata ha il TitleBlock3 con i nostri dati (FencingHitDetector, Politecnico di Torino, Corso Castelfidardo 39, 10129 Torino - Italy) e che il progetto è quello giusto (`fencinghitdetector.opj` con path assoluto in GlobalState verso eseproject).
- Altri file che contengono il path sbagliato: `Capture.ini` (PSpiceSymLibPath, DBO_DEFAULT_LIBRARY_CREATION_DIRECTORY, Project Directory, capLastSaveAsDestinationDir, File1, File2=tmp), `spinfo.ini` (recenti), `cdns_internal_workspacedb\settings.ini` (`DM_FILE_WATCHER_FOLDER`), `fencinghitdetector.opj`. Nessuna occorrenza nel registro di Windows.
- Scritto `_tools\fix_workspace_layout.py` (dry-run OK): (1) fonde `eseproject\orcad_laboratories` in `ESE Project\ORCAD_LABORATORIES` (i nostri file stanno; i default del Template nuovo si aggiungono: axrc05, smdcap, smdres, soic8, SMSOT23123 ecc. + TEMPLATES.OLB); (2) elimina il duplicato `eseproject` e `C:\tmp\fencing`; (3) riscrive i path in opj/Capture.ini/spinfo.ini/settings.ini → `C:\ORCAD_LABORATORIES` (junction, senza spazi).
- **Prossimi 2 passi**: chiudere Capture (File → Exit) → lanciare `python _tools\fix_workspace_layout.py`; riaprire Capture → Cloud workspace = `C:\ORCAD_LABORATORIES` → aprire `C:\ORCAD_LABORATORIES\workspace\projects\fencinghitdetector\fencinghitdetector.opj`.
- **Decisione utente**: NON serve rinominare `ESE Project` (la junction dà già path senza spazi). `C:\tmp` non serve più: il progetto vive nel workspace.
- Aggiornata la nota Step 1 qui sotto: il "File → New → Project" VA FATTO CON **Use Workspace** attivo oppure direttamente nel workspace, non in `C:\tmp`.
- **Eseguito il fix** (dopo che l'utente ha chiuso Capture): EXIT=0. Esito verificato: `C:\ORCAD_LABORATORIES\workspace\{libraries (footprints 46 file + ina333_stencil.fsm, symbols\TEMPLATES.OLB, STEP\SOT23-5.stp), log, projects\fencinghitdetector, upload, Template.json}` + `cdns_internal_workspacedb`, `shared_ws`; `File1` in Capture.ini = `C:\ORCAD_LABORATORIES\workspace\projects\fencinghitdetector\fencinghitdetector.opj`; `DM_FILE_WATCHER_FOLDER=C:\ORCAD_LABORATORIES` (x2, riga doppia preesistente di Capture); opj: path assoluto → `C:\ORCAD_LABORATORIES\WORKSPACE\PROJECTS\FENCINGHITDETECTOR\FENCINGHITDETECTOR.DSN`. Nota: `DBO_DEFAULT_LIBRARY_CREATION_DIRECTORY=` e `Project Directory=` erano già vuoti prima del fix (riempiti da Capture all'occorrenza). `ConnectToCloudOnAppLaunch=True` già presente in Capture.ini.
- Backup creati dallo script: `backups\Capture.ini_before_fixpaths.bak`, `backups\spinfo.ini_before_fixpaths.bak`, `backups\settings.ini_before_fixpaths.bak`, `backups\fencinghitdetector.opj_before_fixpaths.bak`.

### Sessione 4 — 2026-12-17 (chiusura Parte 1: libreria creata, problema login cloud)
- Utente: dopo il fix ha riaperto Capture, aperto il progetto, fatto `File → New → Library` e salvato **`FENCING_LIB.olb`** (verificato: esiste in `symbols\`, e `fencinghitdetector.opj` la contiene in `Design Resources → Library`). Il progetto quindi si apre e si salva.
- Utente: `View → Workspace → File Manager` chiede il login; la finestra di login (browser incorporato) mostra il captcha Cloudflare in loop infinito. Verificato che la licenza non c'entra (licenza in `capture.json` = `OrCAD_X_Professional_Plus`; `license.txt` = `ocxcloud_Installed`; è solo il token cloud scaduto: `orLogin.json`, `repository.wsdata`, `downloadinprogress.txt` → 401 JWT empty).
- **Fix**: `Capture.ini` → `ConnectToCloudOnAppLaunch=False` (patch binaria per non perdere i CRLF, backup `backups\Capture.ini_before_nocloud.bak`). Il File Manager non va usato (non serve).
- **Presto**: chiarito che in 26.1 non esiste una voce "Presto" nello Start Menu; si avvia da *Cadence OrCAD X and Allegro X 26.1 → `OrCAD X PCB Editor 26.1`* (`orcadx.exe`); conferma: `doc\orcadx\orcadx.tgf` = "This tag file is used by OrCAD X Presto".
- Creato `_tools\inspect_wsdata.py` (diagnostica: `repository.wsdata` risulta cifrato, non SQLite → non toccabile).
- Ricerca web fatta su MCP/automazione OrCAD → §5b.
- **Prossimo**: utente fa punto 7 (path `.PSM`/`.PAD` in OrCAD X PCB Editor) e punto 8 (zip backup); poi Step 2 (datasheet mancanti B1/B2) e Step 3 (calcoli). In attesa delle decisioni Q1–Q5 di `DESIGN_DECISIONS.md`.

### Sessione 5 — 2026-12-17 (Q confermate, components.md, datasheet)
- **Chiarito (per l'utente)**: in OrCAD X PCB Editor (`orcadx.exe`) con nessun progetto aperto il menu `Edit → Preferences` non fa nulla → prima bisogna fare `File → New → Footprint` (Lab 3 p.11), poi `Edit → Preferences → Libraries → Directories & Paths` (Lab 3 p.14).
- **Regola nuova** (utente): il progetto non ha realizzazione fisica → niente criteri di saldabilità. Rimossa da `DESIGN_DECISIONS.md` §1 (regola 2 riscritta, aggiunta regola 6).
- **Q1–Q5 confermate** dall'utente; **Q5 = automatizza l'agente** (bridge Tcl/MCP in Capture; fallback: istruzioni passo-passo).
- **Datasheet scaricati** in `Labs\` con `_tools\fetch_datasheets.py`: `cc2640r2f_datasheet.pdf` (4,7 MB), `tps7a02_datasheet.pdf` (3,4 MB), `opa333_datasheet.pdf` (1,9 MB), `usblc6-2_datasheet.pdf` (0,58 MB), `bav99_datasheet.pdf` (231 KB, onsemi BAV99LT1), `bss84_datasheet.pdf` (409 KB), `an043_antenna_swra117.pdf` (2,3 MB). Falliti (403/DNS): Nexperia, onsemi-2N7002, Würth, Epson, JST, Digi-Key media. Provate anche con PowerShell `-SkipCertificateCheck`.
- **Creato `components.md`**: elenco completo per pagina (`01_POWER`, `02_PIEZO_AFE`, `03_MCU_BLE`, `04_UI_DRIVERS`) con funzione, package, MPN, stato (definitivo/provvisorio/da definire) e lista datasheet; provvisori: BUZ1 = CUI CEM-1203(42), LED1 = Würth 150060GS75000, CON1 = Samtec FTSH-105-01-L-D-K, D_FLY = 1N4148W.
- **Prossimo**: (a) l'utente scarica i datasheet residui + fa il punto 7; (b) io: Step 3 (calcoli Python) e poi Step 4 (PSpice), e in parallelo provo il bridge Tcl per automatizzare Capture.

### Sessione 6 — 2026-12-17 (bridge Tcl operativo in Capture + `.clinerules`)
- Utente ha incollato `source C:/ORCAD_LABORATORIES/tools/capture_bridge.tcl` in Capture: primo errore `variable "port" already exists` → corretto parametro `start {{p_port 47800}}` in `capture_bridge.tcl`. Secondo test in `tclsh` evidenziava off-by-one sul payload (perdeva l'ultimo carattere) → corretto `startIdx = lenIdx[1] + 2`. Ora `--status` → `OK:listening on 127.0.0.1:47800` da Capture.
- Nuovo script di sonda in sola lettura **`_tools\tcl\probe_design.tcl`** → confermato lo stato del progetto: `SCHEMATIC1`, 1 pagina `PAGE1`, 0 componenti.
- **Creato `.clinerules`** (root): regole per ogni chat nuova → leggere `progress.md`, `PROJECT_CONTEXT.md`, `DESIGN_DECISIONS.md`, `components.md` prima di agire; uso `_extracted`; aggiornare `progress.md` a fine sessione; convenzioni OrCAD 26.1 (Presto = OrCAD X PCB Editor, mai editare `Capture.ini` con Capture aperto, niente login cloud); uso del bridge Tcl e cautela DBO.
- Aggiornato `PROJECT_CONTEXT.md` §10 con il riferimento a `.clinerules`.
- **Prossimo**: Step 3 calcoli Python (`afe_design.py`, `power_budget.py`) + test del bridge per la creazione delle pagine (Step 5); in attesa dei datasheet residui (B1) e del punto 7 (path `.PSM`/`.PAD` in OrCAD X PCB Editor).

### Sessione 7 — 2026-12-17 (verifica acquistabilità + dati CAD dei componenti)
- Richiesta dell'utente: controllare che i componenti siano (1) acquistabili adesso e (2) con dati scaricabili per Capture/OrCAD, perché le librerie built-in (CIS ODBC, SamacSys, Ultra Librarian, SnapMagic) sono vuote/bloccate; fornita anche una sua lista di alternative (SnapEDA: CC2640R2FRHBR, INA333AIDGKRG4, MAX1555EZK+T, TPS7A0215PDQNR, JS17855, 1051640001, C3E-24.000-12-1530-X-R, CMI-1210-5-95T, FDC6420C, BAT54TA, WP7113ID, EVQ-P7A01P, RCLAMP0502A.TCT, SMA).
- Verifiche: **ti.com** (lifecycle ufficiale) + **Octopart via proxy di lettura `r.jina.ai`** (prezzi/stock; gli accessi diretti a Murata/Panasonic/ADI/SnapEDA falliscono, Bing/DDG inutili). Tutto riportato in `components.md` §8.
- Esito: **tutti i nostri componenti sono active e in stock**, con 3 MPN da correggere:
  1. `L_DCDC` LQM18FN100M00D **discontinued** → **LQM18DN100M70** (10 µH 20 %, 0603; 46k–88k pz, $0,07–0,13);
  2. `U3` INA333AIDR**T** → **INA333AIDRGR**: il codice `AIDRGT` è segnalato "available until stocks are exhausted" (Arrow 20 pz); `AIDRGR` è lo stesso WSON-8 (DRG) in bobina grande;
  3. `D_FLY` 1N4148W (SOD-123) → **BAT54** (SOT-23): riusa il padstack SOT-23 di BAV99/2N7002/BSS84.
  + `FB1`: usare il codice con suffisso **BLM18HE152SN1D**.
- Dato utile: il piezo Murata 7BB-27-4L0 è descritto **4,1–5,1 kHz** → conferma i ~4,6 kHz della slide dei colleghi (era un punto aperto §6.2 di PROJECT_CONTEXT). Quarzo Epson 24 MHz: **CL = 9 pF** (annotarselo per le load cap).
- Proposte utente non adottate (e perché) in `DESIGN_DECISIONS.md` §5 (es. TPS7A0215PDQNR = 1,5 V in X2SON: sbagliato; INA333AIDGKRG4 = VSSOP-8 vs nostra scelta WSON-8).
- Regole nuove in `DESIGN_DECISIONS.md` §1 (7: acquistabilità; 8: CAD creati da noi) + §5; `components.md` §8 nuova + §6/§7 aggiornate.
- **Prossimo**: Step 3 calcoli Python; l'utente scarica i 10 datasheet residui e fa il punto 7 (path `.PSM`/`.PAD` in OrCAD X PCB Editor).

### Sessione 8 — 2026-12-17 (riordino file + datasheet caricati dall'utente)
- L'utente ha caricato tutti i datasheet in `Labs\`. Dettagli in §1 (blocco sessione 8).
- **Struttura nuova**: `datasheets/` (23 datasheet), `assets/` (`ina333_stencil.fsm`, `SOT23-5.stp`, png), `backups/duplicati/` (copia identica di MAX1555). `Labs\` = solo Lab 0–6 + `BLE_TH_Sensor`, `FullAdder`, `VIEWS`. Script: `_tools/organize_datasheets.py`.
- **Scoperta 1**: il datasheet 7BB-27-4L0 dice **Discontinued** → serve sostituire il piezo (**Q6**: PUI Audio AB2746B proposto, 27 mm / 4,1–5,1 kHz, ~$0,60).
- **Scoperta 2**: `SC20S-7PF20PPM.pdf` è in realtà la scheda Epson **TSX-3225/FA-238** (24 MHz) → il datasheet del 32,768 kHz manca ancora.
- **Dato utile**: CC2640R2F ha le **load cap del 24 MHz integrate** e il DC/DC richiede solo 10 µH; il LED verde Würth ha **VF 3,2–3,5 V** → con 3,3 V R_LED va ricalcolata (o si cambia LED con VF≈2 V).
- **Prossimo**: Step 3 = `scripts/afe_design.py` + `scripts/power_budget.py` (con i dati di `DESIGN_DECISIONS.md` §6), poi PSpice. Punto 7 (path `.PSM`/`.PAD` in OrCAD X PCB Editor) e zip di backup ancora da fare (utente).

### Sessione 9 — 2026-12-18 (Q6 chiusa, ultimi 3 datasheet, spiegazione punto 7)
- L'utente conferma **AB2746B** (Q6 chiusa) e carica in `datasheets/`: `specs-AB2746B-LW100-R.pdf`, `DS_bat54.pdf`, `SC-20S_Leaflet_e_26.pdf`.
- Rinominati per coerenza: `AB2746B-LW100-R_piezo_bender.pdf`, `BAT54_datasheet.pdf`, `SC-20S_32k768_crystal.pdf`; estratti i testi (`_extracted/datasheets/`). Totale **26 datasheet → nessuno mancante**.
- Dati nuovi (in `DESIGN_DECISIONS.md` §6): AB2746B (4 600 ±500 Hz, R1 ≤ 250 Ω, C 16 nF ±30 % @100 Hz, V_in max 30 Vp-p, Ø27,0 mm, fili 100 mm); SC-20S (CL 7 pF, ESR ≤ 70 kΩ, ±20 ppm, 2,0×1,2×0,5 mm); BAT54 (40 V/300 mA, VF 240 mV @0,1 mA, C 7 pF, SOT-23 single).
- **Trovato nel reference `BLE_TH_Sensor`**: sullo XOSC_LF (32k) ci sono **C3, C4 = 12 pF** esterni su `X32K_Q1`/`X32K_Q2`; sul 24 MHz nessun cap esterno (coerente col datasheet CC2640: load cap del 24 MHz integrate; XOSC_LF richiede CL 6–12 pF, ESR 30–100 kΩ) → in schema prevedere **2 C da ≈12 pF sul 32k**.
- Spiegato il **punto 7** con lo screenshot dell'utente: in OrCAD X PCB Editor → `Edit → Preferences → Libraries → Directories & Paths` aggiungere `C:/ORCAD_LABORATORIES/workspace/libraries/footprints` sia a **Footprint .PSM search path** (dialog `psmpath Items`) sia a **Padstacks .PAD search path** (dialog `padpath Items`), in cima alla lista; OK.
- **Prossimo**: Step 3 (calcoli Python `scripts/afe_design.py`, `scripts/power_budget.py`) — nessun blocco aperto.

### Sessione 10 — 2026-12-18 (Step 3: calcoli AFE + power budget)
- L'utente conferma di aver fatto il **punto 7** (path `.PSM`/`.PAD` = `C:/ORCAD_LABORATORIES/workspace/libraries/footprints`). Step 1 completo al 100 % (resta lo zip di backup, se non fatto).
- Creati ed eseguiti `scripts/afe_design.py` e `scripts/power_budget.py` (Python puro, nessuna dipendenza da OrCAD). Risultati completi in `DESIGN_DECISIONS.md` §7.
- Numeri chiave AFE: Z_th piezo 248 Ω (10 kΩ → 0,976 a f_res, non attenua); clamp 2,59 mA @30 V / 4,59 mA @50 V, V_clamp 4,07/4,10 V (BAV99 margine ×83/×47); 7,2/20 µJ per impulso; bias τ = 32 ms (f_hp 4,97 Hz, 5τ 160 ms; con 100 kΩ: 3,2 ms); C 10 nF diff in ingresso → fc 796 Hz da NON mettere (100 pF per lead = 159 kHz ok); INA333 G=2, ~97 kHz, swing 0,05–3,25 V → Vdiff ±0,80 V; filtro uscita proposto **1 kΩ + 22 nF = 7,23 kHz**; VREF errori 100 µV (IB) + 20 µV (Vos); ADC 806 µV/LSB, 40 campioni in 2 ms; rumore bias 38,8 µVrms (0,05 LSB).
- Numeri chiave power: idle 80 µA sul 3V3 → 71 µA dalla batteria → **88 giorni** (slide 87 gg ✔); 3,7 mC/colpo (LED 2 mA); in uso 1 colpo/10 s: 0,44 mA (LED verde 1,5 mA) → **381 h**, 0,61 mA (LED 10 mA) → **275 h** (slide 0,68 mA → 220 h, conservativa ✔); ricarica 1,5 h.
- Proposte/decisioni: filtro 1 kΩ + 22 nF; niente 10 nF diff; **Q7** (aperta, minore): R_BIAS 1 MΩ vs 100 kΩ e LED verde (~1,5 mA) vs rosso (~10 mA).
- Verificato che **posso scaricare da solo i modelli PSpice di TI**: provato `https://www.ti.com/lit/zip/SBOM166` (OPAx333 TINA-TI Spice model, contiene `OPAx333.LIB` SPICE) → salvato in `work/pspice/SBOM166_opa333_tina.zip`. ti.com accessibile; Ultra Librarian/SnapEDA richiedono login (non servono: simboli/footprint li facciamo noi).
- **Prossimo**: Step 4 = schema PSpice del front-end e analisi transient (serve che l'utente apra/usi PSpice o mi dica come procedere in GUI); poi Step 5 schematico.

### Sessione 11 — 2026-12-18 (Q7 chiusa, report `CALCOLI.md`, modelli SPICE scaricati)
- **Decisioni dell'utente su Q7**: in PSpice si usa **R_BIAS = 100 kΩ** come default; il **LED resta verde**; i **condensatori** li scelgo io («come ha più senso»).
- Scelte tecniche applicate: R3/R4 = **100 kΩ** (τ 3,2 ms, 5τ 16 ms dentro il dead time); R_LED = **100 Ω** con LED verde Würth → ~3 mA; ingresso **2×100 pF** verso GND e **nessun 10 nF differenziale**; uscita **1 kΩ + 22 nF** (fc 7,23 kHz); C5 = 100 nF (R_iso solo se serve); quarzo 32 kHz con **2×10 pF** (C = 2·(CL − C_stray), CL 7 pF, C_stray ≈ 2 pF) e nessun C sul 24 MHz (load cap interne al CC2640R2F).
- Script aggiornati (`scripts/afe_design.py`: R_BIAS 100 kΩ, sezione [8] modello equivalente del piezo, sezione [7] rumore aggiornata; `scripts/power_budget.py`: R_LED 100 Ω, scenari LED, nuova sezione [7] tabella R_LED).
- **Nuovo report**: **`CALCOLI.md`** (radice), generato da **`scripts/calcola_tutto.py`** — cattura l'output dei due script (blocchi `text`) e aggiunge spiegazioni (formule, perché delle scelte, dati di partenza, tabelle Q7/quarzi/modelli). Si rigenera con `python scripts\calcola_tutto.py`.
- **Modelli SPICE scaricati** in `work/pspice/` (ti.com accessibile, Nexperia via reader perché il download diretto dà 403):
  - `SBOM382_ina333_pspice.zip` → `INA333.LIB` (`.SUBCKT INA333 IN+ IN- VCC VEE OUT REF RG+ RG-`), `INA333.OLB`, test circuit
  - `SBOC084_opax333_pspice.zip` → `OPAx333.LIB` (`.SUBCKT OPAx333 IN+ IN- VCC VEE OUT`), `OPAx333.OLB`
  - `SBOM166_opa333_tina.zip` → `OPAx333.LIB` TINA
  - `SBVM950_tps7a0x_pspice.zip` → `tps7a02_03.lib` (`.SUBCKT TPS7A02_03 VIN EN GND VOUT NC`)
  - `BAV99_nexperia_spice.txt` → `.SUBCKT BAV99 1 2` (un diodo per chiamata; il BAV99 ha 2 diodi in serie, pin 3 = nodo centrale)
  - 2N7002/BSS84 SPICE Nexperia: URL 404 → non scaricati (non servono per il front-end)
- Ricerca dei codici dei modelli: Brave Search (`search.brave.com`) funziona; DuckDuckGo e Bing non usabili da qui.
- Aggiornati: `DESIGN_DECISIONS.md` (§2.2/2.3/2.4, §7 numeri + Q7 chiusa, v7), `components.md` (R_BIAS, C_IN_DIFF/CM, R_FILT/C_FILT, C_X24/C_X32, R_LED), `PROJECT_CONTEXT.md` (mappa file), questo file.
- **Prossimo**: Step 4 — schema PSpice (piezo equivalente + clamp BAV99 + INA333 + filtro 1 kΩ/22 nF + buffer VREF) e analisi Transient; possibile via Capture/PSpice GUI (chiedere all'utente di aprire il progetto PSpice) oppure netlist testuale.

### Sessione 12 — 2026-12-18 (CAD dai provider: CIS vuoto, UL bloccato da captcha, elenco link in `work\cad\README.md`)
- Richiesta utente: **non creare i simboli/footprint a mano** se esistono da CIS ODBC / SamacSys / Ultra Librarian / SnapMagic; provare a scaricarli, altrimenti passare i link + dove metterli.
- **CIS dentro Capture**: verificato il file di configurazione (`AppData\Roaming\SPB_Data\cdssetup\OrCAD_Capture\26.1.0\BackupCaptureCIS.ini`): Configuration File = `C:\Cadence\OrCADX_26.1\tools\Capture\Samples\BENCHACC.DBC` (database di esempio), `Number of Configured Libraries = 0`, Symbol Selector = CAPSYM.OLB → **part selector CIS vuoto**, come visto dall'utente. Nessuna cache locale di SamacSys/UL/SnapMagic su disco. Il cloud Cadence resta disattivato.
- **Ultra Librarian (pagine embedded TI, gratuite senza account)**: verificate HTTP 200 con PartUniqueId per `INA333 DRG 8` → **INA333AIDRGR**, `OPA333 DBV 5` → **OPA333AIDBVR**, `TPS7A02 DBV 5` → TPS7A0212PDBVR (stesso package/pinout della nostra 3,3 V), `CC2640R2F RHB 32` → **CC2640R2FRHBR**. RHA non esiste. Altre pagine embedded (ADI/Molex/Würth) NON esistono.
- **Download automatico UL impossibile**: la pagina ha un **reCAPTCHA** (div `g-recaptcha`, sitekey `6LeEwX0e...`). Il POST `/TI/Auth/SubmitAgreement` (consent, con `checkedConsentIds[]`, JSON o form) passa; `/TI/Export/QueueExport?cid=...` risponde `{"success":false,"message":"An error occurred please try again shortly."}`. Scritto `_tools\ul_download.py` (flusso completo: consent → queue → poll CheckQueue → Download) ma **non utilizzabile finché c'è il captcha**; in pratica si scarica a mano dal browser.
- **SnapEDA (SnapMagic)**: pagine presenti (SnapEDA/`snapeda.com/parts/...`) ma **account gratuito obbligatorio** + Cloudflare blocca gli script (403, anche via reader).
- **SamacSys (Component Search Engine)**: pagine `part-view` presenti (es. EVQP7C01P Panasonic, 150060GS75000 Würth, INA333AIDGKR TI) ma Cloudflare 403 da script + **registrazione gratuita** per il download.
- **BAV99 e BAT54** trovati come nomi dentro `C:\Cadence\OrCADX_26.1\tools\capture\library\Discrete.olb` (e Misc.olb): simboli utilizzabili dalle librerie Cadence (con footprint `smsot23123` nostro).
- **Creato `work\cad\README.md`**: elenco link verificati (4 IC TI via UL embedded; MAX1555 via ADI/SnapEDA; Molex 105164-0001, EVQ-P7C01P, 150060GS75000 via SnapEDA/SamacSys/UL app; discreti; connettori/quarzi/buzzer da cercare per MPN) + formati da scegliere (OrCAD Capture v23.1+ e OrCAD PCB Editor v23.1+) + **dove mettere i file** (`work\cad\*.zip`). Nota d'esame: per INA333, MAX1555, Molex, EVQ-P7C01P, CC2640R2F il **footprint va disegnato da noi in Presto** (dal pacchetto si usa il simbolo `.OLB` + il pinout come verifica).
- **Prossimo**: l'utente scarica gli zip in `work\cad\` (priorità: i 4 IC TI da UL); io li importo in `FENCING_LIB.OLB` / `footprints\` e poi si parte con lo Step 4 (PSpice).

### Sessione 13 — 2026-12-18 (bottone "Download Now" UL non parte: diagnosi)
- L'utente segnala che su UL (pagina TI, dentro ti.com) il pulsante Download Now non fa nulla pur accettando tutto.
- Ispezionata la pagina e la logica JS (`exportvalidation` in `/js/handler.min.js`): il bottone `#SubmitLink` ("Submit"/"Download Now") è **disabilitato** se non sono veri TUTTI: (a) **almeno un formato spuntato** (`exports`, 1..5 → bisogna espandere "Cadence" e spuntare `OrCAD Capture v23.1+` val 33 / v17.x val 8, ecc.), (b) consenso T&C spuntato, (c) reCAPTCHA valido, (d) cookie abilitati.
- Trovato l'avviso nascosto nella pagina: "3rd party cookies are currently disabled and are required for exporting CAD models" → la pagina gira in iframe su ti.com (`X-Frame-Options: AllowAll`) e usa un cookie antiforgery `SameSite=None; Secure` su `vendor.ultralibrarian.com` → se i **cookie di terze parti** sono bloccati l'export fallisce.
- Verificato che l'IP NON è bloccato: pagina UL risponde ancora HTTP 200 (i miei tentativi erano ~15 richieste, non migliaia; eventualmente un 429 "Too many downloads" è temporaneo).
- Aggiunta in `work\cad\README.md` la sezione "Se il bottone Download Now / Submit non parte" con i 5 punti (format spuntato → consenso → captcha → cookie/iframe → rate-limit) e la raccomandazione di aprire il **link diretto** a `vendor.ultralibrarian.com/TI/embedded/?...`.
- **Prossimo**: l'utente riprova col link diretto, espande Cadence, spunta OrCAD Capture v23.1+ (+ opz. PCB Editor v23.1+), risolve il captcha, scarica e mette gli zip in `work\cad\`.

### Sessione 14 — 2026-12-18 (CAD scaricati dall'utente: riordino + verifica)
- Nella cartella `temp\` l'utente aveva messo: 4 cartelle SnapEDA (105164-0001, EVQ-P7C01P, MAX1555EZK_T, WL-SMCW_0603), 9 zip SnapEDA (2N7002, BLM18HE152SN1D, BSS84, CEM-1203_42_, FTSH-105-01-L-D-K, LQM18DN100M70B, SM02B-SRSS-TB_LF__SN_, TSX-3225_25.0000MF18X-G0, USBLC6-2SC6) e 3 file senza estensione da UL (INA333AIDRGR, OPA333AIDBVR, TPS7A0212PDBVR → **non sono CAD**: contengono il testo `File already downloaded` / `File download is not ready`).
- **Riordinato tutto in `work\cad\<MPN>\`** (zip scompattati con `IO.Compression.ZipFile`), `temp\` rimossa. I 3 file-testo messi in `work\cad\_UL_non_scaricati\`.
- **Verifica** (`work\verify_cad.py`, legge gli `.edf`): ogni pacchetto SnapEDA = OLB (simbolo) + .dra/.psm/.pad (footprint Allegro 17) + .edf + CFG. Pin verificati:
  - 105164-0001: 11 pin (1–5 + SHIELD, SHIELD_1…5) — Molex con schermo;
  - EVQ-P7C01P: 4 pin (1, 1__1, 2, 2__1 = 2 coppie);
  - MAX1555EZK+T: 5 pin (USB, GND, C\H\G\, DC, BAT), footprint SOT95P275X110-5N;
  - WL-SMCW_0603: 2 pin (‑, +), valore simbolo "LED" (famiglia Würth WL-SMCW 0603 → LED1 150060GS75000; + = anodo);
  - 2N7002/BSS84: G,S,D (3); BLM18HE152SN1D, LQM18DN100M70B, SM02B-SRSS-TBLFSN, CEM-120342: 2 (N,P per il buzzer); FTSH-105-01-L-D-K: 10 (01…10); USBLC6-2SC6: 6 (I/O1_IN, GND, I/O2_IN, I/O2_OUT, VBUS, I/O1_OUT); TSX-3225: 4 (1, GND, 2, GND) ma è il **variante 25 MHz** (MPN 25.0000MF18X-G0, non il nostro 24.0000MF15X-AC3: stesso package/pin, si rinomina; meglio prendere l'MPN giusto).
- **Ancora mancanti**: INA333AIDRGR, OPA333AIDBVR, TPS7A0233DBVR (i 3 file UL erano messaggi), CC2640R2FRHB (UL non lo dà più; opzione: estrarre il simbolo dal reference `Labs\BLE_TH_Sensor\BLE_TH_SENSOR.DSN` — contiene il CC2640 nel Design Cache), SC20S-7PF20PPM (nessun CAD → lo faccio io), BAV99/BAT54 (simboli in Cadence Discrete.olb + footprint smsot23123), passivi 0603 (simboli Cadence + footprint lab).
- Aggiornato `work\cad\README.md` con il manifest completo (tabella stato + mancanti + dove mettere i nuovi).
- **Prossimo**: l'utente scarica da SnapEDA i 3 IC TI mancanti (INA333AIDRGR, OPA333AIDBVR, TPS7A0233DBVR) e, se vuole, CC2640R2FRHBR + il quarzo 24 MHz giusto; poi importo gli OLB in `FENCING_LIB.OLB` e i footprint in `ORCAD_LABORATORIES\workspace\libraries\footprints` (Step 5/6).
### Sessione 15 — 2026-12-18 (simboli: creati TPS7A0233DBVR e SC20S-7PF20PPM + librerie in workspace)
- **Arrivati** (cartella `temp\` → scompattati in `work\cad\`): `INA333AIDRGR` (9 pin: RG_2, VIN-, VIN+, V-, REF, VOUT, V+, RG, EP), `OPA333AIDBVR` (5 pin: OUT, V-, +IN, -IN, V+), `CC2640R2FRHBT` (33 pin: RF_P, RF_N, RX_TX, X32K_Q1/Q2, DIO_0..14, VDDS2, DCOUPL, JTAG_TMSC/TCKC, DCDC_SW, VDDS_DCDC, RESET_N, VDDS, VDDR, X24M_N/P, VDDR_RF, EGP). TPS7A0233DBVR **non esiste** su SnapEDA.
- **Scoperta API**: `DboSession GetLib <path>` apre un `.olb` già esistente (anche non in sessione); parte = `NAMEPART.Normal`. Ricetta di creazione simboli trovata in `C:\Cadence\OrCADX_26.1\tools\capture\tclscripts\capPSpiceModelApp\...\MdlANDSymbolCreate.tcl` (NewPackage/NewCell/NewPart/SetCellPtr/SetPackagePtr/NewSymbolPinScalar/NewBox/NewLine/NewDisplayProp/NewDevice+NewPinNumber/SavePart/SavePackageAll/SaveLib). Unità Capture: **100 unità = 1 inch** (`DboPage_GetDocUnitsPerInch`=100). Tipi pin DBO: 0=Input, 1=IO, 2=Output, 3=OC, 4=Passive, 5=HiZ, 6=OE, 7=Power.
- ⚠️ **Crash Capture** durante la sperimentazione DBO (handle DBO usati tra chiamate diverse → non sono validi; usare SEMPRE script autonomo). Capture riaperto dall'utente. Regola: mai riusare handle tra chiamate; mai chiamare comandi che aprono dialoghi (`capOpenDesign`/`capOpenProject`… hanno dato un dialogo modale bloccante).
- **FENCING_LIB.OLB** (in `ORCAD_LABORATORIES\workspace\libraries\symbols`): rimasta vuota e ricostruita con **2 simboli nuovi** creati via Tcl (`_tools\tcl\build_symbols.tcl`):
  - `TPS7A0233DBVR` (package `SOT23-5_DBV`, footprint `sot23-5_dbv`): pin 1=IN(7 Power) y=60, 2=GND(7) y=20, 3=EN(0 Input) y=40 a sinistra; 5=OUT(7) y=60, 4=NC(4 Passive) y=20 a destra; corpo 0..100 × 0..80; Device con numeri 1..5 (verificati su copia del file); display prop Part Reference (0,-10) e Value (0,90). Pinout DBV confermato su datasheet (1 IN, 2 GND, 3 EN, 4 NC, 5 OUT).
  - `SC20S-7PF20PPM` (package `XTAL-2012`, footprint `xtal_2012`): 2 pin passivi a y=10 (1: start 0,10 hot -10,10; 2: start 20,10 hot 30,10), glifo cristallo (2 piastre verticali x=4 e x=16 + corpo 7..13), Part Reference (0,-8), Value (0,26).
  - Verifica su copia del file (`check_flib.tcl`/`check_flib2.tcl`): rilegge esattamente 2 part, pin/posizioni/tipi/display prop corretti.
- **Merging SnapEDA in FENCING_LIB: NON riuscito via DBO** (CopyPart copia solo il part; CopyCell/CopyPackageAll falliscono → i pin non vengono salvati). → **i 16 `.olb` SnapEDA sono stati copiati in `ORCAD_LABORATORIES\workspace\libraries\symbols\`** e vanno aggiunti al progetto da Capture (Place Part → Add Library → selezionare i file). Backup FENCING_LIB pre-esperimenti: `backups\FENCING_LIB_backup_sess15.OLB`.
- **Footprints SnapEDA consentiti copiati** in `workspace\libraries\footprints\`: beadc1608x95n (ferrite), indc1608x95n (induttore), sot95p280x145-6n (USBLC6), sm02b-srss-tblfsn (JST SH), cui_cem-120342 (buzzer), samtec_ftsh-105-01-l-d-k (header cJTAG), xtal_tsx-3225_250000mf18x-g0 (quarzo 3225; nota: variante 25 MHz). NON copiati (da disegnare noi per l'esame): INA333 (son50p300x300x80-9n), MAX1555 (sot95p275x110-5n), Molex 105164-0001, EVQ-P7C01P, CC2640 (ic_ads125h01irhbt), passivi/LED 0603.
- 
- **Prossimo**: aggiungere le librerie al progetto (utente, GUI), poi Step 5: schematico 4 pagine con FENCING_LIB + librerie aggiunte; Step 6: footprint in Presto (sot23-5_dbv, xtal_2012, ina333, molex, evq, cc2640, 0603, via).

### Sessione 16 — 2026-12-18 (Step 4: simulazione PSpice in batch)
- PSpice 26.1 in batch: `C:\Cadence\OrCADX_26.1\tools\bin\psp_cmd.exe <file.cir>` (nessuna GUI). Le tabelle `.PRINT TRAN` nel `.out` accettano solo nodi tra parentesi quadre: `V([NODO])`.
- Nuovi script in `work\pspice\sim\`: `gen_afe_cir.py` (netlist della pagina 02 completa), `parse_out.py` (tabella .out -> CSV), `report_afe.py` (numeri + 5 PNG), `risultati_afe.txt`.
- Modelli usati: INA333 (SBOM382), OPA333 (SBOC084), BAV99 Nexperia (subckt = 1 diodo, 2 chiamate per linea).
- Metodo: alimentazione a rampa + `.TRAN 1u 22m 0 1u UIC` (il bias point dell OPA333 non converge col partitore 1 MΩ); colpo a t=1,5 ms (sinusoide smorzata 4,6 kHz, tau 2 ms, gate 30 us).
- Modello piezo rivisto: **Qm = 30** (Cm 4,613 nF, Lm 0,2595 H); calibrazione sorgente: 24,78 V -> 30,0 V picco; 41,67 V -> 50,0 V picco.
- **Decisione nuova: R_ISO = 1 kohm** (nuovo componente, serie tra uscita U4 e nodo VREF_1V65; C_VREF dopo; feedback di U4 sulla sua uscita). Senza: il buffer oscilla a ~6,1 kHz (instabile anche con 100/220 ohm; stabile da 470 ohm a 2,2 k).
- Risultati: clamp +3,79/-0,49 V (I 1,28 mA a 30 V, 2,29 mA a 50 V); INAOUT 0,46..3,28 V (30 V) / 0,07..3,28 V (50 V) -> satura nel burst, mai fuori rail; VREF 1,650 (max 1,655); recupero bias +-50 mV in 15,7 ms dopo il colpo; filtro coda 0,71 vs 0,844 teorico.
- Aggiornati: `CALCOLI.md` (§2.9 nuovo modello, **§8 risultati PSpice**), `scripts\afe_design.py`, `scripts\calcola_tutto.py`, `components.md` (R_ISO), `DESIGN_DECISIONS.md`.
- **Prossimo**: Step 5 — schematico multi-pagina in Capture (con R_ISO); poi Step 6 — footprint Presto + netlist.

### Sessione 17 — 2026-12-18 (fusione di tutte le librerie in FENCING_LIB.OLB)
- **Trovata la causa dei fallimenti precedenti**: `CopyPackageAll` copia package + cell + part (con i pin) insieme; chiamare anche `CopyCell`/`CopyPart` poi da errore ("A Cell/Part with this name already exists", ORDBDLL-1025/1050). Unico comando necessario: `$lib CopyPackageAll $spkg <nome> $status` poi `SavePackageAll` + `SavePart`.
- **FENCING_LIB.OLB** (workspace\libraries\symbols) rifatta da zero: **18 part** = i 2 nostri (TPS7A0233DBVR, SC20S-7PF20PPM) + i 16 SnapEDA (copia con pin, celle, package, display prop, device pin numbers verificati: OPA333 5 pin, 2N7002 G/S/D = 1/2/3, ecc.). File 44.5 kB.
- Script: `_tools\tcl\merge_all_in_one.tcl` (genera FENCING_LIB_NEW.OLB), `check_flnew.tcl` (verifica).
- **Rimosso il doppione**: la causa era la junction (`C:\ORCAD_LABORATORIES\...` e `...\ESE Project\ORCAD_LABORATORIES\...` caricati come due lib distinte). Ora il progetto apre SOLO `FENCING_LIB.OLB` (1 libreria, 18 part).
- Le 16 .OLB singole SnapEDA sono state spostate in `backups\olb_singole\`; in `workspace\libraries\symbols\` restano solo `FENCING_LIB.OLB` e `TEMPLATES.OLB`. Backup pre-fusione: `backups\FENCING_LIB_pre_merge_sess17.OLB`.
- Capture riavviato da me (Capture.exe con .opj): attenzione, durante le prove un dialogo "Include Design Data" ha chiuso Capture; la pagina di prova dei simboli dell utente NON era salvata (il .DSN non e cambiato) → va rifatta dopo.
- **Prossimo**: Step 5 — schematico 4 pagine in FENCING_LIB unica (con R_ISO); poi Step 6 — footprint Presto + netlist.

### Sessione 18 — 2026-12-18 (repo git per i colleghi + GitHub)
- Creata la cartella **`git\`** (repo git locale, branch `main`) con quello che serve per continuare dal progetto OrCAD in poi: `README.md` (indice semplice di cosa sta dove + istruzioni per i colleghi), docs (`PROJECT_CONTEXT.md`, `progress.md`, `DESIGN_DECISIONS.md`, `components.md`, `CALCOLI.md`, `MiaParte.md`, `Fencing hit detector.txt`), `datasheets/` (26), `scripts/`, `assets/`, `_tools/` (client bridge + utility + tcl), `ORCAD_LABORATORIES/` (tools, `workspace/libraries` con FENCING_LIB.OLB e footprints, `workspace/projects/fencinghitdetector`), `work/pspice/sim/` (netlist, script, modelli, risultati, figure), `work/cad/README.md`.
- **Esclusi** (restano solo sul PC di lavoro): `Labs/`, `Slides/`, `_extracted/`, `backups/`, `work/cad/<MPN>/`, zip TI e `.out`/`.csv` pesanti, `.clinerules`. Aggiunto `.gitignore`.
- Git non era installato: scaricato **MinGit portatile 2.56.1** in `%LOCALAPPDATA%\MinGit\git\cmd\git.exe` (non in PATH).
- Commit: `a00deb5` (157 file, 28 MB). Remote `origin` = https://github.com/samuelfranzoso01/ESE.git.
- **Push in sospeso**: al `git push` si è aperta la finestra **"Connect to GitHub"** di Git Credential Manager → serve il login dell'utente (browser) per completare il primo upload.
- Nota quarzo 24 MHz: il simbolo disponibile è `TSX-3225_250000MF18X-G0` (variante 25 MHz dello SnapEDA): package/pinout identici → in schematico si usa lo stesso simbolo mettendo Value = `TSX-3225 24.0000MF15X-AC3` (oppure si scarica lo SnapEDA del 24 MHz e si rifà la fusione con `_tools\tcl\merge_all_in_one.tcl`).

