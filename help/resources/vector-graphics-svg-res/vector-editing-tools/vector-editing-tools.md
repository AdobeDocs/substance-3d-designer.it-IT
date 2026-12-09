---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/resources/vector-graphics-svg-resource/vector-editing-tools.html"
breadcrumb-title: ""
description: Utilizza gli strumenti di modifica vettoriale per creare e modificare la grafica SVG in Substance 3D Designer per la texture procedurale.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource > Vector editing tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Strumenti di modifica vettoriale
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1866'
ht-degree: 1%
---

# Strumenti di modifica vettoriale

Questa pagina descrive gli strumenti di modifica disponibili nel pannello [vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view) per la grafica vettoriale compatibile.


## Panoramica

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Il pannello [vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view) offre strumenti di base per la modifica vettoriale che consentono di creare o modificare la grafica vettoriale *manualmente* direttamente in [Substance 3D Designer](https://www.adobe.com/it/products/substance3d-designer.html). Questi strumenti sono particolarmente utili, ad esempio, per creare rapidamente *maschere* o *pattern*.

Gli strumenti supportano l&#39;input penna. Per sfruttare le visualizzazioni a penna, puoi [disancorare](https://docs.substance3d.com/display/SDDOC/Customizing+your+workspace) il pannello [Vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view), quindi posizionarlo e ridimensionarlo in qualsiasi configurazione più adatta per la pittura.

Le modifiche possono essere *annullate singolarmente* e tutte le altre funzioni del pannello vista 2D sono ancora *disponibili* mentre modificate l&#39;immagine vettoriale, ad esempio il pannello [Istogramma](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Histogram), [Visualizzazione affiancata](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Viewport) e [Immagine di sfondo](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Backgroundimage).

</td>
<td style="border: 0;" valign="top">

![](vector-editing-tools.resources/2dview-vectorediting-main.png){zoomable="yes"}

</td>
</tr>
</table>

>[!IMPORTANT]
>
> È possibile modificare solo [risorse grafiche vettoriali](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) che sono [nuove o importate](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources).

>[!TIP]
>
> Gli utenti con accesso ad **Adobe Illustrator** possono creare grafica vettoriale in Illustrator, quindi importare i file di Illustrator (`.ai`) in Designer per utilizzare le tavole da disegno del file direttamente nei grafici come bitmap rasterizzate.
>
> Ulteriori informazioni nella pagina dedicata: [Importazione di file Illustrator](../../ai-artboard-resource/ai-artboard-resource.md)


## Attivazione degli strumenti di modifica vettoriale

Gli strumenti di modifica vettoriale verranno attivati automaticamente nel pannello [Vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view) quando vengono soddisfatti i seguenti criteri relativi a un&#39;immagine grafica vettoriale:

* L&#39;immagine grafica vettoriale è una risorsa [nuova o importata](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources)
* La bitmap viene visualizzata nel pannello [Vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view)

È possibile creare *nuove* immagini grafiche vettoriali nei modi seguenti:

* Nel pannello [Esplora risorse](https://docs.substance3d.com/display/SDDOC/The+Explorer+Window), fate clic su RMB in un *pacchetto SBS* o in una *cartella* all&#39;interno di un pacchetto per aprire il relativo menu di scelta rapida, quindi aprite il sottomenu **Nuovo** e selezionate l&#39;opzione **SVG**
* In un [grafico](https://docs.substance3d.com/display/SDDOC/The+Graph+view), creare un [nodo SVG](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) e selezionare l&#39;opzione **Da nuova risorsa...** nel menu di scelta rapida

Verrà aperta la finestra **Nuovi dati vettoriali**, che consente di impostare *nome* e *risoluzione* della nuova risorsa grafica vettoriale.

>[!TIP]
>
> Per prestazioni ottimali con gli strumenti di modifica vettoriale, consigliamo di utilizzare immagini grafiche vettoriali con risoluzioni *pari a due*, ad esempio 128, 256, 512, 1024, ...

### Esportazione di grafica vettoriale da altri software

Designer *only* supporta la grafica vettoriale utilizzando il formato di file **SVG**.

Per ottenere la migliore compatibilità e affidabilità in Designer e nei suoi strumenti di modifica, assicuratevi che tutti gli oggetti siano convertiti in *contorni* e separati in *oggetti* separati che utilizzano *colori piatti*, in modo che *nessuno dei seguenti elementi rimanga*:

* **Testo**
* **Sfumature**
* **Pattern** (sia per i riempimenti che per i contorni del tratto)
* **Stili**

Gli utenti di **Adobe Illustrator** possono fare riferimento all&#39;immagine allegata per le impostazioni di esportazione consigliate di SVG *.*

+++ Opzioni di esportazione di Adobe Illustrator

![Opzioni di esportazione di Illustrator per SVG](vector-editing-tools.resources/demo-svg.png "Opzioni di esportazione di Illustrator per SVG"){width="80%" align="center" zoomable="true"}

+++

>[!NOTE]
>
> Per ulteriori informazioni sulle limitazioni di SVG, sull&#39;esportazione da altri software e sulle proprietà di SVG in Designer, consultare la sezione [risorsa Grafica vettoriale (SVG)](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md).


## Strumenti

Gli strumenti e le opzioni di pittura sono disposti in *barre degli strumenti* nel pannello [Vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view). Queste barre degli strumenti possono essere riposizionate su *qualsiasi lato* del pannello o come *barra degli strumenti mobile*, facendo clic e tenendo premuto **LMB** sulla relativa *maniglia*, visualizzata come tripla riga, quindi rilasciando **LMB** nella posizione desiderata.

Quando sono attivati gli strumenti di modifica vettoriale, vengono visualizzate due barre degli strumenti:

* **Selezione strumento** **barra degli strumenti**: consente di *selezionare uno strumento* e *i colori di riempimento/contorno* e per impostazione predefinita viene posizionato sul lato *sinistra* del pannello vista 2D
* **Barra degli strumenti opzioni**: consente di impostare le *opzioni* per lo *strumento attualmente selezionato* e per impostazione predefinita viene posizionato sul lato *superiore* del pannello vista 2D

Le scelte rapide da tastiera consentono di accedere rapidamente agli strumenti e sono contrassegnate di seguito tra parentesi dopo il nome dello strumento/funzione:

+++ Selezione del colore

![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-primary.png)![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-secondary.png) La **Selezione colore** *miniature* consente di definire un colore di *riempimento* e di *contorno* per le forme vettoriali. Puoi aprire l&#39;**Editor colori** per ciascuno di questi colori nei modi seguenti:

* **Colore riempimento:** Fare clic sulla miniatura del colore *riempimento* (in alto) oppure fare doppio clic su LMB nell&#39;area di lavoro

* **Colore contorno:** Fare clic sulla miniatura del colore *contorno* (in basso) oppure *tenere premuto Ctrl* e fare doppio clic su LMB sull&#39;area di lavoro

I colori impostati verranno quindi applicati alle *forme attualmente selezionate*.

Se il colore *contorno* corrente è *nero*, ovvero luminanza 0 o RGB (0, 0, 0), *non* verrà applicato alle forme selezionate finché non si farà *clic sulla miniatura del colore di contorno*.

+++

+++ Trasformazione

![Strumento di trasformazione](vector-editing-tools.resources/2dview-vectorediting-transformation.png "Strumento di trasformazione"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-transformation.png) Lo strumento **Trasformazione** (V) può selezionare le forme, che vengono quindi incluse in un gizmo di trasformazione.\
Questo gizmo consente di eseguire le seguenti azioni:

| Azione | Descrizione |
| :-- | :-- |
| **Sposta** | Fai clic e tieni premuto *LMB all&#39;interno* del gizmo. |
| **Scala** | Fai clic e tieni premuto LMB su una delle *maniglie quadrate* lungo il gizmo per *ridimensionare* l&#39;oggetto in orizzontale, verticale o in entrambe le direzioni. Per impostazione predefinita, il ridimensionamento viene eseguito relativamente alla maniglia sul lato *opposto* del gizmo. Puoi tenere premuto il tasto Alt per eseguire il ridimensionamento in relazione al *centro* del gizmo e tenere premuto il tasto Maiusc per *bloccare* la larghezza/il height del gizmo *rapporto*. |
| **Ruota** | Fai clic e tieni premuto LMB accanto a una delle *maniglie quadrate* lungo il gizmo, *fuori* il gizmo. |

+++

+++ Nodo

![Strumento nodo](vector-editing-tools.resources/2dview-vectorediting-node.png "Strumento nodo"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-node.png) Lo strumento **Nodo** (A) consente di selezionare singoli vertici (ad esempio nodi) della forma selezionata e di modificarne la posizione e le maniglie, nonché di aggiungere e rimuovere vertici. Una volta selezionata una forma, è possibile eseguire le seguenti azioni:

| Azione | Descrizione |
| :-- | :-- |
| **Aggiungi vertice** | Ctrl+LMB sul contorno della forma |
| **Rimuovi vertice** | Ctrl+LMB sul vertice |
| **Sposta vertice** | Tieni premuto LMB sul vertice |
| **Spostare le maniglie del vertice** | Tieni LMB sulla maniglia |
| **Sposta la maniglia del vertice in modo indipendente** | Tieni premuto Alt+LMB sulla maniglia. Tieni presente che le maniglie verranno *scollegate* oltre questo punto finché non saranno *reimpostate* |
| **Ripristina maniglie** | Fai clic su Alt+LMB sul vertice. Le maniglie verranno reimpostate sulla *posizione del vertice* |
| **Spostare le maniglie di reimpostazione dei vertici** | Tieni premuto Alt+LMB sul vertice. Verranno visualizzati *handle collegati* |

+++

+++ Forma

![Strumento Forma](vector-editing-tools.resources/2dview-vectorediting-main.png "Strumento Forma"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icons-shape.png) Lo strumento **Forme** (M) offre una serie di forme primitive, utilizzando il colore corrente di *riempimento*, che possono essere create e modificate:

* Rettangolo
* Ellisse
* Rettangolo arrotondato: gli angoli arrotondati hanno un raggio bloccato.
* Poligono: crea un ottagono.

Per disegnare un elemento di base, tenete premuto LMB in un punto qualsiasi dell&#39;area di lavoro da uno dei suoi *angoli*. Tieni premuto Alt+LMB per disegnare la forma dal suo *centro*.

+++

+++ Penna

![Strumento Penna](vector-editing-tools.resources/2dview-vectorediting-pen.png "Strumento Penna"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-pen.png) Lo strumento **Penna** (P) consente di disegnare una nuova forma personalizzata utilizzando il colore corrente di *riempimento*. Sono disponibili due modalità: **Percorso** e **&#x200B;**.

**PERCORSO**

La forma viene disegnata con un vertice alla volta. Sono disponibili i seguenti controlli:

| Azione | Descrizione |
| :-- | :-- |
| **Aggiungere un vertice diritto di attacco/stacco** | Fare clic su LMB |
| **Aggiungere il vertice di attacco/stacco della curva** (tangenti allineate) | Tieni premuto LMB e trascina |
| **Aggiungere il vertice di attacco/stacco della curva** (tangenti non allineate) | Tieni premuto LMB e trascina, quindi tieni premuto Alt+LMB |
| **Aggiungi vertice interno/esterno della curva** | Come il vertice di attacco/stacco della curva (tangenti non allineate), ma la linea di stacco deve essere posizionata *sopra il nuovo vertice* |
| **Aggiungi vertice in entrata/in uscita retto** | Tieni premuto Alt+LMB e trascina |
| **Chiudi forma al vertice successivo** | Tieni premuto Ctrl |
| **Chiudi forma nel vertice corrente** | Premi Invio o fai clic su LMB sul *primo vertice* della forma corrente |

**&#x200B;**

Consente di disegnare le forme direttamente trascinando la penna sull&#39;area di lavoro tenendo premuto LMB.

I vertici vengono *posizionati automaticamente* lungo il tratto in modo che il tracciato risultante corrisponda il più possibile al tratto. La forma è *chiusa automaticamente* al termine del tratto, collegando il primo vertice all&#39;ultimo del tratto.

+++

+++ Estrusione

![Strumento Estrusione](vector-editing-tools.resources/2dview-vectorediting-extrude.png "Strumento Estrusione"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude.png) Lo strumento **Estrusione** (E) *aggiunge* una forma con un *diametro impostato*, disegnata lungo un tracciato utilizzando la *modalità di disegno* selezionata e applica il risultato nell&#39;area di lavoro seguendo la *modalità di unione* impostata nella barra degli strumenti delle opzioni.

Sono disponibili le seguenti modalità di disegno:

| Modalità di disegno | Descrizione |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-freeformpng.png) **Figura a mano libera** | Disegna la forma *direttamente trascinando* la penna sull&#39;area di lavoro tenendo premuto LMB.<br>La forma viene aggiunta insieme alla fine del tratto. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-polygonal.png) **Poligonale** | Disegna la forma *un volto alla volta* facendo clic su LMB per aggiungere un angolo.<br>La forma viene aggiunta quando si preme il tasto Invio.<br><br>La forma disegnata può essere controllata utilizzando i seguenti parametri:<ul><li><b>Dimensioni</b>: controlla il diametro della forma radiale disegnata nella posizione del cursore.</li><li><b>Smoothness</b>: controlla di quanto deve essere *smussata e semplificata* la forma disegnata quando sommata insieme alla fine del tratto.</li></ul> |

Al termine del disegno, la forma viene aggiunta e unita alla forma attualmente selezionata utilizzando una delle *modalità di unione* disponibili:

| Modalità di unione | Descrizione |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-nomerge.png) **Nessuna unione** | La forma viene disegnata *sopra* della forma selezionata come *oggetto separato*. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-union.png) **Unione** | La forma è *aggiunta* alla forma selezionata. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-subtract.png) **Sottrazione** | La forma selezionata è *ritagliata*. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-intersection.png) **Intersezione** | Restano solo le *parti sovrapposte* della forma nuova e selezionata. |

+++


## Operazioni sulle forme

![Operazioni forma](vector-editing-tools.resources/2dview-vectorediting-shape-operations.png "Operazioni forma"){zoomable="yes"}

Oltre agli strumenti elencati in precedenza, è possibile eseguire diverse operazioni su *forme selezionate*, utilizzando il menu di scelta rapida disponibile quando si fa clic su RMB. Quasi tutte queste operazioni hanno una scelta rapida da tastiera da tastiera (tra parentesi) e sono organizzate nelle seguenti categorie:

+++ Aggiunta e rimozione di forme

| Azione | Scelta rapida | Descrizione |
| :-- | :-- | :-- |
| **Copia selezione** | Ctrl + C | Copia le forme selezionate negli Appunti |
| **Taglia selezione** | Ctrl + X | Copia le forme selezionate negli Appunti e *rimuovi* le forme |
| **Incolla** | Ctrl + V | Crea la forma copiata attualmente negli Appunti, nella *posizione del cursore* |
| **Incolla nella stessa posizione** | Ctrl + Maiusc + V | Crea la forma copiata attualmente negli Appunti, nella *posizione della forma copiata* |
| **Elimina selezione** | Elimina | Rimuovi le forme selezionate |

+++

+++ Disposizione delle forme

Le forme sono disposte in una *pila*, che imposta l&#39;*ordine* delle forme nell&#39;area di lavoro, ovvero il livello superiore. Per impostazione predefinita, vengono create nuove forme *sopra* l&#39;area di lavoro e i seguenti controlli consentono di modificare questa disposizione:

| Azione | Scelta rapida | Descrizione |
| :-- | :-- | :-- |
| **Porta in primo piano** | Home | *Alza* le forme selezionate nella *parte superiore* della serie di forme |
| **Porta avanti** | Pagina su | *Solleva* le forme selezionate di *un livello* nella serie di forme |
| **Porta indietro** | Pagina giù | *Abbassa di* un livello *le forme selezionate nella pila delle forme* |
| **Porta in secondo piano** | Fine | *Abbassa* le forme selezionate nella parte *inferiore* della serie di forme |

+++

+++ Invia a nuova immagine SVG

È possibile utilizzare le forme nell&#39;immagine corrente per creare una *nuova [risorsa SVG](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)* nel [pacchetto](../../../before-you-start/overview/overview.md) corrente. A tal fine sono disponibili le seguenti azioni:

| Azione | Descrizione |
| :-- | :-- |
| **Copia selezione nel nuovo SVG** | Crea una nuova risorsa SVG e copia le forme selezionate *in posizione* in questa nuova immagine. |
| **Taglia selezione su nuovo SVG** | Crea una nuova risorsa SVG, copia le forme selezionate *in posizione* in questa nuova immagine e *le rimuove* dall&#39;*immagine corrente*. |

+++
