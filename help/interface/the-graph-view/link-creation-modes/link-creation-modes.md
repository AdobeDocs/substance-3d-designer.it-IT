---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/interface/the-graph-view/link-creation-modes.html"
breadcrumb-title: ""
description: Scoprite le modalità di creazione dei collegamenti nella vista Grafico di Substance 3D Designer per connettere i nodi in modo efficiente.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Link creation modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Modalità di creazione del collegamento
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4bc8119f74d46907451904f1824a73608cec762c
workflow-type: tm+mt
source-wordcount: '424'
ht-degree: 0%
---

# Modalità di creazione del collegamento

Nei grafici a Substance, è possibile connettere i nodi utilizzando una delle tre modalità seguenti:

<table style="table-layout:fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Modalità creazione collegamento: standard](link-creation-modes.resources/link-creation-mode-standard.gif "Modalità creazione collegamento: standard"){zoomable="yes"}\
*Fare clic per ingrandire*

</td>
<td style="border: 0;" valign="top">

![Modalità creazione collegamento: materiale](link-creation-modes.resources/link-creation-mode-material.gif "Modalità creazione collegamento: materiale"){zoomable="yes"}\
*Fare clic per ingrandire*

</td>
<td style="border: 0;" valign="top">

![Modalità creazione collegamento: materiale compatto](link-creation-modes.resources/link-creation-mode-compact-material.gif "Modalità creazione collegamento: materiale compatto"){zoomable="yes"}\
*Fare clic per ingrandire*

</td>
</tr>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-standard.png) **Standard** (1)

Nessuna condizione applicata.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-material.png) **Materiale** (2)

Input e output vengono confrontati in base al loro utilizzo.

Se solo uno dei due presenta un utilizzo, la connessione viene eseguita come in modalità Standard.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-compact.png) **Materiale compatto** (3)

Come Materiale.

Input e output appartenenti allo stesso *gruppo* sono compressi.

</td>
</tr>
</table>

È possibile passare da una modalità all&#39;altra in qualsiasi momento nella barra degli strumenti del grafico facendo clic sul pulsante ![](link-creation-modes.resources/link-creation-mode.png) **Modalità creazione collegamento** o utilizzando le scelte rapide da tastiera elencate sopra.

Nelle modalità **Materiale** e **Materiale compatto**, le connessioni tra input e output con *utilizzi non corrispondenti* non sono consentite.

## Le modalità

|                 | ![link-creation-mode-icon-standard.png](link-creation-modes.resources/link-creation-mode-icon-standard.png)<br>Standard | ![link-creation-mode-icon-material.png](link-creation-modes.resources/link-creation-mode-icon-material.png)<br>Material | ![link-creation-mode-icon-compact.png](link-creation-modes.resources/link-creation-mode-icon-compact.png)<br>Materiale compatto |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Input** | Tutti gli input sono visibili. | Tutti gli input sono visibili | Solo 1 ingresso per gruppo |
| **Output** | Tutti gli output sono visibili. | Tutti gli output sono visibili | Solo 1 output per gruppo |
| **Collegamenti** | Tutti i collegamenti sono visibili. | Tutti i collegamenti sono visibili | Solo 1 collegamento per gruppo (verde) |
| **Connessioni** | Collegate i collegamenti uno alla volta. | Puoi collegare i collegamenti tra loro come gruppo di materiali con più collegamenti in base agli usi corrispondenti.<br>Quando è presente un utilizzo su un&#39;estremità, la connessione è di tipo Standard. | I collegamenti vengono collegati insieme come gruppo di materiali a collegamento singolo. |

{style="table-layout:fixed"}

## Assegnazione di gruppi

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Per utilizzare le modalità **Materiale** e **Materiale compatto**, dovete assegnare dei gruppi ai nodi **Input** e **Output** del grafico.

È possibile assegnare un gruppo nei parametri **Attributi** del nodo, compilando il nome del gruppo nella proprietà **Gruppo**. Un gruppo può essere qualsiasi valore di stringa e i collegamenti verranno raggruppati se condividono lo *stesso*, con distinzione tra maiuscole e minuscole.

Gli input e gli output raggruppati di un grafico vengono identificati visivamente da *racchiusi in una capsula scura* nelle istanze del nodo che fanno riferimento a quel grafico.

</td>
<td width="25%" style="border: 0;" valign="top">

![Capsula di gruppo sul nodo](link-creation-modes.resources/link-creation-mode-group-node.png "Capsula di gruppo sul nodo"){zoomable="yes"}

</td>
</tr>
</table>

![Attributo gruppo](link-creation-modes.resources/link-creation-mode-group.png "Attributo gruppo"){zoomable="yes" align="center"}\
*Fare clic per ingrandire*

## Corrispondenza del collegamento con l&#39;utilizzo

Una volta raggruppati i collegamenti, i singoli input devono corrispondere agli output. Questa operazione viene eseguita tramite l&#39;attributo **Utilizzo** dei nodi **Input** e **Output**. Se l&#39;utilizzo tra input e output *corrisponde*, verrà creato un collegamento. Se non viene trovato un utilizzo corrispondente, non viene creato alcun collegamento.

![Attributo di utilizzo](link-creation-modes.resources/link-creation-mode-usage.png "Attributo di utilizzo"){zoomable="yes" align="center"}\
*Fare clic per ingrandire*
