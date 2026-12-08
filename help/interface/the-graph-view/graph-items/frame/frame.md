---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/interface/the-graph-view/graph-items/frame.html"
breadcrumb-title: ""
description: I fotogrammi nella vista Grafico di Substance 3D Designer consentono di organizzare e raggruppare i nodi per una maggiore chiarezza visiva.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Frame
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Cornice
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1717'
ht-degree: 1%
---

# Cornice

<table>
<tr style="border: 0;">
<td width="25.00%" style="border: 0;" valign="top">

![Elemento grafico: Fotogramma](../graph-items.resources/graphatomic_frame.png "Elemento grafico: Fotogramma"){width="200px"}

</td>
<td width="75.00%" style="border: 0;" valign="top">

Un fotogramma agevola la leggibilità e il layout dei grafici, raggruppando visivamente gli oggetti in quel grafico e consentendo di spostare facilmente tutti questi oggetti insieme.

Ad esempio, i fotogrammi possono essere denominati e colorati in modo che la struttura del grafico venga visualizzata chiaramente quando si prende in considerazione una panoramica, il che è di grande aiuto man mano che aumenta la complessità di un grafico.

Possono anche essere annotati e quindi fungere da strumento di documentazione per spiegare perché alcuni nodi sono stati impostati in un modo specifico.

</td>
</tr>
</table>

## Aspetto

A seconda della posizione del cursore del mouse o se fa parte di una selezione, un fotogramma si presenta con stili visivi diversi per consentirvi di sapere se e come interagire con esso.

+++ Predefinito

Per impostazione predefinita, il fotogramma è un rettangolo con angoli arrotondati riempiti con il colore selezionato nella proprietà **Colore Fotogramma**. Una tonalità più scura di quel colore viene applicata al contorno del fotogramma.

Il set di titoli nella proprietà **Titolo** è visualizzato in grigio nell&#39;angolo superiore sinistro del fotogramma.

![Fotogramma (stato predefinito)](frame.resources/graph-frames-default.png "Fotogramma (stato predefinito)"){width="512px" align="center"}

+++

+++ Passaggio con il mouse sull’intestazione

Quando si passa il cursore del mouse sopra il fotogramma, viene visualizzata una barra di intestazione.

Per spostare il fotogramma, trascinate la barra di intestazione o il titolo.

![Fotogramma (stato passaggio)](frame.resources/graph-frames-hover.png "Fotogramma (stato passaggio)"){width="512px" align="center"}

+++

+++ Selezionato

Quando questa opzione è selezionata, il contorno del fotogramma viene evidenziato in blu. Il contorno diventa più spesso.

![Fotogramma (stato selezionato)](frame.resources/graph-frames-selected.png "Fotogramma (stato selezionato)"){width="512px" align="center"}

+++

## Creazione di fotogrammi

I fotogrammi possono essere aggiunti con qualsiasi tipo di grafico, in uno dei modi seguenti:

+++ Menu Nodo

Premi **Barra spaziatrice** nella vista Grafico per aprire il **menu Nodo** e seleziona la voce &#39;Fotogramma&#39; nell&#39;elenco.

Digitare `frame` nel campo di ricerca per visualizzare l&#39;elemento in superficie e trovarlo più rapidamente.

+++

+++ Scelta rapida

Se una scelta rapida da tastiera da tastiera è mappata all&#39;elemento &#39;Fotogramma&#39; nelle [Preferenze](../../../../interface/preferences-window/preferences-window.md), premere la scelta rapida da tastiera quando è attiva la visualizzazione Grafico.

+++

+++ Menu contestuale

Nella vista Grafico, premi <b>RMB</b> su qualsiasi oggetto o in uno spazio vuoto e seleziona l&#39;opzione <b>Aggiungi Fotogramma</b>.

+++

+++ Barra degli strumenti Grafico

Nella barra degli strumenti Visualizzazione grafico fare clic sul pulsante &#39;Fotogramma&#39; nella <b>Palette dei nodi</b>.

+++

+++ Libreria

Nella libreria, seleziona la categoria **Elementi del grafico**, quindi trascina l’elemento &quot;Fotogramma&quot; nella vista Grafico.

+++

### Selezioni di frame

Se una selezione è attiva in un grafico quando viene creato un fotogramma, quel fotogramma verrà regolato automaticamente in modo da includere completamente gli oggetti selezionati.

Tenendo presente questo aspetto, la creazione di fotogrammi mediante una scelta rapida da tastiera da tastiera rende ancora più veloce il fotogramma del contenuto in un grafico.

![Fotogrammi: inquadratura delle selezioni](frame.resources/graph-frames_creation.gif "Fotogrammi: inquadratura delle selezioni"){zoomable="yes" align="center"}

>[!TIP]
>
> Quando viene creato un fotogramma, la relativa proprietà &quot;Titolo&quot; diventa automaticamente attiva in modo da poter modificare immediatamente il titolo del fotogramma.

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Colorazione casuale

Quando viene creato un fotogramma, per impostazione predefinita il suo colore è impostato su una tonalità casuale.

Questo comportamento può essere attivato utilizzando un&#39;opzione dedicata nella sezione **Grafico** delle [Preferenze](../../../../interface/preferences-window/preferences-window.md#graph): &quot;Usa colori casuali durante la creazione di nuovi fotogrammi&quot;.

</td>
<td width="40%" style="border: 0;" valign="top">

![graph-fotogramma-random-colors.gif](frame.resources/graph-frames-random-colors.gif){zoomable="yes"}

</td>
</tr>
</table>


## Manipolazione dei fotogrammi

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

È possibile che i fotogrammi vengano <b>spostati</b> trascinandone la barra del titolo o dell&#39;intestazione e che vengano <b>ridimensionati</b> trascinandone i bordi o gli angoli.

L&#39;illustrazione evidenzia le zone di interazione per il panning (blu) e il ridimensionamento (giallo).

</td>
<td width="40%" style="border: 0;" valign="top">

![Fotogrammi: zone di interazione](frame.resources/graph-frames_interaction-zones.png "Fotogrammi: zone di interazione")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Aggancio alla griglia

Per impostazione predefinita, un fotogramma si aggancia alla griglia media quando viene spostato o ridimensionato.

Tieni premuto il tasto <b>Ctrl</b> (Windows) / <b>Cmd</b> (macOS) per spostare l&#39;aggancio alla griglia piccola per regolazioni più precise.

</td>
<td width="40%" style="border: 0;" valign="top">

![Fotogrammi: aggancio griglia](frame.resources/graph-frames_grid-snapping.gif "Fotogrammi: aggancio griglia"){zoomable="yes"}

</td>
</tr>
</table>

## Proprietà

Quando è selezionato un fotogramma, nell&#39;ancoraggio [Proprietà](../../../../interface/properties/properties.md) sono disponibili le seguenti proprietà:

+++ Titolo

**Titolo** in alto a sinistra nel fotogramma. È possibile attivare o disattivare la visibilità del titolo utilizzando la proprietà **Titolo visibile**.

Le dimensioni del titolo possono essere bloccate con una dimensione minima dello schermo in modo che rimanga leggibile quando si esegue lo zoom out del grafico. A tale scopo, selezionare l&#39;opzione &#39;Titoli Fotogramma&#39; nell&#39;elenco a discesa **Informazioni** della barra degli strumenti [Visualizzazione grafico](../../../../interface/the-graph-view/the-graph-view.md).

![Fotogrammi: Titolo](frame.resources/graph_frames_title.gif "Fotogrammi: Titolo"){zoomable="yes"}

+++

+++ Descrizione

La **Descrizione** è una parte di testo aggiuntiva facoltativa che può essere utilizzata per annotare il contenuto del fotogramma.

Il testo può essere formattato utilizzando i tag HTML. Per attivare e disattivare questa formattazione, fare clic sul pulsante ![](frame.resources/graph-frames_html-markup-button.png) **markup HTML**.

Ulteriori informazioni sono disponibili nella sezione Descrizione riportata di seguito.

![Fotogrammi: descrizione](frame.resources/graph-frames_description.gif "Fotogrammi: descrizione"){zoomable="yes"}

+++

+++ Colore

Il **colore Fotogramma** viene utilizzato per riempire il fotogramma nella vista Grafico. Al momento della creazione del fotogramma, per impostazione predefinita il colore è [impostato in modo casuale](#random-coloring).

Usa il selettore colore per modificare il colore. Il canale alfa del colore controlla l&#39;*opacità* del fotogramma, dove un valore pari a 0 indica che il fotogramma è completamente trasparente.

![Fotogrammi: Colore](frame.resources/graph-frames_colour.gif "Fotogrammi: Colore"){zoomable="yes"}

+++

## Descrizione

Un fotogramma può essere annotato con un testo che verrà inserito all’interno del fotogramma. Il testo è allineato a sinistra e inizia nell&#39;angolo superiore sinistro del fotogramma. Per modificare il testo, utilizzare la proprietà [Descrizione](#properties) del fotogramma.

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Standard

Il <b>Titolo</b> è visualizzato in grassetto in alto a sinistra nel fotogramma. La visibilità del titolo può essere attivata o disattivata.

Le sue dimensioni possono essere bloccate con una dimensione minima dello schermo in modo che rimanga leggibile quando si esegue lo zoom out del grafico. A tale scopo, selezionare l&#39;opzione &#39;Titoli Fotogramma&#39; nell&#39;elenco a discesa <b>Informazioni</b> della barra degli strumenti [Visualizzazione grafico](../../../../interface/the-graph-view/the-graph-view.md).

</td>
<td width="40%" style="border: 0;" valign="top">

![Fotogramma (descrizione predefinita)](frame.resources/graph-frames-descr.png "Fotogramma (descrizione predefinita)"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Formattazione HTML

È possibile formattare il testo utilizzando i tag HTML nella proprietà **Descrizione** del fotogramma. La formattazione deve essere abilitata utilizzando il pulsante ![](frame.resources/graph-frames_html-markup-button.png) **markup HTML** nella stessa proprietà.

</td>
<td width="40%" style="border: 0;" valign="top">

![Fotogramma (descrizione formattata HTML)](frame.resources/graph-frames-descr-html.png "Fotogramma (descrizione formattata HTML)"){zoomable="yes"}

</td>
</tr>
</table>

È possibile copiare e incollare questo esempio nella proprietà Description del fotogramma per verificare personalmente questa funzionalità:

```
<h2>HTML formatting</h2>

<p>This is a description formatted using <b>HTML markup</b>.</p>

<p>Formattig text makes it more <i>pleasant</i>, <font color="#CC8822">impactful</font> and <code>clearly structured</code> for users.</p>

<p><img src="image_filepath">  Images are also supported! <sup>How nice!</sup></p>
```

Di seguito è riportato un elenco di tag utili per la formattazione del testo:

+++ Tag di formattazione dei HTML

|                          |                                             |
|--------------------------|---------------------------------------------|
| Grassetto | `<b>...</b>` |
| Corsivo | `<i>...</i>` |
| Colore | `<font color="#4A567C">...</font>` |
| Paragrafo | `<p>...</p>` |
| Interruzione di riga | `<br>` |
| Intestazioni | `<h1>...</h1>`, `<h2>...</h2>` e così via |
| Immagine | `<img src="{path_to_image}">` |
| Apice | `<sub>...</sub>` |
| Elenco non ordinato (punti elenco) | `<ul>   <li>...</li>   <li>...</li>  </ul>` |
| Elenco ordinato (numeri) | `<ol>   <li>...</li>   <li>...</li>  </ol>` |
| Codice | `<code>...</code>` |


+++

## Regole di inclusione

Un oggetto viene considerato incluso in un fotogramma se soddisfa la relativa regola di inclusione. Queste regole variano a seconda dell&#39;oggetto e del caso speciale. Sono elencati di seguito.

Il simbolo giallo in ogni illustrazione rappresenta il punto o l&#39;area che deve essere interamente compreso nei limiti di un fotogramma affinché un oggetto venga incluso in quel fotogramma.

+++ Nodi

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

**punto centrale** utilizzato.

I distintivi, i connettori e le informazioni visualizzati sotto il nodo vengono tutti ignorati.

</td>
<td width="25%" style="border: 0;" valign="top">

![Inclusione Fotogramma: nodi](frame.resources/frame_inclusion_node.png "Inclusione Fotogramma: nodi")

</td>
</tr>
</table>

+++

+++ Nodi ancorati

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Viene utilizzato il **punto centrale** del nodo *host*.

Il nodo host è il nodo in cui è ancorato un nodo.

Se più nodi sono ancorati in una catena, il nodo host dell&#39;ultimo nodo ancorato viene utilizzato per l&#39;intera catena.

</td>
<td width="40%" style="border: 0;" valign="top">

![Inclusione Fotogramma: nodi ancorati](frame.resources/frame_inclusion_node_docked.png "Inclusione Fotogramma: nodi ancorati")

</td>
</tr>
</table>

+++

+++ Nodi alti

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

I nodi possono essere di height diversi, a seconda del numero di connettori di ingresso o di uscita.

Quando i connettori vengono visualizzati o nascosti, aggiunti o rimossi, il height del nodo viene regolato dal relativo *centro*.

</td>
<td width="25%" style="border: 0;" valign="top">

![Inclusione Fotogramma: nodi alti](frame.resources/frame_inclusion_node_tall.png "Inclusione Fotogramma: nodi alti")

</td>
</tr>
</table>

+++

+++ Nodi punto

Viene utilizzato il **punto centrale** del punto.\
I connettori, le icone dei portali e i nomi vengono ignorati.

![Inclusione Fotogramma: nodi punto](frame.resources/frame_inclusion_dot.png "Inclusione Fotogramma: nodi punto")

+++

+++ Commenti


<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Viene utilizzato il **punto centrale** del *rettangolo di selezione* del commento (contorno giallo).

I commenti associati non seguono le regole di inclusione per i commenti.\
Viene invece utilizzato il <b>punto centrale</b> del nodo *padre*.

I distintivi, i connettori e le informazioni visualizzati sotto il nodo vengono tutti ignorati.

</td>
<td width="50%" style="border: 0;" valign="top">

![Inclusione Fotogramma: commenti](frame.resources/frame_inclusion_comment.png "Inclusione Fotogramma: commenti")

</td>
</tr>
</table>

![Inclusione Fotogramma: commenti associati](frame.resources/frame_inclusion_comment_parented.png "Inclusione Fotogramma: commenti associati"){width="256px"}

+++

+++ Puntine

Viene utilizzata la **punta** dell&#39;icona del segnaposto.

![Inclusione Fotogramma: segnaposti di navigazione](frame.resources/frame_inclusion_pin.png "Inclusione Fotogramma: segnaposti di navigazione")

+++

+++ Fotogrammi

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Viene utilizzato il **rettangolo di selezione** del fotogramma nidificato.

Ciò significa che un fotogramma nidificato deve rientrare interamente nei limiti di un altro fotogramma per essere incluso in quest&#39;ultimo.

Il titolo viene ignorato.

</td>
<td width="40%" style="border: 0;" valign="top">

![Inclusione Fotogramma: fotogrammi nidificati](frame.resources/frame_inclusion_frame.png "Inclusione Fotogramma: fotogrammi nidificati")

</td>
</tr>
</table>

+++

## Adatta dimensione a contenuto

![Fotogrammi: Adatta dimensioni a contenuto](frame.resources/graph-frames_fit-size-to-content.png "Fotogrammi: Adatta dimensioni a contenuto")

Man mano che apportate le regolazioni nel grafico, un fotogramma potrebbe non essere più adeguato al suo contenuto. In questo caso, è possibile regolare automaticamente la posizione e le dimensioni del fotogramma in modo che si adatti all&#39;estensione del suo contenuto, con una spaziatura interna di una cella della griglia media.

A tale scopo, fare clic su **RMB** sul titolo o sulla barra di intestazione del fotogramma - vedere [Aspetto](#appearance) - e selezionare l&#39;opzione <b>Adatta dimensioni a contenuto</b> nel menu di scelta rapida.

>[!NOTE]
>
> L&#39;opzione è disponibile se almeno *un* oggetto grafico soddisfa le [regole di inclusione](../../../../interface/the-graph-view/graph-items/frame/frame.md) del fotogramma.

<table style="border: 0">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Adattamento del testo della descrizione

Se il fotogramma dispone di una descrizione, questa viene regolata in modo da utilizzare qualsiasi spazio vuoto accanto alla descrizione, se possibile.

Se nessun oggetto incluso può essere inserito in quello spazio, il height del fotogramma viene regolato ulteriormente per contenere la descrizione.

</td>
<td style="border: 0;" valign="top">

![Fotogrammi: Adatta dimensioni a contenuto (con descrizione)](frame.resources/graph-frames_fit-description.png "Fotogrammi: Adatta dimensioni a contenuto (con descrizione)")

</td>
</tr>
</table>

+++ Esempio

![Fotogrammi: Adatta dimensioni a contenuto (GIF)](frame.resources/graph-frames_fit-size-to-content.gif "Fotogrammi: Adatta dimensioni a contenuto (GIF)"){width="80%" align="left" zoomable="yes"}

+++

## Espandi automaticamente

![Fotogrammi: espansione automatica](frame.resources/graph-frames_auto-expand.png "Fotogrammi: espansione automatica")

Man mano che il grafico cresce, potrebbe essere necessario riorganizzare il contenuto dei fotogrammi. I nodi potrebbero spostarsi per fare spazio ad aggiunte o potrebbe essere necessario spaziare di più i contenuti per promuovere la leggibilità.

Per facilitare queste regolazioni, è possibile espandere automaticamente un fotogramma quando si spostano [oggetti inclusi](#inclusion-rules): tenete premuto <b>Maiusc</b> in qualsiasi punto mentre spostate un oggetto in modo che i bordi del fotogramma si adattino automaticamente per mantenere l&#39;oggetto entro i limiti.

Questo vale anche per le selezioni che possono includere più oggetti. In tal caso, il fotogramma host di ciascun oggetto verrà regolato contemporaneamente.

Se un oggetto non è completamente racchiuso nei limiti del fotogramma ma soddisfa ancora la [regola di inclusione](#inclusion-rules), il fotogramma viene regolato in modo da racchiuderlo completamente con un&#39;ulteriore spaziatura interna di una cella della griglia media non appena viene premuto il tasto <b>Maiusc</b>.

>[!NOTE]
>
> Anche se il tasto <b>Maiusc</b> può essere premuto o rilasciato in qualsiasi momento durante lo spostamento per attivare o annullare la regolazione automatica del fotogramma, *deve* essere premuto al completamento dello spostamento per applicare in modo efficace la regolazione.

+++ Esempio

![Fotogrammi: Espansione automatica (GIF)](frame.resources/graph-frames_auto-expand.gif "Fotogrammi: Espansione automatica (GIF)"){width="80%" align="left" zoomable="yes"}

+++

## Interazione indipendente con fotogrammi e contenuti

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Tieni premuto `Alt` (Windows, Linux) / `⌥` (macOS) prima di spostare un fotogramma per spostarlo indipendentemente dal suo contenuto.
Il contenuto del fotogramma rimarrà attivo durante lo spostamento del fotogramma.

</td>
<td width="40%" style="border: 0;" valign="top">

![Fotogrammi: sposta solo fotogramma](frame.resources/graph-frames-move-frame-only.gif "Fotogrammi: sposta solo fotogramma"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Tieni premuto `Alt` (Windows, Linux) / `⌥` (macOS) prima di disegnare un riquadro di selezione per ignorare il fotogramma nella selezione.\
Alla selezione verrà aggiunto solo il contenuto del fotogramma.

</td>
<td width="40%" style="border: 0;" valign="top">

![Fotogrammi: selezione solo contenuto](frame.resources/graph-frames-marquee-select-content-only.gif "Fotogrammi: selezione solo contenuto"){zoomable="yes"}

</td>
</tr>
</table>
