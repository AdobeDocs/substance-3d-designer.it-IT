---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: Utilizzate il nodo Bitmap per importare e utilizzare immagini bitmap come texture nei grafici di composizione delle Substance.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bitmap
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---

# Bitmap

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nodo atomico: Bitmap](../atomic-nodes.resources/comp_bitmap.png "Nodo atomico: Bitmap"){width="200px"}

<b>In:</b> Nodi Atomici

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Carica una [risorsa bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) nel grafico.

Questo nodo viene utilizzato per importare una [bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#b) nel grafico oppure per creare una nuova bitmap da utilizzare con gli [strumenti di pittura bitmap](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

Esistono alcuni modi per creare questo nodo e tutti richiedono che tu comprenda[la differenza tra il collegamento e l&#39;importazione delle risorse.](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="descrizione comando bitmap" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Potete creare il nodo da zero o rilasciando una [bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#b) in un formato supportato nella vista Grafico.

>[!TIP]
>
> Le bitmap generate o importate a 8 bit possono essere colorate con [strumenti di pittura bitmap](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) nel dock [Vista 2D](../../../../interface/2d-view/2d-view.md).

>[!IMPORTANT]
>
> Questo nodo dipende da una risorsa esterna, pertanto è necessario tenere presente alcuni punti quando si lavora con queste risorse:
> 
> * I nodi bitmap possono restituire colore o scala di grigi, ma per impostazione predefinita il colore viene applicato anche se la risorsa è una bitmap in scala di grigi. Questo può influire sulle prestazioni e sulla complessità del grafico, quindi assicuratevi sempre di passare al [metodo colore](#parameters) in scala di grigi, se necessario.
> * L&#39;eliminazione di un nodo bitmap non comporta l&#39;eliminazione della [risorsa bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) nel [pacchetto](../../../../learning-tutorials/essentials/glossary/glossary.md#p). È necessario eseguire questa operazione manualmente in [Explorer](../../../../interface/the-explorer-window/the-explorer-window.md).
> * D&#39;altra parte, prestare attenzione quando si elimina una [risorsa bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) in Esplora risorse: funzionerà ancora nel grafico per quella sessione poiché è mantenuta nella cache, ma la risorsa verrà contrassegnata come mancante al successivo caricamento del [pacchetto](../../../../learning-tutorials/essentials/glossary/glossary.md#p).
> * Quando un grafico a Substance è [cucinato](../../../../learning-tutorials/essentials/glossary/glossary.md#c), la risoluzione della bitmap verrà fissata in base alla sua risoluzione all&#39;interno del grafico e non in base alle sue dimensioni originali. Si consiglia di verificare che il parametro &#39;Output size&#39; [base](../../../../learning-tutorials/essentials/glossary/glossary.md#b) di un nodo Bitmap utilizzi il [metodo di ereditarietà](../../../../learning-tutorials/essentials/glossary/glossary.md#i) &#39;Absolute&#39; e che il nodo sia seguito da un nodo [Trasforma 2D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md) impostato su &#39;Relative to parent&#39; (ovvero, la risoluzione del grafico host).


## Parametri

|  |  |
| --- | --- |
| <b>Metodo colore</b><br>Booleano | Determina il tipo di output del nodo da restituire a colori o in scala di grigio. |
| <b>Percorso risorsa PKG</b><br>Stringa | Percorso della risorsa [Bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) a cui fa riferimento il nodo.   Si consiglia di non digitare manualmente ma di copiare una risorsa dall&#39;elenco delle cartelle e incollarla nel campo di testo del parametro oppure di trascinare una risorsa bitmap direttamente da [Esplora risorse](../../../../interface/the-explorer-window/the-explorer-window.md) nel nodo Bitmap del grafico. |
| <b>Modalità Ridimensionamento</b><br>Intero | Controlla le dimensioni della bitmap nell&#39;area di lavoro di output:<ul><li><b>Allungamento:</b> Allungamento la bitmap per riempire completamente l&#39;area di lavoro.</li><li><b>Mantieni proporzioni:</b> ridimensionate l&#39;immagine per adattarla all&#39;area di lavoro mantenendo le proporzioni originali.</li><li><b>Nessun ridimensionamento:</b> Non ridimensionare la bitmap. Questa operazione ritaglia la bitmap se è più grande dell&#39;area di lavoro.</li></ul> |
| <b>Metodo Resize</b><br>Integer | Metodo di filtraggio della bitmap durante il ridimensionamento:<ul><li><b>Uniforme:</b> applica un filtro bilineare per interpolare i pixel con i pixel vicini, per un aspetto più uniforme ma più sfocato.</li><li><b>Più vicino:</b> applica il valore dal pixel più vicino così com&#39;è, ottenendo un aspetto più nitido ma con aliasing.</li></ul> |
| <b>Allineamento</b><br>Intero | Metodo di posizionamento della bitmap nell&#39;area di lavoro di output quando non viene riempita:<ul><li><b>Centrato:</b> Allineare la bitmap al centro dell&#39;area di lavoro di output</li><li><b>In alto a sinistra:</b> allineare la bitmap all&#39;angolo superiore sinistro dell&#39;area di lavoro di output</li></ul><i>Nota:</i> questo parametro viene ignorato quando <b>Modalità ridimensionamento</b> è impostato su <code>Allungamento</code>. |
| <b>Colore riempimento</b><br>Virgola mobile 4 | Colore utilizzato per riempire lo spazio vuoto quando la bitmap non copre l&#39;intero output.<br><br><i>Nota:</i> Questo parametro viene ignorato quando <b>Modalità di ridimensionamento</b> è impostata su <code>Allungamento</code>. |


## Funzioni aggiuntive

### Strumenti di pittura Bitmap

Le bitmap possono essere modificate in Designer. Ulteriori informazioni sugli strumenti di modifica in [questa sezione](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

### Contesto UDIM

Quando si lavora in un grafico a Substance in un contesto UDIM, i nodi bitmap che fanno riferimento a risorse bitmap configurate come modelli UDIM selezioneranno automaticamente l&#39;immagine corretta per la porzione UDIM corrente.


## Esempi

<table style="table-layout:fixed">
    <tr style="border: 0;">
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-stretch.png" class="modal-image" alt="Modalità Ridimensionamento: Allungamento" />
            <i>Modalità ridimensionamento: Allungamento</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-keep-aspect-ratio.png" class="modal-image" alt="Modalità di ridimensionamento: mantieni proporzioni" />
            <i>Modalità ridimensionamento: mantieni proporzioni</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-no-resize.png" class="modal-image" alt="Modalità ridimensionamento: nessun ridimensionamento" />
            <i>Modalità ridimensionamento: nessun ridimensionamento</i>
        </td>
    </tr>
</table>
