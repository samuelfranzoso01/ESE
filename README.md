# ESE — Fencing Hit Detector (Politecnico di Torino)

Progetto n. 36 del corso ESE: bersaglio da scherma che conta i colpi (piezo -> front-end
analogico -> CC2640R2F -> Bluetooth LE). Cartella di lavoro condivisa del gruppo.

**Stato attuale:** setup del workspace fatto, componenti scelti e verificati, datasheet
raccolti, calcoli fatti, simulazione PSpice del front-end fatta, simboli OrCAD pronti
(libreria unica). **Prossimo passo: schematico multi-pagina in OrCAD Capture (Step 5)**,
poi footprint in OrCAD X PCB Editor e netlist (Step 6).

---

## Documenti (nella radice)

- `PROJECT_CONTEXT.md` — contesto generale: regole d'esame, architettura, convenzioni, mappa file
- `progress.md` — stato puntuale: cosa e' fatto, cosa e' in corso, log delle sessioni di lavoro
- `DESIGN_DECISIONS.md` — decisioni tecniche prese (D), domande aperte (Q), scelte componenti
- `components.md` — elenco componenti: MPN, datasheet, note CAD, dove stanno nei file
- `CALCOLI.md` — tutti i calcoli con spiegazioni (front-end, filtri, VREF, ADC, power budget,
  load capacitance quarzi, verifica PSpice)
- `MiaParte.md`, `Fencing hit detector.txt` — consegna e requisiti originali del progetto

## Cartelle

- `datasheets/` — i 26 datasheet PDF dei componenti (servono per simboli, footprint, BOM)
- `scripts/` — calcoli in Python:
  - `afe_design.py` (front-end analogico)
  - `power_budget.py` (consumi e durata batteria)
  - `calcola_tutto.py` (rigenera `CALCOLI.md` da solo: `python scripts\calcola_tutto.py`)
- `assets/` — file di supporto: `ina333_stencil.fsm` (stencil WSON-8 per Presto),
  `SOT23-5.stp`, `EC-classification-ENGLISH-200316.png`
- `_tools/` — automazione e utility:
  - `capture_client.py` — client del bridge Tcl di Capture (`--status` per verificare)
  - `extract_text.py` — estrae il testo da PDF/PPTX
  - `organize_datasheets.py`, `verify_cad.py`, `ul_download.py`, `fetch_datasheets.py`, `dll_scan.py`
  - `tcl/` — script Tcl: `build_symbols.tcl`, `merge_all_in_one.tcl`, `check_flnew.tcl`,
    `probe_design.tcl`, `test_bridge.tcl`
- `ORCAD_LABORATORIES/` — il workspace OrCAD (da copiare cosi' com'e', vedi sotto):
  - `tools/capture_bridge.tcl` — bridge Tcl di Capture (socket 127.0.0.1:47800)
  - `tools/capFenceBridgeInit.tcl` — autoload del bridge: va copiato in
    `C:\Cadence\OrCADX_26.1\tools\capture\tclscripts\capAutoLoad\`
  - `workspace/libraries/symbols/FENCING_LIB.OLB` — **libreria simboli unica con tutti i
    18 componenti** (i nostri TPS7A0233DBVR e SC20S-7PF20PPM + i 16 da SnapEDA)
  - `workspace/libraries/symbols/TEMPLATES.OLB` — libreria template di Cadence
  - `workspace/libraries/footprints/` — libreria footprint dei lab + i footprint SnapEDA
    aggiunti (`.dra` / `.psm` / `.pad`)
  - `workspace/libraries/STEP/SOT23-5.stp` — modello 3D
  - `workspace/projects/fencinghitdetector/` — progetto Capture: `FENCINGHITDETECTOR.DSN`
    (design, per ora pagina vuota), `fencinghitdetector.opj`, `FENCINGHITDETECTOR.png`,
    `fencinghitdetector_output/` (BOM di prova)
- `work/pspice/sim/` — Step 4 (simulazione PSpice):
  - `afe_30V.cir`, `afe_50V.cir` — netlist dei burst a 30 V e 50 V
  - `gen_afe_cir.py` — genera le netlist; `parse_out.py`, `report_afe.py` — post-processing
  - `ina333.lib`, `opax333.lib`, `bav99.lib` — modelli SPICE usati
  - `risultati_afe.txt` — numeri principali
  - `fig_30V_ingressi.png`, `fig_30V_uscita.png`, `fig_50V_ingressi.png`,
    `fig_50V_uscita.png`, `fig_recupero.png` — grafici per il report
- `work/cad/README.md` — da dove arrivano i simboli/footprint (SnapEDA, Ultra Librarian, link)

## Non incluso nel repo (presente solo sul PC di lavoro, non serve per continuare)

- `Labs/`, `Slides/`, `_extracted/` — materiale del corso (PDF/estrazioni testo)
- `backups/` — copie di sicurezza (`FENCING_LIB` precedenti, `.OLB` singole SnapEDA, ZIP)
- `work/cad/<MPN>/` — pacchetti CAD SnapEDA originali (gia' importati in
  `ORCAD_LABORATORIES/workspace/libraries/`), `work/pspice/` (zip TI, `.out` / `.csv` pesanti)
- `.clinerules` — istruzioni interne per l'agente AI

## Come continuare il progetto (colleghi)

1. Aprire il progetto **OrCAD X Capture**
   (`ORCAD_LABORATORIES/workspace/projects/fencinghitdetector/fencinghitdetector.opj`).

2. Il `.opj` punta la libreria al percorso
   `C:\ORCAD_LABORATORIES\workspace\libraries\symbols\FENCING_LIB.OLB`.
   Se i percorsi non coincidono, creare la junction (in PowerShell come amministratore):
   ```
   cmd /c mklink /J C:\ORCAD_LABORATORIES "<percorso>\ESE\ORCAD_LABORATORIES"
   ```
   In alternativa, in Capture: nel Project Manager, tasto destro sulla libreria mancante ->
   `Add File...` -> selezionare `ORCAD_LABORATORIES/workspace/libraries/symbols/FENCING_LIB.OLB`.

3. In **OrCAD X PCB Editor**: `File > New > Footprint` poi
   `Edit > Preferences > Libraries > Directories & Paths`: aggiungere come prima voce
   `.../ORCAD_LABORATORIES/workspace/libraries/footprints` sia ai `psmpath Items` (`.PSM`)
   sia ai `padpath Items` (`.PAD`).

4. Per usare l'automazione Tcl: copiare `ORCAD_LABORATORIES/tools/capFenceBridgeInit.tcl` in
   `C:\Cadence\OrCADX_26.1\tools\capture\tclscripts\capAutoLoad\`, riavviare Capture e
   verificare con `python _tools\capture_client.py --status`.

5. **Cosa resta (Step 5 e 6):**
   - Step 5: disegnare le 4 pagine dello schematico in Capture (`01_POWER`, `02_PIEZO_AFE`,
     `03_MCU_BLE`, `04_UI_DRIVERS`) usando `FENCING_LIB.OLB`, con net alias espliciti,
     off-page connector, power pin, test point, note; poi Annotate, Cross Reference,
     Live BOM (campo `Manufacturer Part Number`), DRC. Dettagli in `progress.md` e
     `components.md`. Attenzione a: `R_ISO = 1 kOhm` in serie all'uscita dell'OPA333
     (trovata in PSpice), 2 condensatori da 10 pF sul quarzo 32,768 kHz, nessun
     condensatore sul quarzo 24 MHz (load cap interne al CC2640), 2x100 pF in ingresso
     (niente 10 nF differenziale), R_BIAS 100 kOhm, R_LED 100 Ohm.
   - Step 6: creare in Presto i footprint obbligatori: `sot23-5_dbv` (MAX1555, TPS7A02,
     OPA333), `ina333_wson8` (+ stencil), `molex_1051640001`, `evq_p7c01p`,
     `cc2640_rhb32`, `xtal_2012`, passivi 0603 (`smdres`/`smdcap` dei lab), via.
     Poi `PCB Footprint` su ogni istanza, `Create Netlist` e zip da mandare a chi fa il PCB.
   - Dettagli, valori e decisioni: `CALCOLI.md`, `DESIGN_DECISIONS.md`, `components.md`.

