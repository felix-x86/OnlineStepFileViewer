# STEP Viewer

Viewer STEP completamente lato client, pensato per aprire velocemente file CAD nel browser senza installare applicazioni desktop o inviare i modelli a servizi esterni.

![Anteprima di STEP Viewer](docs/screenshot.png)

## Funzionalita

- Importa file **`.step`** e `.stp` tramite selezione dal disco oppure trascinamento nella finestra.
- Supporta modelli STEP ISO 10303-21 B-Rep, inclusi gli schemi AP203, AP214 e AP242 ricostruibili.
- Ricostruisce superfici piane, cilindriche, coniche, sferiche, toroidali, di estrusione, di rivoluzione e B-spline.
- Renderizza il modello con **WebGL** e dispone di un fallback raster CPU quando WebGL non e disponibile.
- Permette rotazione, pan, zoom, doppio clic per adattare la vista e sei viste ortogonali predefinite.
- Disponibili tre stili di visualizzazione:
  - ombreggiato con spigoli;
  - ombreggiato;
  - solo spigoli.
- Include proiezione ortogonale e prospettica.
- Offre pannello delle parti con selezione, visibilita, isolamento e zoom sulla singola parte.
- Fornisce sezione 3D lungo gli assi X, Y o Z con posizione e direzione regolabili.
- Permette misure tra vertici, centri, spigoli e punti superficiali.
- Propone piu temi grafici, configurazione del mouse e asse verticale Z/Y.
- Mantiene preferenze e tema in `localStorage`.
- Elabora i file con un Web Worker, mantenendo la risposta dell'interfaccia durante la triangolazione.

## Avvio

Non sono necessari installazione, pacchetti npm, build o servizi backend.

Apri direttamente `index.html` in un browser moderno oppure avvia il repository con un server HTTP locale:

```bash
python3 -m http.server 4173
```

Quindi visita `http://localhost:4173`.

Per usare il progetto su GitHub Pages, pubblica il branch principale come Pages source: l'applicazione e pronta senza passaggi di build.

## Uso

1. Seleziona **Apri...** oppure trascina un file `.step`/`.stp` nell'area 3D.
2. Usa il pulsante **Adatta** per riempire il modello nella finestra.
3. Seleziona una parte dal pannello a destra per isolarne l'ingombro o modificarne la visibilita.
4. Usa **Misura** per scegliere due punti e leggere distanza e delta sugli assi.
5. Usa **Sezione** per scegliere l'asse e spostare il piano di taglio.

I file vengono letti e elaborati nel browser. Non vengono caricati su un server.

## Controlli

| Azione | Controllo |
| --- | --- |
| Ruota | Tastiera: 1-6 per le viste, `0` per isometrica |
| Adatta | `F` o doppio clic |
| Cambia stile | `W` |
| Proiezione ortogonale/prospettica | `O` |
| Misura | `M` |
| Piano di sezione | `S` |
| Pannello parti | `P` |
| Tema | `T` |
| Nascondi parte selezionata | `H` |
| Isola parte selezionata | `I` |
| Mostra tutto | `A` |
| Pan | Frecce oppure configurazione mouse |
| Zoom | Rotellina oppure `+` / `-` |
| Menu sulla parte | Clic destro |
| Annulla | `Esc` |

Le modalita mouse possono essere configurate dal pannello impostazioni:

- **Standard:** sinistro ruota, centrale/destro pan;
- **SolidWorks:** centrale ruota, Ctrl+centrale pan;
- **Fusion:** centrale pan, Shift+centrale ruota.

Su touch, un dito ruota la vista mentre due dita permettono zoom e pan.

## Architettura

Il progetto contiene una sola pagina `index.html` e non usa librerie esterne:

- il parser legge il formato STEP ISO 10303-21 / Part 21;
- il contesto geometrico interpreta i riferimenti di unita, placements, curve e superfici;
- il tessellatore converte le superfici e i contorni B-Rep in mesh triangolari;
- un Web Worker esegue parsing e triangolazione per evitare il blocco dell'interfaccia;
- il renderer usa WebGL con buffer non indicizzati, compatibili anche con file con piu di 65.535 vertici;
- una pipeline Canvas 2D con z-buffer costituisce il fallback senza WebGL;
- l'interfaccia gestisce camera, selezione, misure, sezioni, temi e preferenze.

## Compatibilita

Serve un browser moderno con supporto a:

- `Web Workers`;
- `Canvas`;
- `WebGL` o, in alternativa, Canvas 2D;
- `ResizeObserver`;
- `localStorage`.

I modelli STEP sono limitati dalla geometria effettivamente supportata dal parser e dal tessellatore. Superfici gia tessellate o prodotti non ricostruibili possono essere segnalati con un errore nell'importazione o con facce omesse nel riepilogo del modello.

## Struttura

```text
.
├── index.html        Applicazione completa, parser, triangolatore e renderer
├── docs/
│   └── screenshot.png Anteprima interfaccia
└── README.md
```

## Licenza

Nessun file di licenza e presente nel repository al momento. Aggiungere una licenza prima della distribuzione o del riuso esterno.
