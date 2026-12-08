---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/interface/the-graph-view/graph-items/dot-node.html"
breadcrumb-title: ""
description: Utilizzate i nodi punto e i nodi portale in Substance 3D Designer per creare punti di connessione e organizzare il flusso del grafico.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Nodo punto (anche portale)
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '567'
ht-degree: 0%
---

# Nodo punto (anche portale)

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Elemento grafico: nodo punto (anche portale)](../graph-items.resources/graphatomic_dot.png "Elemento grafico: nodo punto (anche portale)"){width="200"}

</td>
<td width="75%" style="border: 0;" valign="top">

Il nodo **Punto** è un helper che consente di semplificare e ottimizzare i grafici reindirizzando e raggruppando le connessioni. È particolarmente utile per i grafici con molte connessioni lunghe che operano su altre connessioni o nodi.

Una coppia di nodi punto può essere utilizzata come **portali** per nascondere una connessione che si estende su lunghe distanze o in luoghi in cui l&#39;instradamento della connessione risulterebbe complesso.

</td>
</tr>
</table>

## Creazione di nodi punto

I nodi punto possono essere aggiunti in qualsiasi tipo di grafico, in uno dei seguenti modi:

+++ Inserisci sul collegamento

Tieni premuto il tasto **Alt** mentre posizioni il puntatore del mouse su una connessione per visualizzare l&#39;anteprima del nodo Punto, quindi fai clic su LMB per aggiungere un nodo Punto alla connessione in quella posizione.

![Inserimento di un nodo punto](dot-node.resources/dot-node-insert-optim.gif "Inserimento di un nodo punto"){zoomable="yes" align="center"}

+++

+++ Connettore nodo

Premi il tasto **Alt** mentre trascini una nuova connessione da un connettore nodo per inserire un nodo Punto in quella posizione.

Puoi continuare a trascinare la nuova connessione e ripetere l&#39;operazione per instradarla come preferisci.

![Punto: creazione dal connettore](dot-node.resources/graph-dot_create-from-connector.gif "Punto: creazione dal connettore"){width="80%" zoomable="yes" align="center"}

+++

+++ Menu Nodo

Premi **Barra spaziatrice** per visualizzare il menu **Nodo**, quindi seleziona l&#39;elemento &#39;Punto&#39; o digita `dot` nel campo di ricerca per far apparire l&#39;elemento e trovarlo più rapidamente.

![Nodo punto nel menu Nodo](dot-node.resources/dot-node-insert-menu.png "Nodo punto nel menu Nodo"){width="80%" zoomable="yes" align="center"}

+++

>[!TIP]
>
> Quando viene creato un nodo Punto, la relativa proprietà &#39;Nome&#39; diventa automaticamente attiva in modo da poter modificare immediatamente il nome del nodo.

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## Unione dei collegamenti

Tenete premuto **Alt** mentre spostate un nodo Punto sui collegamenti provenienti dalla stessa origine del nodo Punto per unirli.

</td>
<td width="40%" style="border: 0;" valign="top">

![Unione dei collegamenti](dot-node.resources/dot-node-congrenate-links-optim.gif "Unione dei collegamenti"){zoomable="yes"}

</td>
</tr>
</table>

## Portali

<table style="border: 0">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

![Nodo punto come portale - icona](dot-node.resources/dot-node-portal.png "Nodo punto come portale - icona")

</td>
<td width="85%" style="border: 0;" valign="top">

I nodi punto possono essere utilizzati come **portali** per inviare dati su lunghe distanze nel grafico senza avere un lungo e ingombrante collegamento che ne compromette la leggibilità. In questo modo si nasconde il collegamento tra i nodi punto.

</td>
</tr>
</table>

![Nodo punto come portale](dot-node.resources/dot-node-portal-demo.gif "Nodo punto come portale"){width="80%" zoomable="yes" align="center"}

### Creazione di portali

Viene creato automaticamente un portale tra due nodi punto, un trasmettitore e un ricevitore, quando viene denominato il nodo punto del trasmettitore. Per assegnare un nome a un nodo Punto, è necessario impostare un identificatore univoco nella relativa proprietà **Nome**.

Quando in un grafico sono presenti uno o più nodi punto denominati, qualsiasi nodo punto può essere collegato ad esso come ricevitore mediante:

* creazione di un collegamento tra l&#39;input del ricevitore e l&#39;output di un trasmettitore;
* Selezione del nome del trasmettitore nella proprietà **Portale di input** del ricevitore.

La duplicazione o la copia dei ricevitori mantiene la loro connessione al trasmettitore come portale.

### Identificazione dei portali

I nodi punto utilizzati come portali dispongono di un&#39;icona di segnale wireless posizionata accanto al connettore utilizzato come portale.

Quando si seleziona un nodo Punto utilizzato come portale, le connessioni nascoste ad altri portali vengono visualizzate come linea tratteggiata.

### Eliminazione di portali

Un portale viene eliminato quando il **Nome** del trasmettitore viene cancellato o quando la connessione nascosta viene eliminata da:

* selezione di un portale, quindi selezione della connessione nascosta ed eliminazione;
* Selezionare il ricevitore e premere il pulsante **X** accanto al menu a discesa **Portale di input** nelle proprietà.

>[!IMPORTANT]
>
> L&#39;utilizzo di nodi punto come portali non è supportato nei [grafici FX-Map](../../../../function-graphs/fxmaps/fxmaps.md).

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### Esercitazione

È stata creata un’esercitazione dedicata ai nodi Punto come portali. Fai clic sulla miniatura per guardarla su YouTube.

</td>
<td width="50%" style="border: 0;" valign="top">

[![dot-node-portal-tutorial.jpg](dot-node.resources/dot-node-portal-tutorial.jpg)](https://www.youtube.com/watch?v=n8ihB3YBRPo)

</td>
</tr>
</table>
