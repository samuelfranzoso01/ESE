Per completare le **Parti 1–4** e consegnare ai tuoi colleghi un progetto pulito e pronto per lo sbroglio (Parte 5), ti serve principalmente la suite Cadence (l'unica accettata dal corso, pena il rifiuto automatico del progetto) affiancata a pochi strumenti di supporto.

## Software e file necessari

* **Cadence OrCAD X 23.1** (licenza gratuita studenti PoliTo): userai **Capture CIS** (schematico, librerie simboli, Live BOM, DRC, Netlist), **PSpice AD** (simulazione integrata in Capture) e **OrCAD X Presto** (Padstack Editor e creazione Footprint/3D).


* **Materiali dal portale del corso:** il progetto `BLE_TH_Sensor` (riferimento per CC2640R2F/RF, tenendo presente che contiene errori da correggere) e gli esempi dei lab come `ina333_stencil.fsm` e `SOT23-5.stp`.


* **VSCode + Cline (DeepSeek) + Python:** per automatizzare i calcoli di dimensionamento, verificare il budget energetico e generare tabelle pinout CSV da importare in Capture.
* **Microsoft Excel** (o equivalente): per aprire e controllare la BOM esportata da Capture.


* **Account/accesso web:** datasheet ufficiali dei componenti, distributori (Mouser/DigiKey) per verificare MPN e prezzi, più connessione attiva in Capture per usare SamacSys/Ultra Librarian/SnapMagic e Live BOM.



---

## Parte 1: Setup Workspace e igiene dei file

1. Crea la cartella `C:\ORCAD_LABORATORIES` evitando **qualsiasi spazio o carattere speciale** (`? " @ ! ( ) ~ & = % > * # [ ] <`) in percorsi, nomi file, librerie e net.
2. Apri **OrCAD Capture CIS** → `Options -> Extended Preferences -> Cloud`: imposta `Workspace` su `C:\ORCAD_LABORATORIES`, clicca Apply/OK, **chiudi e riapri Capture** (creerà le sottocartelle `workspace\libraries\symbols`, `footprints`, `projects`).
3. Vai in `Options -> Design Template -> Title Block`: imposta **`TitleBlock3`**, inserisci titolo (`FencingHitDetector`), Politecnico di Torino, indirizzo, nomi del team e Revision `1`.
4. Vai in `Options -> Preferences -> Miscellaneous` e verifica che sia spuntato **`Automatically reference placed parts`**.
5. Crea il progetto (`File -> New -> Project`): nome `FencingHitDetector`, spunta **`Enable PSpice Simulation`**, crea un *blank project*, poi fai tasto destro sul `.dsn` nel Project Manager → **`Add to Workspace`**; chiudi e riapri il `.opj` direttamente dalla cartella `workspace\projects`.
6. Crea la tua libreria locale: seleziona il `.dsn` → `File -> New -> Library`, poi tasto destro sulla libreria → `Save As` in `workspace\libraries\symbols\FENCING_LIB.olb`.
7. Apri **OrCAD X Presto** → `Edit -> Preferences -> Library -> Directories & Paths`: imposta `...\workspace\libraries\footprints` come **prima voce** sia per `.PSM` sia per `.PAD`, e crea la cartella `...\workspace\libraries\STEP` per i modelli 3D.
8. A fine di ogni sessione di lavoro, zippa l'intero workspace con formato `YYYY_MM_DD_01_workspace.zip` e fai backup su cloud/chiavetta.



---

## Parte 2: Dimensionamento circuitale e simulazione

Qui conviene usare **Cline + DeepSeek** per scrivere uno script Python di dimensionamento e poi validare il circuito in **PSpice**:

1. **Raccolta datasheet e congelamento componenti:** scarica i datasheet aggiornati di `Murata 7BB-27-4L0` (piezo), `BAV99`, diodo ESD, `INA333`, `TI CC2640R2FRHB` (VQFN-32), `Molex 105164-0001`, `MAX1555`, `TPS7A02` (LDO 3.3 V), `Panasonic EVQ-P7C01P`, buzzer 3 V, N-MOSFET/P-MOSFET e LED.
2. **Correzione dei 4 punti critici della bozza** (fatti aiutare da Cline per i conti):
* Aggiungi un **op-amp rail-to-rail low-power** (es. `MCP6001` o `OPA333`) come buffer unitario per generare `Vref = 1.65 V` a bassa impedenza verso il pin `REF` dell'INA333.
* Dimensiona $R_G$ dell'INA333 ($G = 1 + 100\text{ k}\Omega / R_G \Rightarrow R_G = 100\text{ k}\Omega$ per $G = 2$) e il filtro passa-basso RC a $f_c \approx 2\text{ kHz}$ + resistenze di bias/bleed da $1\text{ M}\Omega$.
* Sostituisci il semplice Zener da 3.6 V (che perde troppa corrente a 3.3 V) con un TVS/clamp a bassissimo leakage o uno shunt dedicato, e usa un **P-MOSFET high-side** pilotato da N-MOSFET per il partitore di misura batteria (`VBAT` fino a 4.2 V).
* Verifica la rete RF/balun e i quarzi (24 MHz + 32.768 kHz) dal datasheet del CC2640R2F e dal progetto `BLE_TH_Sensor`.


3. **Simulazione in PSpice (dentro Capture):** crea un piccolo schematico di simulazione del front-end piezo (generatore impulsivo da ±30 V / ±50 V in serie a 20 nF → 10 kΩ → clamp BAV99 → filtro RC → stadio amplificatore) e lancia un'analisi *Transient* per verificare che i picchi siano clampati dentro `0 – 3.3 V` e il segnale utile resti in `0.1 – 3.2 V` senza saturare. Salva i grafici: ti serviranno direttamente nel Report.



---

## Parte 3: Schematico multi-pagina, BOM e DRC (OrCAD Capture CIS)

1. **Organizza lo schematico in 4 pagine:** rinomina `SCHEMATIC1` in `FENCING_HIT_DETECTOR` e crea le pagine `01_POWER`, `02_PIEZO_AFE`, `03_MCU_BLE`, `04_UI_DRIVERS` (così i Title Block si aggiornano da soli).
2. **Inserisci i componenti:**
* Usa **`Place Component (M)`** cercando per **MPN esatto** su Ultra Librarian / SamacSys / SnapMagic (preferisci sempre le parti che hanno già simbolo + footprint + 3D). Controlla ogni pinout confrontandolo col datasheet.
* Per i componenti mancanti o custom (es. `CC2640R2FRHB` o `MAX1555`), creali nella tua libreria `FENCING_LIB.olb`: usa **`New Part`** per i piccoli integrati e **`New Part From Spreadsheet`** per il microcontrollore (puoi far estrarre la tabella pinout a **Cline** dal datasheet, ma ricontrolla ogni singolo pin a mano). Usa *Homogeneous* per package con unità identiche e *Power* per i pin di alimentazione (*Bidirectional* se hai dubbi).


3. **Cabla e documenta come vuole il prof:**
* Collega i fogli con **Off-Page Connectors** e **Power Pins** (`3V3`, `3V3_ANA`, `VBAT`, `GND`).
* Assegna un **Net Alias (`N`) esplicito a OGNI net** (non lasciare nomi automatici tipo `N00520`).
* Inserisci tutti i **Test Point** previsti (`VBAT`, `3V3`, `GND`, `TP_PIEZO`, `TP_CLAMP`, `TP_ADC`, `TP_VREF`, `LED_DRV`, `BUZ_DRV`) e aggiungi **note di testo** sullo schematico (formule, vincoli di layout per RF e front-end analogico).


4. **Esegui i 4 comandi obbligatori in Capture:**
* **Annotate** (`Tools -> Annotate`): *Update entire design* + *Unconditional reference update* + *Update Occurrences*.
* **Cross Reference** (`Tools -> Cross References`): *Entire design* + *Use Occurrences*.
* **Live BOM** (`Tools -> Live BOM`): associa un **MPN reale** a tutti i componenti (0 *Unmatched*, tutti *Active/Low Risk*). Poi esporta in Excel con `Tools -> Bill of Materials` includendo `{Manufacturer Part Number}` nella property string.
* **Capture DRC** (`PCB -> Design Rule Checks`): *Online DRC = On*, *Run on Design*, *Occurrences*. Risolvi tutti gli errori elettrici (gli errori di *PCB Footprint missing* li chiuderai al termine della Parte 4).





---

## Parte 4: Padstack, Footprint e Netlist (OrCAD X Presto)

Per i componenti presi da `Place Component` verifica solo che footprint e padstack rispettino il datasheet. Per tutti quelli custom (`INA333`, `MAX1555`, `Molex 105164-0001`, `EVQ-P7C01P`, `CC2640R2FRHB`, passivi `0603` e vias) procedi così:

1. **Imposta Presto:** `File -> New -> Footprint`, seleziona subito **mm** come unità nelle proprietà e griglia `.500/2.50 mm` (scendi a `100/250 µm` per sagome piccole).
2. **Crea i Padstack (`.pad`) con il Padstack Editor:**
* Clic destro su *Add Pin* → **`Padstack Editor`** (evita *Add Pad Wizard*, che ha bug noti e può perdere i fori di drill).
* Imposta `mm` con 4 decimali e prendi le dimensioni **massime** del land pattern dal datasheet (occhio a `1 mil = 0.025 mm`).
* Configura **`Design Layers`** (`Begin Layer` in rame; per SMD niente `End Layer`) e **`Mask Layers`**: `SOLDERMASK_TOP` più grande del pad (+0.05 / +0.1 mm), `PASTEMASK_TOP` più piccolo del pad (o diviso in griglia tramite *Flash Symbol* `.fsm` sui thermal pad di `INA333` e `CC2640R2F`), `FILMMASK_TOP` uguale al `Begin Layer`.
* Crea anche il via standard `via_drill_0d4_pad_0d8_tented` (foro 0.4 mm, pad 0.8 mm) e salva tutti i `.pad` in `workspace\libraries\footprints` con nomi verbosi (es. `smd_rectangle_0d55_1d3.pad`).


3. **Crea ogni Footprint (`.dra` / `.psm`):**
* Disegna il rettangolo (unfilled) del corpo nominale centrato in `(0,0)` su **`Assembly_Top`** e poi su **`Silkscreen_Top`**.
* Aggiungi i padstack con *Add Pin using Search* alle coordinate esatte del datasheet (per file di pin usa *Add Mode: Array* passando temporaneamente a `µm`).
* Aggiungi un cerchio pieno (`D ≈ 0.6 mm`) su `Silkscreen_Top` fuori dal corpo per il **Pin 1** e inserisci il **RefDes** (`U*`, `R*`, `C*`, `J*`) sia su *Silkscreen* sia su *Assembly*.
* Associa il modello **3D `.step`** da `workspace\libraries\STEP` e allinealo in vista 3D.
* Esegui sempre **`Help -> Diagnostics -> DB Check`** (spunta *Update all DRC* e *Check shape outlines*), controlla zero errori nel *Session Log* e salva in `workspace\libraries\footprints`.


4. **Chiusura e passaggio ai colleghi:**
* Torna in **Capture CIS**, apri `Edit Object Properties` sul `.dsn` e verifica che ogni istanza abbia il campo **`PCB Footprint`** compilato col nome esatto del footprint creato/scaricato.
* Riesegui **`Capture DRC`** (ora deve dare **0 errori**) e infine **`Tools -> Create Netlist`** (genera la cartella `allegro` senza errori).
* Zippa il workspace e invialo ai tuoi colleghi: potranno fare `PCB -> New Layout` e iniziare subito il layout della Parte 5 [cite: 80, 146, 155, 157, 159, 163, 167, 169, 175, 176, 177, 186, 187, 200, 201, 202, 213, 216, 217, 218, 221, 222, 234, 247, 250, 251, 256, 262, 263, 270, 271, 274, 275, 277, 279, 280, 282, 283, 286, 314, 315, 316, 317].