---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/levels.html"
breadcrumb-title: ""
description: Utilizza il nodo Livelli per regolare la luminosità, il contrasto e la gamma tonale delle texture per la correzione e il miglioramento del colore.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Levels
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Livelli
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '552'
ht-degree: 3%
---

# Livelli

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nodo atomico: Livelli](../atomic-nodes.resources/comp_levels.png "Nodo atomico: Livelli"){width="200px"}

<b>In:</b> Nodi Atomici

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Regola la gamma tonale globale e il bilanciamento del colore di ombre, mezzitoni e luci di un’immagine.

Il nodo Livelli consente di rimappare i toni di un input impostando i fattori di modifica dell’input e dell’output, presentati in un’interfaccia istogramma familiare ad altri editor di immagini 2D.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="levels.resources/levels-tooltip.gif" alt="descrizione comandi livelli" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

È uno dei nodi principali e più utili di Substance 3D Designer ed è molto spesso utilizzato per rielaborare e regolare i valori in un grafico, in quanto fornisce l’interfaccia più precisa e precisa per modificare i valori.

Sebbene si tratti di un nodo importante, in alcuni casi l&#39;interfaccia può essere un po&#39; scomoda, quindi assicuratevi di esaminare [Livelli automatici](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/auto-levels/auto-levels.md), [Contrasto/Luminosità](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/contrast-luminosity/contrast-luminosity.md) e [Scansione istogramma](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-scan/histogram-scan.md) per trovare alternative.



Il nodo offre due interfacce per regolarne i valori: istogramma e cursori. Puoi passare da uno all’altro con il pulsante più a destra nella barra di intestazione &quot;Parametri specifici&quot;:

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Il pulsante giallo evidenziato alterna l’interfaccia tra i cursori dei valori dell’istogramma (in alto) (in basso)

</td>
<td width="66.67%" style="border: 0;" valign="top">

![](levels.resources/levels-2-1.png)

![](levels.resources/levels-1-1.png)

</td>
</tr>
</table>

|  |  |
| --- | --- |
| <b>Livello in entrata basso</b> *Virgola mobile/Virgola mobile4* | Definisce i livelli di scarsa illuminazione dell&#39;immagine di input. Modifica i valori di input Bassi in modo che diventino nero intero. |
| <b>Livello in entrata alto</b> *Virgola mobile/Virgola mobile4* | Definisce i livelli di luce dell&#39;immagine di input.  Modifica l’input con valori alti per rendere il bianco intero. |
| <b>Livello in entrata medio</b> *Virgola mobile/Virgola mobile4* | Definisce i livelli dei mezzitoni dell’immagine di input.  Modifica i valori di input di Mid in modo che diventino grigio medio. |
| <b>Livella in basso</b> *Virgola mobile/Virgola mobile4* | Definisce i livelli di scarsa illuminazione dell&#39;immagine di output.  Blocca i valori di nero di output per impostare il limite. |
| <b>Livello in uscita alto</b> *Virgola mobile/Virgola mobile4* | Definisce i livelli di luce dell’immagine di output.  Blocca i valori bianchi di output per impostare il limite. |
| <b>Morsetto intermedio</b> *Booleano* | Determina se il valore di input Trasforma è bloccato su [0, 1] prima di calcolare il livello di output. |

## Guida all’uso

Guardate questa panoramica video del nodo Livelli e del relativo editor di istogrammi:

### Azioni rapide

Nella barra di intestazione &quot;Parametri specifici&quot;, potete trovare dei pulsanti per accedere alle funzioni più comode dell’istogramma:

![Azioni rapide nodo Livelli](levels.resources/levels-2.png "Azioni rapide nodo Livelli")

<b>1 - Inverti:</b> scambia i valori dei parametri &#39;Livello in uscita basso&#39; e &#39;Livello in uscita alto&#39;.

<b>2 - Livello automatico:</b> regola automaticamente i valori dei parametri &#39;Livello in entrata basso&#39; e &#39;Livello in entrata alto&#39; rispettivamente sul valore più basso e più alto presente nell&#39;immagine.

<b>3 - Cambia interfacce:</b> Alterna l&#39;editor dell&#39;istogramma e quello del cursore.

### Istogramma

L’editor di istogrammi è destinato a regolazioni visive e rapide, in cui non sono realmente necessari valori accurati e l’esposizione dei parametri non è importante. In genere è il modo più rapido e facile di lavorare con i livelli.

![](levels.resources/levels-histo.gif)

A seconda del tipo di input (a colori o in scala di grigi), potete utilizzare il menu a discesa sopra l’istogramma per scegliere il canale da modificare.

### Cursori

L&#39;editor dei cursori elimina qualsiasi editor visivo e presenta solo cursori numerici, utili soprattutto se desideri bloccare o ridefinire valori molto esatti o se desideri [esporre uno di questi parametri](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md), poiché questo è possibile solo nell&#39;editor dei cursori.

I cursori variano a seconda dell’input di un colore o di una scala di grigi: gli input di colore creano 4 cursori separatamente per ciascun canale RGBA; la scala di grigi ha un solo cursore, rendendo più facile lavorare. Per una spiegazione su ogni cursore, consultate l’Elenco dei parametri sopra riportato.

## Connettori di ingresso

|  |  |
| --- | --- |
| <b>Input</b> *Scala di grigi/Colore* PRIMARIO | Immagine da elaborare. |


## Esempi

*Disponibile a breve.*
