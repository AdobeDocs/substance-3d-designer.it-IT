---
title: Versione 16.1
description: Consulta le note sulla versione per Substance 3D Designer versione 16.1 per informazioni sulle nuove funzioni, i miglioramenti e le correzioni di bug.
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '1737'
ht-degree: 0%
---

# Versione 16.1

Questa versione 16.1 introduce un nuovissimo design grafico per una migliore leggibilità, un’esportazione nativa di MaterialX per utilizzare i materiali in qualsiasi pipeline compatibile e l’importazione di file Illustrator per riutilizzare la grafica vettoriale direttamente nei grafici. Vengono inoltre introdotte nuove opzioni di ridimensionamento per le bitmap.

*Data di pubblicazione: 8 dicembre 2026*

<img src="./version-16-1.resources/version-16-1-banner.png" alt="Banner per Substance 3D Designer versione 16.1" style="margin-top: 32px; margin-bottom: 32px">


## Nuovo ideogramma

Il grafico è alla base di ogni flusso di lavoro di Designer e ha dato un nuovo aspetto.

Nodi, connettori e colori sono stati riprogettati per rendere **più leggibili** i grafici, sia che tu sia un utente esperto che navighi su grafici di grandi dimensioni o che inizi a usare Designer. I materiali da costruzione non si sono mai sentiti così bene.

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-graph-before-after.png" alt="Progettazione di grafici in Designer 16.0 e 16.1" />

### Un look moderno

* **I nodi** ora presentano angoli arrotondati, bordi più sottili e titoli più chiari.
* **I connettori** sono stati riprogettati, inclusi i connettori compressi, raggruppati e &quot;aggiungi input&quot;.
* **Gli stati di selezione e passaggio del mouse** sono stati rielaborati in modo da sapere sempre con cosa si interagisce.
* **I nodi disabilitati, ancorati e vuoti** hanno un aspetto dedicato da identificare immediatamente.
* Una **tavolozza di colori aggiornata** ti aiuta a distinguere rapidamente i tipi di nodo e i colori dello stato degli elementi rimangono completamente visibili quando vengono ingranditi.

Il nuovo design si applica a tutti i tipi di grafici: grafici a Substance, grafici a funzioni e grafici FX-Map.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-substance.png" alt="Nuovo design per la Substance di grafici" /><br><i>Substance grafico</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-function.png" alt="Nuovo design per grafici a funzioni" /><br><i>Grafico delle funzioni</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-fxmap.png" alt="Nuovo design per grafici FX-Map" /><br><i>Grafico FX-Map</i>
        </td>
    </tr>
</table>

### Interazioni più fluide

Anche la ricerca è stata rielaborata: la [barra di ricerca](../../interface/the-graph-view/node-finder/node-finder.md) ora è **sempre a portata di mano** nell&#39;angolo superiore destro del grafico e la ricerca fuzzy restituisce risultati più pertinenti.
Alcuni miglioramenti a livello di qualità di vita velocizzano inoltre l’editing quotidiano dei grafici:

* I nodi aggiunti con le scelte rapide vengono ora creati **nella posizione del cursore**.
* Gli elementi vengono evidenziati al passaggio del mouse e i nodi con passaggio del mouse vengono visualizzati sopra i nodi sovrapposti.
* L&#39;inquadratura con la chiave `F` ignora le connessioni selezionate e si concentra sui nodi selezionati.
* È possibile creare nuovi fotogrammi con un **colore casuale**.
* Tenete premuto `Alt` quando disegnate un riquadro di selezione per escludere fotogrammi dalla selezione.
* L&#39;opzione **Visualizza nomi connettore** è ora disponibile nei grafici FX-Map.


## Esportazione MaterialX

[MaterialX](https://materialx.org/) è uno standard aperto per la rappresentazione di materiale avanzato e contenuti per lo sviluppo del look, ampiamente supportato su DCC, motori di gioco e moduli di rendering e portabile tramite USD.

Seguendo il [supporto OpenPBR introdotto in Designer 16.0](../version-16-0/version-16-0.md#openpbr-support), ora puoi **esportare i tuoi grafici Substance come materiali MaterialX**. Crea il tuo materiale una volta in Designer, quindi portalo in qualsiasi pipeline di MaterialX in pochi clic.

<img style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-materialx-render.png" alt="Materiali esportati da Designer come MaterialX e sottoposti a rendering in altre applicazioni" />

### Esportazione di un grafico come MaterialX

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="50%" style="border: 0">
            <p>Fate clic con il pulsante destro del mouse su un grafico a Substance in Esplora risorse e selezionate <b>Esporta come materialeX</b> oppure aprite la nuova <a href="../../compositing-graphs/export-materialx/export-materialx.md">scheda MaterialeX</a> nella finestra "Esporta output".</p>
            <p>Designer genera un file <code>.mtlx</code> insieme a tutte le texture del grafico:</p>
            <ul>
                <li>Scegliere una <b>cartella dedicata</b> per le mappe texture.</li>
                <li>Gli output vengono <b>verificati rispetto al modello di materiale</b> del grafico in modo che il materiale esportato sia valido.</li>
                <li><b>Spostamento</b> supportato.</li>
            </ul>
        </td>
        <td width="50%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-export-tab.png" alt="Esportare come MaterialX nel menu di scelta rapida di Esplora risorse" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Per fare spazio alla nuova scheda, le schede esistenti della finestra Esporta output sono state rinominate: **Dal grafico** è ora **Texture** e **Batch** è ora **texture batch**.

<img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-comp.png" alt="Materiali esportati da Designer come MaterialX e sottoposti a rendering in altre applicazioni" />
<i>Materiale di OpenPBR sottoposto a rendering in Designer, esportato come file .matx e quindi sottoposto a rendering in Autodesk Maya con Arnold.</i>


## Importazione di file Illustrator

Porta la tua grafica vettoriale direttamente in Designer. I file Adobe Illustrator (`.ai`) ora possono essere [utilizzati come risorse bitmap](../../resources/ai-artboard-resource/ai-artboard-resource.md), proprio come i [documenti Photoshop](../../resources/psd-resource/psd-resource.md).

Loghi, decalcomanie, etichette, pattern... Continua a progettare in Illustrator e riutilizza la grafica come punto di partenza per infinite varianti del materiale.

### Collegamento dei file Illustrator

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p><a href="../../resources/importing-linking-and-new/importing-linking-and-new-resources.md#linked-resources">Collega</a> un file <code>.ai</code> tramite <b>Collega &gt; file Illustrator</b> in Esplora risorse oppure trascinalo in Esplora risorse o nel grafico.</p>
            <p>Se il file contiene diverse tavole da disegno, la finestra di dialogo <b>Seleziona immagini</b> consente di scegliere quelle desiderate. Ogni tavola da disegno diventa una risorsa propria, nidificata sotto il relativo file <code>.ai</code> in Esplora risorse, allo stesso modo in cui sono ora presenti i livelli dei documenti di Photoshop.</p>
            <p>L'opzione <b>Mostra livelli nei documenti Photoshop</b> nella sezione "Libreria" delle impostazioni del progetto <a href="../../interface/preferences-window/project-settings/project-settings.md"></a> ora si applica anche alle tavole da disegno di Illustrator.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-illustrator-explorer.png" alt="Tavole da disegno di Illustrator in Esplora risorse" />
        </td>
    </tr>
</table>

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-illustrator-select-artboards.png" alt="Finestra di dialogo Seleziona immagini che elenca le tavole da disegno di un file Illustrator" />

### Utilizzo delle tavole da disegno nei grafici

Le tavole da disegno vengono rasterizzate nei nodi Bitmap, che vengono creati con la **risoluzione nativa** della tavola da disegno ed eseguono il rendering utilizzando il **formato del nodo**. In combinazione con le nuove [opzioni di ridimensionamento bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md#parameters), la grafica viene posizionata esattamente nel modo desiderato.

Poiché il file `.ai` è collegato, le modifiche salvate in Illustrator vengono **ricaricate automaticamente** in Designer, in modo che sia possibile continuare a ripetere l&#39;iterazione sulla grafica senza reimportarla. Lo stesso vale per i livelli dei documenti di Photoshop.

>[!NOTE]
>
>L’importazione di file Illustrator è disponibile solo su Windows e macOS.


## Opzioni di ridimensionamento bitmap

Le bitmap raramente corrispondono alle dimensioni del grafico. Il nodo [Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) ora offre il controllo completo sul modo in cui una bitmap viene inserita nel suo output, in modo che loghi, decalcomanie e altre immagini non quadrate mantengano le loro proporzioni.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-stretch.png" alt="Nodo bitmap: Allungamento modalità di ridimensionamento" /><br><i>Allungamento</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-keep-aspect-ratio.png" alt="Nodo bitmap: modalità di ridimensionamento Mantieni proporzioni" /><br><i>Mantieni proporzioni</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-no-resize.png" alt="Nodo bitmap: nessuna modalità di ridimensionamento" /><br><i>Nessun ridimensionamento</i>
        </td>
    </tr>
</table>
<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>Sul nodo Bitmap sono disponibili nuovi parametri:</p>
            <ul>
                <li>La <b>modalità Ridimensionamento</b> controlla il modo in cui la bitmap viene ridimensionata nell'output: <i>Allungamento</i> riempie interamente l'output (comportamento precedente e impostazione predefinita), <i>Mantieni proporzioni</i> ridimensiona la bitmap mantenendone le proporzioni e <i>Nessun ridimensionamento</i> mantiene la bitmap alle dimensioni originali.</li>
                <li><b>Alignment</b> posiziona la bitmap nel <i>centro</i> o nell'angolo <i>in alto a sinistra</i> dell'output quando non la riempie.</li>
                <li><b>Il colore di riempimento</b> riempie lo spazio vuoto attorno alla bitmap.</li>
            </ul>
            <p>Il parametro del metodo <b>Resize</b> consente comunque di scegliere tra il filtro <i>Arrotonda</i> e il filtro <i>Più vicina</i> ed è disabilitato quando non si verifica alcun ridimensionamento.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-fabric.png" alt="Tessuti" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>I nodi bitmap creati dai livelli di Photoshop e dalle tavole da disegno di Illustrator ora utilizzano la potenza di due risoluzioni che corrispondono alla risoluzione nativa del livello o della tavola da disegno, come già avviene per le altre bitmap.


## Altre modifiche

### Modifica grafica vettoriale

Gli [strumenti di modifica vettoriale](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md) delle risorse SVG sono stati migliorati con generatori di forme e tracciati migliorati, nuovi comportamenti della penna di costruzione, modificatori di forme e tracciati perfezionati e supporto completo per bloccare le proporzioni delle forme.

### Icone del grafico

Le icone dei grafici vengono ora generate con i nostri nuovi [moduli di rendering 3D](../../interface/3d-view/3d-renderers/3d-renderers.md) interni per anteprime più precise e passando il cursore del mouse sull’icona nelle Proprietà viene visualizzata un’anteprima più grande.


## Note sulla versione

### 16.1.0

*(Rilasciato L&#39;8 Dicembre 2026)*

### Aggiunto

* [vista 3D] Tenete la scena sotto il cursore del mouse durante il panning della fotocamera
* [vista 3D] Carica i file di scena con materiali di OpenPBR invece di ASM
* [vista 3D] Rinominare &quot;Pathtracer GPU&quot; in &quot;Tracciatore percorso GPU&quot;
* [Bitmap] Aggiungi opzioni di ridimensionamento al nodo Bitmap (metodo di ridimensionamento, allineamento, colore di riempimento)
* [Bitmap] Aggiornamento delle descrizioni dei parametri dei nodi bitmap
* [Engine] Aggiornamento alla versione 9.7.0
* [Esporta] Esporta grafici Substance come MaterialX
* [Esporta] Nascondi casella combinata spazio colore
* [Esporta] Rinomina la scheda &quot;Batch&quot; in &quot;texture batch&quot;
* [Esporta] Rinomina la scheda &quot;Dal grafico&quot; in &quot;Texture&quot;
* [Grafico] Modernizza l&#39;aspetto e le interazioni dei grafici
* [Grafico] Aggiornare l&#39;aspetto del grafico Substance
* [Grafico] Aggiorna l&#39;aspetto del grafico delle funzioni
* [Grafico] Aggiornare l&#39;aspetto grafico FX-Map
* [Grafico] Aggiungere nodi nella posizione del cursore quando si utilizzano le scelte rapide
* [Grafico] Consenti di utilizzare un colore casuale (tonalità) durante la creazione di fotogrammi
* [Grafico] Visualizza il colore dello stato completo degli elementi quando è ingrandito
* [Grafico] Visualizza i nodi posizionati al passaggio del mouse sugli altri
* [Grafico] Non includere fotogrammi nelle caselle di selezione tenendo premuto Alt
* [Grafico] Evidenzia elementi al passaggio del mouse
* [Grafico] Ignora le connessioni selezionate durante l&#39;inquadratura degli oggetti con il tasto &quot;F&quot;
* [Grafico] Barra di ricerca sempre visibile in alto a destra
* [Grafico] Abilita l’opzione per visualizzare le informazioni del grafico &quot;Nomi dei connettori&quot; per i grafici FX-Map
* [Import] Importare file .ai di Illustrator e rasterizzare le tavole da disegno nei nodi Bitmap
* [Importa] Usa il formato del nodo durante il rendering di una tavola da disegno di Illustrator
* [Import] Rendete coerenti le risorse bitmap di collegamento nell&#39;interfaccia utente
* [Importazione] Estende l’impostazione &quot;Mostra livelli nei documenti Photoshop&quot; alle tavole da disegno di Illustrator
* [Importa] Miglioramento del layout di Esplora risorse per le risorse principali/secondarie (livelli di Photoshop, tavole da disegno di Illustrator)
* [Importa] Ricarica automaticamente la tavola da disegno di Illustrator e le risorse dei livelli di Photoshop quando il file sorgente cambia
* [Parametri] Consenti pulsanti affiancati per i parametri enum
* [Player] Risorse di supporto per Illustrator
* [Proprietà] Aggiungi descrizione all&#39;icona del grafico per un&#39;anteprima più grande
* [Proprietà] Genera icone di grafici con il nuovo modulo di rendering vista 3D
* [Properties] Rinominare l&#39;attributo Spazio colore &#39;NormalXYZ&#39; in &#39;DirectX/OpenGL&#39;
* [Cerca] Rendi gli strumenti di ricerca sempre visibili nel grafico
* [SVG] Feedback sul cursore per il gizmo della trasformazione
* [SVG] Generatore di percorsi avanzato
* [SVG] Generatore di forme avanzato
* [SVG] Supporto completo per il blocco delle proporzioni delle forme
* [ThirdParty] Aggiornamento a Qt 6.8.9
* [Esportazione USD] Utilizza l’origine delle texture per denominare le texture esportate anziché un nome generico

### Correzioni

* [vista 2D] L&#39;opzione &quot;Mantieni zoom&quot; non è ripristinata correttamente
* [vista 2D] Arresto anomalo durante il cambio di UDIM per un set di bitmap non disponibile
* [vista 3D] I valori di &quot;Migliora livello&quot; di 0 e 1 producono risultati identici
* [vista 3D] Arresto anomalo alla chiusura di Designer
* [vista 3D] Le scene GLB/GLTF esportate sono interrotte
* [vista 3D] Le risorse create da &quot;Crea risorsa 3D dalla scena corrente&quot; non vengono inserite in &quot;&lt;pkg>/Resources&quot;
* [vista 3D] La finestra della vista viene disegnata con il Garbage di memoria durante l&#39;inizializzazione in un caso specifico
* [Accessibilità] Messaggio di stato non annunciato automaticamente nella finestra di dialogo Esporta output (solo Windows)
* [Accessibilità] Al pulsante del menu accanto a &quot;Pattern&quot; manca un&#39;etichetta nella finestra di dialogo Esporta output (solo Windows)
* [Content] Height Extrude: tipo di editor del parametro &#39;Normal format&#39; errato
* [Arresto anomalo] arresto anomalo di avvio durante l’importazione di moduli predefiniti Python (solo Windows)
* [Engine] Nodo Fusione: la maschera HDR è bloccata sui motori GPU con area di ritaglio modificata
* [Explorer] &#39;New &lt;resource>&#39; crea la risorsa in &#39;Resources&#39; indipendentemente dalla cartella selezionata
* [Export] La finestra di dialogo &quot;Esporta output&quot; visualizza il messaggio &quot;Caricamento non riuscito&quot; quando viene aperta
* [Grafico] Risultato errato sul nodo bitmap con potenza di due risorse quando il metodo di ridimensionamento è &#39;Più vicino&#39;
* [Grafico] L’annullamento della ridenominazione potrebbe attivare la finestra di dialogo aggiorna tracciato sull’istanza fantasma
* [I/O] Nessuna miniatura per i file .webp e .surface nella finestra di dialogo &#39;Seleziona immagini&#39;
* [Importazione] Le miniature non sono centrate nella finestra di dialogo &quot;Seleziona immagini&quot; (solo macOS)
* [Library] arresto anomalo casuale durante il calcolo delle miniature dei grafici
* [PSD] I file con estensione .PSD (maiuscolo) non vengono importati come file .psd
* [Risorse] Il collegamento di un pacchetto come risorsa collega anche il contenuto
* [Cerca] Risolvere i problemi di ricerca fuzzy
* [SVG] L&#39;anteprima del disegno di forme e tracciati ignora i colori di riempimento e traccia correnti
* [UI] La finestra di dialogo &quot;Gestione plug-in&quot; non contiene la barra del titolo e non può essere spostata (solo macOS)
* [UI] I tasti curva sono bloccati durante la modifica nel contesto
