---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/interface/the-graph-view.html"
breadcrumb-title: ""
description: Scoprite come utilizzare la vista del grafico in Substance 3D Designer per creare e modificare grafici dei materiali basati su nodi.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Vista Grafico
user-guide-description: ""
user-guide-title: ""
source-git-commit: a4c2e2345b8c0a83ad95ebf3a88dedb2867e878c
workflow-type: tm+mt
source-wordcount: '3778'
ht-degree: 0%
---

# Vista Grafico

Questa pagina presenta il dock della vista Grafico di Substance 3D Designer.

La vista grafico è la finestra principale di [Substance 3D Designer](https://www.adobe.com/it/products/substance3d-designer.html), in cui puoi creare e modificare i tuoi grafici. La vista del grafico ha due aree principali: una barra degli strumenti nella parte superiore, che fornisce un accesso rapido a determinate funzioni, e l&#39;area del grafico effettiva in cui vengono posizionati i nodi.

La vista grafico viene utilizzata per tutti i tipi di grafico, ma differisce leggermente tra [grafici a Substance](../../compositing-graphs/substance-compositing-graphs.md), [grafici a funzione](../../function-graphs/function-graphs.md) e [grafici FX-Map](../../function-graphs/fxmaps/fxmaps.md), principalmente nell&#39;area della barra degli strumenti.

## Navigazione nella finestra della vista

Per spostarsi all’interno del grafico è possibile effettuare le seguenti operazioni:

+++ Panning

Usa <b>MMB / Ctrl+RMB</b> per visualizzare la vista del grafico. Su un trackpad (solo macOS), utilizza <b>Scorrimento con due dita</b>.

![Panning nella vista grafico](the-graph-view.resources/navigating-pan.gif "Panning nella vista grafico"){width="512px"}

+++

+++ Zoom

Usa <b>rotellina del mouse / Alt + RMB</b> per ingrandire la posizione del cursore nella vista del grafico. Su un trackpad (solo macOS), utilizza <b>Pizzica con due dita/Scorri con due dita tenendo premuto Cmd</b>.

![Zoom nella visualizzazione grafico](the-graph-view.resources/navigating-zoom.gif "Zoom nella visualizzazione grafico"){width="512px"}

>[!NOTE]
>
> Direzione zoom
> 
> Ciascuno dei metodi di zoom viene invertito:
> 
> * La rotellina del mouse verso l&#39;alto *avvicina* la visualizzazione del grafico
> * Alt+RMB e trascina verso l&#39;alto *spinge* la vista del grafico lontano
> 
> La direzione dello zoom può essere invertita nelle [Preferenze](../../interface/preferences-window/preferences-window.md).

+++

+++ Messa a fuoco

Concentrarsi sui nodi selezionati o sull&#39;intero grafico se non è selezionato nulla, con la <b>chiave F</b>.
I collegamenti vengono ignorati: nell&#39;inquadratura vengono considerati solo i nodi.

![Attivazione nella visualizzazione Grafico](the-graph-view.resources/navigating-focus.gif "Attivazione nella visualizzazione Grafico"){width="512px"}

+++

+++ Segnaposti di navigazione

È possibile passare alle parti chiave del grafico utilizzando <b>segnaposti di navigazione </b> con <b>F2 chiave</b>. Consulta [elementi del grafico](#graph-items) di seguito[.](../../interface/the-graph-view/graph-items/graph-items.md)

![Utilizzo dei segnaposti di navigazione nella visualizzazione Grafico](the-graph-view.resources/navigating-pins.gif "Utilizzo dei segnaposti di navigazione nella visualizzazione Grafico"){width="512px" zoomable="yes"}

+++

## Spostamento degli oggetti

Fai clic su LMB su un oggetto (ad esempio, un nodo o un elemento del grafico), quindi tieni premuto e trascina il cursore per <b>spostare un nodo</b> attorno al grafico. Se sono selezionati più oggetti, tutti gli oggetti selezionati vengono spostati insieme a quello sotto il cursore.

Se il cursore <b>raggiunge un bordo</b> della visualizzazione Grafico durante lo spostamento degli oggetti, la visualizzazione viene spostata nella direzione del cursore. Il panning è più veloce quando il cursore si allontana dal bordo.\
Questo vale anche per disegnare caselle di selezione attraverso i bordi della vista grafico.

Per impostazione predefinita, durante lo spostamento gli oggetti vengono <b>allineati alla griglia</b>. Tenete premuto Ctrl (Windows) / ⌘ (macOS) mentre spostate gli oggetti per disattivare l&#39;aggancio.

## Elementi grafico

Sono disponibili diversi oggetti di supporto per organizzare e navigare nel grafico, soprattutto quando si sviluppa in una rete complessa di nodi che può essere difficile da leggere:

* <b>I nodi punto</b> consentono di reindirizzare e unire le connessioni e possono essere utilizzati come <b>portali</b> per nascondere connessioni lunghe o inefficienti;
* <b>Fotogrammi</b> consente di raggruppare i nodi con un titolo e un colore visibili;
* <b>I commenti</b> consentono di tenere traccia dello scopo di un nodo o di un gruppo di nodi e di creare eventuali altre annotazioni utili.
* I <b>segnaposti di navigazione</b> consentono di passare rapidamente ai punti di interesse nel grafico.

>[!NOTE]
>
> Ulteriori informazioni sono disponibili nella sezione [Elementi del grafico](../../interface/the-graph-view/graph-items/graph-items.md) di questa documentazione.

## Menu contestuale Grafico

Quando si fa clic su RMB in uno spazio vuoto del grafico, viene visualizzato un menu di scelta rapida che può includere le seguenti opzioni:

| Opzione | Descrizione |
|---|---|
| **Aggiungi nodo** | Apri il menu Nodo per aggiungere un nodo al grafico. |
| **Aggiungi commento** | Aggiungi un oggetto grafico [Comment](../../interface/the-graph-view/graph-items/graph-items.md) senza elementi padre. |
| **Aggiungi fotogramma** | Aggiungi un oggetto grafico [Fotogramma](../../interface/the-graph-view/graph-items/graph-items.md). |
| **Aggiungi segnaposto** | Aggiungi un oggetto grafico [Segnaposto](../../interface/the-graph-view/graph-items/graph-items.md). |
| **Aggiungi nodo punto** | Aggiungere un nodo [Punto](../../interface/the-graph-view/graph-items/graph-items.md). |
| **Visualizzare gli output nella vista 3D** | Assegna tutti gli output del grafico a un materiale nella [vista 3D](../../interface/3d-view/3d-view.md) mediante usi corrispondenti. Consulta [Interazione con la vista 3D](#interacting-with-the-3d-view) di seguito. |
| **Reimpostare e visualizzare gli output nella vista 3D** | Reimpostate un materiale nella [vista 3D](../../interface/3d-view/3d-view.md) e assegnate tutti gli output del grafico a tale materiale mediante usi corrispondenti. Consulta [Interazione con la vista 3D](#interacting-with-the-3d-view) di seguito. |
| **Visualizza output in Vista 2D** | Visualizza uno degli output del grafico in [Vista 2D](../../interface/2d-view/2d-view.md). Consulta [Interazione con il Vista 2D](#interacting-with-the-2d-view) di seguito. |
| **Calcolare le miniature dei nodi** | Attiva il calcolo del risultato di tutti i nodi nel grafico, che verrà archiviato nella [cache delle immagini](../../interface/preferences-window/preferences-window.md), e utilizza il primo output come miniatura. |
| **Cancella miniature nodi** | Cancella la [cache delle immagini](../../interface/preferences-window/preferences-window.md) contenente il risultato di tutti i nodi nel grafico, che a sua volta cancella le miniature del nodo. |
| **Salva pacchetto** | Salva il pacchetto che contiene questo grafico. |
| **Incolla** | Incollare i nodi copiati negli Appunti, incluse le relative connessioni upstream, nella posizione del cursore. Se il cursore non si trova nella finestra della vista Grafico, i nodi vengono posizionati al centro della finestra della vista. |
| **Incolla senza collegamento** | Incollare i nodi attualmente copiati negli Appunti, escluse le relative connessioni upstream, nella posizione del cursore. Se il cursore non si trova nella finestra della vista Grafico, i nodi vengono posizionati al centro della finestra della vista. |
| **Seleziona tutto** | Selezionate tutti i nodi nel grafico. |
| **segnaposto precedente** | Passa all&#39;oggetto [Segnaposto](../../interface/the-graph-view/graph-items/graph-items.md) precedente nel grafico. |
| **segnaposto successivo** | Passa al successivo oggetto [Segnaposto](../../interface/the-graph-view/graph-items/graph-items.md) nel grafico. |
| **Copia selezione** | Copia negli Appunti i nodi selezionati, le connessioni e i valori dei parametri. |
| **Elimina selezione** | Elimina i nodi selezionati. |
| **Elimina e ricollega** | Eliminare i nodi selezionati e sostituirli con connessioni dirette dai relativi nodi upstream ai relativi nodi downstream, se possibile. |
| **Duplica selezione** | Duplica i nodi selezionati nello stesso grafico, incluse le relative connessioni upstream, nella posizione del cursore. Se il cursore non si trova nella finestra della vista Grafico, i nodi vengono posizionati al centro della finestra della vista. |
| **Duplica selezione senza collegamento** | Duplica i nodi selezionati nello stesso grafico, escludendo le relative connessioni a monte, nella posizione del cursore. Se il cursore non si trova nella finestra della vista Grafico, i nodi vengono posizionati al centro della finestra della vista. |
| **Selezionare i nodi upstream** | Selezionare tutti i nodi a monte dei nodi selezionati. |
| **Selezionare nodi downstream** | Selezionare tutti i nodi a valle dei nodi selezionati. |
| **Scambia collegamenti** | Scambiare i collegamenti tra la coppia di connettori di input e di output selezionata.<br><br>Disponibile solo se la selezione include due collegamenti o tre nodi in cui due nodi sono connessi a input dello stesso terzo nodo. |
| **Disabilita nodo/selezione** | Disabilitare i nodi selezionati in modo che non abbiano alcun impatto sul risultato del flusso. Vedere **Disabilitazione dei nodi** di seguito. |

## Utilizzo dei nodi

I grafici sono principalmente vasi per nodi che possono assimilare, generare e modificare i dati, quindi produrli come risultato del grafico. L&#39;utilizzo dei nodi comporta i concetti e le azioni seguenti.

### Creazione e gestione dei nodi

I nodi possono essere inseriti nei grafici in 5 modi, indipendentemente dal tipo di grafico:

+++ Dalla barra degli strumenti del nodo

Fare clic o trascinare da un&#39;icona sulla barra degli strumenti <b>nodo</b>. Solo [nodi atomici](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) possono essere posizionati in questo modo.

![Creazione di nodi atomici dalla barra degli strumenti](the-graph-view.resources/node-creation-toolbar.gif "Creazione di nodi atomici dalla barra degli strumenti"){width="512px" zoomable="yes"}

+++

+++ Azione Aggiungi nodo

Fai clic con il pulsante destro del mouse su un&#39;area vuota del grafico e scegli <b>Aggiungi nodo</b>. Solo [nodi atomici](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) possono essere posizionati in questo modo.

![Creazione di nodi atomici facendo clic con il pulsante destro del mouse sul grafico](the-graph-view.resources/node-creation-rightclick.gif "Creazione di nodi atomici facendo clic con il pulsante destro del mouse sul grafico"){width="512px" zoomable="yes"}

+++

+++ Dalla libreria

Trascinare una miniatura dalla <b>visualizzazione Libreria</b> nella visualizzazione Grafico. Questo metodo funziona per [tutti i tipi di nodi, incluse le istanze dei nodi](../../compositing-graphs/nodes-reference-for-com/node-library/node-library.md).

![Creazione di nodi dalla libreria](the-graph-view.resources/node-creation-library.gif "Creazione di nodi dalla libreria"){width="512px" zoomable="yes"}

+++

+++ Menu Nodo

Premi <b>Barra spaziatrice</b> per accedere al menu <b>Nodo</b>.

![Creazione di nodi con il menu della barra spaziatrice](the-graph-view.resources/node-creation-spacebar.gif "Creazione di nodi con il menu della barra spaziatrice"){width="512px" zoomable="yes"}

+++

+++ Scelte rapide da tastiera

Utilizza la <b>scelta rapida da tastiera da tastiera</b> mappata a un nodo. Mapping eseguito nella [finestra Preferenze](../../interface/preferences-window/preferences-window.md).

Il nodo viene creato in corrispondenza della posizione del cursore nella vista Grafico.\
Se il cursore si trova all&#39;esterno della finestra della vista, il nodo viene creato al centro della finestra della vista.

![Creazione di nodi con scelte rapide da tastiera](the-graph-view.resources/node-creation-shortcuts.gif "Creazione di nodi con scelte rapide da tastiera"){width="512px"}

+++

Se viene inserito un nodo quando viene selezionato un altro nodo, Designer tenterà di connettere automaticamente il nuovo nodo al nodo precedente.\
Questa connessione automatica posiziona sempre il nuovo nodo *dopo* quello precedente nel flusso.

La rimozione dei nodi può essere eseguita in due modi, a seconda di come si desidera che un collegamento perso venga trattato:

+++ Elimina

Selezionare un nodo e premere <b>Elimina</b> oppure fare clic con il pulsante destro del mouse e scegliere <b>Elimina selezione</b>. In questo modo vengono interrotte tutte le connessioni esistenti, con conseguente potenziale interruzione delle funzionalità.

![Eliminazione di un nodo](the-graph-view.resources/node-deletion-delete.gif "Eliminazione di un nodo"){width="512px"}

+++

+++ Elimina e ricollega

Selezionare un nodo e premere <b>Backspace</b> oppure fare clic con il pulsante destro del mouse e scegliere <b>Elimina e ricollega</b>. In questo modo si tenta di mantenere i collegamenti quando possibile, evitando funzionalità interrotte.

![Eliminazione e ricollegamento di un nodo](the-graph-view.resources/node-deletion-backspace.gif "Eliminazione e ricollegamento di un nodo"){width="512px" zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

### Menu Nodo

Premendo <b>Barra spaziatrice</b> nella visualizzazione Grafico viene visualizzato il menu Nodo.

Questo menu consente di accedere a tutti i nodi della [libreria](../../interface/the-library/the-library.md) tramite un&#39;interfaccia di ricerca e consente di visualizzare i nodi preferiti in cima all&#39;elenco.

È possibile utilizzare i tasti di direzione per esaminare i risultati della ricerca. Gli elenchi *eseguono un ciclo continuo*, in modo che l&#39;utilizzo del tasto freccia &#39;Su&#39; sul primo elemento passi all&#39;ultimo elemento.

La ricerca è *fuzzy*, il che significa che sta perdendo piccole differenze nel termine di ricerca. Ad esempio, &quot;Colore&quot; vs &quot;Colore&quot;, &quot;Normalizza&quot; vs &quot;Normalizza&quot;, ecc.

Se nel grafico è selezionato un *singolo* nodo o il menu Nodo viene generato trascinando un connettore del nodo, i risultati della ricerca vengono automaticamente *filtrati* in base al tipo di output.\
Ad esempio, solo i nodi con un [Input primario](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) di tipo Scala di grigi vengono elencati per un output di tipo Scala di grigi.

</td>
<td width="33.33%" style="border: 0;" valign="top">

![Visualizzazione grafico: menu Nodo](the-graph-view.resources/graph-node-menu_fuzzy-search.png "Visualizzazione grafico: menu Nodo")

</td>
</tr>
</table>

### SELEZIONE DEI NODI

Potete selezionare uno o più nodi da copiare, eliminare, spostare all’interno del grafico e così via.

Per selezionare un *singolo* nodo, posizionare il cursore sul nodo e fare clic su LMB.

Per selezionare *più* nodi, sono disponibili diversi metodi:

+++ Uno a uno

![Selezione dei nodi uno ad uno](the-graph-view.resources/node-selection-onebyone.gif "Selezione dei nodi uno ad uno"){width="512px"}

Tieni premuto <b>Ctrl</b> e fai clic su <b>LMB</b> sui nodi. I nodi non selezionati sono *aggiunti* alla selezione, mentre i nodi selezionati sono *rimossi* dalla selezione.

+++

+++ Casella di selezione

Fai clic su <b>LMB</b> in uno spazio vuoto del grafico, *tieni premuto, quindi trascina* il cursore per disegnare una casella di selezione. I nodi *almeno parzialmente inclusi* nella casella vengono selezionati quando si rilascia LMB.

![Selezione di nodi con una casella di selezione](the-graph-view.resources/node-selection-box.gif "Selezione di nodi con una casella di selezione"){width="512px" zoomable="yes"}

+++

+++ A monte 

Fare clic su <b>RMB</b> in un nodo e selezionare l&#39;opzione <b>Seleziona nodi upstream</b>: il nodo e tutti i nodi che fanno parte di flussi connessi ai *input* del nodo sono selezionati;

![Selezione di nodi upstream](the-graph-view.resources/node-selection-upstream.gif "Selezione di nodi upstream"){width="512px" zoomable="yes"}

+++

+++ A valle

Fare clic su <b>RMB</b> in un nodo e selezionare l&#39;opzione <b>Seleziona nodi downstream</b>: il nodo e tutti i nodi che fanno parte dei flussi connessi agli *output* del nodo sono selezionati.

![Selezione di nodi downstream](the-graph-view.resources/node-selection-downstream.gif "Selezione di nodi downstream"){width="512px" zoomable="yes"}

+++

### Menu contestuale nodo

Quando si fa clic su RMB in un nodo, viene visualizzato un menu contestuale che può includere le seguenti opzioni:

| Opzione | Descrizione |
|---|---|
| **Visualizza output in Vista 2D** | Visualizzare uno degli output del nodo in [Vista 2D](../../interface/2d-view/2d-view.md). Consulta [Interazione con il Vista 2D](#interacting-with-the-2d-view) di seguito. |
| **Visualizza nella vista 3D** | Assegnare tutti gli output del nodo a un materiale in [vista 3D](../../interface/3d-view/3d-view.md) mediante utilizzi corrispondenti. Consulta [Interazione con la vista 3D](#interacting-with-the-3d-view) di seguito. |
| **Reimposta e visualizza nella vista 3D** | Reimpostare un materiale nella [vista 3D](../../interface/3d-view/3d-view.md) e assegnare tutti gli output del nodo a tale materiale mediante utilizzi corrispondenti. Consulta [Interazione con la vista 3D](#interacting-with-the-3d-view) di seguito. |
| **Visualizza output nella vista 3D** | Assegna un output nodo specifico a un materiale nella [vista 3D](../../interface/3d-view/3d-view.md) mediante usi corrispondenti.<br><br>Disponibile per i nodi [dell&#39;istanza del grafico](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md). |
| **Aggiungi commento** | Creare un oggetto grafico [Comment](../../interface/the-graph-view/graph-items/graph-items.md) e crearlo padre in questo nodo. |
| **Aggiungi fotogramma** | Creare un oggetto grafico [Fotogramma](../../interface/the-graph-view/graph-items/graph-items.md) e adattarlo ai nodi selezionati. |
| **Copia informazioni negli Appunti** | Copiare l&#39;identificatore univoco (UID) del nodo negli Appunti. |
| **Esporre i parametri** | Visualizza la finestra di dialogo [Esporta parametri nodo](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) per questo nodo. |
| **Crea** | Crea nodi di input e/o output per ogni input e/o output del nodo.<br><br>Disponibile per i nodi [dell&#39;istanza del grafico](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md). |
| **Apri riferimento** | Caricare il grafico [a cui fa riferimento questo nodo](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) come scheda separata della visualizzazione Grafico.<br><br>Disponibile per i nodi [dell&#39;istanza del grafico](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md). |
| **Apri riferimento nel contesto** | Caricare il grafico [a cui fa riferimento questo nodo](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) nel contesto del grafico corrente, come percorso nella scheda Visualizzazione grafico esistente.<br><br>Disponibile per i nodi [dell&#39;istanza del grafico](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) quando **Abilita modifica in contesto** è archiviato in [Preferenze](../../interface/preferences-window/preferences-window.md). |
| **Crea un grafico dalla selezione** | Copia i nodi selezionati in un nuovo grafico. |
| **Copia selezione** | Copia negli Appunti i nodi selezionati, le connessioni e i valori dei parametri. |
| **Elimina selezione** | Elimina i nodi selezionati. |
| **Elimina e ricollega** | Eliminare i nodi selezionati e sostituirli con connessioni dirette dai relativi nodi upstream ai relativi nodi downstream, se possibile. |
| **Duplica selezione** | Duplica i nodi selezionati nello stesso grafico, incluse le relative connessioni upstream. |
| **Duplica selezione senza collegamento** | Duplica i nodi selezionati nello stesso grafico, escludendo le relative connessioni upstream. |
| **Selezionare i nodi upstream** | Selezionare tutti i nodi a monte dei nodi selezionati. |
| **Selezionare nodi downstream** | Selezionare tutti i nodi a valle dei nodi selezionati. |
| **Scambia collegamento** | Scambiare i collegamenti tra la coppia di connettori di input e di output selezionata.<br><br>Disponibile se la selezione include due collegamenti. |
| **Disabilita nodo/selezione** | Disabilitare il nodo o i nodi selezionati in modo che non influiscano sul risultato del flusso. Vedere **Disabilitazione dei nodi** di seguito. |

>[!IMPORTANT]
>
> Se è stato fatto clic su *RMB* quando il cursore viene posizionato *su un nodo*, molte di queste opzioni di menu contestuali avranno come destinazione *quel* nodo, indipendentemente dal fatto che altri nodi siano attualmente *selezionati* nel grafico.
> 
> Pertanto, per un risultato prevedibile in modo coerente si consiglia di posizionare sempre il cursore sul nodo che fa parte della selezione che si desidera effettivamente mirare con un&#39;azione di menu contestuale.

### Connessione dei nodi

Il *connettore di output* di un nodo A può essere connesso al *connettore di input* di un altro nodo B. In questo modo il nodo B utilizzerà l&#39;output dei dati di A per eseguire i calcoli.

>[!NOTE]
>
> Tutti i connettori di un nodo *non* devono necessariamente essere connessi. Se si lasciano i connettori vuoti, si ottiene quanto segue:
> 
> * per un connettore *input*: il nodo torna a un valore predefinito impostato per tale input;
> * per un connettore *output*: i dati vengono ignorati e scartati durante l&#39;elaborazione del grafico.

Puoi <b>creare</b> un nuovo collegamento facendo clic su LMB su ciascuno di questi connettori, in *qualsiasi ordine*.

![Connessione dei nodi](the-graph-view.resources/links-create.gif "Connessione dei nodi"){width="512px" zoomable="yes"}

Inoltre, se viene creato un nodo B mentre è selezionato un nodo A, il *primo output* del nodo A verrà automaticamente connesso all&#39;*input primario* del nodo B.

![Connessione automatica all&#39;input principale](the-graph-view.resources/links-primaryinput.gif "Connessione automatica all&#39;input principale"){width="512px" zoomable="yes"}

Le seguenti operazioni possono essere eseguite sui collegamenti *esistenti*:

+++ Elimina

Per eliminare i collegamenti, fai clic su <b>LMB</b> sul collegamento e premi *Elimina*<b>, </b>oppure fai clic su una connessione che contiene collegamenti tenendo premuto il tasto Alt. Facendo clic su Alt vengono eliminati tutti i collegamenti della connessione.

![Eliminazione dei collegamenti](the-graph-view.resources/links-delete.gif "Eliminazione dei collegamenti"){width="512px"}

+++

+++ Duplica

Per duplicare i collegamenti, tieni premuto <b>Ctrl</b>, fai clic su <b>LMB</b> su un connettore e trascina il cursore. Fai clic su LMB su un altro connettore per collegare il collegamento.

![Collegamenti duplicati](the-graph-view.resources/links-duplicate.gif "Collegamenti duplicati"){width="512px"}

+++

+++ Sposta

Per selezionare e spostare i collegamenti da un connettore a un altro, tieni premuto <b>Maiusc</b>, fai clic su <b>LMB</b> su un connettore e trascina il cursore. Fai clic su <b>LMB</b> su un altro connettore per collegare il collegamento.

![Spostamento dei collegamenti](the-graph-view.resources/links-move.gif "Spostamento dei collegamenti"){width="512px"}

+++

### Disabilitazione dei nodi

>[!NOTE]
>
> Questo vale solo per [grafici Substance](../../compositing-graphs/substance-compositing-graphs.md).

I nodi possono essere disattivati in modo che non abbiano *alcun effetto* nel grafico, ma non devono essere disconnessi o eliminati.

I nodi disabilitati hanno il seguente comportamento:

* Vengono visualizzati con il badge ![](the-graph-view.resources/graph-badge-disabled.png) <b>Disattivato</b>, un *contorno tratteggiato* e un collegamento interno *reindirizzamento* anziché una miniatura;
* I nodi eseguiranno l&#39;output dei dati ricevuti nell&#39;*input principale*;
* I nodi disabilitati possono essere *concatenati* insieme;
* Le proprietà e le connessioni sono *non modificate*;
* Lo stato disabilitato è *salvato* e persiste in tutte le sessioni.
* Durante la pubblicazione in SBSAR, il file risultante tiene *conto* dello stato disabilitato dei nodi, ovvero quello che viene visualizzato è quello che viene ottenuto.

È possibile disattivare un nodo o un gruppo di nodi selezionati utilizzando la sequenza di tasti <b>Maiusc+D</b> oppure facendo clic con il pulsante destro del mouse sul grafico e selezionando l&#39;elemento <b>Disattiva nodo/Disattiva selezione</b> nel menu di scelta rapida.

![Disabilitazione dei nodi](the-graph-view.resources/node-disabling.gif "Disabilitazione dei nodi"){width="512px"}

>[!IMPORTANT]
>
> È possibile disabilitare solo i nodi che soddisfano i seguenti criteri:
> 
> * Il nodo ha almeno *un input*
> * Il nodo ha solo *un output*
> * I *tipi* dell&#39;input principale e dell&#39;output devono *corrispondere*, ovvero da scala di grigi a scala di grigi, da colore a colore
> * Tutti i nodi selezionati devono avere lo *stesso stato*, ovvero tutti devono essere abilitati e per abilitarli vale la stessa regola

## Interazione con il Vista 2D

>[!NOTE]
>
> Questo vale solo per [grafici Substance](../../compositing-graphs/substance-compositing-graphs.md).

Per visualizzare l&#39;output di un nodo in [Vista 2D](../../interface/2d-view/2d-view.md), fare doppio clic su LMB su un nodo oppure fare clic su RMB sul nodo e selezionare l&#39;opzione [Visualizza output in Vista 2D](#interacting-with-the-2d-view) nel menu di scelta rapida. Se il nodo dispone di più output, selezionare l&#39;output desiderato nel sottomenu.

È possibile visualizzare qualsiasi output del grafico nel Vista 2D facendo clic su RMB in un&#39;area vuota nella [visualizzazione Grafico](https://substance3d.adobe.com/) e selezionando l&#39;opzione [Visualizza output in Vista 2D](#interacting-with-the-2d-view) nel menu di scelta rapida. Se il grafico ha più di un output, selezionate l’output desiderato nel sottomenu.

## Interazione con la vista 3D

>[!NOTE]
>
> Questo vale solo per [grafici Substance](../../compositing-graphs/substance-compositing-graphs.md).

Per applicare l&#39;output di un nodo nella [vista 3D](../../interface/3d-view/3d-view.md), fare clic su RMB su un nodo e selezionare l&#39;opzione <b>Visualizza nella vista 3D</b> nel menu di scelta rapida. Se il nodo dispone di più output, selezionare l&#39;output desiderato nel sottomenu. Quindi scegliete un canale di destinazione dello shader attualmente utilizzato nella vista 3D.

(*[Substance grafico](../../compositing-graphs/substance-compositing-graphs.md) solo*) Puoi applicare tutti gli output del grafico nella vista 3D facendo clic su RMB in un&#39;area vuota della vista Grafico e selezionando l&#39;opzione <b>Visualizza output nella vista 3D</b> nel menu di scelta rapida. Assicurati che nel grafico siano presenti uno o più nodi [Output](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) e che sia [configurato correttamente](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md).

## Barre degli strumenti

>[!NOTE]
>
> L&#39;elenco completo si applica solo a [grafici Substance](../../compositing-graphs/substance-compositing-graphs.md). Altri tipi di grafici dispongono di un *insieme limitato* di queste opzioni.

### Strumenti Grafico

La barra degli strumenti principale si trova in ogni tipo di grafico e fornisce funzioni generali, nonché interruttori per la visibilità delle altre barre degli strumenti. Sono disponibili le seguenti funzioni:

![](the-graph-view.resources/graphtools-focusselection.png) **Selezione elemento attivo** (F)\
Attiva la vista sulla selezione o l’intera scena se la selezione è vuota.

![](the-graph-view.resources/graphtools-resetzoom.png) **Ripristina zoom** (Z)\
Ripristina lo stato predefinito del livello di zoom corrente e centra la vista al centro del grafico. Può voler dire ingrandire o ridurre la visualizzazione.

![](the-graph-view.resources/graphtools-exportview.png) **Esporta visualizzazione grafico**\
</b>Esporta l&#39;intero grafico con una risoluzione 1:1 come immagine. Utile per condividere uno screenshot dell&#39;intero grafico.

![](the-graph-view.resources/graphtools-nodeinfo.png) **Informazioni sul nodo**\
*- Visualizza nome connettore:* Attiva/disattiva la visualizzazione del nome di ogni singolo connettore su un nodo.\
*- Visualizza i badge del nodo:* Attiva/disattiva i badge del nodo in tutti i nodi.\
*- Visualizza dimensioni nodo:* Attiva/disattiva la visualizzazione della risoluzione del nodo ([Substance grafico](../../compositing-graphs/substance-compositing-graphs.md)).\
*- Intervalli visualizzazione:* Attiva/disattiva la visualizzazione degli intervalli di millisecondi per ogni nodo ([Substance grafico](../../compositing-graphs/substance-compositing-graphs.md)).\
*- Limitare il ridimensionamento del testo quando si esegue lo zoom out:* Mantiene il testo di [elementi del grafico](../../interface/the-graph-view/graph-items/graph-items.md) a dimensioni dello schermo costanti oltre la soglia di zoom, mantenendo il testo chiaramente visibile quando si esegue lo zoom out.

![](the-graph-view.resources/image2020-6-26-16-26-52.png) **Ricerca nodi** (CTRL+F)\
Consente a uno strumento di trovare nodi, parametri esposti e altre variabili nel grafico. Ulteriori informazioni nella [pagina dedicata](../../interface/the-graph-view/node-finder/node-finder.md).

![](the-graph-view.resources/graphtools-highlightflow.png) **Flusso evidenziazione**\
Evidenziare tutti i nodi connessi prima o dopo il nodo attualmente selezionato. Ideale per tracciare un percorso complesso di nodi.

![](the-graph-view.resources/graphtools-nodepalette.png) **Palette dei nodi**\
Mostra o nasconde la barra degli strumenti del nodo, vedere di seguito.

![](the-graph-view.resources/graphtools-rectanglelinks.png) **Collegamenti rettangolari**\
Consente di passare da un nodo all&#39;altro con collegamenti arrotondati o rettangolari. Non disponibile per [FX-Maps.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)

![](the-graph-view.resources/graphtools-nodealignment.png) **Strumenti di allineamento dei nodi**\
Abilita gli strumenti per disporre i nodi selezionati nel grafico. Ulteriori informazioni nella [pagina dedicata](../../interface/the-graph-view/node-alignment-tools/node-alignment-tools.md).

#### Substance solo grafici

![](the-graph-view.resources/graphtools-parentsize.png) **Dimensione padre**\
Attiva/disattiva la visualizzazione delle impostazioni del controllo Risoluzione principale, vedere di seguito.

![](the-graph-view.resources/graphtools-linkmodes.png) **Modalità di creazione del collegamento** (1, 2, 3)\
Scegliere tra le modalità di creazione dei collegamenti Standard (1), Materiale (2) e Materiale compatto (3) per collegare i connettori dei nodi singolarmente o in batch. Ulteriori informazioni nella [pagina dedicata](../../interface/the-graph-view/link-creation-modes/link-creation-modes.md).

![](the-graph-view.resources/graphtools-timing.png) **Controllo intervalli**\
Consente di ripristinare tutti i nodi e tutti gli intervalli.

![](the-graph-view.resources/graph-cleaner.jpg) **Strumenti**\
*- Pulizia:* Rimuove tutti i nodi che fanno parte di un flusso non connesso a un nodo [Output](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md).\
*- Esporta output:* Apre l&#39;[interfaccia di esportazione bitmap](../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md).\
*- Esporta nuovamente gli output:* Esegue nuovamente l&#39;operazione di esportazione precedente.\
*- Esportazione PSD:* Apre l&#39;interfaccia [Esportazione PSD](../../compositing-graphs/exporting-psd-files/exporting-psd-files.md).

![](the-graph-view.resources/graphtools-cache.png) **Cache immagini nodo**\
</b>Attiva/disattiva la visualizzazione della cache delle immagini del nodo, vedere di seguito.

![](the-graph-view.resources/graph-cleaner.jpg) **Rimuovi nodi inutilizzati**\
</b>Visualizza le opzioni per la rimozione dei nodi inutilizzati nei grafici, vedere di seguito.

### Palette dei nodi

La barra degli strumenti del nodo varia a seconda del tipo di grafico:

[![Palette dei nodi](the-graph-view.resources/graphtools-nodepalette-substance.png)](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)<br>
<b>[Substance grafici](../../compositing-graphs/substance-compositing-graphs.md):</b> vedere [nodi atomici](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) e [elementi del grafico](../../interface/the-graph-view/graph-items/graph-items.md).


![Tavolozza degli elementi del grafico](the-graph-view.resources/graphtools-nodepalette-function.png "Tavolozza degli elementi del grafico")<br>
<b>[Substance grafici delle funzioni](../../function-graphs/function-graphs.md):</b> vedere [elementi del grafico](../../interface/the-graph-view/graph-items/graph-items.md).


![Tavolozza FX-Map](the-graph-view.resources/graphtools-nodepalette-fxmap.png "Tavolozza FX-Map")<br>
<b>[Grafici FX-Map](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md):</b> vedi [elementi del grafico.](../../interface/the-graph-view/graph-items/graph-items.md)

### Dimensione principale

![Barra degli strumenti dimensioni principale](the-graph-view.resources/graphtools-parentsize.png "Barra degli strumenti dimensioni principale")

Questa barra degli strumenti è disponibile solo in [grafici a Substance](../../compositing-graphs/substance-compositing-graphs.md) e imposta la [dimensione di output](../../compositing-graphs/output-size/output-size.md) del *elemento padre* del grafico, che influisce sulla dimensione di output del grafico se utilizza il *metodo di ereditarietà [relativo al elemento padre*.](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)

Le dimensioni orizzontale e verticale sono collegate per impostazione predefinita, ma possono essere *scollegate* per le texture non quadrate. I valori possono anche essere ripristinati al valore predefinito di 256 x 256.

### Cache immagini nodo

![Impostazione della cache delle immagini dei nodi](the-graph-view.resources/graph-toolbar-node-cache.png "Impostazione della cache delle immagini dei nodi")

Questa opzione consente di attivare o disattivare la cache per l&#39;elaborazione dei nodi in [Substance grafici](../../compositing-graphs/substance-compositing-graphs.md).

Quando si calcola un nodo, le immagini di output vengono memorizzate nella memoria, ovvero nella cache, in modo che possano essere *riutilizzate* durante la rielaborazione del grafico se il nodo non è interessato da una modifica. Ciò significa che viene ricalcolata solo la parte del grafico che cambia effettivamente.

Il limite di archiviazione della memoria di questa cache può essere modificato nella sezione <b>Generali</b> delle [Preferenze](../../interface/preferences-window/preferences-window.md), nella sezione <b>Memoria</b>.

L’attivazione di questa opzione comporta un notevole incremento della reattività complessiva dei calcoli grafici, a scapito di un significativo aumento dell’utilizzo della memoria da parte di Designer.

### Rimuovi nodi inutilizzati

![Rimuovi i nodi inutilizzati dal menu a discesa](the-graph-view.resources/graph-cleaner-menu.jpg "Rimuovi i nodi inutilizzati dal menu a discesa")

Durante l&#39;iterazione nei grafici e la prova, alcuni nodi che non hanno alcun effetto sul risultato finale possono rimanere indietro. Questo aggiunge calcoli ingombranti e dispendiosi, poiché tutti i nodi vengono valutati nelle prime fasi del rendering dei grafici.

Lo strumento ![](the-graph-view.resources/graph-cleaner.jpg) Rimuovi nodi inutilizzati</b> elimina tutti i nodi che fanno parte *non* di un flusso che *termina in un nodo di output*. L&#39;unica eccezione è rappresentata dai nodi *input*, poiché l&#39;eliminazione di questi nodi modificherebbe l&#39;interfaccia dei [nodi di istanza](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) che fanno riferimento a questo grafico.

![Rimuovere i nodi inutilizzati](the-graph-view.resources/graph-cleaner.gif "Rimuovere i nodi inutilizzati")

La prima opzione applica la pulizia esclusivamente al grafico *corrente*.

Se il grafico corrente è un [grafico Substance](../../compositing-graphs/substance-compositing-graphs.md), viene abilitata una seconda opzione che consente di *includere tutte le funzioni dei parametri del nodo* nel processo di pulizia. Ciò significa che se un [grafico della funzione](../../function-graphs/function-graphs.md) che controlla un valore del parametro del nodo ha nodi inutilizzati, anche quel grafico verrà pulito seguendo le stesse regole.

Al termine della pulizia, viene visualizzata una finestra di dialogo di report. Ulteriori dettagli sono disponibili in <b>Console</b>, come registri con tag `GraphCleaner`. Questi registri includeranno il numero di nodi rimossi per grafico e funzioni dei parametri.

La pulizia può essere annullata in tutti i grafici interessati come *singola* azione.
