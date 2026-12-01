---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/output.html"
breadcrumb-title: ""
description: ""
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Output
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Output
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '793'
ht-degree: 0%
---

# Output

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nodo atomico: Output](../atomic-nodes.resources/comp_output.png "Nodo atomico: Output"){width="200px"}

<b>In:</b> Nodi Atomici

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Il nodo di output specifica il <b>risultato</b> di un grafico a Substance o uno dei suoi risultati se in esso sono presenti più nodi di output.

L&#39;immagine o il valore connesso al nodo di output di un grafico viene generato da qualsiasi [nodo di istanza](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) che rappresenta questo grafico e può [essere esportato come output del grafico](../../../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md).

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="output.resources/output-tooltip.gif" alt="descrizione comando dell'output" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Analogamente, quando un [file SBSAR pubblicato](../../../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md) include questo grafico, tale file può generare l&#39;immagine in qualsiasi integrazione o plug-in che utilizza il file.

Dispone di un singolo slot di input indipendente dal tipo, ovvero digita se stesso dopo aver connesso il tipo di dati.

Non ha parametri, ma attributi che sono di grande importanza per etichettare correttamente l&#39;output e metterlo all&#39;uso previsto.

Ogni grafico Substance deve avere *almeno un* nodo di output. Se non esiste alcun output, il grafico non può mai restituire un risultato effettivo e viene generato un [avviso](../../../../technical-issues/warnings-and-errors/warnings-and-errors.md).

## Attributi

|                             |                                                                                                                                                                                                                                                                                                                                      |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>Identificatore</b> *Stringa* | Identificatore univoco dell&#39;output. Questa proprietà non può essere lasciata vuota e non può contenere spazi o caratteri speciali.   L&#39;identificatore viene utilizzato in quanto l&#39;etichetta del nodo è la proprietà &#39;Label&#39; viene lasciata vuota. Può essere utilizzato anche per denominare [texture esportate](../../../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md). |
| <b>Descrizione</b> *Stringa* | Descrizione facoltativa utilizzata come descrizione dell&#39;output sono i grafici a Substance. |
| <b>Etichetta</b> *Stringa* | Viene utilizzata come etichetta per il nodo di output e il connettore corrispondente nei [nodi di istanza](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) che rappresentano questo grafico. L&#39;etichetta può contenere spazi e caratteri speciali. |
| <b>Dati utente</b> *Stringa* | Metadati facoltativi che possono essere utilizzati per operazioni di filtro specifiche. [Substance 3D Painter](https://www.adobe.com/it/products/substance3d/apps/painter.html) utilizza questi dati per [attivare alcune funzionalità](https://experienceleague.adobe.com/it/docs/substance-3d-painter/using/content/creating-custom-effects/user-data). |
| <b>Gruppo</b> *Stringa* | Attributo utilizzato per raggruppare gli output per le [modalità di creazione dei collegamenti](../../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md) di Designer.   Gli output con un attributo &quot;Group&quot; identico vengono presentati come una singola connessione nella modalità di creazione del collegamento &quot;Compact Material&quot;. |

## Attributi integrazione

Si tratta di attributi che devono essere utilizzati da integrazioni/plug-in che utilizzano il grafico in un [file SBSAR pubblicato](../../../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md).

Di conseguenza, non influiscono sul formato delle [esportazioni bitmap](../../../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md). Inoltre, in Designer viene utilizzato solo l&#39;attributo <b>Utilizzo</b>. Per ulteriori informazioni, vedere di seguito.

+++ Utilizzo

|                             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>Componente</b> *Stringa* | Questa tecnica viene utilizzata per associare alcuni canali texture agli input di shader SVBRDF appropriati nei flussi di lavoro AxF. |
| <b>Utilizzo</b> *Stringa* | Definisce il tipo e l&#39;utilizzo del nodo di output. Questa proprietà è importante in quanto guida:<ul data-preserve-html="true"> <li data-preserve-html="true">Connessione di nodi nei grafici a Substance quando si utilizzano alcune [modalità di creazione del collegamento](../../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md) </li> <li data-preserve-html="true">Connessione delle texture agli shader nella vista 3D (vedere di seguito: &#39;[Informazioni sul ruolo degli usi nella vista 3D](#about-the-role-of-usages-in-the-3d-view)&#39;)</li> <li data-preserve-html="true">Connessione della texture ai materiali nelle integrazioni/plug-in</li> </ul> |
| <b>Spazio colore</b> *Stringa* | Imposta lo spazio cromatico in cui deve essere interpretato questo output. Viene utilizzato da alcune integrazioni in altre applicazioni e non ha alcun impatto su Designer. |

+++

### Informazioni sul ruolo degli utilizzi nel vista 3D

Poiché le uscite dei grafici sono spesso intese come il risultato finale per un canale di texture specifico, le uscite possono essere inviate automaticamente al campionatore appropriato dello shader utilizzato nel vista 3D.

Infatti, un output la cui proprietà *Utilizzo</b> corrisponde all&#39;utilizzo di un campionatore* nel vista 3D verrà collegato a tale campionatore. <b>Ad esempio, un output con utilizzo `basecolor` verrà collegato al campionatore `basecolor` dello shader di vista 3D. (Ulteriori informazioni: [Visualizzare i dati nella vista 3D](../../../../interface/3d-view/3d-view.md#view-data-in-3d-view))

Fate clic su RMB in un&#39;area vuota della [visualizzazione Grafico](../../../../interface/the-graph-view/the-graph-view.md) e selezionate l&#39;opzione <b>Visualizza output in visualizzazione 3D</b> nel menu di scelta rapida per connettere tutti gli output ai campionatori di vista 3D con *utilizzi corrispondenti*.

>[!IMPORTANT]
>
> Se sono impostati più usi, ad esempio per assegnare gli usi ai canali di una texture compressa, solo il *primo utilizzo* dell&#39;elenco sarà connesso alla vista 3D. Si tratta di una limitazione nota.

## Output predefinito

Quando un grafico ha più di un output, uno di questi può essere impostato come output predefinito per quel grafico. Specifica quali output devono essere utilizzati per:

* Miniatura di qualsiasi nodo di istanza che rappresenta il grafico
* Visualizzazione di questi nodi di istanza nel vista 2D
* Miniatura del grafico nella libreria (ulteriori informazioni sull&#39;aggiunta di risorse proprie [qui](../../../../interface/preferences-window/project-settings/project-settings.md))

Questa funzione consente di disporre gli output del grafico in qualsiasi ordine indipendentemente da come verrà visualizzato il grafico come nodo.

Per impostare un nodo di output come output predefinito del grafico:

* Fare clic con il pulsante destro del mouse su un nodo Output e selezionare l&#39;azione &#39;Imposta come output predefinito&#39; nel menu di scelta rapida.
* Nelle proprietà del nodo di output, utilizzare il pulsante &#39;Imposta come predefinito&#39; nell&#39;intestazione della sezione &#39;Attributi&#39;.

Di seguito è riportato un esempio di nodi di istanza prima e dopo l&#39;impostazione di un output predefinito:

<table>
  <tr style="border: 0">
    <td style="border: 0">
      <img src="output.resources/defaultouput2.png" alt="defaultouput2">
      <br><i>Prima</i>
    </td>
    <td style="border: 0">
      <img src="output.resources/defaultouput1.png" alt="defaultouput1">
      <br><i>Dopo</i>
    </td>
  </tr>
</table>
