---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/substance-compositing-graphs.html"
breadcrumb-title: ""
description: Scoprite come creare grafici di composizione delle Substance in Substance 3D Designer per flussi di lavoro di texture e materiale procedurali.
helpx_creative_field: ""
helpx_description: Designer > Substance graphs
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Grafici Substance
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '347'
ht-degree: 1%
---

# Grafici Substance

<table>
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

[![](substance-compositing-graphs.resources/graph-5.png){width="120px"}](https://substance3d.adobe.com/)

</td>
<td width="80%" style="border: 0;" valign="top">

I grafici a Substance sono il tipo principale di grafico creato in Substance 3D Designer. Il loro scopo è **generare ed elaborare dati di immagini 2D** che non siano vincolati a una risoluzione, un colore o una forma impostata. Sono intesi come strumenti di elaborazione e generazione delle immagini estremamente versatili, non solo come risultati statici preimpostati.

I risultati possono presentarsi sotto forma di semplici pattern in bianco e nero, di filtri che vengono eseguiti solo su altre immagini e non generano contenuti di per sé, o anche di materiale di procedurali a pieno titolo con più canali.

I grafici a Substance sono [il tipo di grafico più supportato](../before-you-start/overview/overview.md) e possono essere esportati e utilizzati in numerosi flussi di lavoro diversi.

</td>
</tr>
</table>

## Esempi

Di seguito sono riportati alcuni esempi tipici di casi di utilizzo comuni.

+++ Forma semplice

![Forma semplice nel grafico della Substance](substance-compositing-graphs.resources/simpleshape.png "Forma semplice nel grafico della Substance"){width="80%" zoomable="yes" align="center"}

Una semplice forma maschera per una decalcomania viene creata generando [un testo](../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) e una [forma disco](../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape/shape.md), [estraendo il bordo](../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/edge-detect/edge-detect.md) dal disco e infine [unendoli](../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md) prima di impostarli come [output](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) finale.

Il testo con il numero o il thickness del bordo può essere esposto esternamente per rendere questo grafico più dinamico.

+++

+++ Filtro di regolazione

![Filtro di regolazione nel grafico della Substance](substance-compositing-graphs.resources/simplefilter.png "Filtro di regolazione nel grafico della Substance"){width="80%" zoomable="yes" align="center"}

Un grafico di filtro prende una mappa normale come [input](../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md) (con un&#39;anteprima personalizzata), [la converte in curvatura](../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/curvature-smooth/curvature-smooth.md) e quindi [regola il contrasto](../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-scan/histogram-scan.md) per creare una maschera di bordi convessi come [output](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) finale.

I valori di contrasto impostati nell’istogramma possono essere esposti, rendendo questo un filtro semplice ma utile in combinazione con lo slot di input dinamico.

+++

+++ Materiale completo

![Materiale completo nel grafico della Substance](substance-compositing-graphs.resources/simplematerial.png "Materiale completo nel grafico della Substance"){width="80%" zoomable="yes" align="center"}

Un grafico più complicato [fonde due Materiali di base](../compositing-graphs/nodes-reference-for-com/node-library/material-filters/blending-material/material-blend/material-blend.md). Un [Materiale di base](../compositing-graphs/nodes-reference-for-com/node-library/material-filters/pbr-utilities/base-material/base-material.md) è semplice, l&#39;altro utilizza alcuni input personalizzati per aggiungere interesse. Viene utilizzata una maschera per determinare quale dei due materiali viene visualizzato in una posizione prima di essere impostato come [output](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) finale.

In questo esempio vengono utilizzate [modalità di creazione dei collegamenti](../interface/the-graph-view/link-creation-modes/link-creation-modes.md) per semplificare l&#39;utilizzo di più collegamenti.

+++
