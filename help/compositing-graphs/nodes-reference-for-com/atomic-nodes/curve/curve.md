---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/curve.html"
breadcrumb-title: ""
description: Utilizza il nodo Curva per regolare i valori della texture utilizzando curve personalizzabili per un controllo preciso del colore e della luminosità.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Curve
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Curva
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '608'
ht-degree: 2%
---

# Curva

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nodo atomico: curva](../atomic-nodes.resources/comp_curve.png "Nodo atomico: curva"){width="200px"}

<b>In:</b> Nodi Atomici

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Modifica i valori di un’immagine utilizzando una curva personalizzata.

Il nodo fornisce un&#39;interfaccia per la modifica della tonalità dell&#39;immagine, simile ad altre applicazioni di modifica delle immagini 2D. L&#39;utente può posizionare punti e regolare le curve di Bezier per rimappare l&#39;input, che può essere in scala di grigio o a colori.È particolarmente utile quando viene utilizzato con le transizioni di sfumatura per rimapparle a un profilo di height specifico, in quanto consente di modellare con estrema precisione i profili di smusso e simili.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="curve.resources/curve-tooltip.gif" alt="descrizione comando curva" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

A differenza della maggior parte degli altri nodi, il nodo Curva non dispone di un&#39;interfaccia standard tipica con cursori e parametri, ma presenta invece un editor di curve completo. Vedere la sezione espandibile riportata di seguito su come utilizzarlo.

[Ciò significa tuttavia che nessuno dei parametri di un nodo Curva può essere esposto a un grafico secondario](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md). L&#39;unica opzione disponibile è quella di utilizzare un [switch multiplo](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md) per passare da un profilo di curva all&#39;altro.



## Parametri

|  |  |
| --- | --- |
| <b>Applica/Esporta curva</b> *Booleano* | Consente di copiare la curva utente nell&#39;output invece di applicarla all&#39;immagine di input |
| <b>Indirizzamento della curva</b> *Booleano* | Questo parametro determina il modo in cui vengono gestiti i pixel HDR che non rientrano nell’intervallo [0, 1] nell’input: bloccati o piegati fino a [0, 1]. |
| <b>Curva</b> *Matrice di chiavi di curva* | Curva personalizzata utilizzata per mappare i valori in scala di grigio di input.   Può essere modificato utilizzando l&#39;[editor curva](#curve-editor). |

## Editor curva

### Creare e spostare un punto

Per creare un punto, fate doppio clic in un punto qualsiasi della vista Curva:

![](curve.resources/createmovepoint.gif)

### Controllo dell&#39;influenza di un punto

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Per ottenere risultati precisi, i nodi della curva offrono diverse modalità per ciascun punto:

</td>
<td style="border: 0;" valign="top">

![](curve.resources/curvepointsmodes.gif){zoomable="yes"}

</td>
</tr>
</table>

![](curve.resources/reset.png){width="20px"} Reimpostare la modalità punto sul valore predefinito.

![](curve.resources/lock.png){width="20px"} Bloccare e sbloccare i due gestori Bezier in modo che l&#39;utente possa spostarli insieme o in modo indipendente.

![](curve.resources/bezier_both.png){width="20px"} Entrambi i lati del punto sono controllati da un gestore di Bezier.

![](curve.resources/bezier_r.png){width="20px"} Il lato destro del punto è controllato da un gestore di Bezier mentre il lato sinistro rimane piatto.

![](curve.resources/bezier_l.png){width="20px"} Il lato sinistro del punto è controllato da un gestore di Bezier mentre il lato destro rimane piatto.

![](curve.resources/flat.png){width="20px"} I lati dei punti rimangono piatti

### Mostra istogramma di input

È possibile visualizzare o nascondere l&#39;istogramma dell&#39;input facendo clic su ![](curve.resources/histogram.png){width="20px"}.

![](curve.resources/input_histogram.png)

### Controllo individuale di ciascun canale (input colore)

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Quando immettete è un nodo di colore, potete regolare la curva per ciascun canale:

Seleziona la curva da regolare nell’elenco a discesa in alto a destra:

</td>
<td style="border: 0;" valign="top">

![](curve.resources/channels_curves.png){zoomable="yes"}

</td>
</tr>
</table>

In modalità Curva RGB, puoi attivare e disattivare le singole curve dei canali facendo clic su ![](curve.resources/channels.png){width="20px"}.



### Allineamento, specchiatura e capovolgimento

Se fate clic con il pulsante destro del mouse sulla vista curva, verranno visualizzate altre opzioni.

* **Allinea in alto:** Allinea orizzontalmente i punti selezionati a quello più alto.
* **Allinea al centro:** Allinea orizzontalmente i punti selezionati al height medio della selezione.
* **Allinea in basso:** Allinea orizzontalmente i punti selezionati con quello più basso.
* **Distribuisci orizzontalmente/verticalmente:** Distribuisci i punti sull&#39;asse selezionato
* **Capovolgi in orizzontale/verticale:** capovolgi i punti selezionati in base all&#39;asse selezionato.
* **Specchiatura orizzontale/verticale:** Specchiatura dell&#39;intera curva, in base all&#39;asse selezionato

### Scelte rapide da tastiera

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>LMB + Trascina</b>

Disegnate una casella di selezione.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Maiusc + Trascina</b>

Vincola lo spostamento sull’asse X o Y.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/shift_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Alt + LMB + Trascina</b>

Interrompi temporaneamente le maniglie per spostarle in modo indipendente.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/alt_lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Regolare l’inquadratura della curva

Durante l’ottimizzazione dei gestori, potreste trovarvi in un caso in cui un gestore si trova sopra la vista curva.

In tal caso, è possibile utilizzare il pulsante ![](curve.resources/fit.png){width="20px"} per adattare le dimensioni al contenuto.

Il pulsante ![](curve.resources/frame.png){width="20px"} consente di ripristinare il livello di zoom su 1.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/adjust_frame.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>


## Connettori di ingresso

|  |  |
| --- | --- |
| <b>Input</b> *Scala di grigi/Colore* PRIMARIO | Immagine da elaborare. |


## Esempi

*Disponibile a breve.*
