---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/interface/the-graph-view/graph-items/comment.html"
breadcrumb-title: ""
description: Aggiungere commenti ai grafici di Substance 3D Designer per documentare il flusso di lavoro e spiegare le connessioni ai nodi.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Comment
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Commento
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '351'
ht-degree: 1%
---

# Commento

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Elemento grafico: Commento](../graph-items.resources/graphatomic_comment.png "Elemento grafico: Commento"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Un commento è semplicemente un testo mobile che può essere inserito ovunque in un grafico.

Questo metodo consente di annotare e spiegare parti di un grafico. La proprietà <b>Description</b> contiene il testo visualizzato.

</td>
</tr>
</table>

>[!NOTE]
>
> I commenti hanno un’interruzione di riga automatica che mira a ridurne al minimo l’impatto in un grafico.

## Creazione di commenti

Il tipo di commento predefinito viene inserito indipendentemente dai nodi nel grafico.

Può essere creato nei modi seguenti:

+++ Menu Nodo

Premi **Barra spaziatrice** nella vista Grafico per aprire il **menu Nodo** e seleziona la voce &quot;Commento&quot; nell&#39;elenco.

Digitare `comment` nel campo di ricerca per visualizzare l&#39;elemento in superficie e trovarlo più rapidamente.

+++

+++ Scelta rapida

Se una scelta rapida da tastiera da tastiera è mappata all&#39;elemento &quot;Commento&quot; nelle [Preferenze](../../../../interface/preferences-window/preferences-window.md), premi la scelta rapida da tastiera quando è attiva la visualizzazione Grafico.

+++

+++ Menu contestuale

Nella vista Grafico, premi **RMB** su qualsiasi oggetto o in uno spazio vuoto e seleziona l&#39;opzione **Aggiungi commento**.

+++

+++ Barra degli strumenti Grafico

Nella barra degli strumenti Visualizzazione grafico fare clic sul pulsante &#39;Commento&#39; nella **Palette dei nodi**.

+++

+++ Libreria

Nella libreria, seleziona la categoria **Elementi del grafico**, quindi trascina l’elemento &quot;Commento&quot; nella vista del grafico.

+++

>[!TIP]
>
> Quando viene creato un commento, la relativa proprietà &quot;Descrizione&quot; diventa automaticamente attiva in modo da poter modificare immediatamente il testo del commento.

## Commenti associati

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Un commento dipendente è un commento che è *associato a un nodo specifico* nel grafico in modo che quando il nodo viene spostato, segue il commento e quando il nodo viene eliminato, il commento viene eliminato insieme a esso.

I commenti creati quando è selezionato un nodo *singolo* o tramite il menu di scelta rapida di un singolo nodo vengono associati a tale nodo.

Passando il mouse su un commento dipendente, viene evidenziato il nodo a cui è collegato.

</td>
<td width="30%" style="border: 0;" valign="top">

![Commenti: commenti principali](comment.resources/graph-comment_parented.gif "Commenti: commenti principali"){zoomable="yes"}

</td>
</tr>
</table>

## Formattazione HTML

Il testo può essere formattato utilizzando i tag HTML. Questa formattazione viene attivata tramite il pulsante ![](comment.resources/graph-frames_html-markup-button.png) <b>markup HTML</b> nella proprietà <b>Descrizione</b> del commento.

>[!TIP]
>
> Ulteriori informazioni su questa funzione sono disponibili nella sezione <b>Descrizione</b> della documentazione di [Fotogrammi](../../../../interface/the-graph-view/graph-items/frame/frame.md).

![Commenti: markup HTML](comment.resources/graph-comment_html-markup.gif "Commenti: markup HTML"){zoomable="yes" align="center"}
