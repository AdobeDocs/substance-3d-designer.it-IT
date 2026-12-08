---
source-git-commit: 47c41fe42fd87d402ccf62160887ac33a1d6395f
workflow-type: tm+mt
source-wordcount: '585'
ht-degree: 0%
---
# TODO


## Generale

### Strumenti

* [ ] modelli per pagine directory + script per aggiornare le pagine in base alla gerarchia corrente
* [ ] Aggiornamento delle pagine esistenti del nodo a un modello fornito

### Incrementi

* [ Legenda grafico ]
* [ ] collegamenti all&#39;esercitazione (ciclo continuo, ...)
* [ Scelte rapide di ]: aggiungi scelte rapide da touchpad per macOS
* [ ] punti di ingresso per la documentazione delle API Python su AdobeDocs
* [ ] esempi nella pagina a comparsa Documentazione
* [ ] Problemi tecnici > L&#39;applicazione non si avvia: installare manualmente VC Redist in Windows
* [ Glossario di ]:
  * [ ] HDR
  * [ ] metallizzazione/metallizzazione
  * [ ] HDR
  * [ ] Specular
  * [ Mappa altezza ]
  * [ Opacità ]
  * [ Frustum ]
  * [ ] spazio tangente
  * [ ] Numero di inizializzazione/Numero casuale
  * [ ] FX-Map
  * [ elaboratore pixel ]
  * [ Predefinito ]
  * [ Rasterizzazione di ]
* [ ] Aggiornamento del file AGENTS.md e competenze da gestire:
  * [ ] immagini: centratura, zoom
  * [ ] tabelle: layout automatico/fisso, allineamento testo
* [ ] DESIGNER-12465: il parametro `Refine level` è inerte quando la mappa dell&#39;altezza è assente o piatta
* [ ] DESIGNER-12652: Guida alla risoluzione dei problemi relativi alle prestazioni per il modulo di rendering OpenGL
* [ ] DESIGNER-11866: funzioni di mappatura tonale
* [ ] DESIGNER-10655: aggiunta di esempi e riferimenti a progetti di Elaboratore pixel e FX-Maps

### Modifiche

* [ ] Ristrutturazione [Utilizzo delle spline](help/learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md) per assegnare le priorità alle spline
* [ ] Aggiorna `values-in-compositing-graphs` pagina per tenere conto dei nuovi nodi di valori costanti (e rimuovi la menzione del contorno giallo)
* [X] Aggiorna gli elementi visivi dei connettori dei nodi in [inheritance-in-substance-compositing-graphs.md](/help/compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)
* [ ] Decidere se ripetere il file GIF del segnaposto di navigazione su [navigation-segnaposto.md](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.md) e [the-graph-view.md](help/interface/the-graph-view/the-graph-view.md) pagine o visualizzarlo solo su una di esse.
  * [ ] Al termine, rimuovere la [vecchia gif](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.resources/graph-pin_jumping.gif) dalla pagina del Segnaposto.
* [ ] Aggiorna la pagina [3d-scene-resource.md](help\resources\3d-scene-resource\3d-scene-resource.md) (gif precedenti, scene denominate trame, informazioni obsolete sullo stato UDIM della scena)
* [ ] Aggiornare la pagina [working-with-sdf-functions.md](help\learning-tutorials\workflows\working-with-sdf-functions.md) nella sezione &#39;L&#39;input &#39;P&#39;, in cui il GIF è stato modificato e la descrizione deve essere aggiornata di conseguenza
* [ ] Nelle pagine di riferimento dei nodi, aggiorna gli elementi visivi del pannello (non i nodi), che non sono meccanicamente obsoleti ma appaiono molto obsoleti (in particolare, ad esempio, Sfumatura e Livelli)

### Correzioni

* [ ] Correggere la dimensione delle icone in [overview.md](help/getting-started/overview/overview.md)
* [ ] Correggi immagine interrotta nella pagina `BnW spots 2`
* [ ] Correggere il collegamento per l&#39;immagine di primo esempio nelle pagine del nodo (ad esempio nuovi rumori)
* [X] Confermare se la colonna vuota deve essere presente alla fine di [manage-parameters.md](help/compositing-graphs/manage-parameters/manage-parameters.md)

### Indagare

* [ ] prima/dopo il componente


## Versione 16.1

### Riprogettazione grafico

* [X] Composizione di grafici
  * [X] nodi atomici
  * [ ] pagine correlate
* [ ] Grafici delle funzioni:
  * [ ] nodi atomici
  * [ ] colori categoria
* [ ] FX-Maps
* [X] elementi visivi visualizzazione grafico
* [X] elementi del grafico
* Ricerca nodo [X]

### Hub di apprendimento (`learning` branch)

- [X] Informazioni sui blocchi di download dei file SBS ([qui](https://adobe-3di.slack.com/archives/CMF1JGMLY/p1790005804708379))
- [X] Informazioni su come testare le pagine in tempo reale senza che le pagine siano pubbliche o incluse nel ToC:
  - Pagina: Aggiungi `hold: true` all&#39;argomento principale
  - ToC: Aggiungi tag `{hide-from-toc}` su elementi ToC
- [X] Esplorare le opzioni di filtro per l&#39;elenco di esempi: Microsito? ([Esempio](https://experienceleague.adobe.com/en/tools/campaign-error-codes))
  - Valutazione della disponibilità di una libreria in-app
- [ ] Creazione automatica dell&#39;elemento di esempio
  - [ ] Assimila metadati dal file (JSON, YAML, ...) —> Usa informazioni SBS (usa attributi grafico + metadati se presenti)
  - [ ] Popola versione min dalla versione SBS
    - [ ] Configurazione e riferimento alle query per la versione SBS in base alla versione Designer
  - Miniatura in linea [X] (clic per ingrandire)
  - Marcatore [X] `Beginner-friendly`
- [ ] Fornisci agli autori di esempio lo strumento di convalida SBS
- [X] Cita file SBS scaricabili da risorse 3D (con abbonamento attivo)

#### Incrementi

* Pagina di destinazione [X]

Il microsito per il glossario?

### Importa `.ai` file

* Pagina [X] Aggiungi risorsa `.ai`
* Pagina [X] Aggiungi risorsa `.psd`
* Pagina [X] aggiornamento `bitmap-resource`
* Pagina [X] aggiornamento `vector-graphics`
* Pagina [X] aggiornamento `resources`

### Esportazione MaterialX

* Pagina [X] Aggiungi `export-materialx`
* Pagina [X] aggiornamento `exporting-bitmaps`
* Pagina [X] aggiornamento `glossary`
* [X] Dettagli sulla gestione degli spazi colore

### Altri

* [X] Aggiorna `bitmap` pagina nodo atomico per includere nuovi parametri
* [X] Aggiorna la pagina `frame` con un nuovo modificatore per ignorare i fotogrammi nella selezione rettangolare
* [X] Aggiungi collegamenti a nuovi contenuti nella pagina `version-16-1`
* [X] Nuova opzione nelle preferenze per il colore di fotogramma casuale
* [ ] Aggiorna gli elementi visivi della pagina `vector-editing-tools` con nuove visualizzazioni di interazione
* [X] Rinomina &quot;Pathtracer GPU&quot; in &quot;Tracciatore percorso GPU&quot;
