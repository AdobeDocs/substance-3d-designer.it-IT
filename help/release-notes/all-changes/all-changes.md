---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/release-notes/all-changes.html"
breadcrumb-title: ""
description: Esamina tutte le modifiche e gli aggiornamenti nelle versioni di Substance 3D Designer per tenere traccia dell’evoluzione e dei miglioramenti delle funzionalità.
helpx_creative_field: ""
helpx_description: Designer > Release Notes > All changes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Tutte le modifiche
user-guide-description: ""
user-guide-title: ""
source-git-commit: e66ca92ae60f76c6ac4991a1af1407e73a692a2c
workflow-type: tm+mt
source-wordcount: '33027'
ht-degree: 0%
---

# Tutte le modifiche

## Versione 16

### 16.1.2

*(Versione 18 Dicembre 2026)*

**Corretto:**

* [Grafico] Il tipo di grafico e gli attributi del Modello di materiale non vengono salvati correttamente se modificati in Proprietà
* [Grafico] Frequenza dei fotogrammi ridotta durante il panning o lo zoom nei grafici a funzioni con circa 50 o più nodi visibili

### 16.1.1

*(Versione 15 Dicembre 2026)*

**Aggiunto:**

* [Engine] Aggiorna Substance Engine alla versione 9.8.0
* [Export]&#x200B;[MaterialX] Appiattisci la struttura del grafico esportato per semplificare la modifica nelle applicazioni di terze parti

**Corretto:**

* [vista 3D]&#x200B;[MacOS] Perdita di memoria durante l&#39;aggiornamento della texture con il rasterizzatore o il tracciatore del percorso GPU
* L&#39;output della scala Height [Export]&#x200B;[MaterialX] non è presente nel grafico dello spostamento esportato
* I nodi di Mappa normale [Export]&#x200B;[MaterialX] utilizzano un tipo di input errato
* [Libreria] Le tavole da disegno di Illustrator vengono visualizzate solo dopo che il file di origine è stato importato in un pacchetto
* [Library] Le miniature non vengono aggiornate per i nomi di file contenenti determinati caratteri Unicode non canonici
* [Proprietà] Le modifiche consecutive apportate ai parametri enum nelle istanze del grafico non vengono registrate singolarmente nella cronologia di annullamento
* [Resources] Impossibile importare file Photoshop con caratteri speciali nei nomi dei file
* [Resources] Impossibile importare file Illustrator con caratteri speciali nei nomi dei file

### 16.1.0

*(Rilasciato L&#39;8 Dicembre 2026)*

**Aggiunto:**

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

**Corretto:**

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


### 16.0.7

*(Rilasciato L&#39;8 Ottobre 2026)*

**Aggiunto:**

* [Engine] Aggiorna il motore di Substance alla versione 9.6.1
* [OpenGL]&#x200B;[OpenPBR] Miglioramento della stabilità numerica del campionamento VNDF e delle ottimizzazioni delle ALU minori

**Corretto:**

* [vista 3D]&#x200B;[USD] Controllo superficiale errato dopo l&#39;override del materiale in una scena USD specifica
* [Content] Morphing vettoriale: la modalità di Affiancamento non è supportata
* [Sicurezza] È stata corretta una vulnerabilità di dereferenziazione del puntatore NULL nell&#39;analisi del file PLY
* [Sicurezza] È stata corretta una vulnerabilità di overflow dello stack nell’analisi dei file FBX.
* [Sicurezza] È stata corretta una vulnerabilità di overflow dello stack nell&#39;analisi dei file SBSAR.
* [Sicurezza] È stata corretta una vulnerabilità di lettura fuori limite nell&#39;analisi dei file SBSAR.
* [Sicurezza] È stata corretta una vulnerabilità di scrittura fuori limite nell&#39;analisi dei file FBX.

### 16.0.6

*(Rilasciato Il 4 Settembre 2026)*

**Corretto:**

* [Stabilità] È stato corretto un arresto anomalo quando si chiudeva l’applicazione durante la compilazione degli shader.
* [Stabilità] È stato corretto un arresto anomalo durante l’esportazione di un’immagine in un percorso contenente caratteri non ASCII.
* [Protezione] È stata corretta una vulnerabilità di lettura fuori limite nell&#39;analisi dei file TGA.
* [Sicurezza] È stata corretta una vulnerabilità di dereferenziazione del puntatore NULL nell&#39;analisi dei file TIFF.
* [Sicurezza] È stata corretta una vulnerabilità di dereferenziazione del puntatore NULL nell&#39;analisi del file TGA.

### 16.0.5

*(Rilasciato Il 26 Agosto 2026)*

**Aggiunto:**

* [vista 3D] È stato aggiunto un pulsante per selezionare il file AOV corrente
* [Content] Rumore di Perlin/Gaussian: parametro scala di sblocco
* [Contenuto] Nascondere le risorse bitmap non necessarie dalla libreria
<!--
* &#91;Legal&#93; To meet generative AI transparency legal requirements, this version is updated to automatically attach Content Credentials to qualifying content created or edited with generative AI tools.  
-->

**Corretto:**

* [vista 3D] Le modifiche alla visibilità ambientale apportate in OpenGL non vengono trasferite ai moduli di rendering Eclair
* [Baker] Il contesto di Eseguo i baking non è stato eliminato dopo l&#39;aggiornamento dei esegue i baking per una risorsa bitmap UDIM eliminata
* [Baker] È stato corretto un arresto anomalo durante l’eliminazione di una risorsa bitmap UDIM durante l’aggiornamento dei relativi esegue i baking.
* [Content] Splatter forma v2: height forma cilindro non corretto
* [Content] Splatter forma v2: la mappa di densità non funziona correttamente quando le dimensioni del nodo superano 4096
* [Content] Splatter forma v2: l&#39;uso dell&#39;SDF &quot;Rock&quot; dietro un If/Else può portare a un ciclo infinito
* [Security] È stata corretta una vulnerabilità di dereferenziazione del puntatore NULL nell&#39;analisi dei file AXF.
* [Sicurezza] È stata corretta una vulnerabilità di dereferenziazione del puntatore NULL nell&#39;analisi del file GLB.
* [Sicurezza] Risolte vulnerabilità di scrittura fuori limite nell&#39;analisi dei file SBSAR
* [Sicurezza] È stata corretta una vulnerabilità di danneggiamento dell&#39;heap nell&#39;analisi dei file DDS.
* [Sicurezza] È stata corretta una vulnerabilità di danneggiamento dell&#39;heap nell&#39;analisi dei file GLB.
* [Sicurezza] È stata corretta una vulnerabilità di danneggiamento dell&#39;heap nell&#39;analisi dei file TGA.
* [Sicurezza] È stata corretta una vulnerabilità di danneggiamento dell&#39;heap nell&#39;analisi dei file TIFF.
* [Sicurezza] È stata corretta una vulnerabilità di danneggiamento dell&#39;heap nell&#39;analisi dei file USDA.
* [Sicurezza] È stata corretta una vulnerabilità di danneggiamento dell&#39;heap nell&#39;analisi dei file WEBP.
* [UI] Hitbox degli elementi nei menu delle caselle di controllo permanenti si estende solo sul testo dell’elemento


### 16.0.4

*(Rilasciato Il 2 Luglio 2026)*

**Aggiunto:**

* [vista 3D] Blocca la risoluzione di rendering a 4096 in X e Y
* [Baker] Aggiorna eseguite i baking-sdk alla versione 3.22.3
* [Engine] Aggiorna il motore di Substance alla versione 9.4.4
* [OpenGL]&#x200B;[OpenPBR] Riduci il disturbo nel lobo specular per elevata rugosità + anisotropia
* [Scene] Mantenere la modalità di interpolazione UV-primaverile

**Corretto:**

* [vista 3D] Esportazione USD: il percorso delle risorse viene memorizzato con un percorso assoluto
* [Baker] Il Eseguo i baking non riesce quando viene annullato il caricamento di una trama poly elevata (Windows)
* [Baker] L’elenco delle scene 3D con poli alti non include risorse con lo stesso identificatore di poli bassi
* [Baker] Spazio normale: una normale WS viene sempre restituita quando è presente una normale di input
* [Contenuto] Normale non corretto durante il ridimensionamento non uniforme del pattern nello splatter forma V2
* [Content] Splatter forma V2: normali neri per le forme &#39;Piano&#39; e &#39;Disco&#39;
* [Content] Splatter forma v2: la prima forma non viene fusa correttamente con lo sfondo
* [Arresto anomalo] arresto anomalo casuale possibilmente collegato al video (descrizioni comandi avanzate)
* [Grafico] Arresto anomalo quando si incolla un nodo copiato da un nuovo grafico con identificatore vuoto
* [PSD] I file PSD vengono caricati troppe volte

### 16.0.3

*(Rilasciato Il 29 Maggio 2026)*

**Corretto:**

* [Arresto anomalo] Correggere una regressione introdotta nella versione 16.0.2 causando un arresto anomalo all’avvio per alcuni utenti

### 16.0.2

*(Rilasciato Il 28 Maggio 2026)*

**Aggiunto:**

* [OpenPBR] Aggiungere il supporto per le costanti Colori di base/AO

**Corretto:**

* [vista 3D] Perdita di VRAM nel Pathtracer GPU quando è attivato lo spostamento
* [vista 3D] Il thread principale rimane occupato quando il vista 3D esiste
* [vista 3D]&#x200B;[OpenPBR] OpenGL: i widget &quot;Spessore&quot; sembrano bloccati ma accettano valori non compresi nell’intervallo consentito
* [Arresto anomalo] Arresto anomalo durante lo spostamento dell&#39;input di riferimento in più posizioni alla volta
* [Arresto anomalo] Arresto anomalo di annullamento dell&#39;ingrandimento di una finestra
* [Arresto anomalo] Arresto anomalo durante la scrittura di TARGA o BMP dal baker
* [Arresto anomalo] arresto anomalo casuale durante la visualizzazione della vista 3D
* [Grafico] Ordine errato dei segnaposti di I/O durante lo spostamento di I/O dopo la modifica degli identificatori
* [Linux]&#x200B;[Export] Le finestre di dialogo &quot;Publish sbsar&quot; e &quot;Invia a&quot; non aggiungono l&#39;estensione del file

### 16.0.1

*(Rilasciato Il 5 Maggio 2026)*

**Aggiunto:**

* [Samples] Aggiungi un campione di materiale dedicato a SDF/Shape Splatter
* [Content] Visualizzatore 3D: Modificare lo stato predefinito
* [Content] Visualizzatore 3D: aggiungi ambiente predefinito
* [Content] Mappatura splatter forma v2: Aggiungi parametro centro proiezione per asse per mappatura triplanare
* [Content] Mappatura splatter forma v2: Aggiungi parametro Affiancamento
* [Content] Splatter forma v2: abilita estrusione forma per impostazione predefinita
* [3DView] Supporto delle GPU Intel Panther Lake in Pathtracer
* [vista 3D] Migliorare la formattazione delle descrizioni a comparsa per lo Spostamento
* [Engine] Aggiornamento a Substance Engine v9.4.3
* [OpenPBR] geometry_tangent: aggiunta del supporto per le costanti
* [Preferenze] Aggiungete un’opzione affinché TGA/BMP scriva il canale alfa se è completamente opaco
* [ThirdParty] Aggiornamento a &quot;Adobe Color Engine&quot; (ACE) 7.0
* [UI] Rendi sempre visibile la finestra Gestione plug-in (modale)

**Corretto:**

* [vista 3D] Il ridimensionamento della finestra della vista viene applicato quando si utilizza la risoluzione fissa
* [vista 3D]&#x200B;[OpenPBR] Si verifica un blocco durante il caricamento di una scena GLTF esportata da Designer e l’utilizzo di un materiale OpenPBR
* [vista 3D]&#x200B;[OpenPBR] I materiali esportati da Painter non possono essere sostituiti in Designer
* [Content] Visualizzatore 3D: shape.id non è inizializzato e genera messaggi nella console
* [Contenuto] Schizzo forma v2 mappatura scala di grigi: l&#39;input motivo 4 non viene utilizzato nella proiezione triplanare
* [Content] Mappatura splatter forma v2: l&#39;ID SDF è scostato di -1 quando si utilizza la modalità &quot;1 immagine per ID materiale&quot;
* [Eclair]&#x200B;[USD]: risultato errato quando si applica un materiale su un USD generato da Designer
* [Engine] Calcolo di un nuovo nodo Livelli splatter forma V2 grafico principale codificato seguendo calcoli
* [Engine] In alcuni casi, il Modulo di una variabile rispetto al suo valore uguale non restituisce 0 con il motore GPU
* [Engine]&#x200B;[Content] La tangente ad arco 2 restituisce 0 o Pi per i vettori X-right in un caso specifico
* [Engine]&#x200B;[Ubuntu]&#x200B;[SSE2] Arresto anomalo durante il caricamento di SBSAR specifici nel grafico
* [Grafico] Arresto anomalo quando si collega l&#39;output del Processore di valori all&#39;input bitmap
* [Grafico] Arresto anomalo quando si collega valore all&#39;input dell&#39;immagine in alcuni casi
* [Grafico] Il grafico viene calcolato automaticamente su ogni salvataggio automatico quando si utilizza la mappa con baking
* [GraphRender] Arresto anomalo quando si collega l&#39;output del valore dell&#39;Atlas scatter all&#39;input dell&#39;immagine dell&#39;Atlas splitter
* [Linux]&#x200B;[Esporta] Il formato di file modificato viene ignorato nelle finestre di dialogo per il salvataggio dei file
* [Mac]&#x200B;[Steam] All’avvio di Designer viene visualizzata una finestra a comparsa con la protezione
* [Trame] I materiali OBJ non vengono importati correttamente
* [PSD] L’importazione di PSD richiede di estrarre i livelli dal file PSD a ogni salvataggio automatico

### 16.0.0

*(Rilasciato il 14 aprile 2026)*

**Aggiunto:**

* [Contenuto] Nodo splatter forma v2
* [Contenuto] Nodi colore/scala di grigi dello splatter di forme v2
* [Contenuto] Schizzo forma v2 nel nodo maschera
* [Content] Atlante griglia di nodi
* [Content] Nodo visualizzatore 3D
* [Content] Nodi operatore SDF 3D
* [Content] Nodi di base SDF 3D
* [Content] Nodi di Trasforma SDF 3D
* [Content] Nodi di materiale SDF 3D
* [Content] Angolo a nodo vettoriale
* [Content] Nodi a valore costante
* [vista 3D] OpenPBR per il modulo di rendering OpenGL
* [vista 3D] OpenPBR di shader per i moduli di rendering Rasterizzatore e Pathtracer GPU
* [vista 3D] Finestra di Spostamento per impostare la scala del height, il livello del height e la tassellatura
* [vista 3D] Riorganizzare gli elementi della barra degli strumenti
* [vista 3D] Imposta OpenPBR come modello di materiale predefinito nella vista 3D
* [vista 3D] La vista 3D deve tenere conto dell’attributo grafico &quot;Modello di materiale&quot;
* [vista 3D] Sincronizza i modelli di materiale quando si passa dal modulo di rendering Rasterizer/Pathtracer GPU al modulo di rendering OpenGL
* [vista 3D] Assicurati che il modello di materiale sia persistente quando si cambia modulo di rendering 3D e vengono sincronizzate le modifiche alle definizioni del materiale
* [vista 3D] Pathtracer GPU: attiva il ciclo dei pixel blu con disturbo
* [vista 3D] Controllo dell&#39;opacità dell&#39;Occlusione ambientale di esposizione
* [vista 3D] Imposta l&#39;intervallo del parametro &#39;Affiancamenti&#39; su [0, 10] per tutti gli shader
* [vista 3D] Rinomina l&#39;azione &#39;Focus&#39; in &#39;Fotogramma&#39;
* [vista 3D] Gestisce il nuovo parametro refineLevel che sostituisce tessellationFactor
* [vista 3D] Aggiungi contatore FPS
* [vista 3D] Sposta la barra di avanzamento nella stessa barra degli strumenti orizzontale dello spazio colore in basso
* [Baker] Visualizza nell’anteprima l’UV del baker selezionato
* [Grafico] Aggiungere un nuovo attributo &quot;Modello di materiale&quot; ai grafici Substance
* [NewGraph] Aggiungere separatori nella visualizzazione miniature
* [Parameters] Definire il valore costante predefinito per i parametri di input con l&#39;editor &#39;Function&#39;
* [Parametri] Popolare la casella combinata dei parametri di nodo `Set` e `Is defined` con le variabili disponibili
* [Preferenze] Rimuovere l&#39;opzione obsoleta &#39;Descale factor&#39; nella scheda &#39;vista 3D&#39;
* [Publish] Finestra di dialogo Publish: Includi modello di materiale nelle informazioni del grafico
* [Python] Aggiungere una nuova classe SDMaterialModelDescription per ottenere le informazioni di un modello di materiale
* [Python] Consenti di ottenere/impostare la proprietà modello di materiale degli oggetti SDSBSCompGraph
* [Python Editor] Aumenta la dimensione del font a 12
* [Modelli] Aggiungi modelli di OpenPBR
* [Modelli] Convertire i campioni di materiale in OpenPBR
* [ThirdParty] Aggiornamento alla versione 1.88
* [ThirdParty] Aggiornamento dell’API C++ in C++20
* [ThirdParty] Aggiornamento NGL alla 1.42
* [ThirdParty] Aggiornamento di oneTBB alla versione 2022.x
* [Third Party] Aggiornamento OpenColorIO alla versione 2.5.x
* [ThirdParty] Aggiornamento OpenEXR alla versione 3.4.x
* [ThirdParty] Aggiorna Qt &amp; QtForPython a 6.8.x e Python a 3.13.x
* [ThirdParty] Aggiorna TBB a oneTBB 2021.x
* [Deprecato] Rimuovi Iray ed editor MDL

**Corretto:**

* [vista 2D] L’intervallo di selezione dell’istogramma non viene mantenuto quando la larghezza del widget diventa piccola
* [Esportazione 3D] Le trame esportate da Designer non vengono riprodotte nello stesso modo in usdview
* [vista 3D] L’assegnazione di elementi non udim alla modalità di rendering a porzione singola lascia
* [vista 3D] Risultato Blocca quando si utilizza OCIO
* [vista 3D] Arresto anomalo quando si applica una texture del grafico a un materiale non sottoposto a override per una scena specifica
* [vista 3D] Arresto anomalo durante la creazione di buffer di fotogramma
* [vista 3D] Pathtracer GPU Eclair: geometria danneggiata e prestazioni ridotte durante il rendering di un modello specifico
* [vista 3D] Trasformazione della texture errata per scene specifiche
* [vista 3D] Inquadratura incoerente della scena/selezione quando si utilizza la risoluzione di rendering fissa
* [vista 3D] Colore di diffusione errato durante il rendering di alcuni file GLTF
* [vista 3D] Ambiente invisibile quando si cambia modulo di rendering in un caso specifico
* [vista 3D] I materiali non vengono rilevati correttamente quando si importano alcuni file .fbx
* [vista 3D] Se si escludono più volte i materiali, l’Affiancamento viene reimpostato su 1
* [vista 3D] Le proprietà della categoria &#39;UVs&#39; non vengono salvate nei file SBSSCN
* [vista 3D] L’opzione &quot;Reimposta e visualizza output nella vista 3D&quot; dai grafici a output singolo non reimposta i materiali
* [vista 3D] &quot;Salva rendering&quot;: il formato immagine modificato non viene mantenuto
* [vista 3D] La selezione non funziona su GPU AMD
* [vista 3D] La scena 3D indipendente non viene aggiornata quando viene modificata sul disco
* [vista 3D] Alcune proprietà del materiale cromatico non vengono gestite correttamente quando vengono modificate localmente
* [vista 3D] Le texture UDIM non vengono applicate correttamente a una trama specifica
* [vista 3D] La scena USD con materiale MaterialX non viene più riprodotta correttamente
* [Baker] Arresti anomali con alcune trame
* [Baker] Trasferimento Texture: Arresto anomalo in bkBufferViewCopy
* [Cooker] Ciclo infinito nel nodo While Loop in un caso che potrebbe essere impedito
* [Engine] Arresta il motore di Substance alla chiusura dell&#39;applicazione
* [Generale] Evitare arresti anomali casuali quando si esce dall’applicazione (solo Windows)
* [Grafico] Grafico a funzioni: la propagazione del tipo non funziona correttamente in alcune situazioni
* [Grafico] I collegamenti del grafico vengono eliminati quando un nodo di input dell&#39;immagine viene rinominato
* [Grafico] A volte collegamenti e segnaposti visualizzano artefatti
* [Preferenze] Il ridimensionamento del riquadro di visualizzazione è invertito
* [Properties] Arresto anomalo di modifica dell&#39;input grafico durante la visualizzazione dei parametri dell&#39;istanza
* [Python] Impossibile importare moduli PySide6 (possibile conflitto con l&#39;installazione PySide6 esistente)
* [Python] I moduli PySide e Shiboken esistenti sono in conflitto con i moduli Designer
* [UI] Lo stile del passaggio del mouse scompare sui pulsanti in casi specifici (solo Windows)
* [UI] Lo stile del passaggio del mouse non è visibile sui pulsanti a discesa quando si fa clic (solo macOS)
* [UI] Il pulsante &quot;Ulteriori informazioni&quot; nella descrizione comandi &#39;?&#39; non funziona quando la descrizione comandi non rientra nei limiti della finestra di dialogo (solo Windows)

**Problemi noti:**

* [Grafico] Le icone generate per gli OpenPBR non sono accurate
* [vista 3D] Le scene con forme di base animate non sono supportate correttamente
* [vista 3D] Pathtracer non è supportato su tutte le schede grafiche AMD

## Versione 15

### 15.1.3

*(Rilasciato Il 10 Marzo 2026)*

**Aggiunto:**

* [Baker] Aggiungi macro di dimensioni output per il nome file
* [Baker] Evitate di caricare la trama high-poly prima di eseguire i baking
* [Baker] CLI: aggiorna la descrizione dell&#39;opzione &#39;output-size&#39; con le macro di dimensione
* [Baker] Converti il formato della texture di input nel formato richiesto
* [Baker] Disattiva l’opzione &quot;Offset map&quot; quando è selezionata l’opzione &quot;Usa gabbia&quot;
* [Baker] La visualizzazione mappa con baking già quando viene riaperta la finestra di esegue i baking
* [Baker] Mantenere aperta la finestra di esegue i baking fino a quando tutti i processi di esegue i baking non vengono effettivamente annullati
* [Baker] Migrazione della funzione BindTexture
* [Baker] [Impostazioni] Imposta il valore predefinito &#39;modalità di filtro nome&#39; su &#39;Nome padre (versione precedente)&#39;
* [Baker] [Tooltip] Aggiungi il valore &quot;modalità di filtro nome&quot; alla descrizione del parametro &quot;Corrispondenza&quot;
* [Engine] Aggiorna motore di Substance alla versione 9.3.4

**Corretto:**

* [vista 3D] L’opzione &quot;Visualizza output in vista 3D&quot; non sostituisce l’assegnazione esistente sui grafici con output singolo
* [vista 3D] In alcuni casi non è possibile visualizzare gli UV
* [vista 3D] Le tangenti calcolate appaiono rotte per l&#39;USD
* [vista 3D] Arresto anomalo all’apertura del menu Modulo di rendering
* [Baker] Impossibile impostare una distanza maggiore di 1 quando l&#39;opzione &quot;Rispetto alla casella di riepilogo&quot; è deselezionata
* Il completamento del baker di colori [Baker] richiede troppo tempo in casi specifici
* [Baker] Colore: Arresto anomalo quando si eseguono i baking Isole UV
* [Baker] Gli intervalli dei parametri di distanza e raggio sono troppo stretti quando il valore è assoluto
* [Baker] Errore durante la esegue i baking da tangenti e bitangenti mancanti di poli alti non necessari
* [Baker] I colori dei materiali non sono corretti nella riga di comando del baker
* [Baker] In alcune situazioni vengono ignorate più trame poly alte
* [Baker] Normale: output nero quando si utilizza l’antialiasing e la diffusione (solo macOS)
* [Baker] Il controllo del percorso della mappa di offset segnala errori imprevisti durante l&#39;utilizzo delle risorse del pacchetto bitmap
* [Baker] Descrizione comando Offset map non corretta
* [Baker] L’inserimento della risorsa in una cartella specifica della trama non funziona
* [Baker] Trasferimento Texture: il valore &#39;UV set&#39; non viene ripristinato come quando si riapre la finestra eseguita i baking
* [Baker] Trasferimento Texture: un input in scala di grigio non genera un output in scala di grigio
* [Baker] Avviso per il baker ereditato disattivato non cancellato quando si modifica l&#39;origine texture nel baker di destinazione
* [Baker] [UDIM] La mappa di offset viene applicata solo all&#39;UDIM 1001
* [Grafico] L&#39;UDIM 1001 viene sempre calcolato indipendentemente dal file UVT utilizzato

### 15.1.2

*(Rilasciato Il 3 Febbraio 2026)*

**Corretto:**

* Livelli [Engine]: i valori in virgola mobile vengono sempre bloccati su [0, 1]
* [Baker] La corrispondenza della geometria in base al nome padre (versione precedente) non funziona per le sottomissioni
* [Baker] Colore: le modifiche ai colori dei materiali nell&#39;interfaccia utente vengono ignorate
* Il caricamento del file OBJ [vista 3D]&#x200B;[Baker] richiede molto tempo

### 15.1.1

*(Rilasciato il 20 gennaio 2026)*

**Aggiunto:**

* [Esempi] Aggiungete due campioni per creare sezioni da alimentare con lo strumento barra multifunzione di Painter
* [Engine] Aggiornamento a Substance Engine v9.3.2
* [Engine]&#x200B;[Metal] Migliora le prestazioni
* [Engine] L&#39;interpolazione bilineare delle texture intere viene ora eseguita con maggiore precisione (backend CPU)
* [Baker] Registra un avviso se il colore Vertice non è presente nella trama poli alta
* [Branding] Aggiornamento delle icone dei tipi di file
* [NewGraph] Applicare stili al passaggio del mouse sull&#39;icona (i) nelle modalità di visualizzazione &quot;Elenco&quot;, &quot;Pacchetti&quot; e &quot;Directory&quot;

**Corretto:**

* [3DView] Le trame UDIM non eseguono più il rendering di una singola porzione
* [3DView] Arresto anomalo quando non viene rilevato renderDevice
* [Branding] Correggere le icone per i file .SBS su Linux
* [Content] Funzione da RGB a HSL: risultato errato per quasi 0 ingressi
* [Grafico] Il generatore di icone/miniature del grafico non funziona
* [Grafico] Menu Nodo: gli elementi raggruppati senza miniatura non hanno alcun rientro
* [Engine]&#x200B;[Contenuto] Colore da mascherare v2: artefatti sul motore SSE2 quando si utilizza lo spazio colore della distanza Lab
* [Engine]&#x200B;[Content] Colore da maschera v2: artefatti sui motori GPU arm64 quando si utilizza lo spazio colore della distanza Lab
* [Engine]&#x200B;[Metal] Output di irradianza nero per PBR render Node
* [Engine]&#x200B;[Mac] Risultato errato in una funzione di elaboratore pixel su Metal
* [Engine]&#x200B;[Mac] Migliora la precisione per alcune istruzioni utilizzate negli Elaboratori pixel su GPU Apple Silicon M1/M2
* [Engine] Il ridimensionamento delle immagini di input (o delle risorse incorporate) non introdurrà più artefatti dei bordi (backend CPU)
* [Engine] Il filtro Livelli non bloccherà più i valori di input a virgola mobile quando si esegue l&#39;output di texture 8I/16I (back-end CPU)
* [Engine] È stato corretto un bug di FxMaps a causa del quale le immagini di input in scala di grigio utilizzate dai nodi FxMaps potevano essere campionate in modo errato (backend CPU).
* [Engine] Sono stati corretti alcuni artefatti nella versione 1-seed del filtro Distanza (backend GPU).

### 15.1.0

*(Rilasciato l&#39;11 dicembre 2025)*

**Aggiunto:**

* [NewGraph] Rielaborazione della nuova finestra del grafico
* [NewGraph] Aggiungere campioni di materiali e campioni avanzati
* [NewGraph] Aggiungere un nuovo attributo per il grafico per i dati del modello (categoria e sottotitolo)
* [NewGraph] Rimuovi opzione Formato di output
* [Content] Aggiungi funzioni hash
* [Content] Aggiungi tonemapper alle funzioni.sbs
* [Contenuto] Rumore anisotropo v2: aggiungere il formato di output predefinito, aggiungere il disturbo
* [Content] Applicare le maiuscole/minuscole al nodo e alle etichette dei parametri
* [Content] BnW spot 1 v2: aggiungete il formato di output predefinito, nessun supporto Affiancamento
* [Content] BnW spots 2 v2: aggiungete il formato di output predefinito, nessun supporto Affiancamento
* [Content] BnW spots 3 v2: aggiungete il formato di output predefinito, nessun supporto Affiancamento
* [Contenuto] Celle 1,2,3,4 v2: aggiungi formato di output predefinito, nessun supporto Affiancamento, opzioni per i disturbi
* [Content] Cloud 1 v2: aggiungi formato di output predefinito, nessun supporto Affiancamento
* [Content] Cloud 2 v2: aggiungi formato di output predefinito, nessun supporto Affiancamento
* [Content] Cloud 3 v2: aggiungi formato di output predefinito, nessun supporto Affiancamento
* [Contenuto] Da colore a maschera v2
* [Content] Disturbo direzionale 1 v2: aggiungi il formato di output predefinito, nessun supporto Affiancamento
* [Content] Disturbo direzionale 2 v2: aggiungi il formato di output predefinito, nessun supporto Affiancamento
* [Content] Disturbo direzionale 3 v2: aggiungi il formato di output predefinito, nessun supporto Affiancamento
* [Content] Disturbo direzionale 4 v2: aggiungi il formato di output predefinito, nessun supporto Affiancamento
* [Contenuto] Graffi direzionali v2: aggiungi il formato di output predefinito, senza supporto Affiancamento
* [Content] Dirt 1 v2: aggiungi il formato di output predefinito, nessun supporto Affiancamento
* [Content] Dirt 2 v2: aggiungi il formato di output predefinito, nessun supporto Affiancamento
* [Content] Dirt 3 v2: aggiungi il formato di output predefinito, nessun supporto Affiancamento
* [Content] Dirt 4 v2: aggiungi il formato di output predefinito, nessun supporto Affiancamento
* [Content] Dirt 5 v2: aggiungi il formato di output predefinito, nessun supporto Affiancamento
* [Contenuto] Sfumatura Dirt v2: aggiungi formato di output predefinito, nuove opzioni per i disturbi
* [Contenuto] Base Somma frattale v2: aggiungi formato di output predefinito, disturbo, nessun supporto Affiancamento
* [Contenuto] Somma frattale 1,2,3,4 v2: aggiungi formato di output predefinito
* [Content] Gaussian noise v2: aggiungi formato di output predefinito, nessun supporto Affiancamento
* [Contenuto] Punte gaussiane 1&amp;2 v2: aggiungete il formato di output predefinito, nessun supporto Affiancamento
* [Contenuto] Fibre disordinate 1,2,3 v2: aggiungi formato di output predefinito, nessun supporto Affiancamento, opzioni di disturbo
* [Content] Uisture noise v2: aggiungete il formato di output predefinito, nessun supporto Affiancamento
* [Content] Nuovo nodo &quot;Disturbo umidità 2&quot;
* [Content] Noises: aggiorna per aggiungere il formato di output predefinito
* [Content] Perlin noise v2: aggiungi formato di output predefinito, nessun supporto Affiancamento
* [Content] Mappatura forme: aggiungi modalità di filtro
* [Content] Mappatura UV: aggiungi modalità di filtro
* [Contenuto] Forma d’onda 1 v2: usa il formato di output predefinito + nuove opzioni
* [Content] Rumore bianco v2: utilizzate il formato di output predefinito e aggiungete le opzioni di distribuzione
* [Baker] Visualizza gli UV solo dalla trama selezionata
* [Baker] Aggiungete un&#39;opzione per selezionare il metodo di corrispondenza della geometria per nome
* [Baker] Seleziona il Baker più vicino quando viene eliminato un baker
* [Baker] UDIM: definizione di un elenco di porzioni UV da eseguire i baking
* [Baker] Aggiorna sdk eseguo i baking alla versione 3.15.4
* [vista 3D/SceneBrowser] Evitate di selezionare un valore UsdPrimitive quando fate clic con il pulsante destro del mouse
* [ColorManagement] Supporto ACE 2.0
* [Grafico di composizione] Consenti di impostare un nodo di output come &quot;Output predefinito&quot;
* [Cooker] Rimuovere l&#39;avviso sugli input non connessi delle istanze di funzione †
* [Functions] Aggiungi operatore isDefined
* [Grafico] Raggruppare gli elementi per l&#39;attributo &#39;group&#39; nel menu del nodo
* [Grafico] Migliorare il rendering delle miniature

**Corretto:**

* [vista 3D] La texture in scala di grigi L16 viene visualizzata con una tinta rossa quando collegata all&#39;ambiente o a baseColor
* [vista 3D] La modifica della rilegatura del materiale di una scena senza materiale crea un nuovo materiale &quot;predefinito&quot;
* [vista 3D] Le normali calcolate non sono corrette per maglie OBJ specifiche
* [vista 3D] L&#39;ambiente personalizzato da SBSSCN non è visibile al caricamento in Pathtracer
* [vista 3D] Errori nella console durante la rotazione di un ambiente disabilitato
* [vista 3D] Specular level non applicato correttamente
* [vista 3D] Il Specular edge color non funziona quando si utilizza il rasterizzatore Eclair
* [vista 3D] Il materiale aggiunto dall&#39;utente non viene applicato alle scene predefinite
* [vista 3D]&#x200B;[Baker] Il colore del materiale è troppo scuro una volta modificato localmente o quando si utilizza un baker &quot;Colore&quot;
* [vista 3D]&#x200B;[Baker] Nessun colore materiale dal file FBX
* [Baker] I colori dei materiali nei file FBX non vengono rilevati correttamente
* [Baker] L’opzione &quot;ricalcola\_tangenti&quot; è sempre &quot;false&quot; nelle esportazioni di predefiniti JSON
* [Baker] CLI: Arresto anomalo quando si esegue lo stesso baker consecutivamente tramite File JSON
* [Baker] L’aggiornamento del parametro &quot;color-generator&quot; non funziona per &quot;Grayscale&quot;
* [Contenuto] Maschera per tracciati: errore nelle proporzioni non quadrate
* [Content] Renderer PBR render/icone: funzione del lobo specular errata
* [Content] Tracciati da spline: impostare &#39;Dimensioni output&#39; su &#39;Relative a padre&#39; per impostazione predefinita
* [Contenuto] Elenco punti: i punti non sono nell&#39;ordine corretto quando la texture dati non è quadrata
* [Content] Mappatura spline: errore di riga di 1px in casi casuali
* [Contenuto] Mappatura spline: UV allungamento in alcuni casi quando il thickness è 0
* [Grafico] Arresto anomalo quando si elimina l&#39;output di un grafico secondario di funzioni
* [Grafico] Il tipo di colore del nodo di input può essere modificato in pacchetti di sola lettura
* [Graph] L&#39;input principale può essere modificato in pacchetti di sola lettura
* [Proprietà] Il colore del widget di anteprima colore non corrisponde allo stato del pulsante sRGB
* [Scene] Impossibile caricare un file OBJ di dimensioni superiori a 2 GB
* [UI] Gli stati di ancoraggio di Console e Gestione dipendenze non vengono ripristinati dopo il riavvio

### 15.0.3

*(Rilasciato Il 23 Ottobre 2025)*

**Corretto:**

* [Content] L&#39;anteprima dell&#39;output dei nodi di Strumento spline non viene visualizzata per impostazione predefinita
* [Grafico] Arresto anomalo quando si elimina l&#39;output di un grafico secondario di funzioni

### 15.0.2

*(Rilasciato Il 18 Settembre 2025)*

**Aggiunto:**

* [vista 3D/OpenGL] Rimuovi l’effetto wireframe applicato alla trama selezionata
* [vista 3D] Consente di usare il tasto &quot;F&quot; per mettere a fuoco una trama selezionata quando l&#39;Elenco scene è attivo
* [vista 3D] Rendering non aggiornato quando si cambia formato mappa normale
* [BakersCLI] Aggiungi opzione per controllare la dimensione della cache di superficie
* [BakersCLI] Rinomina l&#39;opzione &quot;use\_cache&quot; in &quot;keep\_meshes\_in\_cache&quot;
* [UI] Icona di aggiornamento per le scene 3D nella libreria

**Corretto:**

* [vista 3D] Arresto anomalo durante l’assegnazione di un nodo di materiale a una scena multimateriale
* [vista 3D] Il grafico creato dagli input della texture viene sempre visualizzato in vista 3D, indipendentemente dalle preferenze
* [vista 3D] Utilizzo errato in un tooltip del badge &quot;Visualizzato in vista 3D&quot; in un caso specifico
* [vista 3D] Molti errori USD durante l&#39;override di scene specifiche
* [vista 3D] Artefatti dell’ombra quando si utilizza lo spostamento su una scena piatta nella rasterizzazione
* [vista 3D] Alcune scene specifiche non sono visibili quando si utilizza il modulo di rendering OpenGL
* [vista 3D] La finestra di dialogo utilizzata per &quot;Selezionare il Grafico Substance di destinazione&quot; presenta sempre l’icona del grafico &quot;In sospeso&quot;.
* [vista 3D] Il menu di scelta rapida della finestra della vista non viene visualizzato per scene specifiche
* [vista 3D] I distintivi &quot;Visualizzato in vista 3D&quot; non vengono cancellati quando si cambia scena in un caso specifico
* [vista 3D] Colore sbiadito in vista 3D quando si utilizza la gestione colore ACE Adobe
* [vista 3D]&#x200B;[Linux] Diverse scene vengono renderizzate in nero nel modulo di rendering OpenGL
* [vista 3D]&#x200B;[Visualizzatore scene] I tasti freccia spostano la selezione alla radice
* [BakerCLI] Impossibile eseguire l&#39;override di alcuni parametri
* [Baker] Artefatti durante la dilatazione quando si utilizzano baker normali con anti-alias
* [Baker] Il processo di Esegue i baking si è interrotto bruscamente in CLI mentre si eseguiva i baking un elevato numero di UDIM in 4K
* [Baker] Arresto anomalo quando si spinge il baker verso il basso nell&#39;elenco dei baker in casi specifici
* [Baker] La selezione del formato passa da .surface a .dds
* [Baker] Si verifica un blocco quando si esegue i baking un numero elevato di UDIM in 4K
* arresto anomalo [Baker]&#x200B;[macOS] quando si esegue i baking il trasferimento di Texture con antialiasing
* [Contenuto] Elenco punti: i punti non sono nell&#39;ordine corretto quando la texture dati non è quadrata
* [Content] Visualizza tavolozza colori: i nodi interni vengono calcolati con risoluzioni troppo alte
* [Data] Arresto anomalo durante la ridenominazione dell’output per correggere l’output fantasma nell’istanza
* [Engine] Distanza: la luminanza della maschera di input viene modificata
* [FxMap] $Affiancamenti non ha effetto se FX-Map si trova all’interno di un grafico secondario
* [Grafico] La ricerca fuzzy restituisce risultati irrilevanti
* [Python Editor] Gli script caricati non vengono riaperti tra le sessioni

### 15.0.1

*(Rilasciato il 22 luglio 2025)*

**Aggiunto:**

* [vista 3D] Consenti la texture di trame USD con DisplayColor e nessuna associazione di materiale
* [vista 3D] Non creare automaticamente un materiale per trama che non ha un legame con il materiale
* [vista 3D] Rinomina &quot;Campioni pixel convergenti&quot; in &quot;Campioni&quot;
* [vista 3D] Rinomina il parametro &quot;Scala UV abilitata&quot; in &quot;Abilita Dimensioni fisiche da grafico&quot;.
* [vista 3D] Riduce l&#39;intensità dello spostamento in base al parametro &#39;Affiancamento&#39;
* [vista 3D/OpenGL/Iray] Aggiunge un messaggio nella finestra della vista quando l’ambiente predefinito è disattivato
* [Baker] Usare le icone per i pulsanti per riordinare le linee nell&#39;elenco Rendering Baker
* [Preferenze] Aggiungete un’opzione per definire il modulo di rendering di vista 3D predefinito
* [Properties] Fai in modo che &quot;Ripristina predefiniti&quot; utilizzi gli eventuali valori predefiniti creati

**Corretto:**

* [vista 3D] Artefatti su scene specifiche quando sottoposti a rendering con OpenGL
* [vista 3D] L’ambiente predefinito non è disattivato quando si carica una risorsa scena USD 3D che ne contiene una
* [vista 3D] La visualizzazione del menu di scelta rapida della finestra della vista richiede diversi secondi in scene di grandi dimensioni
* [vista 3D] L&#39;intensità dell&#39;Emissivo è 0 quando si escludono materiali non USD utilizzando solo il colore Emissivo
* [vista 3D] I canali Rosso e Blu vengono scambiati in una texture a 8 bit utilizzata come ambiente
* [vista 3D] Il trascinamento RMB non funziona in modo uniforme a causa del pulsante destro del mouse sul registro
* [vista 3D] &quot;Mostra solo&quot; nel sottoinsieme nasconde la trama principale
* [vista 3D] Le scene predefinite caricate da un file vengono visualizzate con un colore di base errato
* [vista 3D] La proprietà &quot;Scala UV&quot; viene reimpostata quando si passa da OpenGL a un altro modulo di rendering e viceversa
* I rendering [vista 3D]&#x200B;[Iray] sono spesso sfocati e pixelati
* [Baker] Artefatti quando si utilizza la diffusione su una GPU AMD
* [Baker] La Esegue i baking non riesce con alcune scene per i set UV diversi da 0
* [Baker] &#39;texture trasferita&#39;: l&#39;elenco &#39;UV Set&#39; non tiene conto dell&#39;opzione &#39;Use low as high poly&#39;
* [Baker] La selezione dei riquadri UV è sempre impostata su &quot;Tutto&quot;
* [Grafico] Arresto anomalo durante l&#39;eliminazione di un nodo nel contesto
* [Mac OS]&#x200B;[vista 3D] Risoluzione di rendering errata sui display mac
* [Parametri] I parametri modificati non vengono formattati sul primo display
* [UX] Le voci disabilitate nel menu a discesa sono invisibili

### 15.0.0

*(Rilasciato il 15 luglio 2025)*

**Aggiunto:**

* [vista 3D] Nuovo modulo di rendering, con modalità rasterizzatore e tracciatore tracciatore
* [vista 3D] Aggiungi uno strumento di selezione per selezionare un oggetto nella scena 3D
* [vista 3D] Aggiungi nuova &quot;Esporta scena con livelli...&quot; azione nel menu &quot;Scena&quot;
* [vista 3D] Aggiungi nuovi pulsanti della barra degli strumenti
* [vista 3D] Aggiungete la possibilità di passare da una videocamera all’altra contenuta in una scena USD
* [vista 3D] Consente di attivare l&#39;oggetto selezionato quando si preme &#39;F&#39; nella finestra della vista
* [vista 3D] Consente di generare un grafico di composizione Substance da un materiale esistente
* [vista 3D] Consenti l’invio di un grafico composizione SBS nel vista 3D e assegna il suo output univoco all’utilizzo di Ambiente/Panorama
* [vista 3D] Cancella la selezione corrente premendo il tasto Esc
* [vista 3D] Visualizzare una scena 3D importata con la texture
* [vista 3D] Distinguere i controlli di ripetizione delle texture X e Y
* [vista 3D] Attivare/Disattivare le ombre
* [vista 3D] Attivare/Disattivare il piano terreno
* [vista 3D] Nel menu &quot;Materiali&quot;, aggiungi &quot;Rimuovi&quot; solo per il Materiale che è stato aggiunto manualmente e che non è stato utilizzato
* [vista 3D] Nel menu &quot;Materiali&quot;, rimuovi l&#39;azione &quot;Rimuovi tutto&quot;
* [vista 3D] Rendere i file USDZ esportati autonomi
* [vista 3D] Rendi persistenti le proprietà del modulo di rendering quando si cambia modalità
* [vista 3D] Mantenere gli input di materiale esistenti quando si esegue l&#39;override di un materiale
* [vista 3D] Ridisporre le proprietà della videocamera
* [vista 3D] Rimuovi le azioni &quot;Fotocamera/Salva schermata...&quot; e &quot;Videocamera/Copia schermata negli Appunti&quot;
* [vista 3D] Rimuovi l’azione del menu &quot;Materiale/Ricostruisci tutto&quot;
* [vista 3D] Rimuovere il prefisso &quot;Default&quot; dell&#39;etichetta della fotocamera predefinita
* [vista 3D] Impostate l&#39;azione di menu &quot;Ripristina valore predefinito&quot; come ultima nel menu hamburger delle proprietà di input del materiale
* [vista 3D] Rettifiche per Scelta rapida da tastiera
* [vista 3D] Supporto di ombre e traslucidità in modalità tempo reale
* [vista 3D] Supporto degli shader MaterialX da una scena USD importata
* [vista 3D / OpenGL] Rinomina il parametro &quot;Scala UV abilitata&quot; in &quot;Abilita Dimensioni fisiche da grafico&quot;.
* [vista 3D / Effetti post] Fioritura
* profondità del campo [vista 3D/Effetti post]
* [vista 3D/Effetti post] Mappatura toni
* [Browser scene / vista 3D] Consente di visualizzare le proprietà dei materiali quando lo si seleziona in SceneBrowser
* [Browser scene/vista 3D] Nascondi la colonna &quot;Materiale&quot;
* [Visualizzatore vista 3D/scena] Inserire in grassetto le impostazioni di base dell&#39;USD controllate da un&#39;entità predefinita
* [Baker] Aggiungi un menu di scelta rapida nella vista albero con le azioni &quot;Seleziona tutto&quot;/&quot;Deseleziona tutto&quot;
* [Baker] Aggiungete un’opzione per controllare l’interpolazione bitangente
* [Baker] Aggiungi splitter orizzontale nella GUI
* [Baker] Aggiungi macro UDIM per impostazione predefinita nel nome di output quando la scena è udim
* [Baker] Consente di ricalcolare la tangente
* [Baker] Consente di rinominare un baker senza interrompere i collegamenti
* [Baker] Modifica le dimensioni predefinite del pannello centrale
* [Baker] texture di input per flusso di lavoro UDIM
* [Baker] Imposta l&#39;ordine dell&#39;elenco di vista 2D come Baker l&#39;ordine dell&#39;elenco di rendering
* [Baker] Rendi modale la finestra di esegue i baking
* [Baker] Gestire i parametri di mappatura tonale
* [Baker] Rimuovi selezione plug-in spazio tangente
* [Baker] Salvare lo stato &quot;abilitato&quot; o &quot;disabilitato&quot; per i Baker durante il salvataggio di un predefinito
* [Baker] Selezionare il materiale per impostazione predefinita nel widget di selezione
* [Baker] Imposta l’orientamento predefinito della texture di output Normale in relazione alla preferenza
* [Baker] Per impostazione predefinita, imposta le porzioni UV su Tutto
* [Baker] Opzione di aggiunta WordSpaceDirection FromTexture/FromValue
* [Baker] Da mondo a tangente: imposta l&#39;input predefinito su &quot;Da texture&quot;
* [SBSBaker] Create un&#39;opzione per controllare l&#39;ordine backend
* [SBSBaker] Migliore utilizzo dell&#39;argomento StringList
* [SBSBaker] Rinominare &quot;match\_source\_instance&quot; in &quot;match\_mesh\_name&quot;
* [SBSBaker] Rinominare &quot;Submesh&quot; in &quot;GeomSubset&quot;
* [SBSBaker] Rinomina in substance3d\_baker
* [Content] Aggiungi la forma &#39;Hemisphere&#39; ai nodi del generatore che espongono le forme Quadrant
* [Interop] Supporto del formato di file GLTF
* [Interop] Supporto del formato file PLY
* [Interop] Supporto del formato di file STL
* [Library] Uniformizzare le descrizioni comandi per i nodi atomici
* [Mac] Interrompi il supporto della piattaforma MacIntel
* [Nodes] Aggiungere descrizioni comandi avanzate per i nodi atomici
* [Parameters] Chiude la sezione &#39;Attributes&#39; per impostazione predefinita
* [Parametri] Consente all&#39;utente di specificare i valori di default dei parametri di base per le nuove istanze
* [Preferenze] Baker: aggiungi un&#39;opzione booleana per calcolare lo spazio tangente per frammento
* [Preferenze] Rimuovi i plug-in dello spazio tangente
* [Preferenze] Memorizzare le preferenze per le versioni secondarie di SD (XX.X)
* [VFX] Aggiornamento incrementale alla versione 1.85.0
* [VFX] Aggiornate MacOS versione minima alla versione 12.0
* [VFX] Aggiornamento OpenColorIO alla versione 2.4.2
* [VFX] Aggiornamento OpenColorIO alla versione 2.4.x
* [VFX] Aggiornamento di OpenExr alla versione 3.3.x
* [VFX] Aggiornare Qt alla versione 6.5.8

**Corretto:**

* [vista 3D] Le Texture nella scena USD esportata non vengono applicate correttamente
* [vista 3D] [UDIM] Impossibile visualizzare gli output del grafico UDIM in vista 3D quando la visualizzazione automatica all&#39;apertura del grafico è disattivata nelle preferenze del grafico
* [Baker] &#39;Antialiasing.&#39; e &#39;Media. le celle normali per i baker non applicabili sono vuote e modificabili
* [Baker] L’azione &quot;Aggiorna&quot; utilizza il back-end raytracing quando è disattivato nelle preferenze
* [Baker] Baker bloccati come occupati dopo un errore durante la procedura &quot;Aggiorna tutte le mappe con baking&quot;
* [Baker] Arresto anomalo a oltre 180 UDIM quando si esegue i baking la mappa di posizione OpenGL su una trama specifica
* [Baker] Arresto anomalo quando si apre la finestra di dialogo &quot;Esegue i baking informazioni sul modello&quot; più volte in una riga (solo macOS)
* [Baker] Nell’esportazione dei predefiniti JSON, il valore &quot;udim&quot; è sostituito da &quot;1001&quot; quando era impostato su &quot;All&quot;
* [Baker] Memoria non rilevata correttamente su Linux
* [Baker] La dipendenza di input mappa mancante non attiva il rendering di avvisi e/o blocchi
* [Baker] Nessuna etichetta di errore quando il nome dell&#39;output è vuoto
* [Baker] Il passaggio della trama ad alto poli dal file non ha alcun effetto
* [Baker] Il baker di destinazione non è selezionato per impostazione predefinita quando si utilizza l’azione &quot;Ripristina&quot;
* [Engine] Distanza: visibile &quot;taglio&quot; in alcune situazioni
* [Engine] Mappa Fx: i colori negativi non sono supportati quando la profondità di bit è 8 bit (solo motori GPU)
* [Localizzazione] L’input di caratteri torna dal giapponese al latino nel menu dei nodi
* [Sicurezza] Analisi dei file USDC senza vulnerabilità di scrittura associata
* [Security] Vulnerabilità di scrittura II non associata, durante l&#39;analisi del file NEF
* [Sicurezza] Vulnerabilità di lettura non associata III, durante l&#39;analisi del file DNG
* [Preferenze] Problemi UX nelle impostazioni del progetto per progetti di sola lettura
* [Risorse] Più set UV non vengono visualizzati quando si aprono i file FBX
* [UI] Etichette sovrapposte nella barra di stato
* [UI] Le descrizioni del menu a discesa &quot;Modalità creazione collegamento&quot; non vengono visualizzate

## Versione 14

### 14.1.2

*(Rilasciato il 15 aprile 2025)*

**Aggiunto:**

* [Grafico] Utilizza il motore GPU predefinito per generare miniature per il grafico corrente
* [Libreria] Utilizzate il motore GPU predefinito per generare le miniature della libreria

**Corretto:**

* [Grafico] In alcuni casi non è possibile spostare le connessioni in modalità di creazione di collegamenti standard
* [Content] Artefatti nell&#39;output del filtro MLV in un caso specifico
* [Contenuto] Atlas splitter/dispersione: viene disegnata correttamente solo la prima cella (solo macOS + motore GPU)
* [Contenuto] Smusso uniforme: il formato è assoluto 32f
* [Content] Fibre 1: artefatti visivi durante la conversione in mappa normale
* [Content] RT AO, Ombre, Rendering normale piegato in alcuni casi in modo errato
* [Baker] Le voci di menu con i sottomenu perdono un margine a destra del testo
* [MacArm]&#x200B;[sbsrender] Motore CPU errato quando il motore GPU non viene trovato
* [Mac/Linux]&#x200B;[sbsrender] Motore GPU predefinito errato

### 14.1.1

*(Rilasciato il 20 febbraio 2025)*

**Aggiunto:**

* [Grafico] Strumenti di allineamento dei nodi: ripristina le scelte rapide da tastiera e abilita lo stacking per impostazione predefinita
* [MDL] Avvisa gli utenti che i &quot;grafici MDL&quot; diventeranno obsoleti in una versione futura
* [Preferenze] Avvisa gli utenti che i &quot;Plug-in personalizzati per spazi tangenti&quot; diventeranno obsoleti in una versione futura

**Corretto:**

* [vista 2D] Visualizza le coordinate del pixel centrale anziché quelle in alto a sinistra
* [Contenuto] Anisotropo Kuwahara Grayscale: avvertenza dei cuochi per la mancanza della variabile &quot;ignore\_alpha&quot;
* [Contenuto] Avvisi relativi ai fornelli in alcuni nodi di Grunge
* [Contenuto] Errori di cottura per parametro mancante nel nodo &#39;Livelli automatici&#39;
* [Contenuto] Errori di cottura in Console durante il rendering delle miniature di alcuni pacchetti
* [Content] Edge Notch: Avviso di cottura nella console
* [Contenuto] Colore MLV: pagina al vivo a colori nonostante l’utilizzo di Nessun Affiancamento in un caso specifico
* [Contenuto] Maschera su tracciati: in casi specifici, i tracciati possono essere troppi, troppo pochi o di lunghezza zero
* [Content] PBR render v1: alcuni grafici di utilità sono esposti nella libreria
* [Contenuto] Dispersione sulla spline: viene disegnato un pattern anche se non è presente alcun input della spline
* [Parametri] Etichetta &#39;Valore fantasma&#39; quando si incolla un parametro elenco con indice non corrispondente
* [UI] Arresto anomalo quando si chiude Designer tramite l’azione &quot;Esci&quot; nel dock di macOS (solo macOS)
* [UI] I tracciati delle Texture nelle proprietà dello shader non vengono ritagliati in base alla larghezza dell’ancoraggio

### 14.1.0

*(Rilasciato il 14 gennaio 2025)*

**Aggiunto:**

* [vista 2D] Aggiungere la visualizzazione dei pixel bloccati nel pannello Informazioni
* [API] Esposizione dei nodi Dimensione riquadro nella scena di visualizzazione grafico
* [Content] &quot;Fusione Height materiale&quot;: aggiungi output &quot;Maschera Height&quot;
* [Content] &#39;Path Vertex Processor&#39;: usa il pulsante &#39;Edit function&#39; per il parametro &#39;Per vertex function&#39;
* [Contenuto] Livelli automatici: pulisci il parametro non utilizzato, regola le etichette e la descrizione comandi
* [Contenuto] Maschera per tracciati v2
* [Contenuto] Nuova media del nodo della minima varianza (MLV)
* [Contenuto] Nuovo nodo Filtro mediano
* [Content] Quantizza colore: aggiungi l’opzione di filtro &quot;Più vicino&quot;
* [Content] Elenco Spline Bridge: aggiungete parametri di scostamento spline casuali
* [Content] Strumenti spline: nuovo nodo della spline (quadratico)
* [Content] Triangle Grid: modifica il metodo di triangolazione e utilizza i loop
* [Contenuto] Nuove spline Dispersione nel nodo Spline
* [Cooker] Esporre il parametro di base &#39;Pixel ratio&#39; come variabile statica &#39;$pixelratio&#39;
* [CrashReport] Finestra Integra nuovo report di arresto anomalo
* [Engine] Aggiungi la versione Vulkan/Metal del motore di fusione
* [Grafico] Modalità materiale: consente la connessione all&#39;input senza utilizzo quando è selezionato un singolo collegamento
* [Grafico] Collegamento materiale: consenti connessioni standard quando la connessione non è ambigua
* [Grafico] Strumenti di allineamento dei nodi: aggiunta di distribuzioni orizzontali/verticali, allineamenti sinistro/destro/superiore/inferiore e supporto di nodi sovrapposti
* [Libreria] Correggere il colore del testo nei menu contestuali
* [Parametri] Copiare i parametri da un nodo a un altro
* [Proprietà] &quot;Ripristina tutto&quot;: rimuovi la finestra a comparsa di conferma
* [Resources] Impostare il formato su &quot;All format&quot; nella finestra di dialogo &quot;Link Bitmap&quot;
* [Cerca] Aggiungi un modo per abilitare/disabilitare una modalità ricorsiva
* [Cerca] Aggiungi un modo per abilitare/disabilitare la ricerca fuzzy
* [Cerca] Mostra sempre e attiva il campo dei termini di ricerca quando si abilita Ricerca nodi utilizzando la relativa scelta rapida da tastiera da tastiera
* [Search] Rielaborare l&#39;opzione di filtro
* [Scelte rapide] Consenti assegnazione tasti &#39;V&#39;, &#39;H&#39; e &#39;S&#39;
* [ThirdParty] Upgrade to Qt 6.5.7
* [UX] Le finestre di dialogo modali non devono essere minimizzabili
* [UX] Rimuovi scorrimento orizzontale nella finestra di dialogo di avviso

**Corretto:**

* [Content] Smussato: il formato normale non è interessato dalla preferenza globale
* [Contenuto] Il nodo Colore da maschera non ignora il canale alfa
* [Content] Distanza direzionale: risultato errato quando l&#39;input ha un rapporto di immagine verticale
* [Content] Mappatura Flood Fill: avviso generato per la variabile assente
* [Contenuto] Calcolo istogramma: il risultato è 16 volte quello che dovrebbe essere
* [Contenuto] Le caustiche RT non funzionano con risoluzione non quadrata
* [Contenuto] Elenco Spline Bridge: risultato errato quando si utilizzano gli offset di inizio/fine
* [Contenuto] Selezione spline: la quantità di spline di output può essere maggiore della quantità di spline di input
* [Content] Spline Warp genera un risultato nero con il motore SSE
* Triangle Grid [Content]: il pattern non è Affiancamento correttamente
* Triangle Grid [Content]: l&#39;Affiancamento è interrotto in un caso specifico
* arresto anomalo [Data] quando si modifica l’identificatore di input del grafico in un caso specifico
* [Grafico a funzioni] I valori lunghi appaiono sovrapposti sui nodi &#39;Virgola mobile&#39;
* arresto anomalo [Fx-Map] durante la visualizzazione delle proprietà del nodo Quadrante
* [Grafico] [UDIM] Una barra di scorrimento nell&#39;elenco UDIM genera 1..1 1..2 voci
* [Graph]&#x200B;[Shortcuts] Il nodo creato utilizzando una scelta rapida da tastiera non viene posizionato sul collegamento esistente dopo la duplicazione del nodo
* [Properties] Visualizzazione del parametro non corretta quando il valore non è valido
* [Publish] Le dipendenze reciproche generano un ciclo infinito durante la pubblicazione di un pacchetto
* [Publish] Errore invisibile quando si utilizza l&#39;azione &#39;Publish&#39; su un pacchetto con dipendenza scaricata
* [UI] Il widget &quot;Dimensione principale&quot; non viene visualizzato correttamente quando viene espanso e potrebbe bloccare l’interfaccia (solo macOS)
* [UI] In alcuni casi, la finestra principale si trova dietro ad altre applicazioni (solo Windows)

### 14.0.2

*(Rilasciato Il 10 Ottobre 2024)*

<b>Aggiunto:</b>

* [Grafico a funzioni] Miglioramento dell&#39;allineamento del testo all&#39;interno dei nodi
* [MacOS] Consenti nuovamente l&#39;installazione sulla versione BigSur (11.0)
* [Windows] Consenti nuovamente l’installazione su Windows 10 19H2

<b>Corretto:</b>

* [Bitmap] I tratti Pittura nella risorsa bitmap non contrassegnano il pacchetto host come modificato
* [Grafico a funzioni] Arresto anomalo durante la chiusura del pacchetto con il grafico a funzioni che ospita un nodo di istanza
* [Grafico a funzioni] Arresto anomalo quando si annullano due modifiche del nodo Colore di esempio in una riga

### 14.0.1

*(Rilasciato Il 24 Settembre 2024)*

<b>Aggiunto:</b>

* [Motore] Aggiornamento alla Substance Engine 9.1.4
* [Content] Triangle Grid: modifica il metodo di triangolazione e utilizza i loop

<b>Corretto:</b>

* [API] Impossibile caricare di nuovo i plug-in scaricati
* [Contenuto] Calcolo istogramma: il risultato è 16 volte quello che dovrebbe essere
* Triangle Grid [Content]: il pattern non è Affiancamento correttamente
* arresto anomalo [Data] quando si modifica l’identificatore di input del grafico in un caso specifico
* [Engine] Il nodo Distanza produce artefatti quando si utilizzano dimensioni dei pixel molto basse
* [Engine] Risultato nodo Distanza errato con risoluzione 8K sul motore SSE2
* [Grafico a funzioni] I valori lunghi appaiono sovrapposti sui nodi &#39;Virgola mobile&#39;
* [Graph]&#x200B;[Shortcuts] Il nodo creato utilizzando una scelta rapida da tastiera non viene posizionato sul collegamento esistente dopo la duplicazione del nodo
* [Properties] Visualizzazione del parametro non corretta quando il valore non è valido

### 14.0.0

*(Rilasciato il 30 luglio 2024)*

<b>Aggiunto:</b>

* [Contenuto] Nuovo filtro Kuwahara anisotropo
* [Content] Nuovo nodo Smusso uniforme
* [Contenuto] Nuovo nodo v2 arrotondato curvatura
* [Content] Nuovo nodo Distanze direzionali
* [Content] Nuovi strumenti istogramma: Calcola, Equalizza, Rendering
* [Contenuto] Nuovo ID per il nodo Maschera
* [Contenuto] Nuovo nodo Normale per la rimozione della combinazione
* [Content] Nuovi nodi della tavolozza: Crea, Applica, Modifica, Visualizza
* [Content] Nuovo nodo Quantize Color
* [Contenuto] Alterazione direzionale non uniforme: imposta il valore predefinito di Mappa intensità su 1
* [Content] Aggiungere il suffisso &quot;Color&quot; o &quot;Grayscale&quot; a tutte le etichette dei nodi che dispongono di queste versioni
* [Contenuto] L’opzione &quot;Disturbo bianco&quot; obsoleta mantiene solo &quot;Disturbo bianco veloce&quot;
* [Content] Nodo deprecato &#39;Nega Virgola mobile 1&#39; nel grafico delle funzioni della Substance
* [Content] Rinomina &quot;Quantizza colore&quot; in &quot;Quantizza colore (semplice)&quot;
* [vista 2D] Visualizza i valori nel pannello Informazioni per i pixel al di fuori dell’intervallo 0-1
* [Engine]&#x200B;[Testo] Nuova crenatura per alcuni font
* [Grafico] Miglioramento del tempo di invalidamento durante la modifica di grafici secondari profondi durante l&#39;utilizzo di un&#39;edizione contestuale
* [Linker] Non duplicare bitmap in SBSASM
* [Parameters] Aggiungere un nuovo widget &quot;function&quot; per tutti i tipi di parametri di input
* [Proprietà] Miglioramento della visualizzazione dei parametri ereditati
* [UX] Miglioramento del supporto del trackpad (solo Mac)
* [UX] Modernizza il panning quando si raggiunge il bordo del grafico durante la selezione
* [UX] Rimozione della funzionalità &quot;Disattiva High DPI&quot;
* [Branding] Nuovo branding per la schermata iniziale e la finestra Informazioni su
* [Mappa sfumatura] Aggiungi un modo per spostare tutti i tasti e il ciclo
* [Library] Imposta tutti i filtri predefiniti su maiuscole/minuscole
* [API] Aggiungi metodo per raggruppare un nodo specifico nella finestra della vista Grafico
* [API] Metodo Add per aprire una risorsa pacchetto nel relativo editor (ad esempio, un grafico a Substance nella vista Grafico)
* [API] Aggiungi metodo per selezionare una risorsa pacchetto in Esplora risorse (ad esempio, un grafico a Substance)
* [API] Aggiungi metodi per ottenere e impostare il tipo di grafico di un grafico di composizione Substance
* [ThirdParty] Segui le raccomandazioni sulle piattaforme VFX del 2023
* [ThirdParty] Segui le raccomandazioni sulle piattaforme VFX del 2024
* [Third Party] Aggiornamento incrementato alla versione 1.82.0 + USD alla versione 23.08
* [ThirdParty] Aggiornamento NGL alla 1.38
* [Third Party] Aggiornamento OpenColorIO alla versione 2.3.x
* [ThirdParty] Aggiornamento di OpenExr alla versione 3.2.x
* [ThirdParty] Aggiornamento di OpenSubdiv alla versione 3.6.x
* [ThirdParty] Aggiorna Python alla versione 3.11.x
* [ThirdParty] Aggiornamento di Qt alla versione 6.5.x
* [ThirdParty] Aggiornamento di gcc alla versione 11.2.1
* [ThirdParty] Aggiorna glibc a 2.28
* [ThirdParty] Aggiorna libstdc++ ABI a C++11 one
* [Documentazione] Nuova pagina &quot;Glossario&quot;

<b>Corretto:</b>

* [Baker] Arresto anomalo quando si rigenera una scena il cui nome file è stato modificato
* [Baker] Arresto anomalo quando si salvano i baker predefiniti in File JSON
* [Content] &#39;Dispersione su spline&#39;: Esposizione parametro alfa immagine di input
* [Content] &#39;Tile Sampler Color&#39;: espressione visibleif mancante
* [Contenuto] Disturbo anisotropo: un valore negativo per la quantità X/Y produce un risultato errato
* [Contenuto] Disturbo anisotropo: problema di Affiancamento quando si utilizza un valore dispari come quantità X e nessun smoothness
* [Content] Funzione Distrib normale: max() posizionato in modo errato può portare a NaN
* [Contenuto] Le ombre RTAO, Normale piegato e RT non funzionano correttamente su alcune piattaforme
* [Content] Colore Fusione splatter forma: le mappe normali OpenGL non vengono fuse correttamente
* [Content] Spazio non garantito dopo il prefisso &quot;Multi&quot; nelle etichette dei nodi
* [Dipendenze] Arresto anomalo quando si sposta il grafico all’interno o tra i pacchetti
* [Engine] Errore di precisione nei nodi di alterazione che influisce sui nodi di sfocatura Pendenza
* [Engine] Il livello SBSAR in SD non è in grado di leggere SBSAR con contenuto SBSASM > 2 GB
* [Grafico a funzioni] Risultato errato per 0^n
* [Grafico] L&#39;opzione &quot;Dimensione del nodo di visualizzazione&quot; è etichettata in modo errato
* [Grafico] Arresto anomalo durante la copia di un commento principale in un altro grafico
* [Grafico] Si verifica un blocco quando Alt trascina un nodo Punto
* [Grafico] In alcuni casi, la ricerca nei nodi può non rilevare le corrispondenze evidenti
* [Grafico] Problema di prestazioni durante la modifica di un grafico a funzioni istanziato più volte con il supergrafico aperto
* [Grafico] Troppe invalidazioni durante la creazione di un output
* [Sicurezza] Vulnerabilità scrittura analisi fuori limite ICO
* [Protezione] Elimina alcuni formati immagine inutilizzati
* [Parametri] Il percorso di risorsa PKG bitmap non deve essere modificabile
* [Parametri] Risolvi i problemi relativi all&#39;esposizione/batch che espone il parametro di un processore di valori
* [Parametri] I parametri stringa vengono ignorati quando si espone un batch
* [Proprietà] Problema di prestazioni durante la modifica di un grafico a funzioni istanziato più volte con proprietà aperte
* [SVG] Le modifiche alle forme non vengono applicate nell’immagine rasterizzata
* [UI] Correggere alcuni bug/incoerenze con i widget scorrevoli (solo Windows)
* [UI] Ordine incoerente dei formati di file di scena 3D negli elenchi di importazione/esportazione
* [UI] Le azioni della finestra sono duplicate nell&#39;interfaccia utente
* [Controlli versione] Lo script &#39;perforce.py&#39; non funziona su Python 3

## Versione 13

### 13.1.2

*(Rilasciato il 16 aprile 2024)*

<b>Aggiunto:</b>

* [Grafico] Non posizionare nodi duplicati sopra il nodo originale
* [Grafico] Migliorare l&#39;allineamento dei commenti collegati ai nodi
* [Grafico] Migliorare lo spostamento dei commenti
* [Grafico] Agganciare fotogrammi incollati/duplicati e commenti alla griglia
* [Fotogrammi] Agganciare nuovi fotogrammi e commenti alla griglia
* [Content] &quot;Curvatura uniforme&quot;: aggiungete una nota sul supporto degli Affiancamenti nella descrizione
* [3DView]&#x200B;[IRay] Consente l&#39;assegnazione dell&#39;output int al parametro enum
* [AxF] Aggiungi proprietà sul modello di camice trasparente
* [AxF] Miglioramento della gestione degli errori durante l’esportazione
* [AxF] Miglioramento dei materiali GLSLFX e MDL per la rappresentazione &quot;SVBRDF&quot; come memorizzati in un file AXF
* [AxF] Rimuovere la proprietà &#39;CC No Refraction&#39; dal modello &#39;AxF to AxF&#39;
* [AxF] Rinomina le proprietà &quot;properties.has\_xxx&quot; in &quot;features.has\_xxx&quot;
* [AxF] Aggiorna il modello per includere tutte le proprietà utilizzate dai nostri shader SVBRDF

<b>Corretto:</b>

* [vista 3D] Arresto anomalo durante la reimpostazione di un parametro Int MDL mappato a un enumeratore MDL
* [vista 3D] Widget errati per le proprietà dello shader SVBRDF quando il materiale viene reimpostato dopo la modifica della scena 3D
* [vista 3D] Widget errati per le proprietà dello shader SVBRDF quando non viene applicato alcun grafico
* [vista 3D] Il pulsante &#39;Mostra ambiente&#39; è disabilitato per le nuove visualizzazioni senza file SBSSCN predefinito
* [vista 3D] Il passaggio dal modulo di rendering Iray a OpenGL disconnette l’output di un grafico
* [AxF] La variante Fresnel non viene aggiornata dall&#39;output del grafico
* [AxF] Le etichette delle proprietà degli shader AxF sono formattate in modo incoerente
* [AxF] L&#39;avviso relativo alle risorse non modificate viene visualizzato solo in Console
* [Content] &quot;Non uniforme&quot; non viene scritto in modo uniforme in tutti i nodi
* [Content] Dispersione sulla spline: pattern mancanti sulle spline del ponte
* [Content] Mappatura spline: si verifica un blocco quando si imposta un valore &#39;Quantità segmento&#39; negativo
* [Content] &#39;Simmetria&#39;: etichette mancanti e incoerenti
* [Grafico] I commenti esistenti sono leggermente sfalsati
* [Sicurezza] Vulnerabilità di lettura dei file RAS che analizzano elementi fuori limite

### 13.1.1

*(Rilasciato L&#39;8 Febbraio 2024)*

<b>Aggiunto:</b>

* [AxF] Aggiungere proprietà booleane hasClearCoat, hasSheen e così via.
* [AxF] Aggiungi alcune proprietà mancanti
* [AxF] Consenti importazione EP-SVBRDF
* [AxF] Rinomina proprietà &quot;anisotropiche&quot;, &quot;fresnel&quot; e &quot;fresnel variant&quot;
* [AxF] Aggiornamento ad AxF-Editing 1.0.0
* [Grafico] Incolla sulla posizione del mouse se la posizione all&#39;interno della vista Grafico
* [UX] Aumenta il height del campo di testo &quot;Descrizione&quot; del Fotogramma e del commento
* [UX] Attivare i campi dell&#39;edizione di testo durante la creazione di Fotogrammi, commenti o Segnaposti

<b>Corretto:</b>

* [AxF] I valori della mappa &quot;Colore Specular&quot; non sono corretti durante l&#39;esportazione
* [AxF] L’anteprima e la texture non vengono visualizzate correttamente nella finestra di dialogo &quot;Importa AxF&quot;
* [AxF] La proprietà &#39;CC No Refraction&#39; non viene inserita correttamente nel modello &#39;AxF to AxF&#39;
* [Content] &quot;Flood Fill alla posizione&quot; è assente dalla libreria
* [Content] &#39;Splatter Circular&#39;: i valori negativi &#39;Pattern Amount&#39; generano calcoli molto lunghi e intensi
* [Content] &#39;Elenco unione spline&#39;: ordine di input errato
* [Dipendenze] La dipendenza viene rimappata alla relativa copia dopo essere stata salvata come copia
* [Fotogrammi] Il pulsante &quot;Abilita marcatura HTML&quot; non viene attivato quando si annulla l’utilizzo
* [Fotogrammi] La selezione di un fotogramma e il suo contenuto provoca lo spostamento dell’intero contenuto del fotogramma durante l’espansione automatica
* [Grafico] I commenti duplicati dai commenti associati vengono sempre inseriti all’origine del grafico
* [Grafico] L’interruzione di riga nel commento è più severa durante la creazione
* [Publish] Imposta il percorso predefinito per la pubblicazione SBSAR sulla cartella &quot;Documenti&quot;
* [SBSAR] La ripetizione del caricamento SBSAR lo rende modificabile e i suoi dati possono andare persi

### 13.1.0

*(Rilasciato il 12 dicembre 2023)*

<b>Aggiunto:</b>

* [Fotogrammi] Espansione automatica
* [Fotogrammi] Modificare le regole per definire quando un oggetto appartiene a un fotogramma
* [Fotogrammi] Disattiva il ridimensionamento del testo per la descrizione dei fotogrammi
* [Fotogrammi] Adatta dimensioni a contenuto
* [Fotogrammi] Nuovo stato predefinito, passaggio del mouse e stati selezionati
* [Fotogrammi] Aggancia a griglia grande
* [Fotogrammi] Codice HTML di supporto per la descrizione dei Fotogrammi
* [Fotogrammi] Aggiornamento delle zone di interazione
* [Fotogrammi] Aggiorna aspetto visivo
* [Grafico] Crea il nodo al centro del collegamento visibile anziché al centro del collegamento
* [Grafico] Visualizza le proprietà di un elemento se è l&#39;unico elemento con proprietà disponibili in una selezione
* [Grafico] Rimuovi l&#39;opzione &quot;Ridimensionamento&quot; per i commenti nel grafico
* [Grafico] Agganciare i nodi sulla griglia principale durante l&#39;operazione di copia/incolla
* [UX] Consenti ricerca fuzzy nel menu Nodo e Ricerca libreria
* [UX] Eseguire il ciclo continuo dell&#39;elenco dei menu Nodo
* [AxF] Supporto dell&#39;esportazione AxF
* [AxF] Disattiva AxF su Linux
* [API] Imposta la proprietà &quot;Visible if&quot; dei parametri del grafico, degli input e degli output utilizzando l’API Python
* [API] Imposta l’ordine di I/O del grafico utilizzando l’API Python
* [Dipendenze] Aggiorna Incremento a 1.80.0
* [Dipendenze] Aggiornare OpenSubdiv alla versione 3.5.x
* [Dipendenze] Aggiornamento di gcc alla versione 11.2.1 - Problema con Iray/MDL C++20
* [Dipendenze] Aggiornamento dell’SDK FBX al 2020.3
* [Dipendenze] Aggiorna NGL in 1.35.0.20
* [Gestione colore] Aggiungi il supporto per i display ICC OCIO
* [Livelli] Aggiungi un modo per ripristinare l’istogramma
* [Python] Avvisa gli utenti se non è possibile importare QtForPython
* [Vista 2D] Salva lo stato delle opzioni di visualizzazione
* [vista 3D] Aggiungere la tecnica Posizione allo shader informazioni trama
* [Esporta] Aggiungi un pulsante &quot;Salva impostazioni&quot; per salvare le modifiche alle opzioni di esportazione

<b>Corretto:</b>

* [vista 3D] Impossibile assegnare una texture a un input di tipo texture\_2d di un materiale MDL
* [AxF] Gli identificatori del grafico nell&#39;elenco dei modelli possono essere vuoti
* [AxF] Il campo modello grafico Substance è vuoto per impostazione predefinita
* [Content] Atlas scatter: comportamento errato in casi specifici
* [Content] Mappatura Flood Fill: output vuoto quando tutte le forme hanno la stessa dimensione Bbox
* [Content] Riempimento a posizione: artefatti di imprecisione in alcune situazioni
* [Content] Output &#39;Specular&#39; errato nel nodo &#39;BaseColor/Metallic/Roughness converter&#39;
* [Contenuto] Maschera su tracciato non funziona in verticale non quadrato
* [Content] Descrizione mancante per i nodi Valore di input, Scala di grigi di input, Colore di input e Output
* [Content] Descrizione mancante per i nodi Set e Sequence
* [Content] Splatter forma: artefatti di imprecisione nell&#39;output &#39;Splatter data 2&#39;
* [Engine] I booleani nei Processori di valori restituiscono sempre &#39;False&#39; (solo Apple Silicon)
* [Esplora risorse] L&#39;ordine dei pulsanti della barra degli strumenti non è coerente tra i sistemi operativi
* [Fotogrammi] Non acquisire i nodi quando si sposta un fotogramma con il modificatore CTRL
* [Mappa sfumatura] l’opzione ripristina tutto dovrebbe ripristinare anche il widget sfumatura
* [GraphRender] Alcuni nodi vengono renderizzati in nero quando si modifica in modalità di anteprima
* [Grafico] L’anteprima &quot;Valore di input&quot; è bloccata su &quot;False&quot; quando si modifica il valore booleano predefinito (solo Apple Silicon)
* [Grafico] I nodi punto vicini al bordo del Fotogramma non vengono spostati dal Fotogramma
* [Interoperabilità] L&#39;icona di reinvio non viene aggiornata dopo l&#39;invio a Substance 3D Stager
* [MDL] Impossibile modificare la rugosità nei nodi in cui è disponibile questo parametro
* [MDL] Connessioni non valide nel modello &#39;AxF to Rugosità metallica&#39;
* [UI] La finestra &quot;Esporta output&quot; può essere ridotta a icona (solo Windows)
* [UI] Le immagini appaiono pixelate nella schermata Info su quando si utilizza il ridimensionamento della visualizzazione
* [UI] Strumenti di allineamento dei nodi nella barra degli strumenti del grafico creazione di più passaggi di annullamento

### 13.0.2

*(Rilasciato il 27 luglio 2023)*

<b>Aggiunto:</b>

* [Grafico a funzioni] Aggiungi variabile di sistema $getPhysicalSize
* [Schermata Home] Supporto per l’apertura di file SBS tramite trascinamento
* [Content] Mappatura spline/Mappatura flusso spline : Aggiungi parametro &#39;Correzione non quadrata&#39;

<b>Corretto:</b>

* [Schermata Home] Non visualizzare la schermata Home quando un file viene inviato da un altro software
* [Schermata Home] Stato errato dell’icona di Designer nella barra degli strumenti di Windows
* [Content] Atlas splitter: descrizione non corretta
* [Content] Valore di riferimento errato nella funzione &#39;Linear to sRGB (luminanza)&#39;
* [Content] Lo strumento di visualizzazione dei numeri non supporta risoluzioni non quadrate
* [Content] Elenco punti: il valore minimo del parametro &#39;Point number&#39; non è corretto
* [Content] Ombra esterna forma: l&#39;ombra può scomparire quando l&#39;Affiancamento è disattivato
* [Contenuto] Spline (Poly Quadratic): anteprima non corretta delle tangenti e del thickness con risoluzioni non quadrate
* [Content] Spline (Poly Quadratic): le etichette dei punti non vengono nascoste quando si utilizzano le opzioni di connessione di inizio/fine
* [Content] Bridge spline (elenco): il parametro &#39;Correzione non quadrata&#39; non ha effetto
* [Contenuto] Spline Cubic: il parametro di correzione non quadrato non ha effetto sull’output di anteprima
* [Contenuto] Mappatura spline: rendering errato quando la spline ha un thickness molto piccolo
* [Content] Nodi spline: descrizione del segno alfa invertito nella descrizione del comando Spine Coords
* [Content] Nodi spline: il parametro &quot;Correzione non quadrata&quot; non ha effetto sull&#39;output di anteprima
* [Content] Rendering spline: il formato di output è assoluto 32F
* [Content] Rendering spline: l&#39;output è bloccato nell&#39;intervallo [0, 1]
* [Contenuto] Thickness di campionamento spline: la spline può essere sottratta in valori negativi
* [Contenuto] Selezione spline: per impostazione predefinita, le spline vengono chiuse con un singolo segmento
* [Arresto anomalo]&#x200B;[Cooker] Arresto anomalo durante il caricamento di grafici specifici
* [Arresto anomalo]&#x200B;[UI] Arresto anomalo quando si abilitano i menu dopo aver caricato il pacchetto dalla schermata iniziale
* [API] Il collegamento &quot;Documentazione utente&quot; nel riferimento agli script è obsoleto
* Impossibile aprire la funzione di Processore di valori [Properties] in un grafico bloccato
* [Publish] Impossibile pubblicare pacchetti contenenti grafici MDL
* [UI] L’opzione &quot;Gestisci account...&quot; è disattivata nel menu Aiuto
* [UI] Voci mancanti nel menu Aiuto quando si apre Designer tramite un file

### 13.0.1

*(Rilasciato Il 27 Giugno 2023)*

<b>Aggiunto:</b>

* [Content] Spline (Poly Quadratic), Elenco punti: aggiungete il nome dei punti nell&#39;output di anteprima
* [Content] Mappatura spline: aggiungete un parametro per spostare il centro del profilo del cilindro
* [DotNode] Ordina l&#39;elenco dei portali di input in ordine alfabetico

<b>Corretto:</b>

* [Contenuto] Risultato errato in diversi nodi della spline quando si utilizza la distribuzione uniforme
* [Content] Errori minori nelle descrizioni comandi dei nodi Spline &amp; Path
* [Content] Trasforma quadrupla su tracciato: i valori predefiniti p01 e p10 sono invertiti
* [Content] Trasforma quadrupla: il risultato non è corretto in una situazione specifica
* [Contenuto] Cerchio spline: il risultato &quot;Capovolgi direzione&quot; non è corretto quando non si utilizza la distribuzione uniforme
* [Contenuto] Cerchio spline: le tangenti non sono corrette durante la regolazione dei parametri di spirale e dimensione
* [Content] Mappatura flusso spline: striature nere nel risultato quando si utilizza la potenza a spirale elevata in Spline Circle
* [Content] Mappatura spline / Mappatura UV: il colore di sfondo non funziona
* [Content] Mappatura spline: il height di base è 0, con conseguente ritaglio
* [Content] Mappatura spline: il height spline viene modificato dal moltiplicatore di input anche quando l&#39;input non è collegato
* [Content] Mappatura spline: le estremità spline che soddisfano un bordo immagine non vengono mappate
* [Content] Mappatura spline: la Scala UV Y non ha effetto quando si utilizza una forma non piana
* [Content] Mappatura spline: combattimento a Z durante il rendering di spline sovrapposte dello stesso height
* [Content] Spline Poly Quadratic: il risultato &#39;Capovolgi direzione&#39; non è corretto quando non si utilizza la distribuzione uniforme
* [Content] Rendering spline: i giunti non vengono gestiti in modo uniforme tra le opzioni Stile spline
* [Content] Rendering spline: l&#39;ultimo segmento non viene disegnato
* [Contenuto] Rendering spline: la correzione non quadrata non viene applicata correttamente
* [Contenuto] Il colore della mappatura UV viene visualizzato due volte nella libreria
* [DotNode] L&#39;area di aggancio della connessione non viene aggiornata dopo la disattivazione del limite di ridimensionamento del testo
* [DotNode] La creazione tramite menu di scelta rapida è interrotta
* [DotNode] La posizione del nome del portale di input non viene modificata dopo l&#39;annullamento o la ripetizione di una modifica del nome
* [GraphRender] Troppi errori durante la modifica di un grafico a funzioni
* [Grafico] La posizione del widget di trasformazione non viene aggiornata correttamente
* [Localizzazione] I parametri &#39;Soft range&#39; e &#39;Hard range&#39; non sono localizzati nei grafici MDL
* [Parametri] Le modifiche consecutive al testo non vengono registrate nello stack di cronologia
* [Parametri] Hitbox per spostare i parametri di input del grafico nell&#39;elenco non è affidabile
* [Proprietà] Un clic semplice è considerato come un doppio clic sul widget della casella di selezione nei progetti pesanti
* [Publish] L’ordine delle risorse nel pacchetto non viene mantenuto nella risorsa pubblicata

### 13.0.0

*(Rilasciato Il 6 Giugno 2023)*

<b>Aggiunto:</b>

* [Grafico] Nodo portale
* [Onboarding] Nuova schermata iniziale
* Nodo [Content] Spline (Cubic)
* Nodo spline (poli quadratico) di [Content]
* [Content] Spline Circle, nodo
* [Content] - Nodo elenco punti
* Nodo [Content] Spline Bridge (2 spline)
* Nodo [Content] Spline Bridge (List)
* [Content] Spline - Aggiungi nodo
* [Content] Spline Seleziona nodo
* [Contenuto] Nodo Elenco unione spline
* [Content] Spline 2D nodo di Trasforma
* [Contenuto] Nodo Alterazione spline
* [Content] Spline Nodo Height di esempio
* [Content] Spline Nodo Thickness di esempio
* [Content] Nodo Rendering spline
* [Content] Dispersione sul nodo Colore spline
* [Contenuto] Dispersione sul nodo Scala di grigi spline
* [Content] Nodo colore di Spline Mapper
* [Content] Spline Mapper Nodo in scala di grigi
* [Content] Spline Bridge Mapper Nodo colore
* [Content] Spline Bridge Mapper Nodo in scala di grigi
* [Content] Nodo Mappatore flusso spline
* [Content] Nodo colore mappatore UV
* [Contenuto] Nodo in scala di grigi con mappatura UV
* [Content] Percorsi al nodo Spline
* Nodo [Contenuto] Maschere su tracciati
* [Content] Nodenode Trasforma tracciati 2D
* Nodo poligono [Content] Paths
* [Contenuto] Nodo Anteprima tracciati
* [Contenuto] Nodo Alterazione tracciati
* [Content] Seleziona tracciati, nodo
* [Content] Nodo processore vertici tracciati
* [Content] Elaboratore vertici tracciati Nodo semplice
* [Content] Trasforma quadruplo nel nodo Percorso
* [Content] Occlusione ambientale con ray tracing v2
* [Contenuto] Normale curvato con ray tracing v2
* [Content] Ombre con ray tracing v2
* [Engine] Aggiornamento alla versione 9
* [Engine] Nodo loop nei grafici di funzione
* [Motore] Aggiungi modalità solida a Sfumatura
* [Engine] Nodo atomic pow() nel grafico delle funzioni
* [Engine] Aggiungi opzioni di disposizione dei bordi (blocco a spigolo / ripetizione) nel nodo Sampler
* [Engine] Campionamento più vicino nel nodo Altera e Alterazione direzionale
* [Motore] Aggiungete una modalità &quot;punchthrough alfa&quot; al filtro Nitidezza per gli input di colore
* [Engine] FxMap: morphlet Emisfero
* [Engine] Operazioni Atomic Get/Set nei grafici delle funzioni
* [Motore] Funzioni: utilizzare la funzione precisa di log/log2/exp, 2pow - Unificare le funzioni tra la cucina e il motore
* [Engine] Aggiunge un parametro di &quot;offset intensità&quot; al filtro di Alterazione direzionale
* [API] Supporto della gestione dei predefiniti per la composizione di grafici
* [Funzioni] Modificare il nome di input per le funzioni nodi atomici
* [Localizzazione] Aggiungere le lingue portoghese (Brasile), italiano (Italia) e spagnolo (Spagna)
* [Localizzazione] Rispetta la regola &quot;Lingua (Paese)&quot; nell’elenco delle lingue
* [Predefiniti] Disattiva i pannelli &quot;Anteprima&quot; e &quot;Predefiniti&quot; nelle proprietà del grafico quando si utilizza la modifica in contesto
* [Grafico modelli Substance] Fine del supporto dei grafici modelli Substance

<b>Corretto:</b>

* [vista 3D] La visualizzazione di stringhe lunghe nelle statistiche delle scene è tagliata (solo macOS)
* [API] Il modulo &#39;structure::Structure&#39; è ancora incluso nel riferimento API
* [API] I nodi dei punti nei grafici MDL non hanno definizioni né proprietà
* [API] Comportamento errato durante l&#39;impostazione del parametro dei nodi di funzione
* [Content] Voronoi 3D e i nodi 3D voronoi fractal generano un avviso di cottura
* [Engine] Il parametro &#39;Intensity Map Offset&#39; non ha alcun effetto sui dati in scala di grigi nel motore SSE2
* [Explorer] È possibile eliminare l&#39;i/o del grafico
* [Graph] La bitmap viene ignorata quando viene utilizzata nelle istanze
* [Grafico] Posizione del nodo punto errata durante la creazione del nodo da un nodo
* [Grafico] Attivazione errata nella finestra di dialogo &#39;Esporta parametro&#39; quando si utilizza il tasto &#39;Invio&#39;
* [Grafico] Risultato errato nella scansione dell&#39;istogramma con bitmap nella modifica del contesto
* [Localizzazione] Risolvere vari problemi di ritaglio
* arresto anomalo di [Parameters] quando si elimina un parametro di input
* [Publish] I grafici nelle cartelle vengono spostati nella cartella principale nel pacchetto pubblicato
* [Resources] Arresto anomalo durante l&#39;aggiornamento di una risorsa caricata sul disco
* [VisibleIf] Correggere la regressione nella valutazione della visibilità condizionale

## Versione 12

### 12.4.1

*(Rilasciato: 30 marzo 2023)*

**Aggiunto:**

* [Cooker]&#x200B;[Grafico] Tenere in considerazione i tag di trasformazione EXIF nel file JPEG
* [Security] Aggiornamento a USD 23.02
* [Sicurezza] Rimuovi il supporto per l&#39;importazione di formati di file Collada (.dae)
* [Modelli di Substance] Avvertenza sulla fine del ciclo di vita dei grafici dei modelli di Substance nella prossima versione principale

**Corretto:**

* [vista 3D]&#x200B;[ASM] Rivestimento dell&#39;artefatto di rugosità quando si utilizza CoatNormal
* [Content] Il parametro &#39;Gradient Filled Cella&#39; del nodo Alveolus è invertito
* [Content] Il numero di input dei nodi Multi-Switch non è bloccato
* [Contenuto] Avviso di cottura nel nodo Normale di Generator Scratches
* [Data] Arresto anomalo di caricamento manuale del pacchetto dopo aver annullato il caricamento precedente
* [Dati] Arresto anomalo quando si annullano rapidamente più operazioni del grafico fino al carico del pacchetto

### 12.4.0

*(Rilasciato il 31 gennaio 2023)*

**Aggiunto:**

* [vista 3D] Aggiungi tutte le opzioni del menu Visualizza come pulsanti della barra degli strumenti
* [API] Consenti l’aggiunta di azioni alle barre degli strumenti della visualizzazione grafico
* [API] Consenti di creare, modificare o valutare un grafico del modello Substance dall’API
* [Gestione colore] Migliorare la qualità delle LUT 3D eseguite i baking in modalità ACE
* [Documentazione] Progetti di esempio per Substance grafici di composizione
* [Documentazione] Progetto di esempio per i grafici delle funzioni
* [Explorer] Consente di spostare il grafico e le risorse da un elemento padre a un altro senza chiudere o invalidare i widget
* [Editore sfumatura] Seleziona il segnaposto su cui si fa clic durante la visualizzazione dell’editor delle sfumature
* [Grafico] Aggiungere l&#39;opzione nel menu di scelta rapida di un nodo per selezionare tutti i relativi figli
* [Grafico] Pulisci lo strumento grafico per rilevare e rimuovere i nodi inutilizzati in tutti i tipi di grafico e i grafici delle proprietà
* [Grafico] Trasforma l&#39;input dell&#39;immagine in scala di colori/grigi
* [Parametri] Aggiungere un blocco ai widget integer2
* [Parametri] Consente di digitare formule di base come parametro
* [Substance modello] Attiva/disattiva per passare da valori a icone per i nodi di valori e viceversa
* [UI] Pulsante per generare un valore casuale quando è richiesto un valore di inizializzazione casuale
* [UI] L’elemento attivo non è evidenziato nel browser Scena
* [UX] Reimposta gli intervalli del cursore quando il loro valore viene reimpostato

**Corretto:**

* [API] SDProperty.getDefaultValue() restituisce quasi sempre Nessuno
* [vista 3D] Il valore della proprietà &quot;Normale a livello di DirectX&quot; non è condiviso tra i moduli di rendering
* [vista 3D] La visualizzazione delle statistiche della scena viene allungamento quando la finestra della vista è piccola
* [vista 3D] La proprietà di visualizzazione Wireframe non è stata salvata
* [Contenuto] I parametri del colore Sfocatura radiale non hanno alcun effetto sul canale alfa
* [Localizzazione] Ulteriori cursori e pulsanti vengono visualizzati in Proprietà OpenGL dell&#39;ambiente.
* arresto anomalo [MDL]&#x200B;[Modello Substance] durante l&#39;eliminazione di nodi esposti
* [Preferenze] Il file predefinito\_config non viene mai ricreato se viene eliminato
* [Modello Substance] Parametro di riordinamento Arresto anomalo che non viene visualizzato a livello di istanza

### 12.3.1

*(Rilasciato il 24 novembre 2022)*

**Aggiunto:**

* [3DView] Rendering ottimizzato per scene con molti materiali
* [3DView] Visualizzare gli output di un grafico del modello Substance quando viene rilasciato da Esplora risorse
* [Licenza] Clean legacy system per utenti Linux
* [Onboarding] Aggiorna la trasparenza dello sfondo
* [Modelli di Substance] Visualizza un avviso in vista grafico quando input e output condividono lo stesso identificatore

**Corretto:**

* [Risorse 3D] &quot;Guida > Risorse Substance 3D&quot; è erroneamente destinato a Creative Cloud Desktop su Linux
* [vista 3D] I materiali non vengono creati quando viene caricata la trama
* [vista 3D] L&#39;elenco dei materiali si apre quando si rilascia il grafico del modello Substance nella finestra della vista
* [Explorer] Impossibile eliminare la selezione con la tastiera se è incluso un grafico del modello Substance
* [Esplora] Arresto anomalo durante l&#39;apertura del menu contestuale dell&#39;elemento materiale di una risorsa trama in Mac
* [Grafico] Le istanze le cui immagini di input dipendono da Valori generano risultati errati nei nodi successivi
* [Grafico] Risultato errato quando si utilizza la catena di grafici secondari con la modifica contestuale dei grafici abilitata
* [MDL] Arresto anomalo durante il caricamento di un grafico MDL che fa riferimento a un grafico di composizione con output obsoleti
* [MDL] Il nodo 2D Texture non funziona più
* [Onboarding] Testi ritagliati e non localizzati
* [Onboarding] I pannelli non vengono visualizzati correttamente quando si avvia l’app aprendo un file
* [Preferenze] La cache delle immagini ignora il percorso dei file temporanei impostato dall&#39;utente
* [Proprietà] Le modifiche eseguite nei pannelli di anteprima/predefiniti vengono unite nella pila di annullamento
* [Scelta rapida da tastiera] Le Scelte rapide da tastiera assegnate a nodi obsoleti creano conflitti e non possono essere pulite
* [Substance modelli] Arresto anomalo quando si chiude un pacchetto dopo aver eseguito azioni specifiche
* [Modelli di Substance] I nodi delle istanze e i collegamenti dai pacchetti riposizionati non vengono aggiornati correttamente
* [Modelli di Substance] L&#39;annullamento dell&#39;eliminazione dei grafici secondari non aggiorna i nodi delle istanze e i collegamenti in modo coerente
* [Modelli di Substance] Il valore aumenta improvvisamente troppo velocemente nel nodo di Trasforma
* [UI] Le icone di avviso della proprietà &quot;Visible if&quot; non dispongono di una descrizione comandi
* [UI] Il testo delle informazioni sull&#39;immagine è troppo scuro nella finestra della vista di vista 2D
* [Annulla] Quando si sposta un widget posizione in modalità di anteprima vengono memorizzati tutti i valori intermedi

### 12.3.0

*(Rilasciato il 6 ottobre 2022)*

**Aggiunto:**

* [Generale] Pannello Onboarding per accogliere nuovi utenti
* [Generale] Novità del pannello per migliorare la ricerca di nuove funzioni
* [Modello Substance] Supporto di sottografi e istanze
* [Modello Substance] Supporto Visibile se per i parametri esposti
* [Modello Substance] Aggiunta del supporto dei nodi di output
* [Modello Substance] Nodo offset curva
* [Modello Substance] Nodo di ripristino della curva
* [Modello Substance] Nodo di arrotondamento della curva
* [Modello Substance] Nodo di suddivisione della curva
* [Modello di Substance] Nodo dell&#39;innesto
* [Modello Substance] Aggiornamento del nodo &quot;Filtra scena&quot;
* [Modello Substance] Rendere individuabili i nodi non atomici nel menu Nodo
* [Modello Substance] Aggiungere l&#39;azione &quot;Apri riferimento&quot; nel menu di scelta rapida di un nodo di variante
* [Substance modello] Aggiungere un&#39;azione &quot;Visualizza in 3DView&quot; nel menu contestuale dei nodi che possono essere inviati a 3DView
* [Substance modello] Visualizza automaticamente le proprietà di un nodo dopo averlo esposto
* [Substance modello] Finestra Crea &quot;Grafico nuovo modello Substance&quot; con elenco dei modelli
* [UI] Migliorare la coerenza delle opzioni di salvataggio delle immagini in vista 2D e vista 3D
* [UI] Rinomina &quot;Collega > Trama 3D&quot; in &quot;Collega > Scena 3D&quot; nel menu di scelta rapida di Explorer
* [UI] Il ripristino del layout ora si applica a tutte le finestre mobili
* [UI] Usa l’etichetta &quot;Visualizza output in vista 3D&quot; nei menu di scelta rapida per i grafici
* [Library] Supporta i grafici non atomici dei modelli Substance
* [SBSAR] Descrizione dei grafici di supporto nella SBSAR
* [Shader] Imposta il valore predefinito del fattore di tassellatura su 1 per tutti gli shader
* [UI] Esporre il widget a 2 pulsanti per i parametri booleani
* [Engine] Aggiornamento alla versione 8.6.4
* [Steam] Versione ottimizzata per chipset Apple Silicon (Apple M1 / M2)

**Corretto:**

* [UI] Risoluzione dei problemi di ridimensionamento per schermi ad alto DPI
* [UI] Modello &#39;$(udim)&#39; mancante dall&#39;elenco nella finestra di esegue i baking
* [UI] Arresto anomalo durante la visualizzazione del menu Nodo sul bordo destro dello schermo (solo macOS)
* [UI] Il pulsante dell’estensione nel menu della vista 3D non è visibile
* [UI] Il menu dell&#39;estensione della barra degli strumenti Grafico è incompleto
* [UI] Valore del widget del parametro errato dopo aver annullato l’attivazione dell’intervallo rigido
* [Vista 3D] Le impostazioni di shader non predefinite vengono perse su Iray da una sessione a un&#39;altra
* [Baker] Arresto anomalo durante il caricamento di una finestra eseguita i baking con una scena senza trame
* [Function] Arresto anomalo durante la copia di un&#39;istanza nel grafico a cui fa riferimento
* [Funzione] Correggere un possibile arresto anomalo durante la manipolazione dei nodi
* [Globalizzazione] Il corsivo non è sempre disabilitato correttamente in giapponese, coreano e cinese
* [Grafico] identificatore di fallback errato per i nuovi grafici MDL e Substance
* [Grafico] I parametri ereditati guidati da valori a volte vengono calcolati in modo errato
* [GraphRender] Arresto anomalo durante il cambio di motore durante l&#39;elaborazione del grafico ad alta risoluzione (solo macOS)

### 12.2.1

*(Rilasciato il 4 agosto 2022)*

**Corretto:**

* [Grafico] Risultati errati quando si modifica la dimensione principale del grafico
* [Arresto anomalo] Arresto anomalo durante l’elaborazione del grafico composizione Substance a una risoluzione molto elevata
* [Arresto anomalo] Arresto anomalo quando si esaurisce la memoria durante il caricamento del pacchetto
* [Arresto anomalo] Arresto anomalo di utilizzo della parentesi quadra nelle annotazioni del parametro esposto in un grafico del modello Substance
* [Arresto anomalo] Migliorare la stabilità del rendering dei grafici di composizione delle Substance
* [Iray] Aggiornamento alla versione 2021.1.6

### 12.2.0

*(Rilasciato il 19 luglio 2022)*

**Aggiunto:**

* [Apple] Supporto nativo per Apple Silicon (M1) (solo versione di Creative Cloud)
* [Grafico del modello Substance] Visualizza le descrizioni dei nodi nella vista Grafico
* [Grafico del modello Substance] Visualizza le descrizioni dei nodi nella libreria
* [Grafico del modello Substance] Aggiungi una voce di menu contestuale ai nodi di anteprima
* [Grafico del modello Substance] Consenti all&#39;utente di creare scelte rapide per la creazione di nodi
* [UI] Aggiungi l’opzione &quot;Visualizza output in vista 2D&quot; nel menu di scelta rapida del grafico di composizione
* [UI] Suddividi l’impostazione &quot;Visualizzazione automatica degli output&quot; in impostazioni specifiche per vista 2D/vista 3D
* [UI] Aggiungi freccia a discesa e descrizione comandi al pulsante &quot;Visualizza output&quot; nella barra degli strumenti di vista 2D
* [UI] Rimodellare e riordinare gli elementi nel pannello Informazioni di Esplora risorse
* [Gestione colore] Aggiungi gli spazi colore di esportazione &quot;Linear Adobe RGB (1998)&quot; e &quot;Adobe RGB (1998)&quot; per l&#39;esportazione di ACE
* [Gestione colore] Aggiungi spazio cromatico di lavoro &quot;Linear Adobe RGB (1998)&quot; per ACE Adobe
* [Gestione colore] Aggiungi supporto per display ICC OCIO
* [Gestione colore] Nascondi lo spazio colore di lavoro di Adobe RGB dalle preferenze ACE
* [Gestione colore] Migliorare la qualità delle LUT 3D eseguite i baking in modalità ACE
* [Gestione colore] Utilizza il nuovo back-end GPU nel visualizzatore 3D
* [Localizzazione] Aggiornamento completo della lingua coreana
* [Engine] Aggiornamento alla versione 8.6.0
* [Grafico] Assegna un identificatore grafico predefinito quando la proprietà viene lasciata vuota
* [Library] Disattiva i collegamenti ipertestuali delle descrizioni comandi per i nodi non di istanza
* [NewProject] Aggiorna risoluzione predefinita
* [Modelli] Aggiungi modello CLO
* [API] Esporre la proprietà defaultParentSize per gli oggetti SDSBSCompGraph
* [Dipendenze] Aggiorna Alembic alla versione 1.8.3
* [Dipendenze] Aggiornamento di AXF alla versione 1.9.0
* [Dipendenze] Aggiornamento della versione avanzata alla versione 1.76
* [Dipendenze] Aggiornamento FBX alla versione 2020.2.1
* [Dipendenze] Aggiorna IRay alla versione 2021.1.0
* [Dipendenze] Aggiornamento OpenColorIO alla versione 2.1.1
* [Dipendenze] Aggiorna OpenEXR alla versione 3.1.5
* [Dipendenze] Aggiorna TBB alla versione 2020.3
* [Dipendenze] Aggiorna USD alla versione 0.22.3
* [Rimuovi] Disattiva la funzione effetti post (Sì)
* [Rimuovi] Rimuovi il comando &quot;Salva rendering su Artstation&quot; dal menu vista 3D

**Corretto:**

* [Modelli Substance] L&#39;intervallo rigido impostato sul parametro esposto viene salvato quando si annulla l&#39;esposizione
* [Modelli di Substance] L&#39;Identificatore non è di facile utilizzo sui nodi costanti
* [Substance modelli] Miglioramento della ricerca in base alla compatibilità dei nodi
* [UI] L&#39;ordine del sottomenu &quot;Nuovo&quot; non è corretto per le risorse della cartella
* [UI] La dimensione predefinita della finestra principale è molto piccola
* [UI] Le barre degli strumenti non sono interessate dall’opzione &quot;Ripristina layout&quot;
* [UI] Griglia di trasparenza visibile sull&#39;icona della risorsa font in Esplora risorse
* [Cooker] I grafici di composizione istanziati nel grafico MDL vengono sempre completamente ricolorati
* [Grafico] Arresto anomalo quando si incolla un nodo copiato da un grafico con identificatore vuoto
* [MDL] Arresto anomalo durante la chiusura di un grafico MDL specifico
* [Prestazioni] L&#39;applicazione non risponde durante il caricamento di pacchetti di grandi dimensioni
* [Resources] Le risorse Scena 3D possono essere importate in un caso specifico

### 12.1.1

*(Rilasciato il 7 giugno 2022)*

**Corretto:**

* [Content] La risorsa &quot;bluenoise\_256&quot; ha un attributo &quot;colorspace&quot; definito in alcuni nodi
* [Content] I nodi &quot;Ottieni dimensioni&quot; non vengono visualizzati nella libreria e la versione in scala di grigi ha un&#39;etichetta errata
* [Content] Il parametro &quot;Numero colore casuale&quot; nei nodi Voronoi 2D non ha alcun effetto
* [SBSRender] L’esportazione di un grafico in EXR non genera lo stesso bpc di Designer
* [Modelli Substance] &quot;Tipo gamma&quot; non dovrebbe apparire nelle proprietà dei parametri esposti
* [Modelli di Substance] Arresto anomalo di utilizzo della parentesi quadra nelle annotazioni del parametro esposto

### 12.1.0

*(Rilasciato il 26 aprile 2022)*

**Aggiunto:**

* [Principale] Nuovo contenuto per i grafici dei materiali
* [Principale] Invio di materiali a Stager
* [Principale] Supporto dei file USD
* [Principale] Miglioramento della segnalazione degli errori nell’interfaccia utente
* [Principale] Nodi di Gestione scene per i grafici dei modelli
* [Contenuto] Aggiungi più opzioni ai Rumori Perlin 3D (Affiancamento, assoluto...)
* [Content] Nuovo nodo frattale con disturbo ridotto 3D
* [Content] Nuovo nodo Scostamento Texture 3D
* [Content] Nuovo nodo Posizione Texture 3D
* [Content] Nuovo nodo Superficie di rendering Texture 3D
* [Content] Nuovo nodo Volume rendering Texture 3D
* [Content] Nuovo nodo Signed distance field 3D
* [Content] Nuovo nodo Ritaglio automatico
* [Content] Nuove funzioni di ottimizzazione
* [Content] Nuovi nodi di Extend Shape
* [Content] Nuove Mappe Grunge
* [Contenuto] Nuovo nodo Rotazione non uniforme
* [Contenuto] Nuovo filtro Tabella area sommata
* [Content] Nuovo modulo generatore 2 casuale
* [Contenuto] Nuovo generatore pattern Triangle Grid
* [Content] Nuova versione del nodo Quantizza scala di grigi
* [Content] Nuovi rumori frattali di Voronoi e Voronoi (2D/3D)
* [Content] Threshold: aggiungi modalità di confronto &#39;Lower&#39; e &#39;Lower and equal&#39;
* [Content]&#x200B;[vista 3D] Aggiungi una trama adatta per visualizzare i tessuti alle risorse spedite
* [Substance modelli] Nuovo nodo Espandi istanze gruppo
* [Modelli Substance] Nuovo nodo Fuse
* [Substance modelli] Nuovo nodo Rinomina
* [Modelli Substance] Nuovo nodo Reparent
* [Modelli Substance] Nuovo set nodo pivot
* [Substance modelli] Aggiornamento a SDK 1.6.0
* [UI] Migliora il comportamento del menu Nodo quando si fa clic su di esso
* [UI] Apri i grafici secondari nella stessa scheda anche se bloccati
* [UI] Rimuovi il pulsante Segnaposto dalla barra del titolo del pannello Esplora risorse
* [UI] Salva l’opzione &quot;Non visualizzare più&quot; nella schermata di benvenuto nelle diverse versioni
* [ThirdParty] Aggiorna Qt (e QtForPython) alla versione 5.15.8
* [Third Party] Aggiorna Python alla versione 3.9.9
* [ThirdParty] Aggiornamento di OpenSSL a 1.1.1m
* [vista 3D] Visualizza l&#39;unità Griglia nella finestra della vista quando è attivato l&#39;helper &quot;Asse&quot;
* [Automazione] Fornisci lo strumento da riga di comando sbsbaker con Designer
* [Gestione colore] Implementazione del nuovo back-end GPU per Adobe ACE
* [Cooker] Aggiungi un&#39;opzione per cucinare un pacchetto senza timestamp
* [Grafico] Aggiungere i distintivi nel grafico FxMap
* [Library] Aggiungi un nuovo filtro per le funzioni di regolazione
* [Player] Supporto USD
* [Properties] Aggiunge un errore di avvertenza nel parametro &quot;PKG Resource Path&quot; di un nodo Bitmap quando la risorsa non viene trovata
* [Substance Engine] Aggiornamento alla versione 8.4.1
* [Yebis] Avvisa l’utente che gli effetti post Yebis verranno rimossi nella prossima versione
* [Documentazione] Nuova pagina &quot;Avvisi ed errori&quot;
* [Documentazione] Nuova pagina che descrive l’ereditarietà nei grafici di composizione della Substance
* [Documentation] Aggiornamento della sezione &#39;Iray&#39;
* [Documentazione] Aggiornamento della sezione &quot;Grafici MDL&quot;

**Corretto:**

* [UI] Problemi di ritaglio nelle descrizioni dei modelli nella nuova finestra del grafico
* [UI] Difficile leggere il testo bianco nei nodi quando si utilizza la modalità scura in macOS
* [UI] Problema di layout in alcune finestre di dialogo
* [UI] Il messaggio di avviso viene visualizzato troncato durante la creazione del grafico della funzione Substance in Esplora risorse.
* [UX] Il selettore colore si sposta verso il basso su ogni nuova apertura
* [UX] La finestra dell’editor sfumatura si sposta verso l’alto ogni volta che viene generata
* [UX] Le proprietà del grafico non vengono visualizzate automaticamente per i pacchetti caricati
* [Content] Mappatura Flood Fill: selezione di input errata in un caso specifico
* [Content] Flood Fill: pagina al vivo del testo nei pulsanti dei parametri booleani
* [Contenuto] Intervallo errato per il parametro da multi-angolo a angolo luce primo campione del nodo normale
* [Modelli Substance] Nelle proprietà del nodo viene visualizzato l&#39;identificatore anziché l&#39;etichetta
* [Substance modelli]&#x200B;[Vista 3D] Problema di aggiornamento durante la riapertura di un progetto
* [Substance models]&#x200B;[3Dview] Problema di aggiornamento quando si utilizza l&#39;anteprima wireframi
* [Parametri] Arresto anomalo quando si eliminano gli input del grafico in rapida successione in un caso specifico
* [Parametri] Arresto anomalo durante la reimpostazione di un parametro di istanza durante la modifica della relativa descrizione di riferimento
* [Bitmap] Il rilevamento UDIM non viene attivato per i file bitmap eliminati nel grafico
* [Grafico] I nodi Bitmap/SVG non vengono invalidati quando la risorsa viene modificata sul disco dopo aver caricato il pacchetto
* [GraphRender] Perdita di memoria quando la valutazione del grafico Substance viene annullata
* [Localizzazione] La stringa &quot;Ripristina tutte le mappe per questa risorsa&quot; viene visualizzata non localizzata
* [MDL] Parametro esposto inizializzato su 0 se l&#39;input è connesso a un nodo punto non connesso
* [Preferenze] Le descrizioni comandi vengono visualizzate anche quando il cursore si trova in uno spazio vuoto
* [Proprietà] Annullando una modifica del valore dello spazio colore si imposta il valore predefinito anziché in un caso specifico
* [Text] Impossibile annullare il passaggio del font a una risorsa font mancante

## Versione 11

### 11.3.3

*(Rilasciato il 1° febbraio 2022)*

**Corretto:**

* [Modelli di Substance] In alcuni casi gli intervalli possono andare persi
* [Modelli di Substance]&#x200B;[Esporta] La scala varia a seconda del tipo di file
* [Modelli di Substance]&#x200B;[Esporta] Le trame sono duplicate

### 11.3.2

*(Rilasciato il 25 gennaio 2022)*

**Aggiunto:**

* [Documentation] Aggiornamento della sezione &#39;Iray&#39;

**Corretto:**

* [Modelli di Substance] Impossibile pubblicare il pacchetto che contiene grafici di modelli di Substance
* [Substance modelli] Impossibile esportare un grafico modello in alcuni casi specifici
* [Modelli Substance] Rendete più coerenti gli intervalli dei parametri
* [MDL] Arresto anomalo durante l&#39;esportazione del file MDLE
* [MDL] File mdl errato generato quando un grafico MDL contiene nodi punto connessi a parametri esposti
* [vista 2D] Ottimizzare la visualizzazione degli strumenti di pittura
* [Content] Impostazione incoerente dei parametri relativi alle dimensioni dell&#39;output nei grafici di origine del modello
* [Proprietà] Le etichette degli intervalli soft/hard sono errate nel pannello Proprietà per i nodi esposti dei modelli MDL e Substance
* [Modelli] Aggiorna i valori predefiniti degli input nel modello &quot;Filtro Sampler&quot;

### 11.3.1

*(Rilasciato il 13 dicembre 2021)*

**Aggiunto:**

* [Grafico] Aggiungi un avviso quando si elimina un grafico utilizzato in un altro grafico/pacchetto

**Corretto:**

* [UI] L’editor colore è troppo piccolo quando si utilizza un layout dell’interfaccia utente specifico
* [UI] Arresto anomalo durante l’aggiornamento dell’elenco degli ultimi modelli utilizzati
* [UI] Evidenziazione errata nelle preferenze Scelte rapide
* [UI] La dimensione della finestra principale è troppo piccola dopo il riavvio di una sessione con finestre (solo macOS)
* [UI] Il dock ingrandito non viene ridotto a icona all’uscita (solo Windows)
* [UI] Lo spazio mancante nel tooltip del parametro &#39;Livelli in uscita alti&#39;[3DView] Axis nella vista 3D è troppo piccolo quando il rettangolo di selezione della scena è sottile
* [UI] Problema di stile su parte del testo nelle impostazioni del progetto per la lingua francese
* [Modelli di Substance] Il Blocca sui parametri esposti non viene salvato tra le sessioni
* [Modelli di Substance] Il modificatore Maiusc è ancora abilitato dopo l&#39;utilizzo della scelta rapida da tastiera di anteprima del nodo
* [Substance modelli] Alcuni nodi eliminati rimangono nel modulo SBSM esportato
* [Modelli di Substance] I nodi di destinazione della valutazione si accumulano e non vengono eliminati[API] Arresto anomalo durante il rendering del nodo Curva le cui proprietà sono state impostate tramite API
* [Baker] Il widget &quot;Colore materiale&quot; non è visibile e non funziona come previsto
* [Content] Nodo di PBR render: calcolo interno non eseguito alla risoluzione del nodo
* [Grafico a funzioni] In alcuni casi i messaggi che visualizzano i tipi previsti sono errati
* [Grafico] Input relativo all&#39;input: i parametri ereditati non sono corretti con le istanze connesse
* [MDL] Le istanze dei grafici a Substance non vengono aggiornate in modo affidabile nei grafici MDL
* [Publish] Grafico di pubblicazione non riuscita che contiene dipendenze circolari
* [Scelte rapide] Maiusc+Spazio non deve essere una scelta rapida da tastiera da tastiera assegnabile per i nodi
* [Modelli] Formato di output dei modelli personalizzati ignorato

### 11.3.0

*(Rilasciato il 24 novembre 2021)*

**Aggiunto:**

* [Modelli Substance] Aggiungere descrizioni comandi per i parametri dei nodi
* [Modelli Substance] Consente di visualizzare in sovrapposizione nella finestra della vista 3D il risultato di un nodo intermedio
* [Modelli di Substance] Migliorare la visualizzazione della visualizzazione della base
* [Modelli di Substance] Mantiene la gerarchia degli oggetti durante l&#39;esportazione di un grafico del modello Substance in .fbx
* [Modelli Substance] Supporto di più materiali nell&#39;esportazione di FBX/OBJ dal grafico del modello Substance
* [Modelli Substance]&#x200B;[Contenuto] Nodo particelle
* [Modelli di Substance]&#x200B;[Contenuto] Nodo di Trasforma generativo
* [Modelli Substance]&#x200B;[Contenuto] Nodo Pattern organico
* [Modelli Substance]&#x200B;[Contenuto] Particelle dal nodo Istanze
* [Modelli di Substance]&#x200B;[Contenuto] Nodo di potatura delle particelle
* [Modelli Substance]&#x200B;[Contenuto] Nodo tornio
* [Modelli di Substance]&#x200B;[Contenuto] Nodo shell
* [Modelli Substance]&#x200B;[Contenuto] Nodo di proiezione
* [Modelli Substance]&#x200B;[Contenuto] Nodo di rifilo curva
* [Modelli Substance]&#x200B;[Contenuto] Aggiorna nodo Sampler curva
* [Modelli Substance]&#x200B;[Contenuto] Aggiornamento del nodo Sampler mesh
* [Modelli di Substance]&#x200B;[Contenuto] Aggiorna nodo variazione
* Pulsante [UX] per ingrandire la visualizzazione corrente
* [UX] Aggiornare la finestra Nuovo grafico
* [UX] Aggiungi l&#39;opzione &quot;Scarica lettore&quot; nel menu Strumenti e aggrega con &quot;Trova lettore&quot;
* [UX] Aggiungi la voce &quot;Chiudi tutto&quot; al menu del file
* [UX] Applicare maiuscole/minuscole uniformi in tutto il menu principale
* [UX] Visualizza automaticamente le proprietà degli elementi del grafico duplicati
* [UX] Aggiungi pulsanti nella barra degli strumenti del grafico per disabilitare le dimensioni dello schermo costanti per i titoli dei Fotogrammi / Commenti / Segnaposti
* [UX] Pulsanti per copiare le informazioni sulle versioni negli Appunti della finestra di dialogo Informazioni su
* Input [Materiali] relativi agli input
* [Content] Aggiungi l’opzione &quot;Affiancamento&quot; sui rumori Perlin 3D
* [Content] Nuovo nodo del processo di diffusione
* [Content] Nuova versione del nodo di PBR render
* [Interoperabilità] Ricezione di SBS e SBSAR da Sampler
* [Interoperabilità] Invia SBSM a Stager
* [vista 3D] Aggiungi un’opzione per disabilitare l’eliminazione del backface
* [vista 3D] Aggiungete un&#39;opzione per visualizzare lo spazio tangente vertice
* [Esplora] Evidenzia il grafico in Esplora risorse quando si fa doppio clic sullo sfondo della visualizzazione Grafico
* [Esplora] Rimuovi l’opzione &quot;Esplora&quot; dai menu contestuali
* [Baker] Nascondi baker obsoleti
* [Gestione colore] Aggiungi il supporto per le regole del file di configurazione OCIO v2
* [Libreria] Rinomina le categorie in base ai tipi di grafico
* [Preferenze] Disattiva automaticamente la CPU nelle preferenze hardware di Iray se viene rilevata una GPU CUDA supportata

**Corretto:**

* [Substance modelli] Arresto anomalo su Mac quando si utilizza l&#39;opzione &quot;as sudb&quot; su .fbx
* [Modelli di Substance] Arresto anomalo durante l&#39;esportazione in SBSM in un caso specifico
* [Modelli di Substance] Errore di esportazione durante l&#39;esportazione di parametri esposti che non sono mai stati creati
* [Substance modelli] arresto anomalo casuale quando si apre un grafico che fa riferimento a più file .fbx
* [Modelli di Substance] Gli intervalli non vengono applicati dinamicamente nei widget dei parametri esposti
* [Modelli Substance] L&#39;opzione Ricarica trama non funziona sul grafico dei modelli di Substance
* [Modelli di Substance] Le scene non vengono visualizzate in una vista 3D disponibile in un caso specifico
* [UI] L’area di disattivazione è troppo grande nelle opzioni del materiale
* [UI] Problema di stile nella finestra di dialogo &quot;File pacchetto non salvato&quot;
* [UI] Il tasto Tab deve essere premuto due volte per spostarsi tra i valori
* [UI] Lo zoom con il trascinamento del mouse è invertito tra vista 3D e altre finestre di visualizzazione
* [UI] Il caricamento di un SBS già aperto utilizzando l’elenco &quot;File recenti&quot; attiva erroneamente un messaggio &quot;Pacchetto non trovato&quot;
* [UI]&#x200B;[macOS] Layout di interfaccia predefinito non corretto dopo l&#39;avvio dell&#39;applicazione
* [UI] Impossibile salvare i pacchetti nella directory principale di un&#39;unità (solo Windows)
* [Grafico] L&#39;opzione &quot;Visualizza automaticamente in vista 2D&quot; non è coerente in un caso specifico
* [Graph] L&#39;opzione &#39;Apri riferimento&#39; è disponibile per i nodi dell&#39;istanza SBSAR
* [Grafico] Le proprietà del Segnaposto vengono visualizzate solo quando viene creato l&#39;elemento
* [Grafico] Le regole delle stringhe di Segnaposto non vengono applicate in modo coerente
* [Grafico] Arresto anomalo durante il salvataggio di un grafico vuoto
* [vista 3D] L&#39;Angolo di anisotropia viene invertito nello shader ASM
* [vista 3D] Shader ASM: problemi di linearizzazione con le mappe relative a SSS
* [vista 3D] Rendering OpenGL interrotto dopo la chiusura di viste 3D aggiuntive in un caso specifico
* [vista 3D] Le posizioni predefinite delle telecamere non sono corrette in vista 3D con alcuni file .fbx
* [MDL] &quot;Aggiungi nodo&quot; dal menu di scelta rapida non funziona per i grafici MDL
* [MDL] Bug: la connessione del nodo non riesce quando si utilizzano componenti float2.x e simili (SD 11.1.2)
* [MDL] Arresto anomalo all&#39;apertura di un file .sbs specifico
* [MDL] Unità scena per metro nell&#39;Iray non impostate all&#39;avvio della sessione di rendering
* [MDL] Si blocca quando si modifica un nodo lerp nel grafico MDL
* [MDL] Ordine dei parametri nel codice MDL esportato
* [Esplora risorse] dopo l&#39;annullamento della creazione della risorsa viene creata una cartella risorse vuota
* [Explorer] Solo il primo elemento di un pacchetto può essere spostato nella parte inferiore dell&#39;elenco
* [Content] RT Bent Normal e RT AO attivano il calcolo dei nodi nei grafici nidificati
* [Nodo di input] La bitmap nei nodi di input non viene aggiornata quando cambia l&#39;UDIM
* [Iray] Si impiega molto tempo quando si tenta di visualizzare una scena di modelli di Substance con molte istanze
* [Preferenze] Riga vuota quando si annulla l’aggiunta di un file di progetto
* [Editor Python] L’opzione &quot;Chiudi&quot; rimane abilitata dopo la chiusura dell’ultimo script e include ancora il nome æ

### 11.2.2

*(Rilasciato il 28 settembre 2021)*

**Aggiunto:**

* [Proprietà] Aggiungi nuovi tipi di grafici per decalcomanie, atlanti, Luci ambientali e texture leggere

**Corretto:**

* [UI] Layout dell’interfaccia non corretto dopo l’avvio dell’applicazione
* [Stabilità] Correggere gli arresti anomali quando si esce dalla modalità di sospensione su Windows e quando si collegano/scollegano le schermate
* [vista 3D] La creazione di una risorsa Scena 3D da Scena del grafico del modello Substance non ha alcun effetto
* [Fusione] I valori Enum risultano mancanti quando si espone il metodo di fusione
* [Esporta] L’esportazione di scene di modelli di Substance genera una geometria duplicata
* [MDL] Arresto anomalo durante l&#39;apertura di un file SBS specifico
* [Trama] Arresto anomalo quando si collega una trama specifica con geometria difettosa
* [Modelli Substance] L’esportazione non riesce quando il valore predefinito del parametro esposto non è compreso nell’intervallo consentito

### 11.2.1

*(Rilasciato il 27 luglio 2021)*

**Aggiunto:**

* [Modello di Substance] Aggiornamento alla versione 1.0.3
* [Modello Substance] Completare e migliorare la documentazione dei grafici del modello Substance
* [Substance modello] Visualizza i registri nella console
* [Modello Substance]&#x200B;[ScatterOnCurves] Modifica il valore predefinito per la spaziatura
* [Modello Substance]&#x200B;[ScatterOnCurves] Rimozione del parametro HalfSpaceOddEven non necessario
* [Modello Substance]&#x200B;[Trasforma] Aggiorna intervallo morbido rotazione Eulero
* [Publish] Memorizzare le impostazioni nella finestra di Publish
* [Publish] Avvisa l&#39;utente quando almeno una dipendenza presenta modifiche non salvate
* [Publish] Inizializzare il campo &quot;Percorso file&quot;
* [Publish] Aggiungi feedback visivo durante la pubblicazione
* [Interoperabilità] Aggiungere il comando &quot;Invia a lettore&quot; al menu &quot;Invia a&quot;
* [Interoperabilità] Semplificare il flusso di lavoro di invio/invio a Sampler e Painter
* [API] Aggiungi SDApplication.getVersion() per consentire il recupero della versione dell&#39;applicazione host
* [Explorer] Aggiungere un&#39;azione Apri agli elementi del grafico del modello Substance
* [Grafico] Disattiva le azioni &quot;Visualizza nella vista 3D&quot; per i nodi delle istanze fantasma

**Corretto:**

* arresto anomalo di [modello Substance] quando si elimina una sequenza
* [Modello Substance] Le basi non vengono disegnate correttamente in alcuni casi
* [Modello di Substance] Impossibile esportare progetti specifici
* [Modello Substance] Assegnazione del materiale interrotta all&#39;apertura di un progetto con Iray abilitato
* [Modello Substance] L&#39;intervallo rigido minimo non funziona correttamente in determinate circostanze
* [Modello Substance]&#x200B;[Primitivo] Il primo livello di suddivisione dell&#39;icosfera non funziona
* [Modello Substance]&#x200B;[RandomFloat] Gestisce correttamente il caso in cui Min >= Max
* [Vista 3D] Arresto anomalo di trascinamento delle mappe
* [vista 3D] Le stringhe esposte nei materiali MDL utilizzano il widget dello spazio colore
* [vista 3D]&#x200B;[Baker] Gli oggetti padre non vengono gestiti correttamente
* [vista 3D] Messaggio di avvertenza sul nome di utilizzo &quot;heightScale&quot; per il file .glslfx legacy
* [Content] Avvisi di cottura nel nodo Height Extrude
* [Content] Il nodo Irradianza RT non viene visualizzato nella libreria
* [Content] Ombre RT: messaggi di avvertenza di cottura nella console
* [Grafico] Arresto anomalo durante l&#39;apertura di un file con alcuni nodi disattivati
* [Grafico] Il nodo del punto non funziona correttamente in Grafico MDL quando viene selezionato un collegamento
* [Grafico] La vista del grafico non viene riaperta automaticamente dopo aver ricaricato un pacchetto
* [Interoperabilità] Errore durante la selezione di &quot;Scarica...&quot; durante l&#39;invio al lettore
* [Interoperabilità] Il nuovo invio dopo l’eliminazione di tutti gli output genera errori API
* [Interoperabilità] Il nuovo invio subito dopo la chiusura dell’applicazione di destinazione genera errori API
* [Esplora] [Grafico] Dopo aver ricaricato un pacchetto, il primo grafico aperto non è il primo grafico del pacchetto
* [Esplora risorse] I nuovi grafici in un pacchetto non vengono inseriti nello stesso modo a seconda del tipo
* [Esplora risorse] Impossibile aprire un grafico Substance Model o una risorsa scena dopo averlo spostato nell&#39;elenco delle risorse
* [Explorer] Arresto anomalo/blocco quando si sposta un grafico del modello Substance nella gerarchia del pacchetto
* [Library] I file SBSAR rimangono nel percorso dei file temporanei
* [Library] I file XML rimangono nel percorso dei file temporanei
* [Player] Il materiale non ha alcun impatto nel vista 3D quando la lingua è impostata sul giapponese
* [Player] Il collegamento per il download della versione di Substance Player è obsoleto
* [Widget colore] La finestra dell’editor colori si sposta nella parte superiore dello schermo
* [IRay] Correggere il caricamento del modulo IRay su Windows quando la directory dell&#39;app contiene caratteri non ASCII
* [Preferenze] Il pannello MDL viene visualizzato due volte in Project
* [API] I nodi FxMap non supportano getPropertyGraph()

### 11.2.0

*(Rilasciato il 23 giugno 2021)*

**Aggiunto:**

* Il Substance Designer [Branding] diventa Adobe Substance 3D Designer
* [Substance modelli] Nuovi grafici dei modelli Substance per creare modelli 3D procedurali
* [Content] Aggiungi nuove mappe dell’ambiente HDR
* [Content] Nuovo nodo normale piegato
* [Content] Nuovo nodo di Occlusione ambientale RT
* [Contenuto] Nuovo nodo Riflessioni personalizzate
* [Contenuto] Nuovo nodo Riflessioni personalizzate
* [Content] Nuovo nodo Irradianza RT
* [Content] Nuovo nodo Ombre RT
* [Interoperabilità] Invia la risorsa a Painter, avvierà Painter e aggiungerà o aggiornerà la tua risorsa nella libreria (richiede un piano Substance 3D per Adobe)
* [Interoperabilità] Invia la risorsa a Sampler, avvierà Sampler e aggiungerà o aggiornerà la tua risorsa nella libreria (richiede un piano Substance 3D per Adobe)
* [Interoperabilità] Sfoglia la tua risorsa in Adobe Bridge, avvierà Bridge nel percorso della risorsa (richiede un piano Substance 3D di Adobe)
* [ASM] Supporto del nuovo Adobe Standard Material (ASM) nel Grafico Substance e nel grafico MDL
* [ASM] Aggiunta di maschere ASM
* [ASM] Aggiunta di Shader OpenGL per ASM
* [ASM] Impostate lo shader ASM come Shader di default
* [Generale] Aggrega tutti i file temporanei nella directory temporanea impostata dall&#39;utente
* [Generale] Nuovo comando &quot;Salva una copia con nome&quot;
* [Generale] Menu Aggiorna file
* [Generale] Aggiorna menu?
* [Publish] Nuova finestra di pubblicazione
* [Publish] Aggiungi l’opzione nelle preferenze per non salvare il file SBS durante la pubblicazione di un file SBSAR
* [Proprietà] Aggiungi il campo del tipo di grafico alle proprietà del grafico
* [Proprietà] Riordina le proprietà dei grafici in modo più pertinente
* [Branding] Nuova finestra Informazioni su
* [Branding] Aggiorna stile applicazione
* [GLSLFX] Aggiungi un’etichetta alle tecniche
* [GLSLFX] Aggiungere la possibilità di impostare l’etichetta di uno shader dell’GLSLFX
* [Metadati] Aggiungere metadati nelle risorse del pacchetto
* [Metadati] Consenti edizione metadati per grafici, input, output e risorse
* [Localizzazione] Nuove traduzioni in tedesco, francese e cinese semplificato
* [UX] Inverti zoom nella vista 3D in caso di trascinamento del mouse
* [AXF] Aggiornamento alla versione 1.8.0
* [Registri] Aggiungi i plug-in installati ai registri
* [VFX] Aggiungere la configurazione OpenColorIO 1.2
* [API Python] Aggiungi un metodo per eseguire una query sulla directory tmp specificata nelle impostazioni
* [API Python] Aggiungi un metodo isModified a SDPackage per verificare se un pacchetto è stato salvato
* [API Python] Aggiungi alcuni metodi di conversione del colore a SDColorManagementEngine
* [API Python] Elimina gli oggetti del grafico (Commenti, segnaposti, fotogrammi, ecc.)
* [API Python] Esposizione della proprietà della Dimensioni fisiche per i nodi dell&#39;istanza del grafico
* [API Python] Esponi Salva una copia con nome
* [API Python] Correggere il metodo SDPackageMgr.savePackage
* [API Python] Ottieni un elenco di oggetti grafici selezionati
* [API Python] Introduzione di nuovi nomi di metodi per l’utilizzo delle selezioni dei grafici
* [API Python] I plug-in non possono aggiungere azioni al primo pannello di navigazione creato

**Corretto:**

* [Parametri] I valori negativi nei parametri Integer1 a discesa determinano un comportamento incongruente nell&#39;istanza
* [Parametri] Problema durante l’incremento di un valore su un widget angolo
* [Grafico] Problemi di tempo quando l&#39;output viene visualizzato nella vista 2D o 3D.
* [Internazionalizzazione] Alcuni caratteri specifici vengono trasformati in spazi negli identificatori di file
* [Preferenze] L’etichetta del file &quot;Progetto utente&quot; non viene riconvertita dal giapponese
* [API Python] RecursionError durante l&#39;esecuzione del metodo SDUIMgr.getCurrentGraphSelectedNodes()
* [API Python] SDApplication.getPath(SDApplicationPath.InstallationDir) non restituisce nulla
* [API Python] SDSBSARExporter non invia notifiche di salvataggio dei file

### 11.1.2 (2021.1.2)

*(Rilasciato il 17 marzo 2021)*

**Corretto:**

* [Libreria] Le miniature non vengono aggiornate in modo uniforme
* [Content] La proprietà &#39;Pixel ratio&#39; dei grafici &#39;Vector morph&#39; è impostata su &#39;Allungamento (Absolute)&#39;
* [Contenuto] Le bitmap utilizzate negli strumenti di pittura vengono visualizzate nel menu Nodo
* [Contenuto] Output NaN per l&#39;input di colore piatto nel nodo Livelli automatici con precisione a virgola mobile
* [Engine]&#x200B;[SSE2] Un valore &#39;Livello in entrata medio&#39; diverso da 0,5 genera un output 1,0
* [Miniatura] Le mappe di input vengono ridotte a 256
* [UI] Le descrizioni dei nodi atomici contengono un&#39;interruzione di riga errata

### 11.1.1 (2021.1.1)

*(Rilasciato il 10 febbraio 2021)*

**Corretto:**

* [Vista 3D] Problema di rendering quando si utilizza sbs con alte frequenze nella mappa normale
* [vista 3D] Le immagini non vengono applicate se la proprietà di output &quot;Component&quot; non è impostata su RGBA o RGB
* [vista 3D] Le scene non vengono caricate correttamente in alcune situazioni specifiche
* [UI] Il campo di input &quot;Texture file&quot; nell’editor pennelli viene ridimensionato in verticale
* [UI] I pulsanti Segnaposto e Dock scompaiono dalla scheda quando la scheda attiva è chiusa
* [Baker] Risultato errato quando il riquadro globale delle trame di poli superiori non include l’origine della scena
* [Gestione colore] La proprietà del materiale della Texture del Colore di base sRGB non viene sostituita nello stato Scena personalizzato
* [Console] Il messaggio di registro &quot;GPU disponibili&quot; non elenca le GPU e viene visualizzato in modo casuale
* [Console] Stringa non corretta registrata durante l’utilizzo dell’esportazione in batch
* Il parametro &quot;Input normal format&quot; di [Content] Atlas splitter influisce sul canale rosso anziché sul verde
* [Cooker] Arresto anomalo o output NaN quando si utilizza \*.surface bitmap in SBSAR
* [Engine] I valori di output non compresi nell’intervallo consentito per la mappa sfumatura si aggirano intorno a 0 quando il formato di output ha un intervallo compreso tra 0 e 1
* [Parametri] I cursori Min/Max/Predefinito non si adattano automaticamente nella finestra dei parametri Esposizione
* [SBSAR] Arresto anomalo durante l&#39;importazione di alcune SBSAR
* [SVG] Arresto anomalo quando si annulla l&#39;importazione di risorse

### 11.1.0 (2021.1.0)

*(Rilasciato il 28 gennaio 2021)*

**Aggiunto:**

* [Tinte piatte] Supporto dei colori Pantone in Designer
* [Grafico] Disattivare i nodi
* [vista 3D] Esportare trame tassellate dal riquadro di visualizzazione
* [Internationalization] Aggiorna la versione giapponese
* [vista 3D] Ottimizzare il consumo di memoria quando non si utilizza Iray
* [API Python] Aggiungere il metodo SDResource.delete() per eliminare un SDResource
* [API Python] Aggiungi il supporto per le tinte piatte all’API Python
* [API Python] Nuova richiamata da attivare alla chiusura di un pacchetto
* [vista 2D] Convertire il database dei pennelli dal formato SQLite al formato JSON
* [vista 2D] Miglioramento delle prestazioni di rendering e dell’affidabilità (calcolo CPU)
* [Library] Aggiungi l’opzione &quot;Escludi pattern&quot; nelle impostazioni del progetto
* [Library] Rinomina &quot;Escludi pattern&quot; in Escludi estensioni file&quot; nelle impostazioni del progetto
* [UX] Rimuovi il pulsante &quot;?&quot; nelle barre del titolo della finestra in Windows
* [UX] Sposta la scelta rapida da tastiera Ctrl+E su &quot;Apri riferimento&quot; quando la modifica nel contesto è disattivata
* [Baker] Elimina la cache di anteprima quando si elimina un baker nell’elenco dei esegue i baking
* [Prestazioni] Miglioramento del budget della cache delle immagini su hardware con GPU con memoria condivisa
* [Preferenze] Adattare il valore &quot;Limite cache GPU&quot; al pool di memoria disponibile
* [Properties] Visualizza attributo Dimensioni fisiche nell&#39;istanza del nodo
* [Scripting] Contrassegna il sistema di scripting esterno come obsoleto
* [Condividi] Rimuovi le funzioni &quot;Esporta in Substance share&quot;

**Corretto:**

* [Contenuto] Ordine di I/O incoerente nei nodi Materiale
* [Content] L&#39;input primario sui nodi di alterazione non è coerente
* [Contenuto] Risolvi gli avvisi del Cooker dal nodo Sfocatura radiale
* [Esportazione] L’esportazione in batch con il motore CPU utilizza l’VRAM per determinare il budget della memoria
* [Export] Se si esporta in un percorso non esistente, le cartelle verranno create
* [Esporta] Il budget di memoria è troppo basso quando si utilizza l’esportazione in batch
* [vista 2D] Artefatti/striature durante la copia di immagini HDR negli Appunti
* [vista 2D] L&#39;esportazione di immagini dalle risorse esporta sempre 8 bit
* [vista 3D] Iray: la modifica del valore normale con l&#39;editor fornisce un risultato strano
* [vista 3D] Iray: disabilitando il canale normale non si ottiene il risultato giusto
* [Library] Il filtro in base all’URL non funziona correttamente
* [Library] Le risorse corrispondenti a un pattern escluso dalla libreria non possono essere importate manualmente
* [Baker] La ridenominazione di un baker non influisce sulla sua voce nell’elenco di anteprima del vista 2D
* [Esplora] Perdita di sincronizzazione tra Esplora risorse e dati del grafico
* [Grafico a funzioni] Arresto anomalo durante l&#39;impostazione del nodo a funzioni con tipo di output non corrispondente come output
* [MDL] I nodi dell&#39;istanza SBS non hanno anteprima, generano 0 e non attivano il calcolo del grafico
* [API Python] Impossibile modificare la proprietà &#39;editor&#39; del parametro di input
* [Python] Il ripristino del layout non reimposta correttamente i dock creati da Python
* [Resources] Impossibile collegare/importare un documento PSD a 32 bit

## Versione 10

### 10.2.2 (2020.2.2)

*(Rilasciato il 17 dicembre 2020)*

**Aggiunto:**

* [vista 3D] Ripristinare la posizione della fotocamera memorizzata in una risorsa Scena
* [Grafico] Rimuovi &quot;nodi di input&quot; nel menu di scelta rapida per FXMap e processori di valori

**Corretto:**

* [Contenuto] Ordine di I/O incoerente nei nodi Materiale
* [Contenuto] PBR render: campionamento IBL errato per il contributo dello specular
* [Content] PBR render: alcuni pixel sono sempre trasparenti
* [Content] PBR render: output UV non corretto per la forma Cilindro
* [Content] Il parametro &#39;Pattern Specific&#39; di Splatter Circular non ha effetto
* [MDL] Arresto anomalo durante la creazione e la connessione di un nodo
* [MDL] Arresto anomalo durante la duplicazione di un costruttore di array color[] con l&#39;input del valore esposto connesso
* [MDL] Arresto anomalo durante la riconnessione di una connessione non valida
* [MDL] Gli MDL esportati hanno parametri duplicati
* [MDL] I parametri esposti non vengono esportati in un file mdl
* [Parametri] Un parametro nodo può essere definito due volte nell&#39;SBS in un caso specifico
* [Parametri] Arresto anomalo durante il recupero del tipo di output del grafico della funzione di un parametro
* [Parametri] Arresto anomalo quando si seleziona l’opzione &quot;Modifica input grafico esposto&quot; in assenza di input corrispondente
* [vista 3D] L’utilizzo dell’ambiente non viene considerato correttamente dal modulo di rendering OpenGL.
* [vista 3D] IOR è 0 e deve essere ripristinato in un caso specifico
* [vista 3D] I raggi UV del piano/piano Hi-res sono sfalsati
* arresto anomalo [Bitmap] quando si annulla l&#39;importazione di risorse
* [Bitmap] Arresto anomalo durante la creazione di un nuovo nodo Bitmap con un tipo di file non supportato
* [Dipendenze] Arresto anomalo quando si annulla &quot;Riposiziona&quot; per risolvere un&#39;istanza fantasma
* [Grafico a funzioni] Arresto anomalo durante l&#39;apertura del grafico a funzioni per un parametro
* [Editore sfumatura] Lo spostamento di cursori e tasti registra troppe azioni nella pila della cronologia
* [License] Arresto anomalo durante l&#39;analisi di un file license.key non valido
* [SBSAR] Impossibile creare nodi di istanza SBSAR dalla libreria se i grafici esposti si trovano nelle cartelle

### 10.2.1 (2020.2.1)

*(Rilasciato il 4 novembre 2020)*

**Corretto:**

* [Generale] Arresto anomalo quando si esce dalla modalità di sospensione di Windows
* [Generale] Arresto anomalo su Annulla dopo il caricamento di una risorsa Scena 3D
* [Engine] Le linee degli artefatti vengono visualizzate nell&#39;output del nodo Distanza su Direct3D
* [Engine] Arresto anomalo quando si seleziona Mappa sfumatura nodo in un grafico aggiornato
* [Engine] Nessun avviso quando si immette un valore predefinito diverso da 0 in modalità di compatibilità Engine v7
* [vista 3D] &#39;Rimuovi tutto&#39; lascia trame con materiali predefiniti senza alcun materiale applicato
* [vista 3D] &quot;Ripristina scena&quot; rimuove tutte le texture dalla trama nell&#39;Iray
* [vista 3D] OpenGL: la modifica del valore predefinito di un campionatore in un file .glslfx non si riflette correttamente nell’interfaccia utente
* [vista 3D] Pixel rossi e neri sul bordo più a destra delle immagini sottoposte a rendering OpenGL
* [Dipendenze] Impossibile riposizionare le dipendenze mancanti di tipo &#39;Altro&#39;
* [Dipendenze] Arresto anomalo all&#39;uscita quando Dependency Viewer è aperto
* [Grafico] Arresto anomalo durante la duplicazione di un nodo dell&#39;istanza Ghost
* [Grafico] La modifica in contesto è disponibile tramite la sequenza di tasti quando è disattivata in Preferenze
* [UI] Il titolo della finestra di avviso &quot;Individua lettore&quot; non è corretto
* [UI] L&#39;attivazione guidata ha un comportamento errato
* [Explorer] I pacchetti raggruppati sono sempre modificabili in Windows
* [MDL] Arresto anomalo durante il caricamento del grafico da una versione precedente con connessioni ora non valide
* [Proprietà] Il colore predefinito del nodo di input non viene aggiornato quando si annulla
* [SBSRender] I profili ICC delle bitmap iniettate non vengono utilizzati

### 10.2.0 (2020.2.0)

*(Rilasciato il 12 ottobre 2020)*

**Aggiunto:**

* [Content] Aggiungi nodo &quot;Cross Section&quot;
* [Content] Aggiungere la funzione &quot;Cross product vec2&quot; alle funzioni.sbs
* [Content] Aggiungi nodo valore &quot;Get Size&quot;
* [Contenuto] Aggiungere la funzione &quot;Orthogonal vec2&quot; alle funzioni.sbs
* [Content] Aggiungi funzioni Average a functions.sbs
* [Content] Aggiungi filtro Soglia
* [Content] Corrispondenza colori: aggiungete un input maschera per specificare dove applicare il filtro
* [Content] Tile Generator/Sampler: aggiungete nuove opzioni per controllare le dimensioni del pattern
* [Content] Aggiorna il nodo del PBR render con il valore predefinito per gli input dell&#39;immagine
* [Parametri] Aggiungere icone di avvertenza per evidenziare i problemi in Parametri istanza
* [Parametri] Ignora istruzioni If visibili per Input/Output che coinvolgono parametri a cui è applicata una funzione
* [Parametri] Miglioramento dell&#39;esperienza utente per l&#39;associazione dei gruppi
* [Parametri] Rielaborazione del modo in cui esporre un singolo parametro
* [Parametri] Evidenzia parametri esposti
* [Parametri] Miglioramento della pulizia dei parametri non utilizzati
* [Engine] Nodo di curva: nuova opzione per generare la texture della curva
* [Engine] Valori predefiniti sulle immagini di input
* [Engine] Nodo Distanza: nuove modalità di distanza (distanze Manhattan e Chebyshev)
* [Engine] Nodo sfumatura: nuova modalità di interpolazione per un mix più naturale tra i colori
* [UX] Alcuni parametri sono ora disattivati a seconda di altri parametri
* [UX] Accettare colori RGB a 6 cifre nel campo esadecimale del Selettore colore
* [UX] Evita di visualizzare le proprietà dei commenti non appena vengono selezionati
* [UX] Visualizzare i gruppi rilevanti quando si inizia a scrivere un nome di gruppo
* [UX] Scelta rapida da tastiera per riesportare gli output del grafico
* [UX] Rendi tutte le caselle combinate Dropdown-textfield diverse dalle caselle combinate normali
* [GraphRender] Visualizza le miniature dei nodi uno alla volta e non solo quando vengono calcolate tutte
* [GraphRender] Migliora il ritardo di annullamento durante il rendering del grafico
* [GraphRender] Migliora la precisione della barra di avanzamento del rendering
* [Miniature] Calcolo automatico delle miniature (icona)
* [Miniature] Rielaborazione dell&#39;esperienza utente per aggiungere una miniatura (icona) a un pacchetto
* [Preferenze] Abilita Raytracing GPU per impostazione predefinita per i nuovi utenti
* [Preferenze] 3DView/OpenGL/Qualità: sostituisci il cursore per il conteggio dei campioni con un elenco di opzioni più intuitivo
* [Baker] Miglioramento delle prestazioni post-elaborazione
* [Gestione colore] Mostra lo spazio colore di lavoro corrente nella finestra di dialogo delle preferenze.
* [Iray] Passa automaticamente alla modalità CPU quando non è disponibile una GPU compatibile
* [Prestazioni] Migliorare il tempo di risposta per calcolare il nodo di interesse (ora calcolato per primo)
* [API Python] Nuovo metodo addActionToExplorerToolbar per aggiungere icone alla barra degli strumenti di Esplora risorse
* [Resources] Aggiornamento a FBX 2020.0.1
* [iRay] Aggiornamento a Iray 2020.1.0
* [API] Aggiungi l’accesso Python alle impostazioni e alle proprietà della gestione colore

**Corretto:**

* [Grafico] La modifica delle dimensioni della pagina principale o del riquadro uv non annulla il rendering corrente
* [Grafico] Arresto anomalo durante lo spostamento di una connessione di output, quindi premendo Alt+LMB
* [Grafico] Arresto anomalo durante lo spostamento delle connessioni in modalità Materiale o Materiale compatto
* [Grafico] I nodi di input non possono visualizzare in anteprima le risorse bitmap
* [Grafico] Compatibilità del nodo interrotta sulle istanze
* [Grafico] Troppi nodi sono invalidati quando si modifica un parametro del grafico
* [Contenuto] La forma di output &quot;Estrusione forma&quot; viene capovolta in casi specifici: è necessaria una nuova versione, quella precedente è deprecata
* [Contenuto] Risultato errato con Variazione colore personalizzata nel nodo Corrispondenza colore
* [Content] Il rapporto tra dimensioni X/Y in Atlas scatter ha l&#39;effetto opposto
* [Content] Il rapporto tra dimensioni X/Y nello splatter di forma ha l&#39;effetto opposto
* [vista 3D] Arresto anomalo sull’operazione Annulla dopo il caricamento di una risorsa Scena da un pacchetto
* [vista 3D] Ambiente personalizzato non salvato in SBSSCN se il percorso contiene alias con caratteri speciali
* [vista 3D] Quando si passa dal formato normale alle impostazioni del materiale, gli stati vengono capovolti
* [UI] Il testo del pulsante &quot;Imposta come principale&quot; è in eccesso dall’area di visualizzazione
* [UI] La posizione della finestra principale non viene ripristinata correttamente quando si lavora in modalità finestra
* [UI] Il testo della barra di stato viene scostato quando la finestra è a schermo intero o trascinata vicino al bordo dello schermo
* [Iray] Arresto anomalo con messaggio &quot;Tag non valido&quot; quando si passa da un modulo di rendering all’altro
* [Iray] Facce visibili su superfici non opache
* [Predefiniti] Arresto anomalo quando si applicano predefiniti in istanze di alcuni grafici a Substance Source
* [Predefiniti] nome errato visualizzato dopo l&#39;annullamento sull&#39;istanza sbs
* [Rendering] Rendering errato durante l’ottimizzazione di un parametro in modalità di anteprima
* [Baker] L’aggiornamento di più mappe con baking genera avvisi che bloccano alcuni esegue i baking
* [Cooker] La modifica dei nodi SBSAR nelle istanze SBS genera un output pari a 0 dall&#39;istanza
* [Explorer] Gli alias personalizzati non vengono passati quando si utilizza &#39;Salva e apri in Substance Player&#39;
* [Editore sfumatura] La selezione assoluta del colore non influisce su tutti i tasti selezionati

### 10.1.3 (2020.1.3)

*(Rilasciato l&#39;11 giugno 2020)*

**Aggiunto:**

* [Content] Esponi il parametro &#39;Colore mascherino&#39; nel nodo Trasforma in scala di grigi sicuro
* [Content] PBR render: aggiungi un’opzione di input in background personalizzata
* [Contenuto] Nodi luce panorama: nuova opzione per campionare il colore dall&#39;immagine di sfondo
* [Parametri] Nascondere i parametri con il flag &#39;not-supported&#39; dall&#39;elenco della finestra Parametri di esposizione

**Corretto:**

* [vista 3D] Arresto anomalo di cambio di trame personalizzate in un caso specifico
* [vista 3D] Il formato normale è sempre all’avvio di DirectX
* [Content] Disturbo di Worley 3D: rendering artefatto quando si utilizza un valore elevato per le dimensioni della griglia
* [Content] La fusione del nodo Dissolve non è corretta
* [Contenuto] PBR render: rimuovi avviso cucina
* [Content] PBR render: il risultato contiene colori negativi in alcuni casi
* [Cooker] Problema di inserimento nella cache per nodi di istanze con più output
* [Esplora risorse] Arresto anomalo di chiusura di un pacchetto contenente un grafico MDL visualizzato
* [Grafico] Cottura a 2 passaggi: la modifica del tipo di nodo non attiva un ricreazione
* [Grafico] Arresto anomalo di eliminazione degli input durante l&#39;utilizzo della connessione
* [Grafico] Gli endpoint del collegamento possono essere spostati in uno spazio vuoto
* [MDL] Arresto anomalo durante l&#39;annullamento dell&#39;esportazione MDL dal grafico MaterialX
* [MDL] Errore durante l&#39;annullamento dell&#39;esportazione in MDLE
* [Predefiniti] Arresto anomalo nella scheda Predefiniti dopo aver modificato il tipo di parametro incluso nel predefinito
* [Risorse] L&#39;elenco dei materiali è vuoto nel menu di scelta rapida del grafico per le trame collegate come non UDIM

### 10.1.2 (2020.1.2)

*(Rilasciato il 27 aprile 2020)*

**Aggiunto:**

* [Content] Aggiungi modello di filtro Alchemist
* [Content] PBR render: aggiungete i parametri per controllare l&#39;intensità delle ombre di diffusione/specular
* [Content] Nodi luce forma: aggiungete il parametro della posizione della fotocamera
* [News] Lo stile &quot;Freccia&quot; del gruppo viene interrotto la prima volta che la finestra viene visualizzata
* [Baker] Aggiungete la scelta rapida da tastiera Z alla vista 2D per visualizzare l&#39;immagine in formato 1:1
* [Project] Nascondi l&#39;alias $(PROJECT\_DIR) dall&#39;elenco
* [Esplora risorse] Non creare risorse personalizzate per le risorse che non sono un file su disco

**Corretto:**

* [Player] Segnala alias mancanti durante il caricamento dei pacchetti SBS
* [Player] Visualizza il valore di Numero casuale in base decimale
* [Player] Raggruppa tutte le mappe dell&#39;ambiente incluse nel Substance Designer
* [Player] Arresto anomalo all&#39;uscita da macOS High Sierra
* [Player] Impossibile caricare i pacchetti che utilizzano sbs://
* [Content] Disturbo di Worley 3D: rendering artefatto quando si utilizza un valore elevato per le dimensioni della griglia
* [Content] L&#39;input &#39;majorThanZero&#39; nel nodo &#39;Wave&#39; non è utilizzato
* [Contenuto] Luce piana: la modalità Posizione spazio mondo non funziona
* [Content] Sphere Light: la posizione interna della luce non funziona correttamente
* [Baker] Arresto anomalo quando si esegue i baking con la finestra di esegue i baking mentre è in esecuzione una mappa con baking di tipo &quot;Aggiorna tutto&quot;
* [Baker] Eseguo i baking non riuscito su Optix per AO da Trama utilizzando Bassa come Alta con una Mappa normale
* [Baker] La risoluzione dell&#39;anteprima dei file UVT non corrisponde alle dimensioni dello schermo
* [vista 3D] La bitmap assegnata viene sostituita durante il caricamento di un file MDL se il valore predefinito non è texture2d
* [vista 3D] I widget Proprietà materiali cambiano dopo la reimpostazione di una proprietà
* [vista 3D] La preferenza globale Formato normale non funziona più
* [MatX] Libreria: la categoria Grafico di MaterialX non visualizza tutti i nodi disponibili
* [MatX] Il menu di scelta rapida di un grafico personalizzato può contenere sottocartelle vuote nella cartella &quot;Aggiungi nodo&quot;
* [SBSAR] L&#39;input principale viene ripristinato al primo input nell&#39;elenco
* [Library] Solo il primo grafico è incluso da SBSAR con più grafici
* [CustomGraph] In alcuni casi i nodi che non fanno parte del tipo di grafico corrente vengono creati automaticamente
* [Iray] Il parametro &#39;Profondità&#39; della proiezione della casella non funziona correttamente
* [Preferenze] Migliorare il layout nelle impostazioni del progetto
* [Parametri] Arresto anomalo durante lo spostamento di un widget posizione dopo aver eliminato un parametro
* [UI] Arresto anomalo quando si modifica la gerarchia degli usi nel nodo degli output
* [Grafico] Arresto anomalo durante l&#39;utilizzo di un riquadro di selezione su un commento e un nodo contrassegnato

### 10.1.1 (2020.1.1)

*(Rilasciato il 10 aprile 2020)*

**Corretto:**

* [vista 3D] L’utilizzo di memoria è troppo elevato quando si lavora sul grafico della composizione
* [Content] Forme impreviste nell&#39;output non quadrato dei nodi &#39;Polygon&#39;
* [Content] PBR render: la fotocamera Ortografica non funziona correttamente quando si utilizza la risoluzione non quadrata
* [Content] PBR render: il bokeh vorticoso aumenta la luminosità del bordo dell&#39;immagine
* [Gestione colore] Il selettore colore nella finestra di dialogo Nuova bitmap non è sottoposto alla gestione del colore.
* [Gestione colore] I selettori colore negli strumenti pittura e vettoriale nella vista 2d non sono gestiti.

### 10.1.0 (2020.1.0)

*(Rilasciato il 9 aprile 2020)*

**Aggiunto:**

* [Scelte rapide] Gestione scelte rapide per la creazione di nodi
* [Content] Nuovo nodo PBR render
* [Content] Nuovo filtro FXAA
* [Content] Nuovo filtro Hald CLUT
* [Content] Esporre i filtri nei nodi &quot;Ritaglia&quot;
* [vista 3D] Migliorare i parametri degli Shader/flusso di lavoro di assegnazione delle texture
* [vista 3D] Nuovo shader non illuminato
* [vista 3D] Aggiungi un &quot;Valore zero scalare&quot; agli ombreggiatori di spostamento
* [vista 3D] Aggiungere un’opzione per ridurre la risoluzione della finestra della vista quando è attivato il valore High DPI
* [vista 3D] GLSLFX: consente di impostare le informazioni dell&#39;interfaccia grafica del campionatore (impostazione predefinita, min, max, guiMin, guiMax, guiStep, guiWidget, guiName, guiGroup)
* [vista 3D] Aggiungi l’opzione &quot;Carica stato con trama...&quot; nel menu Scena
* [vista 3D] Aggiungere il Trasforma di output con mappatura tonale ACE nella modalità di gestione colore legacy
* [Baker] Nuovo metodo di campionamento in AO, Curvatura, Normale piegato, baker Thickness
* [Baker] Nuove opzioni di normalizzazione nei baker di Height e Thickness
* [Gestione colore] Integrazione di ACE Adobe (Adobe Color Engine)
* [Gestione colore] Aggiungi opzioni per impostare il comportamento predefinito quando manca il profilo ICC
* [Parametri] Rendete i cursori incrementali coerenti con Substance Painter
* [Packaging] Aggancia il maggior numero di DLL Qt possibile per gli script Python
* [Progetto] Disattiva le impostazioni per i file di progetto di sola lettura e comunica chiaramente tale stato
* [Preferenze] Nascondi impostazioni non chiare specifiche relative alla reattività e ai periodi di calcolo
* [UI] Rinomina Pow2 -> 2Pow
* [Proprietà] Ottimizzare la visualizzazione delle proprietà del grafico di composizione
* [AXF] Aggiornamento a AXF SDK 1.7.1

**Corretto:**

* [vista 3D] I parametri della luce ambiente non sono visibili anche se è attivato
* [vista 3D] glslfx: il widget colore è sempre un vec3 senza alfa
* [vista 3D] Il set di mappe dell&#39;ambiente da una risorsa non viene salvato nella risorsa scena
* [vista 3D] Iray: la luce ambiente viene convertita in una luce punto all’origine della scena
* [vista 3D] glslfx: il widget colore è sempre un vec3 senza alfa
* [Parametri] L&#39;URL del pacchetto dell&#39;istanza non è corretto nel gruppo di attributi
* arresto anomalo di [Parameters] durante l&#39;esposizione dei parametri
* [Parametri] Le icone non sono allineate correttamente nei parametri dei nodi di Curva
* [Parametri] La stringa del nodo &quot;Testo&quot; viene visualizzata in modalità &quot;Anteprima&quot; solo se esposta
* [Parameters] Arresto anomalo durante la ridenominazione di un parametro di input utilizzato nell&#39;istruzione &#39;Visible If&#39;
* [Parametri] Arresto anomalo durante l&#39;eliminazione di un nodo Livelli con una funzione impostata in uno dei relativi parametri
* [UI] L&#39;icona di avviso nell&#39;elenco dei parametri di input viene posizionata sopra un pulsante esistente
* [UI] Gli avvisi non vengono cancellati in un elemento parametro di input corretto in un caso specifico
* [UI] Impedisce l&#39;utilizzo di &quot;Is mesh UDIM ?&quot; pop-up da visualizzare quando gli UV della trama si trovano rigorosamente nella sezione [0,1]
* [UI] Gli elenchi a discesa Predefiniti possono essere scorsi con la rotellina del mouse con un semplice passaggio del mouse
* [UI] L’opzione &quot;Calcolo output/i&quot; negli attributi del grafico non è denominata correttamente
* [MDL] Arresto anomalo quando si inserisce una risorsa del grafico SBS in un grafico MDL
* [MDL] Il nodo SBS con input immagine non funziona correttamente
* [MDL] Associazioni texture e nomi di utilizzo non corretti
* [Grafico] Il gruppo di valori di input e l’utilizzo vengono ignorati nella modalità di creazione del collegamento &quot;Materiale&quot;
* [Grafico] I valori di input utilizzano il valore predefinito anziché i dati di input per Booleans
* [Baker] Normali non corrette nel baker World Space Normals che utilizza una Mappa normale tangente in casi specifici
* [Baker] Utilizzo di memoria eccessivo durante la esegue i baking con la finestra di anteprima aperta
* [Predefiniti] predefinito danneggiato rende arresto anomalo il rendering
* [Predefiniti] Il parametro booleano del vecchio SBS non è interessato dal predefinito
* [Library] Le risorse del primo pacchetto aperto sono elencate nel menu mobile di creazione del nodo
* [Publish] La pubblicazione su SBSAR restituisce il codice di errore 13 in SBSCooker su macOS
* [Publish] Avviso argomento obsoleto in SBSCooker durante la pubblicazione in SBSAR
* [API] Impossibile ottenere i metadati da un pacchetto proveniente da un file .sbsar
* [Esporta] In modalità Legacy, l’opzione spazio colore torna ai valori predefiniti per output specifici
* [vista 2D] La copia negli Appunti non tiene conto dello stato di Gestione colore
* [Unix] Designer ignora i segnali di sistema
* [Libreria] Alcuni filtri nella libreria non funzionano correttamente a causa dei tag tradotti
* [Cooker] La radice quadrata di numeri negativi dovrebbe restituire 0 invece di NaN
* [vista 2D] I canali rosso e blu vengono scambiati dopo aver annullato il primo tratto pittura
* [Console] Troppi messaggi di avviso nella console &quot;QPixmap::scaled: Pixmap è un pixmap null&quot;
* [Content] &quot;Shape Glow&quot;: avvertenza di cottura
* [Dipendenze] L’assegnazione di un grafico situato in un pacchetto diverso a una trama non crea dipendenze
* [Iray] Le proprietà dei materiali diventano inattive dopo aver cambiato la geometria

## Versione 9

### 9.3.3 (2019.3.3)

*(Rilasciato il 14 febbraio 2020)*

**Aggiunto:**

* [Batchtools] Spedire profili OCIO predefiniti con strumenti batch

**Corretto:**

* [Contenuto] Atlas scatter: problemi quando si utilizza colore casuale/normale in alcune situazioni

### 9.3.2 (2019.3.2)

*(Rilasciato il 4 febbraio 2020)*

**Aggiunto:**

* [SBSRender] Aggiunta del supporto per la gestione del colore

**Corretto:**

* [Content] Linear sRGB to ACEScg node: le etichette I/O non sono corrette
* [Content] ACEScg al nodo sRGB: le etichette di output non sono corrette
* [Content] Nodi di luce panoramica: regolate l&#39;intervallo di temperatura
* [Grafico] Le prestazioni peggiorano e si bloccano in modo grave quando si modifica un grafico nidificato con &quot;Modifica in contesto&quot; attiva
* [Grafico] Arresto anomalo quando si eliminano più nodi in FX-Map
* [Prestazioni] Il processo di Designer potrebbe rimanere in vita dopo la chiusura

### 9.3.1 (2019.3.1)

*(Rilasciato il 27 gennaio 2020)*

**Corretto:**

* [Grafico] Le prestazioni peggiorano e si bloccano gravemente quando si modifica un grafico nidificato con &quot;Modifica in contesto&quot; attiva
* [Grafico] Impossibile immettere un valore enum compreso tra [0, 99] nella modifica Integer1
* [Grafico] Il commento non viene spostato quando il fotogramma corrispondente viene spostato
* [Grafico] Nomi di input mancanti nel nodo di istanza personalizzato
* [Grafico] Le miniature potrebbero essere renderizzate durante il caricamento del grafico, anche se l&#39;opzione corrispondente è disattivata nelle Preferenze
* [vista 2D] L&#39;opzione Alfa negativo mostra il controllo indipendentemente dall&#39;opzione di visualizzazione
* [vista 2D] La conversione della superficie da 32f a 8 bit non riesce con valori alti
* [vista 2D] Inclinazione superiore/sinistra e &#39;Crea quadrato&#39; impostano alcune coordinate su valori enormi nelle matrici di trasformazione in avanti
* [vista 2D] Gli UV di tutti gli oggetti con trama non vengono visualizzati su set UV diversi da &quot;0&quot;
* [Contenuto] Smussato: la modalità Angular non funziona correttamente su maschera Affiancamento
* [Contenuto] Flood Fill a sfumatura: il valore pendenza immagine non viene campionato al centro della forma
* [Content] Funzione; &quot;Equality Boolean&quot; è interrotto
* [Baker] Artefatti quando si utilizza la mappatura automatica dei toni nel baker &quot;Curvatura da trama&quot; in casi specifici
* [Baker] Arresto anomalo in DXR quando si esegue i baking senza materiale selezionato
* [Baker] Problema di prestazioni nel vista 2D quando si abilita &quot;info&quot;
* [Engine] La funzione &#39;Pow&#39; genera valori enormi quando si utilizza un valore di input molto basso e un esponente elevato sul motore SSE2
* [Engine] Arresto anomalo quando si utilizza una compressione jpg elevata sulle risorse bitmap
* [Engine] Il Processore di valori restituisce un valore $size errato quando è all’interno di un grafico secondario
* [Parametri] Viene visualizzata una finestra a comparsa vuota quando si seleziona un nodo di istanza con un numero elevato di parametri
* [Parametri] Il valore intero non viene visualizzato negli elementi dei parametri a discesa
* [Parametri] Il pulsante &quot;Modifica&quot; della Matrice di trasformazione non è disponibile in modalità di anteprima
* [Cooker] $size in ValueProcessor è errato quando si trova all’interno di un’istanza del grafico
* [Cooker] Outputsize non corretto quando il collegamento del valore passa da un nodo punto a un nodo atomico
* Il pulsante [UI] per visualizzare tutti gli elementi nella barra inferiore del vista 2D non è visibile
* [UI] L’anteprima dei valori RGB selezionati mostra numeri errati quando si utilizza Gestione colore
* [Esportazione] Le immagini RGBA 16f vengono esportate come scala di grigi
* [vista 3D] Impossibile importare OBJ con più spazi
* [Gestione colore] La configurazione OCIO non viene presa in considerazione durante la pubblicazione del file sbsar
* [Color Widget] Gli intervalli dei cursori dei colori possono espandersi in modo esponenziale in un caso specifico
* La sezione [Doc] &quot;paramValue&quot; è incompleta nella Guida di riferimento del formato Sbs
* [MDL] Il widget colore nelle istanze sbsar non è corretto
* [Predefiniti] Arresto anomalo durante l’aggiornamento dei predefiniti in un caso specifico
* [PSD] Errore FreeImage durante il caricamento di file PSD dalle versioni recenti di Photoshop
* [Resources] Arresto anomalo quando si annulla il collegamento bitmap direttamente nel grafico
* [SVG] I nodi SVG non si aggiornano automaticamente quando si utilizzano gli strumenti vettoriali

### 9.3.0 (2019.3.0)

*(Rilasciato il 19 dicembre 2019)*

**Aggiunto:**

* [Generale] Supporto della gestione del colore mediante il file di configurazione OpenColorIO
* [Predefiniti] Migliorare la gestione dei predefiniti
* [Predefiniti] Sincronizzare il widget del vista 2D e i cursori di anteprima
* [Predefiniti] Ripristina i valori di anteprima quando si torna alla modalità Anteprima
* [Predefiniti] Mantiene attiva la modalità di anteprima quando si modificano altri nodi, risorse o grafici
* [Predefiniti] L’annullamento funziona in modo uniforme quando si naviga tra le 3 schede dei predefiniti
* [Predefiniti] Consenti di ripristinare i parametri al valore predefinito del grafico o al valore predefinito del predefinito in modalità Anteprima
* [Predefiniti] Migliorare il fissaggio dei parametri
* [Predefiniti] Importa/esporta in un file tutti i predefiniti di un grafico
* [Baker] Nuovo baker &quot;Curvatura da trama&quot; in base al raytracing
* [Baker] Aggiungi opzione piano terreno nel baker &quot;AO da trama&quot;
* [Baker] Aggiungi opzione Corrispondenza per nome per ignorare il backface nel baker &quot;AO da trama&quot;
* [Content] Nuovo nodo di Atlas scatter
* [Content] Nuovi nodi e funzioni di conversione dello spazio colore (ACEScg)
* [Content] Miglioramento della coerenza dei nomi per i nodi con versioni a colori/scala di grigi
* [Grafico] Migliorare le prestazioni in modalità Anteprima predefiniti
* [Grafico] Opzione Aggiungi macro $(colorspace) per esportare gli output del grafico
* [Parametri] Quando un parametro è impostato su invisibile, nascondi il gizmo corrispondente nel vista 2D
* [Parametri] Non aggiungere &quot;Gruppo di input grafico&quot; come prefisso quando si espongono i parametri
* [Parametri] Aggiungi descrizione per VisibleIf nei parametri del grafico
* [AXF] Aggiornamento di AXF SDK alla versione 1.6

**Corretto:**

* [Linux] Designer non si avvia su CentOS 8 a causa di un errore di caricamento della piattaforma Qt.
* [Linux] AVVISO: la libreria Freetype è stata rimossa dall&#39;applicazione SD: gli utenti con versione CentOS &lt;= 7.5 devono installarla manualmente.
* [AxF] Arresto anomalo durante l&#39;importazione di file creati con versioni AxF più recenti
* [2DView] Le texture del pennello alimentate da una risorsa non vengono applicate
* [2DView] Arresto anomalo durante la modifica degli input del grafico istantaneo con regolazione della posizione
* arresto anomalo [3DView] quando si annulla il caricamento... azione
* [3DView] Opzione Aggiungi spazio colore per le texture di emissione negli shader GLSLFX
* [Baker] Le mappe inviate tramite le risorse vengono ignorate durante la esegue i baking
* [Baker] Le opzioni &quot;World Space Direction&quot; sono bloccate in modo errato
* [Bitmap] Le bitmap EXR con valori a virgola mobile vengono riprodotte come immagine nera
* [Content] Flood Fill da indicizzare: il rilevamento delle forme non riesce in un caso particolare
* [Content] Ritaglio: problema di campionamento quando il nodo di ritaglio ha una risoluzione inferiore all&#39;input
* [Generale] Arresto anomalo quando si chiude Designer durante la generazione della libreria
* [Grafico] I nodi bitmap non riflettono la compressione della bitmap associata
* [Grafico] La cache non viene cancellata quando si cancellano le miniature dei nodi dopo il primo rendering
* [Grafico] Dimensione del nodo invalidata in modo errato
* [Grafico] Arresto anomalo in alcuni casi durante la modifica delle connessioni di input in un nodo di Elaboratore pixel
* [Grafico MDL] Errore durante il ripristino di un valore predefinito della chiamata di funzione
* [Proprietà] I pulsanti &quot;Modifica&quot; e &quot;Matrice&quot; nei parametri della matrice di trasformazione sono confusi

### 9.2.3 (2019.2.3)

*(Rilasciato il 26 novembre 2019)*

**Aggiunto:**

* [MacOS] Autentica il software per soddisfare i nuovi requisiti di distribuzione di MacOS Catalina

**Corretto:**

* [Baker] Arresto anomalo quando si esegue i baking utilizzando una risorsa mappa di inclinazione con un collegamento non valido
* [Baker] I set UV diversi da 0 non sono considerati su Embree
* [Baker] &quot;Normali incurvate da trama&quot; genera risultati errati con set UV diversi da 0 su DXR
* [Baker] I parametri &#39;UV Set&#39; vengono reimpostati sul valore &#39;0&#39; quando si riapre la finestra eseguita i baking
* [Baker] ‘Posizione’ genera un’immagine nera con set UV diversi da 0
* [Content] Smart Auto Tile: problema di campionamento in 8k
* [Content] Atlas splitter: il rilevamento della forma in alcuni casi non riesce, il parametro di precisione dovrebbe essere esposto
* [Content] Pow in alcuni casi non restituisce il valore corretto
* [Content] Flood Fill da indicizzare: risultato errato quando pubblicato in sbsar
* [Library] Arresto anomalo durante il caricamento del primo pacchetto SBS della sessione
* [Library] L’impostazione &quot;Mostra risorse nella libreria per impostazione predefinita&quot; viene ignorata per le risorse importate direttamente nel pannello Esplora risorse
* [Console] Messaggio imprevisto nella console quando si utilizza il menu nodo
* [Parametri] Impossibile rimuovere una singola voce nell&#39;elenco Utilizzo output
* [3DView] la scena non viene ricaricata correttamente quando il file della scena viene modificato su disco.[Grafico] I filtri del menu Nodo non sono corretti quando si utilizza l&#39;output dei valori

### 9.2.2 (2019.2.2)

*(Rilasciato il 23 ottobre 2019)*

**Corretto:**

* [Grafico] I filtri del menu dei nodi non sono corretti quando si utilizzano gli output dei valori
* [Grafico] Arresto anomalo durante la visualizzazione del menu del nodo
* [Grafico] Quando si utilizza Maiusc scelta rapida da tastiera, viene visualizzato lo strumento di ricerca
* [Grafico] Arresto anomalo in cui i menu dei nodi vengono generati consecutivamente dal connettore di input del valore
* [Grafico] I commenti contenenti stringhe lunghe vengono ritagliati
* [Grafico] L&#39;evidenziazione del flusso non è corretta quando si crea un nodo utilizzando il menu Trascina dal connettore
* [Grafico] Arresto anomalo quando si rimuovono tutti gli elementi del grafico dalla scena durante il caricamento di un grafico diverso
* [Grafico] Arresto anomalo quando si utilizza per creare un nodo mentre si utilizza clic e trascinamento dal connettore
* [Grafico] Arresto anomalo durante l’utilizzo dello strumento &quot;Ricerca nodi&quot;
* [Grafico] Il colore del segnaposto di output non è corretto nella modalità &quot;Materiale compatto&quot;
* [Cooker] I nodi a valle dei nodi con più output non vengono aggiornati correttamente
* [Cooker] Problema con gli output di valore e i nodi passthrough
* [Cooker] Il Processore di valori genera risultati errati quando viene utilizzato solo un nodo &#39;Get&#39;
* [Content] Il nodo &#39;Contrast/Luminosity&#39; genera un valore di Alpha di 1,0
* [Content] Il modello &#39;Studio Panorama&#39; non ha descrizione
* [Content] Flood Fill da indicizzare: risultato errato quando l&#39;input contiene una forma a capo
* [Content] &quot;HDR Merge&quot;: calcolo dell&#39;esposizione interna non corretto
* [Nodo punto] Arresto anomalo quando si utilizza un livello e un nodo punto
* [Gestione dipendenze] L’azione &quot;Vai a&quot; non funziona più
* [PSD] Arresto anomalo quando si annulla l&#39;eliminazione di più nodi inclusi nell&#39;Esportazione PSD
* [UI] Arresto anomalo quando si chiude un grafico utilizzando il menu &quot;Finestra&quot; e si apre di nuovo uno mentre uno è bloccato
* [Editore sfumatura] Il pulsante &quot;Rimuovi tasto&quot; è troppo grande
* [Engine] Problema di precisione con sqrt() acos() e asin()
* [Baker] AO Da trama: il cursore &quot;Angolo di diffusione&quot; presenta un intervallo di valori errato quando viene modificato

### 9.2.1 (2019.2.1)

*(Rilasciato il 20 settembre 2019)*

**Aggiunto:**

* [Modelli] Aggiungi nodi di input predefiniti a Specular/Lucentezza e ad altri modelli
* [Modelli] Aggiungi modello di Anisotropia PBR
* [vista 3D] Aumentare le distanze del piano di taglio automatico
* [vista 3D] PBR Coated: modifica il valore predefinito per l&#39;ereditarietà dei Normali del rivestimento
* [Content] Atlas splitter: aggiungi l&#39;opzione per la funzione &quot;Ritaglio automatico&quot;
* [Menu Nodo] Non filtrare i nodi senza input

**Corretto:**

* [Contenuto] Atlas splitter: alcuni output non vengono ritagliati correttamente quando si utilizza l’opzione &quot;Ritaglio automatico&quot;
* [Contenuto] Fusione Height materiale: errore di cottura relativo a parametro inesistente
* [Contenuto] &quot;Luce piana&quot;: la modalità UV del pattern non funziona correttamente
* [Content] &quot;Height a unità normale&quot;: l&#39;input è forzato a 16 bit
* [Contenuto] Forme impreviste quando si utilizza il nodo angular &quot;Smussato&quot; senza Affiancamento su forme piccole
* [Library] Le icone per sbsar non sono visibili nella libreria
* [Libreria] L’utilizzo di &quot;\&quot; per filtrare l’URL non funziona più
* [Library] I valori dei filtri fanno distinzione tra maiuscole e minuscole
* [Library] Il filtro di ricerca non funziona quando &quot;Composizione&quot; è selezionato
* [Baker] Se si fa doppio clic su celle specifiche e si annulla la modifica, queste vengono ripristinate a valori errati
* [Baker] Il testo dello stato backend nella finestra baker mostra sempre &quot;Accelerazione GPU: abilita&quot;
* [Cooker] Arresto anomalo durante l&#39;elaborazione di una dipendenza &#39;impostore&#39; in un grafico
* [Cooker] la conversione in scala di grigi ha dimensioni di output errate quando si utilizza il valore
* [Esplora risorse] Arresto anomalo durante l’elaborazione di &quot;Publish su condivisione&quot;
* [Grafico] Arresto anomalo durante l&#39;apertura di un pacchetto specifico
* [MDL] Arresto anomalo quando si utilizza l&#39;operatore di cast
* [Modelli] Gli identificatori di output non sono corretti nel modello patinato PBR

### 9.2.0 (2019.2.0)

*(Rilasciato il 29 agosto 2019)*

**Aggiunto:**

* [Contenuto] Nuove forme &quot;Luce panorama&quot;
* [Content] Nuovo filtro &quot;Panorama Nadir patch&quot;
* [Content] Nuovo filtro &quot;Nadir extract panorama&quot;
* [Content] Nuovo filtro &quot;Raddrizza orizzonte panorama&quot;
* [Content] Nuovo filtro &quot;Rotazione panorama&quot;
* [Content] Nuovo nodo &quot;Posizione panorama&quot;
* [Content] Nuovo nodo &#39;Panorama Physical Sun and Sky&#39;
* [Content] Nuovi nodi &quot;Sfumature panorama&quot;
* [Content] Nuovo filtro &quot;Unione HDR&quot;
* [Content] Nuovo filtro &quot;Anteprima HDR&quot;
* [Content] Nuovo filtro &quot;Color temperature adjustment&quot;
* [Content] Nuovo nodo &#39;Blackbody&#39;
* [Content] Nuovo filtro &quot;Esposizione&quot;
* [UI] Menu per la creazione dei nodi: visualizza e gestisci i preferiti nel menu
* [UI] Aggiunge/rimuove un nodo dai preferiti dal menu Creazione nodo
* [UI] Menu per la creazione di nodi: crea un menu facendo clic/trascinando un collegamento da un output
* [UI] Menu per la creazione dei nodi: filtra il contenuto in base al tipo di selezione corrente
* [vista 3D] Anisotropia di supporto
* [vista 3D] Effetto di rivestimento di supporto
* [vista 3D] Supporto della dispersione del sottosuolo
* [Grafico] Nodo punto
* [Grafico] Ottimizza il rendering dei grafici memorizzando nella cache i risultati della cottura
* [Preferenze] Modificate il valore predefinito &quot;Limite dimensione cottura&quot; in 8192
* [Preferenze] Aggiungi un interruttore per attivare/disattivare la nuova funzionalità del tasto &quot;Tab&quot;
* [API] Aggiungi metodo SDResource.getPackage()
* [Iray] Aggiornamento a NVIDIA Iray RTX 2019.1.3 SDK (317500.3714)
* [Explorer] Consente di collegare qualsiasi tipo di file come risorsa nel pacchetto
* [GradientNode] Premete ESC per annullare la selezione della sfumatura
* [Parametri] Rimuovi maiuscole automatiche sugli identificatori
* [Project] Aggiungi un&#39;opzione per specificare se i grafici e le risorse sono &quot;Visibili nella libreria&quot; per impostazione predefinita
* [Predefiniti] segnaposto automaticamente i parametri modificati

**Corretto:**

* [MDL] Impossibile esportare il modulo a causa di un problema di tipo di parametro
* [MDL] L&#39;Exposedint non è visibile durante il caricamento
* [MDL] Arresto anomalo che si verifica durante l&#39;esportazione MDL
* [MDL] Arresto anomalo durante la modifica del colore di un nodo di superficie materiale
* [MDL] MDLGraphNodeControllerSelector vuoto::updateSelectorCurrentMember(const DataMessage&amp; msg) interrotto
* [Grafico] thickness di collegamenti errato nella visualizzazione del grafico
* [Grafico] Troppe invalidazioni vengono attivate quando si modificano i parametri
* [Grafico] Arresto anomalo di chiusura di un pacchetto mentre sono aperte due relative finestre e utilizzo della modifica in contesto
* [Grafico a funzioni] L&#39;avviso non viene visualizzato quando si chiude la vista delle funzioni
* [vista 3D] Arresto anomalo sull&#39;inizializzazione del vista 3D quando la proiezione della fotocamera è impostata come &#39;ortografica&#39; come stato della scena predefinito
* [vista 3D] La funzione DOF post-FX rimane abilitata in Iray
* [Vista 2D] La finestra di selezione del pennello scompare quando si modifica la dimensione del pennello
* [vista 2D] Pannello Informazioni: i valori vengono ritagliati con un layout specifico
* [vista 2D] L&#39;immagine viene spostata quando si riduce a icona e si ripristina la finestra principale
* [Baker] L’elenco di selezione &quot;Da risorsa&quot; non viene filtrato correttamente
* [Baker] Arresto anomalo di concatenamento dei baker &#39;Mappa colori da mesh&#39; e &#39;Mappa normale da trama&#39; su Embree
* [Baker] La esegue i baking di curvatura per vertice provoca artefatti gravi
* [Explorer] Impossibile importare le risorse UDIM trascinandole in Esplora risorse
* [Esplora risorse] La finestra di Esplora risorse non viene filtrata correttamente quando si collegano trame e font dopo aver collegato formati di file insoliti
* [Explorer] Le risorse sono visibili quando il grafico ha &#39;show in Library&#39; impostato su &#39;no&#39;
* [Content] Gli input &#39;Pow&#39; e &#39;clamp&#39; non sono nell&#39;ordine corretto
* [Content] Gli input del nodo &#39;RGBA Merge&#39; non sono etichettati
* [Cooker] Connessioni non valide di valori numerici valutate comunque
* [Cooker] Asserzione quando si collega un input di immagine a un valore di input
* [UI] In alcuni casi particolari il cursore del mouse si blocca nello stato &quot;ridimensiona&quot;
* [UI] Facendo clic con il pulsante destro del mouse nella vista pacchetto non viene visualizzato il menu corretto su Linux
* [Dipendenze] Il percorso del file delle risorse temporanee non è corretto
* [Dipendenze] L&#39;avviso di risorsa bitmap mancante rimane attivo dopo il trasferimento
* [Libreria] Alcune miniature non vengono generate
* [Library] I file MDL vengono visualizzati nella libreria
* arresto anomalo di [Parameters] durante l&#39;esposizione dei parametri
* [Parametri] Arresto anomalo dopo la ricreazione di un nuovo elemento nell&#39;elenco a discesa
* [Esportazione] L’esportazione batch 8K non riesce
* [Predefiniti] Arresto anomalo quando si applica un predefinito che coinvolge booleani nelle istanze SBS
* [Scripting] La schermata iniziale viene ancora visualizzata quando si utilizza l&#39;argomento della riga di comando &#39;—quit&#39;

### 9.1.3 (2019.1.3)

*(Rilasciato il 19 agosto 2019)*

**Corretto:**

* [Baker] Arresto anomalo in DXR quando le proporzioni dell&#39;output eseguo i baking e della mappa di inclinazione non corrispondono
* [Baker] Il baker &quot;Occlusione ambientale da trama&quot; genera risultati errati con Optix o DXR quando si utilizza una Mappa normale
* [Baker] Il baker &quot;Curvatura&quot; genera risultati errati quando si utilizza l’impostazione &quot;Per vertice&quot;
* [Baker] I messaggi di errore indicano il backend che non è riuscito invece della causa dell&#39;errore
* [Baker] Arresto anomalo durante l&#39;elaborazione di un baker di mappe di dettaglio senza una trama poly elevata
* [Baker] La mappa di inclinazione non sembra influire su tutto l’output con DXR abilitato
* [Content] mg\_leaks: errore di battitura nel nome dei parametri
* [Content] &quot;Shape&quot; restituisce un avviso di cottura
* [Content] I poligoni 1 e 2 non supportano funzioni casuali
* [Content] Il poligono 1 e 2 può avere meno di 3 lati
* [Content] Normale alla sede centrale del Height non funziona correttamente in non quadrato
* [Parametri] Parametri di input interi: l&#39;elenco a discesa non mostra i valori

### 9.1.2 (2019.1.2)

*(Rilasciato il 2 luglio 2019)*

**Corretto:**

* [vista 3D] L’esportazione vista 3D con la profondità di campo attivata non sembra corretta
* [vista 3D] Il Canale alfa di immagini PSD è errato quando si utilizza il rendering di salvataggio
* [vista 3D] I file PNG e PSD non funzionano quando si utilizza l’opzione Salva rendering con Iray
* [Vista 3D] il formato dds non funziona durante il salvataggio del rendering
* [Grafico] I nodi vengono sfalsati quando si combina destra e sinistra e si fa clic sul trascinamento in modi specifici
* [Grafico] Quando si modificano le istanze di una funzione, il risultato del nodo non viene più aggiornato
* [Grafico] Arresto anomalo durante la visualizzazione del menu Barra spaziatrice
* [Contenuto] Estrusione forma: problema di qualità quando la forma non ha rotazione
* [Contenuto] Ombra esterna forma (e scala di grigi) non produce ombre senza Affiancamento H e V
* [Contenuto] Problema normale di Ritaglio materiale
* [Baker] I predefiniti dei baker JSON non vengono caricati correttamente
* [Baker] Arresto anomalo quando si eseguono i baking trame pesanti utilizzando Optix o DXR (ora potrebbe non riuscire a causa di Vram insufficiente, ma non arresto anomalo)
* [Editor bitmap] Gli strumenti di pittura bitmap spostano i tratti e ridisegnano nel rettangolo di selezione del tratto
* [Editor bitmap] Strumenti di pittura bitmap danneggiati in OSX
* [UI] Il menu di alcuni pulsanti è a malapena raggiungibile
* [UI] Arresto anomalo durante il trascinamento di un’istanza di baker
* [SVG] Gli strumenti di modifica di SVG incorporati non sono affidabili
* [Parameters] Arresto anomalo quando si applica un predefinito con parametri booleani in un&#39;istanza SBSAR
* [Rete] Arresto anomalo talvolta quando si verifica un errore in una connessione crittografata SSL

### 9.1.1 (2019.1.1)

*(Rilasciato il 28 maggio 2019)*

**Aggiunto:**

* [PythonIntegration] Salvare e ripristinare lo stato di Gestione plug-in
* [Preferenze]&#x200B;[Dipendenze] Aggiungi un’opzione per determinare come archiviare il percorso del file delle dipendenze
* [Content] Mappatura Flood Fill: aggiungete un&#39;opzione &quot;Adatta casella forma&quot;

**Corretto:**

* [Content] Mappatura Flood Fill: &quot;Rotazione Scala automatica&quot; fa l&#39;effetto opposto
* [Content] L&#39;input &quot;luminance\_offset\_map&quot; non viene utilizzato da &quot;Flood Fill Mapper Color&quot;
* [Content] Il nodo &#39;Mappatura Flood Fill scala di grigi&#39; genera artefatti di incremento
* [Content] Impossibile pubblicare il Height Extrude
* [Parametri] I predefiniti incorporati in sbsar non vengono caricati in Designer
* Il nome del Baker [Baker] non viene visualizzato correttamente nell&#39;elenco dei baker
* [vista 3D] L’opzione &quot;Visualizza output in vista 3d&quot; non funziona per i valori
* [Cooker] Arresto anomalo durante la correzione di un tipo di parametro errato
* [API] La funzione SDResource.setInputPropertyFromId non funziona sui parametri di input SDSBSCompGraph
* [Updater] alcuni sbs non possono essere aggiornati nel 2019
* [Explorer] Arresto anomalo durante l&#39;importazione di un file obj specifico
* [PythonIntegration] Backslash non eseguito correttamente in Windows durante l&#39;inizializzazione di PYTHONPATH
* [UI] problema di valore con alcuni cursori nei baker
* [Linux] Designer non può essere eseguito su CentOS &lt; 7.6

### 9.1.0 (2019.1.0)

*(Rilasciato il 9 maggio 2019)*

**Aggiunto:**

* [API] Aggiungi il parametro &#39;updatePackages&#39; al metodo SDPackageMGR.loadUserPackage() per controllare se gli aggiornamenti devono essere applicati o meno durante il caricamento
* [API] Aggiungi la possibilità di disconnettere una connessione SDConnection
* [API] Aggiungi la classe SDSBSARExporter per pubblicare un pacchetto SDP
* [API] Aggiungi la classe SDHistoryUtils per gestire i comandi non eseguibili
* [API] Aggiungere la definizione del nodo di input in scala di grigio nel grafico composizione Substance (sbs::compositing::input\_grayscale)
* [API] Aggiungere la definizione del nodo di input del valore in Substance grafico di composizione (sbs::compositing::input\_value)
* [API] Aggiungere il metodo SDProperty.isFunctionOnly()
* [API] Aggiungi il supporto del parametro di input personalizzato in SDSBSCompNode
* [API] Aggiungi il parametro &#39;reloadIfModified&#39; al metodo SDPackageMGR.loadUserPackage() per controllare se un pacchetto è stato ricaricato se modificato
* [API] Aggiungi metodo SDPackageMgr.getPackages()
* [API] Aggiunta della possibilità di ottenere, aggiungere o rimuovere percorsi radice da SDModuleMgr
* [API] Consente di ottenere il puntatore del buffer di pixel e l&#39;intonazione di una texture SDT
* [API] Consente di recuperare il puntatore di MainWindow.
* [API] Consente di creare menu personalizzati nel menu principale
* [API] Consente di creare DockWidget personalizzati nella finestra principale
* [API] Utilizzare i nomi degli oggetti per trovare i menu nelle barre degli strumenti
* [API] Fornisci il sistema per gestire le notifiche delle applicazioni all’API
* [PythonIntegration] Aggiungi variabile di ambiente predefinita per cercare i plug-in python
* [PythonIntegration] Aggiungi la ricerca di testo e sostituiscilo nell&#39;editor Python
* [PythonIntegration] Instanciare i plug-in Python all&#39;avvio
* [PythonIntegration] Considera variabile di ambiente PYTHONPATH
* [PythonIntegration] Consente la creazione di barre degli strumenti nei widget del grafico
* [PythonIntegration] Supporto dei thread Python
* [PythonIntegration] Aggiungi una gestione dei plug-in (nel menu &#39;Strumenti&#39;)
* [Content] Rotazione vettoriale normale: aggiungete un input immagine opzionale per guidare l&#39;angolo
* [Content] Nuovo filtro Min/Max
* [Content] Nuovo filtro &quot;Flood Fill per indicizzazione&quot;
* [Content] Nuovo filtro &quot;Mappatura Flood Fill&quot;
* [Content] Nuovo filtro Atlas splitter
* [Content] Migliora il filtro Planare Tri
* [Content] Nuovo filtro Non Uniform Directional Warp
* [Content] New Multi Alterazioni direzionali (Contenuto)
* [Content] Nuovo filtro Height Extrude
* [Engine] Fxmap: nuovo pattern &quot;Gradazione con offset&quot;
* [Engine] Supporto per l&#39;elaborazione uniforme dei valori (nuovo nodo di Processore di valori)
* [vista 3D]&#x200B;[Baker] Miglioramento delle prestazioni del caricatore OBJ
* [vista 3D] Aumentare le distanze piane della clip della videocamera
* [Preferenze] Aggiungere impostazioni per i Baker
* [Grafico] Annullare la convalida più rapidamente evitando i confronti tra stringhe
* [MDL] Supporto di array MDL
* [UI] Miglioramenti dell’interfaccia utente per la selezione del motore
* [IRay] Aggiornamento a IRay SDK 2018.1.4
* [Gestione dipendenze] Utilizzare &quot;ultimo percorso&quot; quando si riposiziona una risorsa
* [Cucinare] Aggiungi il supporto delle etichette booleane nella barra degli strumenti
* Integrazione Di Qt 5.12.2

**Corretto:**

* [Grafico] Le connessioni sono interrotte quando si modifica il nome dell&#39;input
* [Grafico] Troppe invalidazioni vengono attivate quando si modificano i parametri
* [Grafico] L’azione &quot;Copia negli Appunti&quot; non funziona se si fa clic con il pulsante destro del mouse su un badge
* [Grafico] Lo spostamento di un fotogramma mediante Alt non è memorizzato nel file sbs
* [MDL] Il profilo colore non viene aggiornato automaticamente nell&#39;editor MDL
* [MDL] arresto anomalo durante l&#39;esportazione di un modulo che contiene una configurazione specifica
* [MDL] Impossibile esportare un grafico MDL contenente un LightProfile o una risorsa MBSDF
* [UI] Le scelte rapide non vengono più visualizzate nei menu di scelta rapida
* [UI] La finestra mobile diventa ancorabile dopo il riavvio
* [Scripting] L’opzione Annulla non funziona nell’editor Python
* L’opzione [Scripting] &quot;Sì a tutti&quot; nel menu Salva non funziona
* L&#39;elenco a discesa [Parametri] non viene visualizzato correttamente dopo la copia
* [Esplora risorse] Per impostazione predefinita, quando si riposizionano le risorse viene aperto l&#39;ultimo percorso riposizionato
* [Libreria] Il contenuto della libreria viene sempre ricostruito quando si passa da una versione all&#39;altra
* [Library] Le bitmap importate vengono invalidate al salvataggio
* [IRay] Lo spazio tangente non è calcolato correttamente / mappatura normale non corretta
* [Funzione] Arresto anomalo o errore durante la creazione di un nuovo grafico da una selezione
* [API] valore predefinito delle proprietà non definito

## Versione 8

### 8.3.4 (2018.3.4)

*(Rilasciato il 12 aprile 2019)*

**Aggiunto:**

* [Content] Trasforma normale/Trasforma materiale: aggiungete un&#39;opzione per abilitare la trasformazione Scala e Inclina

**Corretto:**

* [Content] Il filtro a spirale non funziona correttamente quando vengono utilizzate funzioni casuali nelle funzioni dei parametri
* [Contenuto] Trasforma normale/Trasforma materiale: il normale non viene normalizzato dopo una trasformazione di scala
* [Contenuto] Il vortice fornisce risultati errati quando la quantità è casuale
* [Grafico] Arresto anomalo in cui si trascina un output tenendo premuto il tasto Maiusc e si passa poi al trascinamento tenendo premuto il tasto Ctrl
* [Grafico] Arresto anomalo durante la manipolazione dei punti di divisione
* [Grafico] Calo delle prestazioni durante la visualizzazione dei badge del nodo
* [Scripting] L’utilizzo di azioni personalizzate può verificarsi un arresto anomalo dopo 30 secondi
* [Preferenze/Progetti] Gli script abilitati da tutti i progetti devono essere eseguiti (nella sezione &quot;Scripting&quot;).
* [MDL] arresto anomalo quando si collega un grafico MDL a un altro grafico MDL
* [Parametri] I nodi non si aggiornano dopo aver impostato il valore di inizializzazione casuale del grafico su un parametro esposto
* [PSD] L’assegnazione del nodo di colore cambia la dimensione della miniatura del livello, ma l’assegnazione di un nodo in scala di grigio non
* [API] Eccezione non gestita con SDNode.getPropertyValueFromId()

### 8.3.3 (2018.3.3)

*(Rilasciato il 19 febbraio 2019)*

**Corretto:**

* [Content] Gli output del Materiale di base PBR non dispongono del nome di gruppo corretto

### 8.3.2 (2018.3.2)

*(Rilasciato il 19 febbraio 2019)*

**Aggiunto:**

* [Baker] Aggiungi un’etichetta che indica l’impostazione corrente del suffisso &quot;Corrispondenza per nome&quot;

**Corretto:**

* [Grafico] Arresto anomalo durante la manipolazione dei punti di divisione
* [Grafico] Problema di annullamento convalida quando viene modificata la profondità di bit del nodo di input
* [Grafico] Le opzioni di calcolo delle miniature non funzionano più
* [Grafico] Viene visualizzato uno spazio vuoto sotto il percorso con un layout di interfaccia utente specifico
* [Grafico] Lo stile del collegamento non è corretto nel contesto
* [Grafico] Le miniature non vengono visualizzate correttamente nei grafici a funzione/mdl sugli schermi ad alta risoluzione
* [Contenuto] Colore Fusione splatter forma: nessuna opzione per specificare il formato mappa normale
* [Contenuto] Errore ortografico nella descrizione comando dell’interpolazione lineare
* [Content] Il Trasforma normale non gestisce correttamente la trasformazione a specchio e inclinazione
* [Content] Le funzioni Assiale sfumatura, Radiale e Circolare non supportano le funzioni casuali
* [Contenuto] La Sfumatura radiale non funziona correttamente in un non quadrato
* [API] output\_esportazione.sbs deve sempre essere aggiornato quando si utilizza lo script export\_output
* [API] Arresto anomalo dopo l’utilizzo dello script export\_output
* [API] Impossibile impostare il valore numerico delle annotazioni sugli input del grafico di composizione
* [Esplora risorse] arresto anomalo casuale durante il salvataggio di un progetto
* [Explorer] Impossibile aprire sbs con estensione maiuscola
* [UI] Le dimensioni della finestra &quot;Nuova Substance&quot; non sono persistenti
* [UI] Il menu di scelta rapida sull’istanza della funzione non è coerente con la composizione del grafico
* [Baker] Arresto anomalo durante l’apertura dei baker su una trama specifica
* [Baker] Calcolo errato per i baker DXR quando gli UV hanno un valore di ordinata 0
* [Updater] Arresto anomalo quando si annulla il programma di aggiornamento
* [vista 3D] Sphere primitive ha i suoi UV scostati di 1 unità
* [Cooker] Dithering casuale durante la cottura di bitmap
* [Player] I pulsanti di controllo della finestra sono piccoli
* [Lettore] Le icone dei pulsanti non funzionano

### 8.3.1 (2018.3.1)

*(Rilasciato il 20 dicembre 2018)*

**Aggiunto:**

* [API] Aggiungi SDConnection.getOutputProperty() e SDConnection.getOutputPropertyNode()
* [API] Aggiungi documento su tutte le definizioni di risorse
* [API] Per coerenza, modifica la proprietà di annotazione &#39;visibleif&#39; di SDSBSCompNode in &#39;visible\_if&#39;

**Corretto:**

* [Grafico] Se si preme di nuovo il tasto TAB, il menu Nodo non viene chiuso
* [Grafico] I vista 3D non funzionano correttamente in alcune situazioni
* [Grafico] I pacchetti di sola lettura possono essere modificati
* [Baker] La barra di avanzamento si comporta in modo strano quando si carica una trama poly molto alta
* [Baker] Artefatti sulla trama con normali rivolti verso l&#39;interno
* [Baker] Impossibile decomprimere l&#39;output dei Baker e il widget dei parametri
* [Explorer] Le risorse 3D vengono caricate all&#39;apertura di un pacchetto
* [CmdLineArgs] &quot;—news hide\_changelog:true&quot; non funziona più

### 8.3.0 (2018.3.0)

*(Rilasciato il 5 dicembre 2019)*

**Aggiunto:**

* [Grafico] Aggiungi un percorso di navigazione durante la modifica di sottografi/funzioni
* [Grafico] Aggiungi TAB come scelta rapida da tastiera per generare il &quot;menu nodo&quot;
* [Grafico] Evidenziatore nodo per i nodi padre della selezione
* [Grafico] Aggiungi Ctrl+E come scelta rapida da tastiera per aprire la funzione e i grafici secondari Elaboratori pixel
* [Grafico] Collega il nuovo nodo al primo output visibile del nodo selezionato
* [Grafico] Aggiungere il nodo &#39;Distintivi&#39;
* [Grafico] Aggiungere un avviso per la composizione dei nodi tramite i distintivi
* [Grafico] Aggiungi la possibilità di cercare un nodo in base al nome, agli attributi o all&#39;UID
* [API] Consenti di creare e modificare i dati
* [API] Consente di esportare SDPackage e SDMDLGraph nei moduli MDL (vedere SDMDLExporter)
* [API] Consente di recuperare tutti i nodi, le enumerazioni e le definizioni di struct (vedere SDModuleMgr)
* [vista 3D] Passa a cubi per il modulo di rendering OpenGL
* [vista 3D] Esportare un’immagine hdr lineare durante il salvataggio in .exr o .hdr
* [Baker] Integrazione della tecnologia DXR raytracing
* [IRay] Integrazione di IRay SDK 2018.1
* [Engine] Supporto SSE (CPU) Engine per elaborazione immagini a virgola mobile hdr
* [Engine] Aggiungi un&#39;opzione della riga di comando (—gpu x) per specificare il dispositivo GPU dedicato al motore di Substance
* [Content] Nuovo nodo di PBR render
* [UI] Rielaborare le schede e la barra del titolo
* [Gestione dipendenze] Impedisci l&#39;aggiornamento dell&#39;elenco di dipendenze quando le azioni utente non influiscono sulle dipendenze

**Corretto:**

* [Grafico] Arresto anomalo quando si crea un’istanza di un grafico su se stesso
* [Grafico] Nodo duplicato non selezionato
* [Grafico] problema di calcolo quando si utilizza la stessa istanza di nodo in 2 grafici MDL diversi
* [Grafico] Il tasto Z dovrebbe centrare la vista al centro della casella di testo della scena
* [Grafico] Ignora spazio colore nelle regole di connessione quando si utilizza il collegamento materiale
* [Grafico] Evita di aprire gli output nella vista 3D quando si apre un grafico in una console
* [Grafico] L&#39;operazione Incolla nodi è lenta quando l&#39;opzione &quot;Apri nodo appena creato&quot; è abilitata
* [Vista 3D] Asserzione quando si trascina e si rilascia una trama specifica
* [Vista 3D] L&#39;opzione Scala UV abilitata non funziona sulla mappa dell&#39;altezza
* [Content] Tri-Planari: Vari problemi relativi all&#39;asse e ai Trasforma
* [Contenuto] Pendenza scala di grigi sfocatura: uno dei campioni non dispone del metodo di fusione corretto quando si utilizza min o max
* [Contenuto] Risultato errato sfumatura lineare 2 a bassa risoluzione
* [API] SDPackage.findResourceFromUrl() può anche recuperare risorse che si trovano in un altro SDPackage
* [API] SDPackage.getChildrenResources() restituisce sempre il primo elemento in modalità non ricorsiva
* [API] [Documentazione] Gli enumeratori, gli struct che si trovano nella cartella &#39;generate&#39; non sono riportati nella documentazione
* [UI] La larghezza del Vista 2D non deve essere vincolata
* [Sfumatura] Arresto anomalo durante il prelievo su Mac
* [Esplora risorse] Arresto anomalo di chiusura e riapertura di un grafico
* [Mac] Il selettore colore non funziona su più schermi
* [Parametri] La casella di selezione sui parametri interi non funziona
* [Cooker] Arresto anomalo durante la creazione di determinati nodi su OSX 10.13
* [Filtro curva] Le chiavi e i punti di controllo possono terminare con un valore -0,0 o un valore &quot;quasi zero&quot; strano nell&#39;editor della curva
* [vista 2D] Il widget Posizione non è disponibile per i grafici provenienti da sbsar
* [PSD] Problema di livello dopo l’esportazione con dipendenze

### 8.2.2 (2018.2.2)

*(Rilasciato il 4 ottobre 2019)*

**Corretto:**

* [Contenuto] Ombra forma non funziona correttamente quando l’Affiancamento è disattivato
* [Contenuto] In alcuni casi, l’opzione Riempimento a scala di grigi casuale o colore non funziona correttamente
* Il Flood Fill [Content] non è corretto in un elemento non quadrato
* [Contenuto] Il Flood Fill a colore/scala di grigi è interrotto
* [Content] QuadTransform è irregolare nella CPU
* [Content] Star Shape genera un Affiancamento &quot;No Affiancamento&quot;
* [Content] Fusione splatter forma Output del colore assoluto 32f bitdepth
* [Contenuto] Il colore della Fusione dello splatter di forma è lungo da calcolare se il suo formato non è impostato su 32F
* [Grafico] Arresto anomalo quando si collega un’immagine come input di una mappa Fx mentre sono visualizzate le proprietà di iterazione
* [Grafico] Gli intervalli sembrano errati durante la modifica del grafico nel contesto
* [Grafico] arresto anomalo casuale durante il salvataggio del grafico
* [Grafico] la modalità materiale non funziona con sbsar
* [vista 3D] L&#39;assegnazione del materiale non viene ripristinata correttamente
* [vista 3D] Alcune impostazioni del file di stato 3Dview non vengono caricate correttamente
* [vista 2D] Il display Alpha visualizza sempre il nero
* [vista 2D] Il pulsante Visualizza immagine in scala di grigio non funziona per le immagini con canale alfa
* [UI] il gestore delle dipendenze si attiva all’avvio anche se non è attivato in Mac
* [UI] Alcuni pulsanti eseguono azioni anche quando si rilascia il mouse all’esterno
* [API] Arresto anomalo quando si tenta di mantenere un elemento di array al di fuori dell&#39;ambito dell&#39;array da cui proviene
* [Grafico MDL] Anteprima nodo capovolta
* [Grafico MDL] Lo Spostamento del nodo di anteprima è diverso da quello di 3DView
* [Console] Le prestazioni diventano molto lente quando la console contiene molti messaggi
* [Console] Avvisi Qt all&#39;avvio di Designer su CentOS
* arresto anomalo [FX-Map] durante l’eliminazione dei collegamenti tra input e FX-map
* [Functions] Impossibile impostare un nodo di tipo stringa come output nella risorsa funzione
* [Preferenze] Il menu Preferenze è vuoto e l&#39;utente può modificare accidentalmente un valore durante lo scorrimento
* Casella combinata Indice immagine di input [FX-Map] non aggiornata correttamente quando si aggiungono o si rimuovono input
* [Dipendenze] Arresto anomalo quando si eliminano le risorse UDIM utilizzate in un grafico
* [API] SDLocationContext.getCurrentGraph() restituisce sempre null
* [Publish] URL errato per la pagina di download Substance Player

### 8.2.1 (2018.2.1)

*(Rilasciato il 17 agosto 2018)*

**Aggiunto:**

* [UI] Aggiungi un messaggio nella barra delle applicazioni quando &quot;Modifica in contesto&quot; è abilitato
* [Preferenze] Riformulare l’etichetta dell’opzione &quot;Modifica in contesto&quot;

**Corretto:**

* [Grafico] Incolla senza scelta rapida da tastiera di collegamento non funziona nel grafico di composizione
* [Grafico] L&#39;annullamento della convalida è molto lungo quando è abilitata la modifica in contesto
* [Grafico] Arresto anomalo durante il collegamento dei nodi
* [Grafico] Arresto anomalo di ricollegamento dei nodi
* [Grafico] Arresto anomalo di fotogrammi mobili
* [Grafico] Arresto anomalo in cui il cambio di file UVT nel grafico e nella trama non è più udim
* [Grafico] Arresto anomalo quando si utilizza ctrl+z dopo aver incollato i nodi
* [Grafico] Seleziona nodi principali è molto lento
* [Baker] Lo spostamento delle mappe in alto/in basso consente all’utente di ridimensionare la riga
* [Baker] Il percorso per salvare o caricare il predefinito non viene mai salvato
* [Baker] La gabbia viene utilizzata anche quando non è selezionata nella finestra di esegue i baking
* [Baker] La correzione dell’inclinazione non funziona correttamente
* [Baker] Prestazioni molto lente quando è visibile uno spazio UV negativo
* [Baker] Facendo clic sul pulsante Annulla non si annulla il caricamento della trama
* [Baker] Impossibile eseguire i baking utilizzando una gabbia se la mappa di inclinazione è vuota e impostata su true
* Il Flood Fill [Content] è lento in 4K
* [Content] La funzione lineare a sRGB è interrotta
* [Content] Affianca sfondo a gradazioni di grigio casuali è guidato da un float4 invece di un float, impedisce la cottura
* [Content] Splatter forma: il moltiplicatore posizione/mappa vettoriale non funziona correttamente
* [Scripting] Ctrl + o non funziona nell’editor di pitoni
* [Scripting] L’editor Python continua a visualizzare richieste anche dopo la chiusura
* [Scripting] Blocco durante la creazione di più nuovi script
* [UI] Le icone nella libreria sono pixalate
* [UI] I pannelli mobili per impostazione predefinita si comportano in modo errato
* [Esplora] Arresto anomalo sull’importazione di una trama in CentOS
* [Esplora risorse] La trama UDIM viene caricata due volte
* [Cooker] Nessun intervallo per i nodi nel contesto
* [Cucina] Sovraccarico della pila durante la cottura
* [Licenza] Autenticazione non valida con credenziali valide
* [Licenza] Licenza mobile segnalata più di una volta per lo stesso utente
* [Vista 3D] Il valore V predefinito del materiale per le porzioni UV è errato
* [vista 3D] Regressione delle prestazioni rispetto al 2018.1.x
* [Preferenze] Arresto anomalo di utilizzo di un file di configurazione da un server
* [Library] Arresto anomalo di eliminazione di un filtro all&#39;interno della libreria
* [SVG] Problema di dipendenza quando si utilizza l’alias
* [Livelli] Le bitmap HDR a 32 bit fanno lampeggiare l’editor di livelli mentre si spostano i widget
* [PSD] La finestra Importazione PSD collegata viene visualizzata due volte
* [Iray] La scena viene aggiornata quando viene modificata una luce disattivata
* [MDL] Arresto anomalo durante l&#39;eliminazione di tutti i nodi di un modello MDL
* [Engine] L’enorme quantità di scostamento in FX-Map può bloccare SD
* Arresti anomali di Crashpad all’avvio
* La variabile di ambiente Python rende Designer arresto anomalo all’avvio

### 8.2.0 (2018.2.0)

*(Rilasciato il 19 luglio 2018)*

**Aggiunto:**

* [UI] Nuovo stile
* [UI] Nuovi cursori
* [UI] Rendi le finestre mobili davvero mobili mobili
* [UI] Modificare il layout della finestra Preferenze
* [UI] Libreria: rimuovi barra filtro
* [UI] Libreria: rimuovi la sovrapposizione di visualizzazione della selezione
* [UI] Aggiungi un messaggio nella barra delle applicazioni quando l’applicazione sta salvando automaticamente un pacchetto
* [UX] Proprietà: unione dei menu &quot;funzione&quot; e &quot;ripristina predefiniti&quot;
* [Content] Nuovi nodi di splatter forma (+ filtri complementari)
* [Content] Aggiungere Flood Fill ai filtri Colore/Scala di grigio
* [Contenuto] Nuovo supporto Flood Fill: supporta forme con fori
* [Contenuto] Da Flood Fill a sfumatura: aggiungi input da Pendenza e angolo
* [Contenuto] Ottimizza il filtro Livello automatico
* [Contenuto] Nuovo filtro Estrusione forma
* [Content] Trasforma materiale: aggiungi supporto per mappe normali ruotate
* [Contenuto] Nuovi filtri Rotazione vettoriale normale e Trasforma normale
* [Contenuto] Normale: migliora la qualità dei risultati.
* [Content] Nuovo filtro di Trasforma Trapezoid
* [Content] Nuovo filtro Quad Trasforma
* [Content] Aggiungi pattern emisfero al nodo Shape
* [Contenuto] Aggiungere nuove sfumature con i controlli nel vista 2D
* [Content] Aggiungi output UV al nodo &quot;Cube GBuffers&quot;
* [Grafico] Fotogramma: ignora il testo del titolo più grande della casella del fotogramma per la selezione
* [Grafico] Aggiungi supporto per l&#39;edizione contestuale di sottografi (sperimentali)
* [Grafico] La creazione di un Fotogramma o commento dovrebbe influire sul nodo sotto il cursore quando si utilizza RMB
* [Grafico] Fotogramma: ignora il testo del titolo più grande della casella del fotogramma per la selezione
* [Grafico] Riutilizzare la scheda esistente quando si apre una funzione già aperta
* [Grafico] Crea una nuova scheda quando viene utilizzato &quot;Apri riferimento&quot;
* [Grafico] Funzione: non visualizzare le proprietà della funzione quando si fa clic sullo sfondo
* [Parametri] Rimuovi il pulsante &quot;Esposizione&quot; dai grafici fxmap
* [Parameters] Livello: aggiungi un pulsante &quot;Inverti&quot;
* [Parametri] Espandere il gruppo &quot;Parametri di input&quot; durante la creazione di un nuovo parametro di input
* [Proprietà] Aggiungi le informazioni sull&#39;URL del pacchetto negli attributi del grafico
* [Proprietà] Aumentare le dimensioni del campo di descrizione per i nodi di output
* [Proprietà] Consente di immettere la funzione Per Pixel di Elaboratore pixel anche per i pacchetti di sola lettura
* [Scipting] Nuovo editor Python/API Python (prima iterazione)
* [Baker] Ottimizzare il trasferimento della geometria durante il rendering
* [vista 3D] Passa al profilo principale OpenGL
* [vista 3D] Supporto di spostamento/tassellatura in Mac
* [Functions] Risorsa funzione: elenca gli input dell’immagine nei nodi del campionatore

**Corretto:**

* [Grafico] arresto anomalo quando si collega un nodo a un altro
* [Grafico] il recupero delle variabili nella funzione di inizializzazione casuale del grafico non funziona
* [Grafico] arresto anomalo di trascinamento del disturbo in un grafico
* [Grafico] arresto anomalo quando si apre un grafico specifico
* [Contenuto] Il risultato è diverso tra Colore casuale porzione e Scala di grigi
* [Content] Tile Random: il risultato cambia quando si modifica &quot;Simmetria modalità casuale&quot;
* [Content] Il rilevamento di Edge non funziona con risoluzioni non quadrate
* [Baker] Artefatti durante la esegue i baking di curvatura utilizzando una trama UDIM
* [Baker] La mappa di Occlusione ambientale dalla trama viene invertita quando si utilizza una mappa normale
* [Baker] L&#39;elenco dei set UV deve essere limitato ai set UV disponibili
* [Esplora risorse] arresto anomalo di eliminazione delle risorse durante la esegue i baking
* [Trasforma 2D] Arresto anomalo durante l&#39;esposizione dei parametri del livello della mappa Mip e del colore di sfondo
* [Trasforma 2D] Comportamento errato durante l’esposizione di un Livello mipmap di Trasforma
* L&#39;esportazione di [PSDExport] PSD non esporta correttamente la scala di grigi 32F
* [vista 2D] Il calcolo dell’istogramma non funziona con i nodi 16F
* [PSD] PSD collegati non funzionanti
* [Cooker] La funzione nel parametro outputsize non viene valutata correttamente
* [Esporta] Il percorso degli output di esportazione deve essere uguale al percorso del pacchetto
* [Esporta] Il percorso di esportazione non viene salvato utilizzando un pattern vuoto
* [Modelli] Gruppo mancante per posizione nel modello Painter
* [Help] la guida della riga di comando non visualizza —news su Mac
* [Dipendenze] L&#39;esportazione due volte dopo la modifica del nome di una cartella non funziona

### 8.1.2 (2018.1.2)

*(Rilasciato il 31 maggio 2018)*

**Aggiunto:**

* [vista 3D] Consenti di impostare lo stato predefinito della luce nelle impostazioni del progetto
* [Controllo versione] Rimuovi il timeout degli anni &#39;30 quando chiami gli script python

**Corretto:**

* [Contenuto] Base Somma frattale: risultato errato con il terzo livello (è stato aggiunto un nuovo grafico)
* [Contenuto] Il Frattale Disturbo Perlin 3D è forzato a 32 bit
* [Contenuto] La sfumatura lineare 3 non fornisce il risultato corretto quando si utilizza una dimensione non uniforme
* [Content] Sobel normale non supporta le opzioni di Affiancamento
* [Content] Checker\_1 è forzato a 8 bit
* [Contenuto] Da multiplo a normale: problema di calcolo interno
* [Contenuto] Il motivo Stripe non supporta valori &quot;Maiusc&quot; negativi (arresto anomalo motore)
* [MDL] Arresto anomalo quando si tenta di aprire un progetto MDL specifico
* [MDL] Il grafico MDL non viene calcolato dopo un&#39;operazione chiusa/riaperta
* [Esporta] Gli output di grafici non assegnati vengono esportati utilizzando lo strumento batch
* [Esportazione] L’esportazione di C16F in exr genera un’immagine in scala di grigio
* [Baker] Le funzioni di inclinazione non sono disattivate nell&#39;interfaccia utente quando si esegue i baking con una gabbia
* [Baker] Arresto anomalo in cui la gabbia non ha un set UV corrispondente
* [Cooker] sbscooker: errore di cottura relativo a &quot;blend\_switch.sbs&quot;
* [Cooker] Il grafico pubblicato non viene riprodotto correttamente
* [Engine] Trasformazione 2D: colore opaco non corretto
* [Explorer] Arresto anomalo durante la reimportazione di una trama FBX
* [Color Widget] Il selettore colore in scala di grigio seleziona solo il valore del canale rosso
* [vista 3D] L’utilizzo &quot;textcoordN&quot; non funziona più
* La Mappa normale [Iray] viene applicata due volte per i dielettrici

### 8.1.1 (2018.1.1)

*(Rilasciato il 12 aprile 2018)*

**Aggiunto:**

* [vista 3D] Impostare l&#39;intervallo predefinito di &quot;Fattore di tassellatura&quot; su [0, 16]

**Corretto:**

* [vista 3D] Artefatto visivo strano con una specifica GPU AMD
* [vista 3D] Blocco con GPU AMD specifiche
* [vista 3D]&#x200B;[Baker] Le normali generate da .obj hanno bordi netti sulla giuntura UV
* [vista 3D] Arresto anomalo durante il calcolo delle armoniche sferiche
* [Baker] Impossibile impostare la risorsa come incorporata
* [Baker] arresto anomalo durante la esegue i baking
* [Baker] La Esegue i baking di 2 versioni diverse di una mappa dalla trama UDIM è interrotta
* [Baker] arresto anomalo quando si passa da un grafico contestuale a un grafico non contestuale
* [Baker] Avere lo stesso baker due volte li renderà sincronizzati
* [Baker] la ridenominazione della macro $(custom) impedisce di eseguire i baking correttamente
* [Baker] L’aggiornamento di una mappa con baking deve bloccare l’interfaccia utente
* [Baker] Aggiorna tutte le mappe con baking crea risorse vuote
* [Baker] Premendo &quot;Invio&quot; per confermare il valore di un parametro si rimuove il poly alto
* [Contenuto] Tile Generator: errore casuale rotazione quando l&#39;importo X e Y sono diversi
* [Contenuto] alcune mappe grunge contengono istanze fantasma
* [Content] Cubo 3d: l&#39;uso di funzioni casuali nei parametri non fornisce il risultato atteso
* [Contenuto] I rumori frattali non vengono riprodotti correttamente quando il Non square expansion è disattivato
* [Contenuto] Le Celle 2 e 4 non si comportano correttamente quando il Non square expansion è disattivato
* [Grafico] L’aggiornamento di un’istanza sbsar crea un grafico fantasma
* [Grafico] L&#39;assegnazione tramite clic con il pulsante destro del mouse non dovrebbe visualizzare il sottomenu dei riquadri UV per le trame non UDIM
* [Grafico] La barra secondaria ripubblicata non è aggiornata correttamente
* [Grafico] I nodi non vengono invalidati correttamente quando la risorsa cambia
* [Cooker] Il parametro di fusione alfa predefinito non viene recuperato correttamente da sbsar
* Il filtro Livelli [Cooker] non blocca i valori quando viene cotto in una barra spaziatrice
* [Cooker] La Trasforma implicita viene eseguita prima dei nodi FX-Map
* [Explorer] Premendo il tasto del su un pacchetto si chiede all&#39;utente se desidera eliminarlo
* [Explorer]&#x200B;[Baker] Problema di ricollocazione
* [Curva] arresto anomalo casuale durante la manipolazione dei tasti nell&#39;editor della curva
* [MDL] Tipo di gamma non impostato correttamente per l&#39;utilizzo personalizzato
* [Parametri] Arresto anomalo che espone un parametro con lo stesso identificatore di un input esistente
* [Proprietà] L&#39;utilizzo dell&#39;output viene modificato con lettere maiuscole e minuscole senza distinzione tra maiuscole e minuscole

### 8.1.0 (2018.1.0)

*(Rilasciato il 9 marzo 2018)*

**Aggiunto:**

* [Baker] Ottimizzare la esegue i baking ad alto poli
* [Baker] Miglioramento dei risultati sulle giunture per il baker di curvatura
* [Baker] Esegue i baking mappe per trama basata su UDIM
* [Baker] Aggiungi un Vista 2D dedicato nella finestra Baker
* [Grafico] Supporto per UDIM
* [Grafico] Ottimizzare le prestazioni della cucina
* [Grafico] Migliorare la velocità di generazione delle miniature dei nodi
* [Grafico] Mantieni cache nodi solo per i grafici aperti
* [Grafico] Aggiungi la barra degli strumenti nel grafico di composizione per controllare la modalità di generazione delle miniature
* [vista 3D] Aggiungere una cache della geometria per ottimizzare la visualizzazione delle trame ad alta definizione
* [vista 3D] Supporta la visualizzazione UDIM (visualizza il riquadro corrente)
* [vista 3D] Aggiornamento del cubo arrotondato con topologia uniforme
* [vista 3D] Evita di salvare sempre le scene
* [Content] Aggiungi nodi 3D (Perlin, Perlin Fractal, Worley, Simplex)
* [Content] Aggiungi nodo maschera volume 3D
* [Content] Aggiungi nodo di 3D linear gradient
* [Content] Aggiungi nodo Gbuffer cubo 3D (utile per previsualizzare i nodi basati su 3D)
* [Content] Aggiungi nodo proiezione Planari 3d
* [Content] (Contenuto) Aggiungi filtro Sfocatura radiale
* [Parametri] Visualizza le proprietà di input/output dell’immagine nelle proprietà del grafico
* [Parametri] Consenti l&#39;edizione del percorso delle risorse
* [Engine] Supporta fino a 8.000 texture con il motore CPU (SSE2)
* [Motore] Consenti al convertitore in scala di grigi di utilizzare i pesi HDR per il motore HDR
* [Preferenze] Aggiungi un&#39;opzione per disabilitare la creazione automatica del nodo di conversione
* [Preferenze] Impostate la compressione predefinita per il png su &#39;velocità migliore&#39;
* [UI] supporta il collegamento html nelle proprietà del grafico
* [UI] Centra i pulsanti &quot;Sì / No / Annulla&quot; nella finestra di dialogo di conferma del salvataggio
* [Esplora] Migliora visualizzazione gerarchia trama
* [IRay] Integrazione di IRay SDK 2017.1.4

**Corretto:**

* [Baker] Quando si aggiunge una macro nel campo del nome di output, questa non viene aggiunta alla posizione del cursore
* [Baker] Nessun materiale viene visualizzato nell&#39;elenco se l&#39;oggetto non contiene materiale
* [Baker] Premendo Invio per confermare i parametri del baker, si apre un menu a discesa
* [Baker] Se si Eseguono i baking texture, i comandi nella pila di annullamento non vengono generati
* [Baker] Arresto anomalo che esegue i baking una Texture trasferita da trama senza specificarne una texture
* [Explorer] &quot;Salva con nome&quot; deve utilizzare il nome del file esistente invece del nome della prima risorsa
* [Explorer] Comportamento errato quando si trascina una risorsa da un pacchetto a un altro
* [Explorer] Il clic con il pulsante destro del mouse non consente di aprire i dati nelle proprietà
* [Esplora risorse] L’icona degli elementi della scena non ha lo sfondo corretto
* [Grafico] Ctrl + D non funziona su Linux
* [Grafico] A volte la funzione di ricollegamento multiplo collega un solo collegamento
* [Grafico] Ctrl+Maiusc+D dovrebbe rimuovere solo i collegamenti esterni, non quelli interni
* [Grafico] Il collegamento tra scala di grigi e colore non è corretto
* [vista 3D] Impossibile impostare una risorsa come mapping env
* [vista 3D] Lo shader informazioni trama non visualizza i risultati nello spazio cromatico corretto
* [Parametri] I parametri non esponibili possono essere esposti utilizzando CTRL+P
* [Parametri] I campi di testo non vengono aggiornati correttamente in caso di annullamento/ripetizione
* [Content] Artefatti in Grunge Mappa 003
* [Content] L&#39;input primario della scala di grigi vettoriale morphing non sembra corretto
* [Cooker] sbscooker genera un errore quando manca una risorsa
* [Cooking] Arresto anomalo con overflow dello stack quando la catena dei nodi è troppo lunga
* [UI] Il pulsante &quot;Esci&quot; nella gestione licenze non funziona

## Versione 7

### 7.2.5 (2017.2.5)

*(Rilasciato il 19 febbraio 2018)*

**Aggiunto:**

* [Content] Errori di battitura nella funzione.sbs
* [Contenuto] Riduci l&#39;intervallo predefinito di disturbo perlin e disturbo gaussiano
* [vista 3D] Regola l&#39;intervallo predefinito per il parametro &quot;Scala Height&quot;
* [AXF] Aggiorna modelli mdl

**Corretto:**

* [vista 3D]&#x200B;[Baker] Le normali non vengono ricalcolate se il modello non contiene normali
* [Grafico] Una volta creata l&#39;istanza, la risorsa bitmap non quadrata è vuota
* [Content] Il rumore di Perlin dà risultati diversi tra la CPU e il motore GPU

### 7.2.4 (2017.2.4)

*(Rilasciato: 8 febbraio 2018)*

**Aggiunto:**

* [Importazione AXF] Consente di specificare la modalità di filtro sulle bitmap di input
* [vista 2D] Non modificare le proporzioni dell&#39;immagine nella Vista 2D quando la dimensioni fisiche è abilitata

**Corretto:**

* [Libreria] arresto anomalo di attivazione/disattivazione del percorso nelle preferenze
* [Baker] La corrispondenza per nome ignora alcune trame con nomi specifici
* [Content] Il filtro Premult to Straight rimuove il canale alfa

### 7.2.3 (2017.2.3)

*(Rilasciato il 19 gennaio 2018)*

**Corretto:**

* Tipo [Content] nel nodo &quot;PBR Basecolor Validate&quot;
* [Contenuto] Il parametro del disturbo è interrotto nelle Celle 2
* [Content] Cella 3 invertita quando si utilizzano valori specifici nei parametri
* [Content] Poligono 2: artefatti visivi con impostazioni specifiche
* [Contenuto] Per impostazione predefinita, la scala di grigi del Tile Generator è a 8 bit
* [Content] Campionatore porzione: il parametro casuale specifico del pattern non funziona
* [Contenuto] Mappatura forme: le funzioni casuali non possono essere utilizzate per guidare Quantità pattern, Raggio, Larghezza e così via
* [Contenuto] Poligono 2: impossibile utilizzare funzioni casuali per aumentare la quantità dei lati
* [Contenuto] Alcuni rumori/generatori di pattern generano avvisi nella console
* [Content] La scala di grigi non quadrata genera una dimensione dei pixel errata
* [Content] Il filtro a spirale non considera la modalità di Affiancamento
* [Grafico] Il trascinamento della risorsa bitmap sul nodo di input dell&#39;immagine non funziona più
* [Grafico] CTRL+R (ricarica) non funziona più
* [Grafico] Problema durante l&#39;utilizzo del fotogramma in un altro fotogramma
* [Grafico] Arresto anomalo durante lo spostamento di fotogrammi contenenti Segnaposti
* [Grafico] L&#39;istanza &quot;Shape (Legacy)&quot; viene Trasforma in &quot;Shape&quot; al salvataggio
* [Baker] arresto anomalo quando si utilizza una non alimentazione di 2 immagini
* [Baker] Colore da trama: l&#39;ID poligruppo o trama secondaria restituisce sempre un&#39;immagine nera
* [Baker] AO da trama: la distanza di occlusione è bloccata a 1 indipendentemente dal valore di input
* [Iray] Arresto anomalo che passa a Iray
* [Iray] Il valore Affiancamento deve influire sull&#39;intensità della scala heighScale
* [Iray] Impossibile caricare IRay sul computer Windows in cui non era presente VCCOMP110.dll
* [vista 3D]&#x200B;[Baker] Gli UV non possono essere decodificati dall&#39;oggetto esportato da Modo
* [vista 3D] Le intensità di Spostamento non sono coerenti tra Opengl e Iray
* [vista 3D] L’intensità dell’Occlusione Spostamento/Parallasse è il doppio di quella prevista
* [vista 2D] offset durante la visualizzazione dell&#39;immagine alfa
* [Cooker] Impossibile trovare il parametro Constant ($Affiancamenti) se utilizzato all’interno di un’istanza del grafico
* [Cooker] Valutazione errata della variabile nelle istanze concatenate
* [Parametri] Il percorso di risorsa PKG bitmap non deve essere modificabile
* [Parametri] I parametri di uno stesso gruppo sono invisibili se un solo parametro ha la sua visibilità su false
* [PSD] Impossibile importare o collegare un file PSD da una cartella denominata con caratteri speciali
* [Funzioni] I parametri nelle funzioni non devono avere un&#39;opzione di visibilità
* [LicenseService] Eccezione generata durante il recupero di informazioni sui nodi
* [UI] Se selezioni il testo nel campo descrizione, questo viene mantenuto evidenziato

### 7.2.2 (2017.2.2)

*(Rilasciato il 23 novembre 2017)*

**Corretto:**

* [Content] Composizione &quot;Direzionale ...&quot; nodi
* [Content] Vari errori di battitura
* [Content] Tile Sampler è impostato su &quot;Absolute 32 bit&quot;
* [Contenuto] Mappatura forme: in alcuni casi, artefatti visibili sul bordo della forma
* [Content] I parametri &quot;Non-Square Expansion&quot; e &quot;Affiancamenti Content&quot; nel poligono 1 sono interrotti
* [Content] &quot;Numero casuale&quot; e &quot;Espansione non quadrata&quot; non funzionano con Disturbo anisotropo
* [Content] Istanza &quot;Shape&quot; danneggiata in alcune mappe di Grungi
* [vista 3D] Il ridimensionamento UV non viene applicato se la scala height è 0
* [vista 3D] Il riflesso con il cieco shader non funziona più
* [vista 2D] Il layout della finestra delle informazioni è interrotto
* [Grafico] problema durante il controllo delle dimensioni di output con la funzione su un&#39;istanza bitmap collegata creata in un grafico
* [Funzione] Il grafico non viene invalidato quando viene eliminato un collegamento
* [Library] I preferiti non funzionano
* [Esportazione PSD] Il contenuto del file PSD cambia ogni volta che viene eseguita un’esportazione
* [Sfumatura] Arresto anomalo durante la manipolazione dei tasti nell’editor della sfumatura
* [Modelli] La mappa della posizione per i modelli di Substance Painter non è corretta
* [AxF] height fisico errato
* [MDL] Il ridimensionamento UVW da dimensioni fisiche è invertito nei nodi SBS MDL
* [Baker] $custom non funziona più
* [Preferenze] arresto anomalo all’avvio in Mac

### 7.2.1 (2017.2.1)

*(Rilasciato il 20 ottobre 2017)*

**Corretto:**

* [Engine] Arresto anomalo durante il rendering del testo con il motore GPU
* [Content] Affianca Sampler: l&#39;ID riga/colonna non funziona correttamente con non quadrato
* [Content] Affianca colore Sampler: la parametrizzazione del colore è errata
* [Content] Affianca Sampler: valore predefinito errato per la quantità di pattern X / Y
* [Esporta] Metadati mancanti nel PSD esportato

### 7.2.0 (2017.2.0)

*(Rilasciato il 19 ottobre 2017)*

**Aggiunto:**

* [Content] Aggiungi Floodfill e i filtri associati (converti una maschera in bianco e nero in sfumature, colori casuali, ecc.)
* [Content] Aggiungi nuovi generatori di Disturbo, Mappe Grunge e Pattern che supportano il formato non quadrato (la vecchia versione è contrassegnata come &quot;Legacy&quot;)
* [Content] Aggiunto nuovo Splatter Circular con molte più funzionalità
* [Content] Aggiungi nuovo generatore di Scratches
* [Content] Aggiungi filtro vortice
* [Content] Aggiungi selezione istogramma
* [Content] Aggiungi pattern a stella
* [Content] Aggiungi filtro Mappatura forme
* [Content] Aggiungi filtro morphing vettoriale
* [Contenuto] Aggiungi sfumatura lineare 3
* [Content] Affianca casuale / Tile Generator: aggiungi modalità simmetria (h+v, h, v)
* Tile Generator [Content]: aggiungete più immagini
* [Content] Rinomina &quot;Unione RGB-A&quot; in &quot;Unione Alpha&quot;
* [vista 2D] visualizzazione dell&#39;output del nodo dello switch utilizzando il tasto C
* [vista 2D] Ottimizzare il layout di istogramma/info in base al rapporto di visualizzazione
* [vista 2D] Aggiungi un pulsante per attivare/disattivare la visualizzazione dell&#39;Affiancamento
* [3DView] Ottimizzare la velocità di calcolo delle armoniche sferiche
* [vista 3D] Aggiornate gli shader PBR per utilizzare il campionamento di Fibonacci invece di Hammersley
* [vista 3D] Aggiungi un’opzione per salvare lo stato della scena corrente come predefinito
* [vista 3D]&#x200B;[Baker] Serializza i dati in un formato leggibile
* [Baker] Aggiungere predefiniti di esportazione/importazione (json)
* [Publish] Crea l&#39;archivio sbsar come non solido
* [Publish] Memorizza l’immagine o la miniatura del grafico nel database
* [Publish] Visualizza una barra di avanzamento quando viene pubblicato un pacchetto
* [Dipendenze] Visualizzare il file sbs che richiede una dipendenza nella finestra &quot;Dipendenze mancanti&quot;
* [Dipendenze] Finestra del report: visualizza un&#39;icona verde quando il problema è stato risolto
* [Dipendenze] Aggiungi un&#39;opzione per aprire le dipendenze personalizzate del pacchetto nell&#39;elenco delle cartelle dei pacchetti
* [Preferenze] Aggiungete un’opzione per impostare lo stato predefinito della scena nelle impostazioni del progetto
* [Preferenze] Aggiungi un’opzione per abilitare/disabilitare il percorso della libreria
* [Grafico] Aggiungi un&#39;opzione per creare una schermata (in scala 1:1) del grafico
* [Grafico] Rimuovi descrizione comandi dallo sfondo della composizione dei grafici
* [Scripting] Callback Add onBeforeFileLoaded e onAfterFileLoaded
* [Engine] Aggiungi un parametro di base per regolare la modalità Proporzioni pixel
* [Console] Migliorare le prestazioni della console
* [Parametri] Widget Nuova posizione (XY)
* [Iray] Aggiornamento a IRay SDK 2017.1
* [PSD] Salva lo stato del widget PSD come testo anziché come binario
* [Library] Utilizza i pollici dalla barra delle applicazioni, se esiste
* [Explorer] Rinomina &quot;Dipendenze&quot;. voce in &quot;Gestione dipendenze&quot;
* Importazione file AXF

**Corretto:**

* [MDL] Impossibile esportare il modulo MDL se texture è connesso a un parametro esposto
* [MDL] Provare a registrare la dipendenza per le variabili stringa MDL (nodo costante)
* [MDL] arresto anomalo dopo la chiusura del pacchetto
* [MDL] arresto anomalo durante il collegamento di un float 3 a un nodo di colore
* [MDL]: impossibile aprire la libreria dei nodi durante il rilascio di un nodo di collegamento in un fotogramma
* [MDL] arresto anomalo quando si utilizza una texture di file
* [MDL] Il comportamento delle dipendenze registra troppi operandi
* [Grafico] I nomi dei connettori sono disattivati dopo la modifica FX-Map
* [Grafico] arresto anomalo quando si annulla
* [Grafico] Comportamento anomalo con collegamenti tra nodi
* [Grafico] I nodi compressi si dispersione e si scollegano quando si annulla
* [Grafico] L&#39;istanza della funzione non viene aggiornata quando viene modificato il riferimento
* [Controlli versione] Il pacchetto viene ricaricato quando viene attivata un&#39;azione personalizzata di Controllo versione
* [Controllo versione] Gli spazi di lavoro controlli versione disattivati sono ancora disponibili nel menu di scelta rapida di un pacchetto
* [Controlli versione] Rimuovi azione personalizzata non rimuoverla dal menu di scelta rapida di un pacchetto
* [Proprietà] L&#39;anteprima del parametro non viene aggiornata quando si utilizza il gizmo
* [Iray] Problema di visualizzazione del tempo massimo
* [Iray] Problema di opzione Pausa
* [Baker] arresto anomalo quando si esegue i baking Converti UV in SVG utilizzando la traduzione coreano/giapponese
* [Baker] la modifica del tracciato dopo una prima esegue i baking non funziona
* [Esportazione PSD] problema di annullamento
* La cartella [PSD] e i livelli sono bloccati in Photoshop CS5
* [UI] il cursore colore è sempre impostato sul bianco quando viene creato il nodo di colore uniforme
* [UI] Se apri una scheda esistente, dovrebbe visualizzarla invece di duplicarla.
* [Predefiniti] arresto anomalo quando si modifica il tipo di parametro utilizzato in un predefinito
* [vista 3D] i campionatori con lo stesso utilizzo vengono uniti
* [vista 2D] Le informazioni sui pixel non funzionano per le immagini la cui risoluzione non è una potenza di 2
* Problema [Libreria] durante la ridenominazione dei filtri
* [Data] Correggere vari errori di battitura nei file SBS
* Nodo di livello [Parameters] - problema di precisione a livello automatico
* [Preferenze] I pulsanti delle directory dei modelli devono essere disattivati per &quot;Progetto predefinito&quot;

### 7.1.4 (2017.1.4)

*(Rilasciato il 2 ottobre 2017)*

**Aggiunto:**

* [Baker] Aggiungi la curvatura dalla trama in secondo piano
* [Controllo nuova versione] Aggiungere un&#39;opzione della riga di comando per disabilitare il controllo della nuova versione (—news hide\_changelog:true)
* [Scripting] Disabilita timeout Qprocess

**Corretto:**

* [Baker] non può cambiare il colore del materiale da UV a SVG
* [UI] non può chiudere la vista del grafico usando il clic della rotellina
* [Contenuto] Alcuni rumori sono in 8 bit invece di 16 bit
* [Content] Curvature Smooth restituisce un risultato errato quando l&#39;Affiancamento è disattivato
* [Text] arresto anomalo durante il ridimensionamento di font specifici

### 7.1.3 (2017.1.3)

*(Rilasciato il 31 agosto 2017)*

**Corretto:**

* [vista 3D] arresto anomalo quando si tenta di visualizzare le opzioni di vista 3D su Mac 10.10.5
* [vista 3D] Le informazioni sul testo non vengono visualizzate nella vista 3D quando si utilizza lo schermo con valori elevati di dpi
* [vista 3D] La preferenza globale per OpenGL/DirectX non viene considerata quando si reimposta il materiale
* [Contenuto] Height normale: il valore normale viene invertito quando si utilizza Sobel sampling
* L&#39;Occlusione ambientale [Content] (hbao\_2) non si comporta correttamente se impostata su non quadrato
* [Content] Gli input di Generatori di maschere non sono nello stesso ordine di &quot;Mesh Data Combiner&quot;
* [vista 2D] Istogramma: le informazioni sulla selezione non vengono aggiornate quando si modifica l’immagine
* [vista 2D] Istogramma: le informazioni sull’intervallo utilizzato non vengono visualizzate per le immagini in scala di grigio
* [Predefiniti] arresto anomalo durante la ridenominazione di un predefinito di un grafico utilizzato in un altro grafico
* [Grafico] X e Y vengono invertiti nella barra degli strumenti Dimensione principale

### 7.1.2 (2017.1.2)

*(Rilasciato il 3 agosto 2017)*

**Corretto:**

* [Contenuto] Problema di filtro nei filtri &quot;Smart Auto Tile&quot; e &quot;Crop Grayscale&quot;
* [Content] I filtri libreria non tengono conto della preferenza OpenGL/DirectX
* [Contenuto] Impossibile cucinare SBSAR con non\_square\_Trasforma
* [Content] Forma Panorama: il punto attivo viene riflesso nel canale RGB
* [Content] Tile Sampler: la parametrizzazione del colore della posizione non è normalizzata
* [Content] Affianca Sampler: i pattern sono invisibili se l&#39;Affiancamento è disattivato
* [Grafico] L&#39;opzione $normal\_map\_format non funziona quando si utilizza il menu libreria/barra spaziatrice
* [Graph] Formato errato nel nodo bitmap durante il trascinamento di una risorsa RGBxxF
* [Baker] Il colore della trama con il colore del materiale è interrotto
* [vista 3D] ogni modifica nella vista 3D genera azioni in una pila di annullamento
* [Dipendenze] arresto anomalo di un grafico a cui mancano risorse nella libreria personalizzata
* [Iray] L&#39;arresto anomalo all&#39;avvio della versione OSX è precedente alla versione 10.11

### 7.1.1 (2017.1.1)

*(Rilasciato il 18 luglio 2017)*

**Aggiunto:**

* [Baker] Aggiungere un&#39;azione &quot;Ripristina&quot; nei campi delle risorse
* [Baker] Usa colore nero se non viene trovato alcun colore di vertice
* [Predefiniti] Nascondi il widget dei predefiniti sulle istanze quando non sono disponibili predefiniti
* [Preferenze] Rimuovi l’opzione &quot;Calcola binormale per frammento&quot; nelle impostazioni del progetto (ora questa opzione viene gestita nel plug-in fotogramma tangente)
* regolazioni di sbsupater.exe

**Corretto:**

* [Baker] Il sistema di &quot;errore&quot; non funziona più
* Serializzazione opzioni [Baker]: le chiavi precedenti restano invariate
* [Baker] arresto anomalo quando si modifica il nome di un baker
* [Baker] Problemi di interfaccia utente
* [Content] Filtro Corrispondenza colori - differenza tra CPU e GPU
* [Contenuto] Alcuni GrungeMaps generano immagini a 8 bit invece di 16 bit
* [Grafico] Arresto anomalo di utilizzo dei &quot;collegamenti switch&quot; X sul nodo fx-map
* [vista 3D] arresto anomalo casuale all&#39;apertura del vista 3D
* [vista 3D] Binormal vengono sempre calcolati per frammento, indipendentemente dal plug-in dello spazio tangente
* [Updater] Errore XML quando si utilizza un font specifico
* [Cooker] Il modulo su numero negativo non restituisce lo stesso risultato del motore
* [UI] problema dell’interfaccia quando si utilizza la sfumatura selettiva su uno schermo con DPI elevato
* [MDL] Il nodo del colore non mantiene il valore
* [Packaging] Plug-in spazio tangente Mikkt Unreal mancante

### 7.1.0 (2017.1.0)

*(Rilasciato il 29 giugno 2017)*

**Aggiunto:**

* [Baker] Nuova interfaccia utente
* [Baker] Mantieni una cache mesh ad alta definizione fino a quando la finestra del baker non viene chiusa
* [Baker] Aggiungete un’opzione per correggere la deformazione dell’inclinazione utilizzando una maschera in scala di grigio
* [Baker] Supporto per l&#39;utilizzo di-alto-poli-come-basso-poli nei baker a trama
* [Baker] Rendi non modale la finestra Baker
* [Baker] Archivia lo stato in un file .sbs in un formato leggibile
* [Parametri] Copiare/incollare parametri da un grafico a un altro
* [Parametri] Aggiungere un&#39;opzione per copiare un singolo parametro di input e incollarlo in seguito
* [Parameters] Rimuovere il pulsante di funzione sul parametro &quot;Color Mode&quot;
* [Parametri] Modificare/salvare/visualizzare i parametri predefiniti incorporati
* [Parametri] Consente all&#39;utente di copiare gli attributi dei parametri quando un pacchetto è bloccato
* [vista 3D] Non memorizza più le impostazioni della vista 3D dell’ultima sessione nel Registro di sistema
* [vista 3D] Crea una nuova risorsa 3D dalla scena corrente
* [vista 3D] Non memorizza più lo stato della vista 3D da una sessione all’altra nel Registro di sistema
* [vista 3D] Unire i menu &quot;Scena&quot; e &quot;Geometria&quot;
* [vista 3D] Conversione sRGB separata dallo shader del frammento (sarà necessario aggiornare gli shader personalizzati!)
* [vista 3D] Aggiungere un&#39;opzione per la creazione di una nuova risorsa 3d dallo stato corrente
* [vista 3D] Migliora il messaggio di errore generato quando #include non riesce in un codice di shader
* [vista 3D]&#x200B;[Esplora risorse] Creazione di scene 3D da forme di base
* [vista 3D] Visualizza il numero di riga corretto quando la compilazione di shader GLSL non è riuscita e il codice contiene istruzioni #include
* [Grafico] Ridimensionare un fotogramma da tutti gli angoli/bordi
* [Grafico] Memorizza le informazioni relative alle dimensioni padre nella risorsa grafico anziché nel Registro di sistema locale
* [Grafico] ottimizzazione della velocità di generazione delle miniature dei nodi
* [Grafico] Esporre il budget della cache di memoria nelle Preferenze
* [Grafico] Aggiungere un&#39;opzione &quot;Ripristina e visualizza in vista 3D&quot; sui nodi
* [Contenuto] Convertitore PBR: aggiungete nuovi predefiniti Arnold 4/5, Corona 1.6 e Renderman
* [Content] Ottimizzazione del nodo AutoLevel e supporto dell&#39;input HDR
* [Contenuto] Ottimizza il filtro HBAO quando Ottimizzazione GPU è disattivata, aggiungi 16 versioni di esempio
* [Cooker] SVG di output con funzionalità non supportate nel registro
* [Cooker] Non eliminare tutte le risorse SVG se una sola funzione non è supportata
* [UI] Aumenta dimensioni blocco descrizione
* [UI] Aggiungi informazioni sul percorso del file nelle istanze del grafico
* [Funzioni] Aggiungere &quot;Apri riferimento&quot; alle istanze di funzione
* [Funzioni] Visualizza l&#39;elenco dei grafici delle funzioni quando si trascina .sbs in un grafico delle funzioni
* [Esplora risorse] Crea nuova risorsa 3D da primitiva
* [Engine] Aggiungi variabile $Affiancamenti
* [Curva] Aggiungete le opzioni per riflettere in orizzontale/verticale la curva
* [Gestione colore] Lettura del profilo ICC nelle bitmap
* [Esportazione] Aggiungere &quot;Etichetta&quot;, &quot;Gruppo&quot; e &quot;Dati utente&quot; nell&#39;elenco delle macro di tipo Pattern
* [Preferenze] aggiungete la possibilità di modificare il percorso per i file temporanei
* [Doc] Aggiungere il formato grafico MDL alla documentazione del formato SBS

**Corretto:**

* [Grafico] Problema di cache: la visualizzazione degli output in vista 3D non funziona più
* [Grafico] Problema di cancellazione della cache
* [Grafico] Le richieste di generazione delle miniature dei nodi non vengono annullate quando il grafico viene invalidato
* [Grafico] Problemi di risoluzione dopo l&#39;utilizzo di F5
* [Grafico] visualizzazione grafico mancante all’avvio
* [Graph] La modifica di un parametro genera più chiamate di rendering
* [Grafico] arresto anomalo quando si utilizza un modello personalizzato che contiene mappe con baking
* [Grafico] Arresto anomalo in cui i nodi collegati in una funzione del grafico
* [vista 3D] Caricamento parallelo in corso con ProgressManager
* [vista 3D] Rendering con iray a risoluzione personalizzata immagine non completa fotogramma
* [vista 3D]&#x200B;[Iray] La definizione del materiale non viene mantenuta
* [vista 2D] L&#39;istogramma è vuoto sulle immagini LDR
* [vista 2D] Problema di visualizzazione quando la modalità di Affiancamento è abilitata
* Parametri [MDL] non esposti
* [MDL] arresto anomalo durante lo spostamento di un file MDL da un pacchetto a un altro durante il rendering
* [MDL] Non chiedere dove assegnare l&#39;MDL quando si fa doppio clic sul grafico
* [Baker] Arresto anomalo quando si esegue i baking un file .obj specifico
* [Baker] Texture trasferita da trama/normale restituisce un risultato errato
* [Trasformazione 2D] Impossibile utilizzare i tasti freccia per modificare l&#39;offset nel nodo di Trasforma 2D
* [Trasformazione 2D] problema di artefatto a bassa risoluzione
* [Updater] Il report di aggiornamento non viene visualizzato utilizzando Ctrl+o/apri
* [Proprietà]&#x200B;[Formato] Alcuni caratteri sono preceduti da escape due volte in UserTags
* [Nodo bitmap] Ctrl Z non funziona su vista 2D
* [Preferenza] Spazio vuoto inutilizzato nella scheda Alias
* [Programma di installazione] L’installazione di una versione precedente non funziona la prima volta
* Elenco a discesa [Parametri]: l&#39;inserimento di alcuni spazi nell&#39;ultima etichetta di valore blocca SD a tempo indeterminato
* [UI]&#x200B;[MAC] &quot;informazioni sulla versione di Substance&quot; visualizza le informazioni Iray
* [SVG] arresto anomalo durante l’importazione di un SVG specifico
* [Contenuto] Filtro HBAO: il parametro Radius si comporta in modo diverso in funzione della risoluzione (è stato aggiunto un nuovo hbao\_2.sbs, il vecchio hbao.sbs è ora deprecato)

## Versione 6

### 6.0.4

*(Rilasciato il 21 giugno 2017)*

**Corretto:**

* [Grafico] arresto anomalo con scelta rapida da tastiera X
* [Grafico] arresti anomali dopo l&#39;eliminazione di un collegamento tra nodi
* [Grafico] L’eliminazione di un punto di divisione genera un arresto anomalo SD
* [Contenuto] Errore di battitura in mg\_surface\_brush
* [Contenuto] Qualità inferiore su HBAO rispetto a 6.0.2
* [Libreria] Le icone dei filtri personalizzati non vengono salvate
* [Esplora risorse] Arresto anomalo di apertura di una risorsa 3D che fa riferimento a un file mancante
* [Baker] L’opzione Trasferisci Texture da trama è speculare se è abilitata l’opzione &quot;Normale&quot;

### 6.0.3

*(Rilasciato: 1 giugno 2017)*

**Aggiunto:**

* [Esporta] Salva dimensioni fisiche come dpi nella texture esportata
* [vista 2D] Visualizza l&#39;etichetta del parametro della matrice nel menu Trasformazione

**Corretto:**

* [Content] Tile Sampler: la parametrizzazione del colore della posizione non è normalizzata
* [Content] Ritaglio: grafico fantasma in elaboratore pixel
* [Content] Forma Panorama: il punto attivo viene riflesso nel canale RGB
* [Content] Il filtro HBAO può generare una risoluzione negativa
* [Content] Il filtro Corrispondenza colori non viene visualizzato correttamente in alcune situazioni
* [Content] &quot;Pre-moltiplicato per semplice&quot; rimuove il canale alfa
* [Content] Errori di battitura in varie etichette
* [Grafico] Le informazioni sulla Profondità di bit vengono tagliate quando il ridimensionamento DPI è impostato su 125.1520 o 175%
* [Grafico] Quando una selezione contenente un fotogramma viene incollata, il fotogramma non viene selezionato
* [Grafico] Quando una selezione contiene un commento, gli elementi incollati vengono spostati nel grafico
* [Grafico] problema di suddivisione dei punti
* [Grafico] Alcuni connettori di Segnaposto non si agganciano al passaggio del mouse
* [Grafico] visualizzazione grafico mancante all’avvio
* [Esporta] bitmap mancanti dopo l’esportazione
* [Export] Non esporta le dipendenze dalla versione a vapore
* [Baker] arresto anomalo con trama che ha troppi set UV
* [Baker] arresto anomalo di baker della mappa UV quando si eseguono i baking trame senza set UV
* [Engine] Bug di Sampler con Fxmap+HDR
* arresto anomalo [Engine] con immagini jpeg ad alta risoluzione
* [vista 2D] Il widget Trasforma manca nel vista 2D quando è attivata la modalità di anteprima dell&#39;Affiancamento
* [vista 3D] L’istanza del grafico con utilizzo personalizzato non viene inviata correttamente al vista 3D
* [Preferenze] Percorso errato per mikktspace.dll
* [Explorer] quando si sposta una risorsa bitmap in un pacchetto, compare il menu &quot;link/embed&quot;
* [Parameters] arresto anomalo quando si utilizza &#39;Affiancamenti&#39; come nome di parametro
* [MDL] nessun collegamento colorato tra nodi
* [Linker] Elaboratore pixel: generazione degli shader GLSL errata
* Problema di Profondità di bit di [Cooker]

### 6.0.2

*(Rilasciato il 17 marzo 2017)*

**Aggiunto:**

* [Engine] Integrazione del motore più recente con l&#39;ottimizzazione della decompressione jpeg

**Corretto:**

* [Contenuto] La patch Clona /Clone non funziona più
* [Content] L&#39;output del Height non fa parte del gruppo di materiali nei modelli
* [MDL] Arresto anomalo durante l&#39;eliminazione di un&#39;istanza del grafico
* [MDL] Nessun avviso tra nodi in conflitto
* [MDL] Messaggi di avviso inutili durante l&#39;esportazione
* [Curva] L’esposizione dei parametri di indirizzamento non deve essere esposta
* [Engine] Arresto anomalo che importa un file sbsar contenente una bitmap HDR
* [Nodo di testo] La specifica del font genera un file XML non valido
* [Editore sfumatura] I valori non vengono bloccati correttamente
* [vista 3D] Arresto anomalo quando si utilizza un HDRi personalizzato (ad alta risoluzione) come ambiente

### 6.0.1

*(Rilasciato il 3 marzo 2017)*

**Aggiunto:**

* [Baker] Miglioramento della gestione delle attività in corso
* [Baker] Modifica la descrizione comando di errore quando non è selezionata alcuna trama
* [Proprietà] I parametri degli effetti Post di DView devono essere disattivati quando &quot;Post-elaborazione&quot; è disattivato in Preferenze
* [Licenza] Consenti di specificare un percorso personalizzato per la licenza del Substance Designer 6
* [Sfumatura] Disattiva il cursore &quot;precisione&quot; se non è stato effettuato alcun selettore sfumatura
* [Cooker] Ignora risorsa mancante nell&#39;input dell&#39;immagine per evitare problemi di cottura
* [vista 3D] Cambiare la gestione delle perdite dovute ai riflessi degli specular
* [Grafico] Aggiungere altri parametri per la compatibilità del motore v6

**Corretto:**

* [Baker] La Mappa normale dalla trama (spazio mondo) viene capovolta sull’asse Y
* [Baker] Se si Esegue i baking una trama senza UV, viene restituito un errore
* [Baker] La media normale non funziona
* [Baker] arresti anomali SD quando si esegue i baking AO con una trama specifica
* [Baker] Il formato di output non viene ripristinato correttamente
* [Text] il font personalizzato non funziona nel lettore
* [Text] Avviso di font non valido quando riapri un pacchetto con font nelle risorse
* [Text] L&#39;input di testo non funziona in modalità di anteprima
* [Text] È possibile esporre il parametro Font
* [Text] blocco/arresto anomalo durante la creazione di una funzione nel parametro text
* [Text] Arresti anomali quando si espongono le dimensioni del font
* [vista 2D] La percentuale di zoom non viene visualizzata correttamente quando si utilizza il tasto &quot;F&quot;
* [vista 2D] L’immagine viene spostata quando si cambia la dimensione
* [vista 2D] Discontinuità durante la visualizzazione dell&#39;Affiancamento
* [vista 2D] Il guizmo di trasformazione non è visibile/modificabile in modalità di anteprima
* [vista 3D] Dimensioni fisiche non presa in considerazione da PBR Parralax shader
* [vista 3D] L&#39;impostazione della frequenza di aggiornamento non viene ripristinata correttamente da una sessione all&#39;altra
* [Graph] multiangle\_to\_normal impedisce la pubblicazione
* [Grafico] La dimensione dell&#39;output del filtro di attivazione è bloccata
* [Graph]Impossibile creare un&#39;istanza dei file .sbsar
* [Curva] Interfaccia utente ritagliata
* [Curva] I numeri sono leggermente ritagliati
* [Curva] Il widget scompare quando la barra degli strumenti viene ridimensionata
* [Contenuto] Il nodo del bagliore è interrotto
* [Content] Affianca Sampler: i pattern sono invisibili se l&#39;Affiancamento è disattivato
* [Content] MG Mask Builder - Parametri di contrasto curvatura invertiti
* [Content] Color Equalizer: parametri personalizzati del gruppo\_color\_variation non connessi
* [Contenuto] Clona /Clone patch: l’area della patch non è visibile se posizionata negli angoli
* [Explorer] Il ricaricamento di un pacchetto mentre è aperta la relativa dipendenza interrompe il pacchetto di dipendenze
* [Explorer] Impossibile importare una risorsa PSD a 32 bit
* [Publish] errore di cottura (ERR:No ereditarietà (assoluta))
* [Sfumatura] La sfumatura dovrebbe essere visualizzata come lineare quando sRGB è deselezionato
* [Transformation2D] Crea un effetto di scostamento quando si sposta un guizmo con vincolo di asse
* [Parametri] Lo stato attivo del mouse viene rubato dal menu a discesa
* [Engine] Nessun Affiancamento non ha effetto sul nodo distanza sul motore GPU
* arresto anomalo [Esporta] durante l’esportazione di output come TGA
* [MDL] il predefinito di esportazione non funziona

### 6.0.0

*(Rilasciato il 14 febbraio 2017)*

<b>Aggiunto:</b>

* [Engine] Nuovo nodo curva
* [Engine] Nuovo nodo di testo
* [Engine] Composizione profondità di bit 16f/32f
* Istanza [Engine] per GPU FX-maps
* [Engine] Aggiungi funzione log2
* [Baker] esegue i baking mappa 8k
* [Baker] Esegue i baking per materiale / &quot;Set di texture&quot;
* [Baker] Visualizza il messaggio di caricamento quando l&#39;output bitmap viene codificato/scritto su disco
* [Baker] Aggiungi un’opzione di annullamento durante la esegue i baking
* [Nodo sfumatura]: aggiungi regolazioni globali per più chiavi selezionate
* [Nodo sfumatura] Semplificare le opzioni del selettore sfumatura
* [Grafico] Aggiungete un&#39;opzione per modificare le dimensioni predefinite della pagina principale
* [Grafico] Visualizza profondità pixel immagine sotto il nodo
* [Preferenze] Preferenze globali per DirectX/OpenGL
* [Preferenze] Usare le schede nell’interfaccia utente di Preferenze/Progetto
* [Preferenze] rimuovere il parametro MaxTextureSize che si trova nelle preferenze &quot;3DView&quot;
* [Preferenze] Visualizza una breve guida sul salvataggio automatico
* [Preferenze] Opzioni per il formato Esposizione immagine
* [Preferenze] Per impostazione predefinita, aggiungi un&#39;opzione per nascondere la mappa dell&#39;ambiente in vista 3D
* [Preferenze] Aggiungi un’opzione per l’opzione alfa predefinita del filtro mappa normale
* [vista 2D] Aggiungi la possibilità di effettuare il panning lontano dai limiti della texture
* [vista 2D] Interpretare il rapporto dimensioni fisiche X/Y
* [vista 3D] Migliorare la gestione delle Texture
* [vista 3D] Disattiva Effetti post per impostazione predefinita (per impedire arresti anomali sulla gpu di fascia bassa)
* [Grafico MDL] Gestione del flag nascosto nel parametro IRay
* [Grafico MDL] Consente di impostare il costruttore &#39;material()&#39; come nodo principale
* [Grafico MDL] Crea anteprima nodo istanza grafico SBS
* [Content] Aggiungi nuovi filtri di Elaborazione scansione
* [Content] Aggiungi nuovi filtri di regolazione (Blocca, Pow, HDR Range Viewer)
* [Content] Aggiungi disturbo blu (approssimazione rapida)
* [Contenuto] Aggiungi nuovi effetti forma (Bagliore, Ombra esterna, Traccia)
* [Publish] Aggiungi un&#39;azione &quot;Esporta come precedente&quot; per ripubblicare l&#39;ultimo pacchetto selezionato
* [Publish] Miglioramento della generazione SBSAR quando si utilizzano bitmap ad alta risoluzione
* [Publish] Avvisa l’utente quando l’impostazione del grafico non è &quot;relativa alla pagina principale x1&quot; durante la pubblicazione o il caricamento su Condividi
* [Properties] Aggiungere l&#39;attributo &quot;Dimensioni fisiche&quot; ai grafici SBS
* [Parametri] Rimuovere le azioni di funzione nei percorsi delle risorse PKG
* [Parametri] Rimuovi la finestra a comparsa &quot;Anteprima valori modificati&quot;

<b>Corretto:</b>

* [Grafico] L&#39;utilizzo della memoria aumenta regolarmente ogni volta che viene aperto il menu di scelta rapida
* [Graph] [In SSE2] I nodi del poligono non visualizzano le forme quando il parametro &quot;Scale&quot; è in negativo
* [Grafico] Arresto anomalo quando si passa da &quot;Integer&quot; a &quot;Virgola mobile&quot; su un parametro esposto
* [Grafico] Lo spostamento di nodi mentre è selezionato un punto di divisione consente di ricalcolare i nodi
* [Grafico] I punti divisi non supportano l’opzione &quot;Annulla&quot;
* [Grafico] descrizione vuota visualizzata quando la descrizione del grafico contiene caratteri non stampabili
* [Grafico MDL] Arresto anomalo di eliminazione del nodo corrente visualizzato nella visualizzazione delle proprietà
* [Grafico MDL] Il grafico MDL che utilizza la funzione di costruzione material() come radice non viene renderizzato correttamente nel vista 3D
* [MDL] Impossibile esportare il modulo MDL quando si utilizza l&#39;operatore condizionale con il parametro di esposizione booleano uniforme
* [MDL] Arresto anomalo durante il caricamento di un modello di grafico MDL due volte
* [Archivio MDL] I materiali che utilizzano una texture non vengono gestiti correttamente
* [vista 3D] Il materiale IRay non viene modificato quando cambia il nodo radice di MDLGraph
* [vista 3D] arresto anomalo casuale durante la chiusura del vista 3D mentre è in corso il caricamento di una trama
* [vista 3D] Yebis non viene riattivato dopo il salvataggio del rendering
* [vista 3D] File PSD non valido generato durante il salvataggio del risultato di rendering di una scena iray
* [vista 3D] la luce 1 del punto non si illumina
* [UI] L’area di rilevamento delle caselle di controllo è troppo ampia nei parametri &quot;Baker da trama&quot;
* [UI] Problema estetico nei parametri &quot;Baker da trama&quot;
* [Mac] L’apertura di SD con doppio clic su un file sbs non invia l’output alla vista 3d
* [Mac] [Iray] Il rendering del cluster Photoreal non funziona su MacOS
* [Engine] Atan2(0, 0) rende il motore arresto anomalo
* [Engine] Problema critico di sincronizzazione
* [Baker] Impossibile disabilitare la normalizzazione automatica per il baker di Height
* [Parametri] quando si converte la scala di grigi in rgba, il valore di alfa deve essere 255
* [Funzioni] È possibile impostare una funzione come nodo di output anche se non compatibile
* [Esporta] Dipendenze non valide dopo l&#39;esportazione di un pacchetto con risorse PSD
* [Console] Se si cancella la console, viene generato l&#39;arresto anomalo SD

## Versione 5

### 5.6.2

*(Rilasciato: 8 febbraio 2017)*

**Corretto:**

* [Preferenze] Lo shader predefinito non viene preso in considerazione
* [vista 3D] Arresto anomalo in cui lo shader predefinito viene modificato in fase di esecuzione
* [Engine] ottieni problema $size

### 5.6.1

*(Rilasciato il 17 gennaio 2017)*

**Aggiunto:**

* [vista 3D] Impostare le dimensioni di base su 100 cm
* [Content] Aggiungere &quot;Filtro input immagine&quot; a &quot;Circolare splatter&quot; e &quot;Splatter&quot;
* [Baker] &quot;Curvatura da trama&quot; Aggiungi avvisi console in &quot;Controllo integrità trama&quot; canale

**Corretto:**

* [vista 3D] Scompare se non ancorato
* [Grafico] I parametri &quot;Disturbo&quot; e &quot;Precisione&quot; della Mappa sfumatura non funzionano più
* [vista 3D] ALT+R non funziona dopo il salvataggio del rendering
* [Baker] arresto anomalo &quot;Curvatura da trama&quot; con alcune trame ZBrush

### 5.6.0

*(Rilasciato il 15 dicembre 2016)*

**Aggiunto:**

* [Content] Aggiunto nuovo filtro &quot;AO (Occlusione ambientale base orizzonte)&quot;
* [Content] Aggiunto nuovo filtro &quot;Fusione Height&quot;
* [Content] Aggiunto nuovo filtro &quot;Height to Normal (world units)&quot;
* [Content] Aggiunto nuovo filtro &quot;Fusione Height materiale&quot;
* [Content] Aggiunto nuovo filtro &quot;Copertina Snow&quot;
* [Content] Aggiunto nuovo filtro &quot;Water Level&quot;
* [Content] Aggiunto nuovo filtro &quot;Corrispondenza colore&quot;
* [Content] Aggiunto nuovo filtro &quot;Istogramma Scan (Non uniforme)&quot;
* [Preferences] [UI] Aggiungi un’opzione nelle Preferenze per disabilitare il rilevamento dell’impostazione Alta DPI
* [Vista 3d] Aggiungere un&#39;opzione &quot;reimposta posizione fotocamera&quot;
* [Iray] Integrazione di IRay SDK 2016.2 per il supporto dell&#39;architettura Pascal
* [Grafico] Aggiungere l&#39;opzione &quot;Copia informazioni nodo negli Appunti&quot; nel menu di scelta rapida

**Corretto:**

* [MDL] la radice del materiale alghe non viene rimossa dal predefinito esportato
* [Grafico MDL] i collegamenti per la risorsa mancante non vengono eliminati nel grafico MDL
* [Library] La creazione di un nuovo filtro crea due condizioni di base
* [Library] Folders non filtra più il contenuto della libreria
* [Baker] Barra di avanzamento continua
* [Baker] Una risorsa gabbia inesistente impedisce di eseguire i baking
* [Contenuto] Vari errori in &quot;Functions.sbs&quot;
* [Esporta] Il formato del file è sempre reimpostato su png
* [UI] Problema di ridimensionamento dell’interfaccia utente di Substance Designer
* [Grafico] Arresto anomalo durante lo spostamento del pacchetto originale di un&#39;istanza di grafico
* [Preferenze] se non viene trovato il plug-in predefinito shader/tangente/.., utilizzate quelli definiti nel progetto predefinito
* [Parametri] I cursori hanno molta precisione su Mac
* [Explorer] Lo spostamento della trama 3D da una cartella a un&#39;altra danneggia questa risorsa
* La chiusura della finestra non interrompe il processo SD
* La finestra di dialogo Apri file non visualizza i file con filtro &quot;Tutti i formati&quot;

### 5.5.3

*(Rilasciato il 28 ottobre 2016)*

**Corretto:**

* [Shelf] Arresto anomalo durante la creazione della cartella
* [Baker] World\_Space\_Direction non funziona più

### 5.5.2

*(Rilasciato il 18 ottobre 2016)*

**Aggiunto:**

* [Grafico MDL] Propaga i valori predefiniti del grafico SBS all&#39;istanza del nodo grafico SBS nel grafico MDL
* [MDL] Supporto per trascinamento del grafico SBSAR
* [IRay] aggiornamento a SDK 2016.1.6 (261500.16187)
* [sbsrender] Ottimizza la gestione della memoria del sbsrender in base alle prestazioni del lettore
* [vista 3D] Consente di ridurre le dimensioni del widget rispetto alla barra dei menu superiore
* [Console] Consenti di copiare alcune righe negli Appunti

**Corretto:**

* [Player] Arresto anomalo durante la riproduzione di un pacchetto direttamente in Designer tramite il pulsante di riproduzione
* File nvcuvid.dll mancante nella visualizzazione popup [Avvio]
* [Inizializzazione ambiente] quando si fa doppio clic su un file .sbs, questo non viene caricato in SD
* [Esporta] arresto anomalo Esporta con dipendenze
* [MDL] Problema di sincronizzazione tra un grafico e la relativa istanza
* [MDL] I nodi dell&#39;istanza sbsar stanno eseguendo l&#39;output di texture\_return anziché di valori
* [vista 3D IRay] Nel modulo di rendering Iray il &quot;Canale Height&quot; non viene aggiornato correttamente quando si modifica la mappa dell&#39;altezza
* [vista 3D IRay disancorato] &quot;Fotocamera>Salva rendering&quot; non funziona dopo aver nascosto l&#39;app nella barra delle applicazioni di Windows
* [Mac IRay] GPU NVIDIA non più rilevata da IRay
* [Baker] Arresto anomalo Texture trasferita da trama quando si eseguono i baking texture non POT
* [Arresto anomalo] Arresto anomalo durante l’esportazione di un grafico su un Substance share
* [Grafico] Arresto anomalo durante la selezione di un&#39;istanza fantasma
* [vista 3D] Impossibile spostare (Zoom in o Zoom out) la fotocamera ortografica in modalità Iray
* [UI] Il selettore colore non gestisce la visualizzazione ad alto valore DPI
* [Graph] (MacOS 10.11.06) Calcolo infinito con nodo di fusione multimateriale
* [Grafico] Copia/Incolla il contenuto del grafico ==> incolla nel contenuto e anche un riferimento a quel grafico
* [Grafico] Diverse fusioni di materiali multipli nella scena, seleziona automaticamente gli output errati
* [Grafico] L&#39;Edge Wear metallico blocca il PC
* [Library] I file &quot;SBSAR&quot; visualizzano il logo &quot;S&quot; invece delle miniature
* [Library] La cartella all&#39;interno di .sbsar viene visualizzata nella libreria

### 5.5.1

*(Rilasciato: 8 settembre 2016)*

**Aggiunto:**

* [Iray] Aggiunta della modalità &quot;IQ&quot; per il rendering cloud
* [Iray] Aggiornamento a Iray SDK 2016.1.5

**Corretto:**

* [MDL] La vista in vista 3D non funziona correttamente la prima volta
* [MDL] la sfumatura\_interpolation\_linear non viene esportata con il percorso completo
* [MDL] l&#39;angolo inferiore destro del fotogramma appena creato è esattamente allineato al nodo correlato
* [MDL] In alcuni casi la miniatura del materiale principale non viene aggiornata
* [MDL] Arresto anomalo quando si eliminano e si ripristinano tutti i nodi
* [MDL] Prestazioni lente nel grafico rispetto al Grafico Substance
* [MDL] Impossibile esportare il modulo MDL a causa del parametro IOR
* [MDL] I parametri visualizzati non corrispondono al nodo selezionato
* [vista 3D] Il materiale MDL proveniente da un grafico MDL non viene reimpostato quando viene eliminato il nodo principale
* [vista 3D] L’inquadratura predefinita della fotocamera viene persa dopo aver caricato la trama di fbx
* [vista 3D] L&#39;assegnazione della Texture non viene mantenuta quando si passa a Iray
* [Iray] Messaggio di avviso da IRay durante lo spostamento della fotocamera
* arresto anomalo [Iray] quando si passa a Iray
* [Iray] Password VCA non salvata
* [Grafico] Arresto anomalo durante l&#39;eliminazione dei nodi
* [Grafico] Premere CTRL per copiare il collegamento non funziona con la modalità Materiale
* [Grafico] Arresto anomalo durante l&#39;eliminazione del nodo di output in un materiale del nodo di istanza
* [Baker]&#x200B;[vista 3D] Impossibile caricare la trama ad alta definizione
* [Mac]&#x200B;[vista 3D] Arresto anomalo durante il tentativo di ripristinare le finestre scollegate sul monitor secondario
* [Parametri] Impossibile modificare un valore in uno spinboxedit senza rimuovere il suffisso
* [UI] Usa &quot;Annulla&quot; quando si chiude SD dovrebbe interrompere la finestra di messaggio
* Arresto anomalo durante l&#39;apertura di due viste 3D
* Arresto anomalo in Alg::Scripting::Engine quando si utilizzano molte condizioni VisibleIf
* I file vengono eliminati dal salvataggio automatico se esiste un file algautosave

### 5.5.0

*(Rilasciato il 25 agosto 2016)*

<b>Aggiunto:</b>

* Il Substance Designer è ora disponibile su Linux
* Nuovo editor MDL (Material Definition Language)
* [Baker] Nuova curvatura da baker trama
* [Library] Utilizza icone SVG anziché file bitmap
* [Library] Aggiungi un&#39;opzione per filtrare il risultato per MDL, Composizione, Funzione e Fxmap
* [Grafico] Estendere &quot;Visualizza nodo appena creato&quot; per copiare/incollare/duplicare i nodi
* [Nuovo documento] Creare un widget di selezione dei modelli durante la creazione di un nuovo grafico MDL
* [vista 3D]&#x200B;[Iray] Visualizza i nodi Modalità rendering + VCA accanto a iterazioni/tempo
* [vista 3D] Migliorare le prestazioni del menu &quot;materiale&quot; all&#39;apertura
* [3DView]&#x200B;[Baker] Aggiornamento a FBX SDK 2017
* [vista 3D] Consente di mostrare/nascondere le informazioni di rendering (risoluzione, iterazioni, ecc.). nel menu display di vista 3D
* [Iray] Esporre i parametri di tassellatura alla modifica della scena
* [Project] Aggiungi alias generato automaticamente per la directory dei file di progetto
* [Progetto] Specificare la texture di ambiente predefinita nelle impostazioni del progetto
* [Content] Aggiunto nuovo studio HDRi
* [Content] Aggiungi il nodo di Trasforma non quadrato alla libreria
* Avvia SD con un file .sbscfg specifico

<b>Corretto:</b>

* [Grafico] Gli input non si collegano automaticamente agli output con lo stesso utilizzo.
* [Grafico] Gli input dei nodi inseriti non sono collegati correttamente
* [Grafico] Deselezionando dovrebbe anche essere selezionato un nodo sotto il mouse
* [Grafico] L&#39;inserimento del nodo non si connette a tutti i collegamenti
* [Baker] Diffusione errata nel baker di curvatura
* [Baker] arresti anomali &quot;Texture trasferita da trama&quot; se la trama ad alta definizione non ha UV
* [UI] L’icona della funzione nei parametri non viene modificata quando viene definita una funzione
* [UI] Suggerimenti per i parametri tagliati
* [vista 3D] più di 1000 luci nella scena
* [vista 3D] GLSL Lambert shader non gestisce correttamente la texture srgb
* [vista 3D] Parametri Affiancamenti mancanti quando si collegano le sostanze nell&#39;Iray
* [Iray] L’esportazione dei predefiniti di mdl non funziona quando gli spazi nel nome
* [Iray] I parametri di suddivisione non sono presi in considerazione
* [Parameters] L&#39;identificatore di parametro non viene più visualizzato
* [Parametri] Arresto anomalo quando si modifica l&#39;URL della risorsa da &quot;Da risorsa...&quot; azione
* [Parametri] Conversione errata di &amp; character
* [Explorer] Quando si fa doppio clic su un grafico &quot;grande&quot;, spesso non si apre nella vista del grafico
* [Explorer] I SVG incorporati risultano mancanti in Esplora risorse
* [Explorer] Arresto anomalo durante la ridenominazione di un elemento con il carattere &quot;&amp;&quot;
* [Contenuto] L&#39;Affiancamento della sfumatura 1 è errato quando si utilizza la rotazione a 90/180°
* [Perforce] L’integrazione non sembra funzionare se l’area di lavoro si trova nella directory principale dell’HDD
* [Data] UID generato per i nodi non univoco
* [Preferenze] L&#39;aggiunta di un alias che ha come destinazione la directory principale del disco rigido comporta la modifica dei percorsi in sbsprj
* [PERDITA DI MEMORIA] Alcuni QDialog non vengono distrutti quando vengono chiusi

### 5.4.0

*(Rilasciato il 29 aprile 2016)*

**Aggiunto:**

* Aggiungi un collegamento a Substance Store
* [UI] Supporto per risoluzioni DPI elevate
* [UI] Consenti di riordinare le schede
* [vista 3D] Consente di esportare il rendering in ArtStation
* [vista 3D] Aggiungete lo shader predefinito all&#39;elenco shader
* [Grafico] Visualizza il nome della risorsa sopra il nodo bitmap
* [Grafico] Migliorare l&#39;ordine di elencazione del menu di ricerca della barra spaziatrice
* [Baker] Nuovo baker &quot;Posizione dalla trama&quot;
* [Baker] Nuova impostazione &quot;mappa normale&quot; per il baker Trasferimento Texture
* [Baker] Nuova impostazione &quot;Tangente&quot; e &quot;Binormale&quot; per il baker World Space Normal
* [Scripting] Consente di eseguire script durante le azioni Salva, Esporta e Publish
* [Dipendenze] Aggiungi un&#39;opzione Comprimi/Espandi in base alla selezione
* È stato aggiunto un avviso relativo ai conflitti di estensione della shell

**Corretto:**

* Arresto anomalo all&#39;uscita
* Il processo di Substance Designer può essere ancora in esecuzione dopo l&#39;uscita
* [Iray] Gli output non vengono inviati ai materiali mdl quando si cambia modulo di rendering
* [Content] Campionatore porzione: la rotazione casuale del pattern non deve ruotare la forma

### 5.3.5

*(Rilasciato il 6 aprile 2016)*

**Corretto:**

* [vista 2D] L&#39;opzione del menu di scelta rapida Trasformazione 2D è disponibile su qualsiasi nodo
* [vista 2D] gizmo trasformazione 2d ancora modificabile dopo l&#39;eliminazione del nodo di trasformazione
* [vista 3D] Il percorso dell&#39;ambiente non deve essere visualizzato in Parametri ambiente
* [vista 3D] I parametri degli Effetti post non vengono salvati nelle risorse 3D
* [vista 3D] Il menu della barra degli strumenti non si comporta come un menu normale
* [Preferenze] Impossibile impostare il &quot;Limite cache motore&quot; su un valore superiore a 4095
* [Preferenze] L’impostazione di uno shader predefinito non viene considerata
* [Iray] I parametri del colore non vengono recuperati correttamente
* [Iray] I colori dei materiali MDL vengono reimpostati
* [Iray] Le bitmap non vengono esportate insieme al predefinito MDL
* [IRay/Mac] Il ridimensionamento delle vista 3D rende arresto anomalo la workstation Mac
* Il documento [Graph] PSD non viene esportato
* [Grafico] Dimensione del nodo visualizzata non corretta
* [Grafico a funzioni] L&#39;immagine di input del nodo di esempio non è modificabile se è collegata una sola immagine
* [Engine] Arresto anomalo durante l&#39;elaborazione del grafico Fxmap
* [Engine OGL] Errore nella generazione dell&#39;elaboratore pixel
* [Sfumatura] Il selettore sfumatura non funziona sul Mac
* [PSD] Immagine a 8 bit non convertita correttamente in 16 bit
* [Parametri] Il widget Istogramma livello non ha lo stesso height nel colore e nella scala di grigi
* [Console] Facendo clic su una cella si scorre la vista orizzontalmente
* [Esplora risorse] Le risorse 3D riposizionate non vengono aperte correttamente nella vista 3D

### 5.3.4

*(Rilasciato il 16 gennaio 2016)*

**Corretto:**

* [Iray] tangente/binormale non sono presi correttamente in considerazione
* [Explorer] Il pacchetto è contrassegnato come salvato subito dopo l&#39;apertura
* [vista 3D] Il riflesso della Diffusa IBL è troppo forte
* [vista 3D] Arresto anomalo quando si trascina un&#39;immagine a 8 bit da explorer a vista 3D
* Arresti anomali di applicazione dal 2016 gennaio 1

### 5.3.3

*(Rilasciato il 10 novembre 2015)*

**Aggiunto:**

* [Content] Aggiungi &quot;White Noise Fast&quot; (in base all&#39;elaboratore pixel)
* [Content] Aggiungi &quot;Offset global horizontal/vertical&quot; sui campionatori porzione

**Corretto:**

* Arresto anomalo durante la creazione di una nuova Substance in alcune situazioni
* [Baker] Arresto anomalo in cui le mappe con baking aggiornano il grafico
* [Baker] L’OBJ proveniente da zbrush deve utilizzare il nome file per Corrispondenza per nome
* [Parametri] Arresto anomalo quando si esegue Annulla/Ripeti/Annulla nel grafico delle funzioni
* [Grafico] I punti di divisione non vengono incollati nella posizione corretta

### 5.3.2

*(Rilasciato il 30 ottobre 2015)*

**Aggiunto:**

* [Contenuto] Aggiungi controllo filtro per input pattern su Tili Generator

**Corretto:**

* [vista 3D] Punto di interesse non inizializzato correttamente
* [vista 3D] Piano della clip remota errato quando si cambia più volte le risorse della trama 3D
* [vista 3D] Breve artefatto di rendering durante il caricamento di una trama
* [vista 3D] La mappa dell&#39;ambiente è nera quando non è possibile trovare il file -> fallback all&#39;envmap predefinita
* [vista 3D] Arresto anomalo dopo l&#39;utilizzo di un&#39;immagine personalizzata di latitudine e longitudine
* [vista 3D] Arresto anomalo durante il caricamento di un file obj specifico
* [vista 3D] il caricamento automatico della trama non funziona correttamente
* [Iray] Impossibile assegnare la texture su un mdl esterno
* [Iray] Impossibile assegnare texture al canale di anisotropia dopo il ripristino del materiale
* [UI] Viene visualizzato il menu di scelta rapida di Windows quando viene rilasciato il pulsante destro del mouse dopo lo spostamento in 3DView
* [vista 2D] Lo strumento Info non restituisce il valore del colore del pixel sotto il cursore
* [Baker] Le immagini in scala di grigio vengono salvate come indicizzate con il formato tga
* [Grafico] Visualizza output in vista 3D dovrebbe reimpostare i canali prima di inviare gli output in vista 3D
* [Parameters] Il nome di input del parametro è vuoto quando viene esposto da &quot;Exposé node parameters&quot;
* [Prestazioni] Impostare il callback onSubstanceCallbackProfileEvent sul motore SOLO se gli intervalli sono abilitati

### 5.3.1

*(Rilasciato il 21 ottobre 2015)*

**Aggiunto:**

* [vista 3D] Visualizza il nome della trama nella scena/modifica invece di &quot;Entità&quot;
* [vista 3D] Ripristina il colore predefinito quando viene aperto un nuovo vista 3D
* [vista 3D] Messa a fuoco della telecamera quando si passa da scena a primitiva
* [vista 3D] Visualizza la risoluzione della finestra della vista di rendering quando viene utilizzata una risoluzione personalizzata
* [Iray] Regola presentazione dei parametri di suddivisione
* [Iray] Trasmette le informazioni di log IRay al log SD
* [Baker] Leggi correttamente i file OBJ per rendere compatibile la corrispondenza per nome

**Corretto:**

* [vista 3D] Visualizzazione errata di maglie con una scala diversa da 1,0
* [vista 3D] Il calcolo automatico del piano vicino alla clip non funziona bene per gli oggetti grandi
* [vista 3D] La modalità Wireframe visualizza fili troppo spessi
* [vista 3D] La finestra Salva rendering non viene visualizzata se gli effetti post sono disattivati
* [vista 3D] Arresto anomalo quando si cambia geometria
* [vista 3D] Messaggio &quot;QOpenGLWidget: Impossibile rendere corrente il widget non inizializzato&quot; nel registro
* [vista 3D] L&#39;illuminazione non viene calcolata se la mappa dell&#39;ambiente viene modificata mentre Iray è in esecuzione
* [vista 3D] Arresto anomalo durante la visualizzazione della trama 3d
* [vista 3D] Prestazioni OpenGL molto cattive dopo aver utilizzato Iray
* [vista 3D] I piani di clipping non vengono calcolati correttamente
* [vista 3D] La modifica della mappa dell&#39;ambiente non aggiorna la vista 3D
* [vista 3D] Le Texture non vengono aggiornate al cambio del grafico
* [vista 3D] I campionatori GLSLFX nascosti sono ancora visualizzati nel menu di selezione
* [vista 3D] Materiale non ripristinato correttamente all&#39;apertura della risorsa mesh
* [vista 3D] Perdita di memoria RAM/VRAM quando si aprono varie trame e si assegnano più grafici su di esse
* [vista 3D] Focus non tiene conto della lunghezza focale
* [Iray] nvcuvid.dll mancante (disinstallare la versione precedente per eliminare il messaggio)
* [Iray] Il pulsante &quot;...&quot; della finestra di dialogo Esportazione predefiniti non apre la finestra di dialogo
* [Iray] La rifrazione/dispersione non funziona correttamente in specular\_diffuso\
* [Iray] Impossibile trovare il mdl predefinito (colore magenta)
* [Iray] Non inserire texture predefinite al materiale mdl per attivare la modalità valore in Modifica materiale
* [Iray] Descale non viene attivato quando si aggiorna una texture
* [Baker] Il baker normale Worldspace esegue il rendering di un’immagine nera
* [Baker] Arresto anomalo quando si esegue i baking una mappa normale con la vista 3d non ancorata
* [Baker] Se si Esegue i baking con il metodo &quot;Embedded&quot; mentre è impostato un percorso non valido per &quot;link&quot;, non è possibile salvare la risorsa.
* [Baker] Se si Esegue i baking con il metodo &quot;Embedded&quot; e si cambia il formato del file, l’estensione del disco non cambia.
* [Baker] I nomi casuali per le risorse incorporate hanno tutti un nome XXX..
* [Baker] Più oggetti in .obj non vengono importati correttamente
* [Contenuto] Fusione materiale: l&#39;output del colore di base non viene nascosto quando il canale è disattivato
* [Contenuto] Bianco\_disturbo e derivati non vengono riprodotti correttamente in 8k
* [Grafico] Prestazioni lente nel grafico
* [Grafico] Arresto anomalo in cui si trascina un elemento di funzione dalla libreria al grafico delle funzioni
* [Grafico] &quot;Visualizza output nella vista 3D&quot; dovrebbe inviare solo l&#39;output visibile del nodo nella vista 3D
* [Preferenze] L’utente predefinito\_project ha un &quot;Suffisso nome&quot; vuoto per la funzione di baker Corrispondenza per nome
* [Engine] La conversione a colori -> in scala di grigi produce perdita di precisione
* [Console] Console/Log è inquinato da molti messaggi
* [Condividi] Arresto anomalo quando si tenta di condividere un pacchetto
* [UI] La descrizione è bloccata sopra il menu File recenti
* Arresto anomalo all&#39;uscita

### 5.3.0

*(Rilasciato il 1° ottobre 2015)*

<b>Aggiunto:</b>

* [vista 3D] Aggiungere il modulo di rendering Nvidia Iray
* [vista 3D] Ruotare l&#39;ambiente utilizzando CTRL+MAIUSC+RMB
* [vista 3D] Esegui il rendering della finestra della vista 3D a una risoluzione personalizzata (Ogl / Iray)
* [vista 3D] Rendi asincrono il caricamento della scena
* [vista 3D] Visualizzare la scena globale nel Visualizzatore scene
* [vista 3D] Disattiva la griglia per impostazione predefinita
* [vista 3D] Aggiungi attenuazione distanza quadrata inversa per luci di posizione
* [vista 3D] Visualizza il parametro del colore in RGB anziché in RGBA
* [vista 3D] Impostazioni Luci/Videocamera/Ambiente separate
* [Condividi] Miglioramenti per la finestra di caricamento del Substance share

<b>Corretto:</b>

* [vista 3D] Errore nella normalizzazione degli shader PBR
* [vista 3D] Arresto anomalo in cui si fa clic con il pulsante destro del mouse sulla cartella principale nell&#39;elenco scene
* [vista 3D] Ombreggiatori PBR: risparmio energetico e luci di posizione diffuse e specifiche
* [vista 3D] Rendi &quot;Materiale/Ripristina&quot; anche ripristinando i canali al colore predefinito
* [Baker] Posizione con normalizzazione Bsphere non centrata
* [UI] Stato mobile di Windows non salvato alla chiusura dell’applicazione
* [Cooker] Impossibile pubblicare quando l&#39;sbs si trova in un percorso contenente un carattere speciale
* [Pubblicazione] Premendo &quot;invio&quot; nel campo del nome dopo la pubblicazione, la finestra di dialogo viene annullata
* [Condividi] L’esportazione sbs non mantiene l’alias sbs://

### 5.2.5

*(Rilasciato il 15 settembre 2015)*

**Aggiunto:**

* [Condividi] Publish di un pacchetto al Substance share
* [UI] Collegamento Aggiungi Substance share nel menu Aiuto

**Corretto:**

* [Cooker] &quot;Dimensione fuori dai limiti&quot; è un errore invece di un avviso
* [Cooker] &quot;Impossibile trovare l&#39;output del grafico secondario&quot; è un errore invece di un avviso
* [vista 3D] Diffusione/specifica PBR preferisce il colore di base anziché quello di diffusione
* [vista 3D] L&#39;Affiancamento non funziona correttamente con gli shader di tasselation
* [Engine] Arresto anomalo durante la creazione di un&#39;istanza di un file sbsar specifico
* [Engine] Le funzioni Sizelog2 / pow2 non funzionano correttamente
* [Engine] L’opzione &quot;set&quot; (Imposta) nella dimensione di output non funziona
* Il Livello mipmap [Engine] non è bloccato per valori negativi
* [Content] Impossibile pubblicare un grafico contenente tre filtri planari

### 5.2.1

*(Rilasciato il 27 agosto 2015)*

**Corretto:**

* [Grafico] Arresto anomalo durante il calcolo di sbsar specifici
* [Grafico] Arresto anomalo durante la creazione di un&#39;istanza di fxmap con più input di immagine
* arresto anomalo [Engine] con sizelog2
* [Engine] Il valore predefinito del parametro esposto viene ignorato con il motore DX10
* [Library] Il calcolo delle miniature è interrotto quando il progetto contiene un alias non valido
* [Cooking] Impostate &quot;unknown\_parameter&quot; e &quot;duplicated parameter&quot; come avvertenza invece di errori
* [Preferenze] Il limite di cache del motore è bloccato a 4095 Mb
* L&#39;etichetta del parametro di input [Function] viene interpretata come identificatore

### 5.2.0

*(Rilasciato il 18 agosto 2015)*

**Aggiunto:**

* [Libreria] Aggiungi un’opzione nelle preferenze per nascondere/visualizzare i livelli PSD
* [Parametri] Consenti dati utente su più righe
* [Grafico] Aggiungi un’opzione di preferenza per eseguire il rendering dei commenti a dimensioni costanti
* [Grafico] Aggiungi un&#39;opzione di preferenza per disattivare la visualizzazione del nuovo nodo in vista 2D
* [Prestazioni] Prestazioni Elaboratori pixel migliorate con il motore DX10
* [vista 3D] Aggiungere tassellatura agli shader PBR
* [vista 3D] Aggiungi opacità semplice agli shader PBR (nessun ordinamento dei volti)
* [Content] Aggiungi le destinazioni Vray/Corona/Redshift/Arnold al filtro di conversione PBR (per convertire le mappe per questi renderer)
* [Content] Aggiungi la tecnica &quot;Detail Oriented&quot; al filtro di combinazione Normale

**Corretto:**

* Arresto anomalo durante l&#39;apertura di sbs con dipendenza vuota
* Il collegamento ai livelli PSD viene interrotto dopo il ricaricamento del pacchetto
* [Funzioni] Funzioni nidificate interrompono la sicurezza del tipo
* [Funzioni] Le etichette, i gruppi e le descrizioni non vengono visualizzati
* [Funzioni] Arresto anomalo quando si copia/incolla da una funzione eliminata
* [Grafico] Collegamento materiale interrotto con grafici a barre
* [Grafico] La creazione di più nodi bitmap dalle risorse rende il nodo sovrapposto tra loro
* [Grafico] elemento commento non creato nella posizione corretta quando è figlio di un nodo
* [Grafico] Selezione area blocco commenti lunghi
* [Baker] La mappa normale dello spazio tangente esegue i baking il nero su Mac
* [Parametri] Visibile Se non funziona quando il nome di input contiene &quot;-&quot;
* [Parametri] Valore passo in Parametri di input ignorato se inferiore a 0,01
* [Library] Il tag &quot;Visible in library&quot; non viene preso in considerazione per sbsar

### 5.1.1

*(Rilasciato il 4 giugno 2015)*

**Aggiunto:**

* [Grafico] Riduzione dello spazio tra due nodi quando si utilizza la connessione automatica
* [Grafico] Disattiva la connessione automatica quando si utilizza il trascinamento nel grafico
* [Grafico] Far scattare il fotogramma sulla griglia
* [Grafico] Disattiva inserimento nodo sopra/su collegamento selezionato per collegamento materiale
* [Preferenze] Imposta il valore massimo per Dimensione massima texture su 8192
* [Contenuto] Aggiungere opzioni simmetria al nodo &quot;Trasforma sicura&quot;

**Corretto:**

* [Grafico] Il nuovo nodo non è allineato sulla griglia
* [Grafico] Lo scambio di collegamenti può generare loop/arresto anomalo
* [Grafico] Problema di visualizzazione quando le dimensioni del nodo e gli intervalli sono disattivati
* [Baker] Arresto anomalo durante la esegue i baking in una risorsa che utilizza lo stesso nome della scena
* [Baker] Il nome della risorsa predefinito non viene ricavato dal file di progetto corretto
* [Engine] Problema di funzione Pow2/log
* [Engine] Errore nella valutazione della funzione
* [Fxmaps] Arresto anomalo quando si reimposta il parametro sul valore predefinito
* [FxMaps] Valutazione della funzione non valida
* [Preferenze] Cliccando sulla scheda del progetto arresti anomali SD
* [vista 3D] L’utilizzo personalizzato viene convertito in lettere minuscole
* [Parametri] Impossibile riordinare gli elementi negli elenchi a discesa
* [Explorer] Arresto anomalo durante lo spostamento di un grafico delle funzioni nell&#39;elenco delle cartelle

### 5.1.0

*(Rilasciato il 28 maggio 2015)*

**Aggiunto:**

* [Grafico] Cerca/visualizza il contenuto dalla libreria tramite il menu della barra spaziatrice
* [Grafico] Visualizza/apre il nodo appena creato
* [Grafico] reindirizzamento collegamenti (alt+maiusc)
* [Grafico] seleziona nodi principali
* [Grafico] Scambia 2 collegamenti (X)
* [Grafico] Inserire un nodo su un collegamento mediante trascinamento
* [Grafico] Crea un grafico da una selezione di nodi
* [Grafico] Elimina collegamento quando si utilizza Alt + LMB su un segnaposto di nodi
* [Grafico] Non connettere il nuovo nodo al precedente utilizzando Maiusc
* [Grafico] Aggiungi una barra degli strumenti per i filtri di base
* [Grafico] Migliorare la griglia (aggancio e risoluzione)
* [Grafico] Spostare il commento, il Fotogramma o il Segnaposto nel menu di scelta rapida
* [Grafico] Crea un nodo su un collegamento selezionato
* [Grafico] Aggiungere icone alle voci di funzione
* [Grafico] Modificare i colori dei segnaposti nel grafico delle funzioni
* [Grafico] Usa Maiusc per disabilitare la connessione automatica del nodo
* [Grafico] Fare in modo che il collegamento selezionato venga disegnato sopra gli altri collegamenti
* [Grafico] Aggiungere icone ai nodi Fxmap
* [Grafico] Aggiungi un interruttore per disegnare collegamenti curvi o rettangolari
* [Funzione] Rendi più distinto il diverso tipo di vettore nel grafico delle funzioni (colori segnaposto/collegamento)
* [Funzioni] Aggiungi icone sui nodi e visualizza valori per costante / set / get
* [Funzioni] Aggiungere colori al titolo del nodo
* [Funzione] Migliorare le prestazioni per la valutazione delle funzioni (utilizzare il codice generato dall&#39;SSE)
* [Function] Visualizza un avviso se il nodo Set/Get è vuoto
* [Baker]&#x200B;[Grafico] Dithering bitmap durante la conversione in 8 bpc
* [Baker] Media delle normali dei vertici nel file OBJ se la trama non contiene alcun valore
* [Baker] Corrispondenza per nome: utilizzare il suffisso come separatore
* [Parametri] Aggiungi l’opzione per passare da RGB a HSV nel widget colore
* [Parametri] Pulsante Aggiungi contagocce nel widget colore
* [Libreria] Aggiungi una categoria per il contenuto di base (nodi di composizione, fxmap, funzione...)
* [vista 2D] Informazioni: aggiungi visualizzazione nell’intervallo [0, 1] e HSV
* [Vista 3D] Aggiunta del supporto mipmap per l&#39;ambiente
* [Dipendenze] Pulisci le dipendenze inutilizzate con il programma di aggiornamento
* [Updater] Non salvare automaticamente i pacchetti

**Corretto:**

* [Arresto anomalo] alla chiusura del pacchetto
* [Arresto anomalo] quando si apre gestione dipendenze su un pacchetto non salvato
* [Arresto anomalo] Esempio di bug colore
* [Engine] Blocco dell&#39;area di Affiancamento FxMap
* [Engine] problema di precisione con il motore SSE con sfocatura e/o nodo di fusione
* [Engine] Il calcolo non si arresta quando viene diviso per 0
* [Explorer] arresto anomalo durante l&#39;esportazione di un pacchetto con dipendenza se contiene cicli di dipendenza
* [Esplora risorse] Il trascinamento delle risorse spesso non funziona
* [Baker] La normale Eseguita i baking è resa nera se è maggiore di 256\*256
* [Baker] Il salvataggio di un pacchetto nella stessa posizione del percorso di esportazione interrompe il percorso
* [Baker] Percorso di destinazione predefinito errato quando il pacchetto non è ancora stato salvato
* [Engine] Risultato pixelsize errato quando ereditato dalla funzione padre
* [Dipendenze] La dipendenza non utilizzata non viene rimossa
* [Dipendenze] arresto anomalo durante l&#39;apertura della finestra delle dipendenze del pacchetto che contiene i cicli del pacchetto
* [Grafico] la selezione della selezione viene ridimensionata in funzione dello zoom
* Il collegamento [Grafico] non &quot;scatta&quot; all&#39;input/output più vicino
* [Grafico] Stack di annullamento errato (può generare arresti anomali)
* [Grafico] La connessione multipla con Ctrl non funziona se il segnaposto è già collegato
* [vista 3D] Il colore della griglia è influenzato dal colore di sfondo
* Il nodo di output [vista 3D]&#x200B;[Grafico] contenente più utilizzi non viene inviato correttamente alla vista 3d
* [vista 3D] shader di tasselation : bug di compilazione nelle GPU AMD
* [vista 2D] Problema di Segnaposto
* [Funzioni] Bug di compilazione delle funzioni (in caso contrario)
* [Preferenze] suffisso alto/basso non letto correttamente da sbsprj
* [Libreria] Se trascini una cartella su un’altra, la rimuovi
* [Windows] È possibile eseguire più sessioni di SD
* [Licenza] La vecchia licenza non viene mantenuta
* [Content] Problema con il filtro Edge Detect

### 5.0.3

*(Rilasciato: 01 aprile 2015)*

**Aggiunto:**

* [Preferenze]&#x200B;[Baker] Aggiungi un’opzione per calcolare la tabulazione per vertice o pixel in modo che corrisponda all’UE4
* [Libreria] Usa filtro bilineare per le miniature
* [Baker] Consente il ridimensionamento della finestra a un height inferiore a 800 px
* [3DView] Equalizza l&#39;esposizione della mappa dell&#39;ambiente / normalizza la rotazione per ottenere un fulmine uniforme
* Nome della scelta rapida da tastiera dell&#39;applicazione con versione principale

**Corretto:**

* [Grafico] Arresto anomalo durante l&#39;eliminazione di alcuni nodi fantasma
* [Grafico] il nodo ancorato rimane ancorato durante la duplicazione del nodo
* [Grafico] Arresto anomalo durante l&#39;eliminazione dei nodi
* [Grafico] Le impostazioni per gli output di esportazione non sono memorizzate per grafico
* [Grafico] Stato di ancoraggio del nodo non valido durante l&#39;eliminazione del nodo
* [Baker] Gli errori non vengono più visualizzati in una finestra di dialogo
* [Baker] La risorsa mancante non viene visualizzata come mancante nella finestra di esegue i baking
* La finestra [Pubblicazione] non riuscita non deve essere modificabile
* [Pubblicazione] Sbsar Risultato non corretto
* [vista 3D] I materiali multipli delle trame FBX aggiornate non vengono ricaricati correttamente
* [vista 3D] La Diffusa SH può produrre valori negativi in alcuni casi negli shader PBR
* [vista 2D] La profondità di bit visualizzata per le immagini delle risorse è sempre di 8 bpc
* [Parametri] I parametri non vengono sempre visualizzati nelle proprietà del grafico
* [Menu] &quot;Esporta file di registro...&quot; azione non gestire per individuare il file log.txt
* [Batchtools] Errore subsmutator
* [Explorer] Il caricamento dei pacchetti mantiene l&#39;evidenziazione
* [Properties] Arresto anomalo durante la cancellazione di una funzione su un parametro enum
* [Preferenze] Il plug-in dello spazio tangente Mikkt non è impostato sull&#39;impostazione predefinita in utente\_progetto
* [Valutazione/Attivazione] Impossibile valutare/attivare online su Windows
* Elaborazione della barra di stato: sposta l&#39;interfaccia durante l&#39;aggiornamento
* Avvia più SD contemporaneamente
* Aggiorna URL lettore quando .exe non viene trovato
* La modifica dei file sul disco non è stata rilevata correttamente

### 5.0.2

*(Rilasciato il 17 marzo 2015)*

**Aggiunto:**

* [Libreria] Aggiungi il controllo normale nel materiale\_adjustment\_blend
* [Libreria] Aggiungi opzione di fusione per normale nel materiale\_color\_blend
* Aggiornamento a Qt 5.4.1

**Corretto:**

* [Arresto anomalo] OSX 10.9 e 10.10 in FreeImage
* [Arresto anomalo] Quando si apre un file fbx contenente elementi senza vertici
* [Grafico] Problemi di trascinamento
* [Grafico] Cancella scelta rapida da tastiera cache interrotta
* [Grafico] TGA appare nero/trasparente in SD
* [Library] Input normale scala di grigi triplanare errato
* [Library] Il nodo di rilevamento di Edge non funziona correttamente con il motore della CPU
* [Parametri] Intervallo del cursore non corretto per float2/3/4
* [Parameters] Esecuzione di &quot;Exposé Parameters&quot; due volte arresto anomalo Designer
* [Console] non è ridimensionato correttamente
* [Console] Duplicazione nell&#39;elenco dei canali: View3D e 3DView
* [3DView] L&#39;ordine dei parametri definito in glslfx non viene mantenuto nella GUI
* [Esplora risorse] Arresto anomalo durante l&#39;aggiornamento delle texture mancanti sul disco
* [Funzione] Modifica il valore e modifica i lead all’arresto anomalo
* [Baker] Arresto anomalo quando si apre la finestra di esegue i baking su una risorsa 3d mancante
* [PSD] arresto anomalo Psdparse (MSVCR120.dll mancante)
* [Informazioni sulla finestra] Interruzione di riga mancante con la versione di Steam
* [Sbs] Nuove funzioni inutilizzate del motore in sbs
* [Sbsar] Nuove funzioni non supportate in SD
* [Interfaccia] La barra di avanzamento non viene cancellata al termine di un&#39;esportazione con dipendenze
* vcomp100.dll non trovato quando si avvia SD su un Windows 7 appena installato

**Problemi noti:**

* [Windows 8] Il trascinamento non funziona al primo avvio. Riavviare SD per risolvere il problema.

### 5.0.1

*(Rilasciato il 5 marzo 2015)*

**Corretto:**

* È stato corretto un bug durante l’esportazione di bitmap in Windows.

### 5.0.0

*(Rilasciato il 4 marzo 2015)*

**Aggiunto:**

* [Esporta] elimina il Canale alfa per TGA e BMP quando è completamente opaco
* [Vista 3d] Impostare lo shader PBR per impostazione predefinita
* [vista 2D] Passa all’immagine di visualizzazione come alfa premoltiplicata
* [Parametri] Dimensione: Aggiungi un blocco di larghezza/Height / valori di visualizzazione negli elenchi a discesa
* [Dipendenze] Nuovo gestore dipendenze
* [Dipendenze] visualizza/trova l&#39;istanza del nodo corrispondente a una dipendenza
* [Dipendenza] Aprire un pacchetto di dipendenze in Esplora pacchetti
* Fusione [Engine]: supporta il parametro Opacità quando si utilizza una maschera
* [Engine] Fusione: aggiunta di nuovi metodi di fusione (overlay, screen, softlight, divide)
* Fusione [Engine]: supporta la fusione alfa retta
* [Egne] Nuovo nodo Sfumatura dinamica
* [Engine] Nuovo nodo Distanza
* [Engine] Nuovo nodo Elaboratore pixel
* [Engine] Fxmap: supporta la funzione dinamica per le immagini di input
* [Engine] Funzione Sampler: supporto del campionamento bilineare
* [Engine] Fxmap: supporta il filtro bilineare/più vicino per le immagini di input
* [Engine] Fxmap: supporta l&#39;immagine di input dritta/premoltiplicata alfa
* [Baker] Aggiungete un&#39;opzione per far corrispondere la geometria in base al nome della trama tra trame a bassa e ad alta definizione
* [Modelli] Creazione di una sostanza modello per Substance Painter
* [Baker] Nuova mappa Texture da baker trama
* [Grafico] Aggiungere una &quot;verifica di compatibilità&quot; per evidenziare i nodi non compatibili con il motore precedente
* [UI] Regolazioni del menu Aiuto
* [Preferenze] impostate il plug-in Mikkt Tangent Space come predefinito (ripristinate le preferenze predefinite se è installato SD4)
* [Library] Aggiungi nuove mappe hdr
* Nuova Substance da modello
* Passa a Qt5
* Aggiornamento del sistema di licenze a SD5

**Corretto:**

* [Solo Mac] Problema del selettore colore con lo schermo della retina
* [Solo Mac] Anche trascinando sulla vista 3D in Mac OS si ruota la vista
* [Baker] Se si Esegue i baking una mappa senza una cartella di output, viene generata una texture vuota
* [Grafico] I nodi ancorati nel fotogramma si spostano in modo strano
* [Parametri] Percorso libreria personalizzato non caricato dai file sbsprj
* [vista 3D] CTRL+R per ricaricare tutti gli shader attiva anche la reimpostazione del vista 3D
* [vista 3D] Inv. Mipmap height uniforme passa all&#39;impostazione predefinita durante il caricamento degli shader
* [vista 3D] shader PBR : Diffusa rispetto a baseColor
* [Library] Il percorso non ricorsivo della libreria interrompe le texture collegate nei pacchetti
* [Library] Mappe ambiente non visualizza .hdr
* [Explorer] &quot;Copia/Incolla&quot; sulla sostanza non dovrebbe essere possibile
* [Explorer] Fare clic con il pulsante destro del mouse sull&#39;opzione &quot;Incolla&quot; ancora disponibile su un grafico
* Descrizione comando [Function] del campionatore errata
* [Grafico] In modalità compatta, le istanze non mostrano tutti i nomi dei collegamenti quando vengono espanse automaticamente per aggiungere un convertitore in scala di grigi
