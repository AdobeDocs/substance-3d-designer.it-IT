---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/directional-warp.html"
breadcrumb-title: ""
description: Usa il nodo di Alterazione direzionale per applicare la distorsione direzionale alle texture per la creazione di effetti di flusso e movimento.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Directional warp
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Alterazione direzionale
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '231'
ht-degree: 9%
---

# Alterazione direzionale

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nodo atomico: alterazione direzionale](../atomic-nodes.resources/comp_directionalwarp.png "Nodo atomico: alterazione direzionale"){width="200px"}

**<b>In:</b> Nodi Atomici**

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Sposta i pixel in una direzione specifica in base a una mappa di intensità, con possibile deformazione.

Altera un input nella direzione impostata dall’utente, moltiplicato per una mappa di intensità impostata dall’utente. Funziona in modo simile a Altera, ma solo in una direzione specifica.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="directional-warp.resources/directional-warp-tooltip.gif" alt="descrizione comando per alterazione direzione" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Il nodo Altera è un nodo semplice ma utile che può essere utilizzato come base per altri effetti più avanzati. Ci sono alternative più avanzate, ad esempio altri nodi correlati di interesse sono [Sfocatura Pendenza](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/slope-blur/slope-blur.md) e [Alterazione vettoriale](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/vector-warp/vector-warp.md).



## Parametri

|  |  |
| --- | --- |
| <b>Intensità</b> *Virgola mobile* | Consente di impostare l’intensità dell’alterazione. |
| <b>Angolo di alterazione</b> *Virgola mobile* | Imposta l’angolo dell’effetto di alterazione, in numero di giri. |
| <b>modalità di filtro di input</b> *Booleano* | Controlla se per il campionamento dell&#39;<b>input</b> viene utilizzato il filtro più vicino o bilineare. |
| <b>Offset mappa intensità</b> *Virgola mobile* | Questo valore viene sottratto dai valori dell&#39;immagine <b>di input intensità</b>. |

## Connettori di ingresso

|  |  |
| --- | --- |
| <b>Input</b> *Scala di grigi/Colore* PRIMARIO | L’immagine in scala di grigio o a colori di input sulla quale deve essere applicato l’effetto di alterazione. |
| <b>Input intensità</b> *Scala di grigi* | Immagine in scala di grigio che definisce la quantità di alterazione da applicare all&#39;immagine <b>Input</b>. |


## Esempi

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Alterazione direzionale - Esempio 1](directional-warp.resources/dir-warp.gif "Alterazione direzionale - Esempio 1"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![Alterazione direzionale - Esempio 2](directional-warp.resources/dir-warp02.gif "Alterazione direzionale - Esempio 2"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![Alterazione direzionale - Esempio 3](directional-warp.resources/dir-warp03.gif "Alterazione direzionale - Esempio 3"){zoomable="yes"}

</td>
</tr>
</table>
