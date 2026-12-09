---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/resources/vector-graphics-svg-resource.html"
breadcrumb-title: ""
description: Importa e utilizza la grafica vettoriale SVG come risorse in Substance 3D Designer per la creazione di materiale procedurale.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Risorsa grafici vettoriali (SVG)
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '792'
ht-degree: 1%
---

# Risorsa grafici vettoriali (SVG)

Substance 3D Designer supporta un tipo limitato e un set di funzioni di grafica vettoriale, tramite il formato SVG (Grafica vettoriale scalabile). I file SVG possono essere importati come risorse esterne o creati direttamente in Designer.

Quando vengono importati o creati, i dati vengono serializzati direttamente nei dati del pacchetto, quindi non sono necessari file esterni. Possono quindi essere modificati nel vista 2D utilizzando [gli strumenti di modifica vettoriale](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Le grafiche vettoriali possono essere utilizzate nei grafici a Substance come nel [nodo SVG](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) che le [rasterizza](../../learning-tutorials/essentials/glossary/glossary.md#r) in pixel.

>[!TIP]
>
> È possibile importare **file Adobe Illustrator** (`.ai`) in Designer. Vedere [Risorse bitmap dai file Illustrator](#bitmap-resources-from-illustrator-files) di seguito.


## Attributi

Le risorse SVG in un pacchetto hanno diversi attributi che è possibile personalizzare. La maggior parte degli attributi non ha uno scopo principale e viene utilizzata per i filtri libreria, ma solo una piccola parte incide sulla qualità del rendering.

| Nome attributo | Scopo |
| :-- | :-- |
| **Identificatore** | Utilizzato per fare riferimento alla risorsa SVG in un pacchetto, deve essere univoco. |
| **Percorso file** | Percorso su disco del file SVG a cui fa riferimento la risorsa. |
| **Descrizione** | Descrizione visualizzata nelle descrizioni comandi [Esplora risorse](../../interface/the-explorer-window/the-explorer-window.md) e [Libreria](../../interface/the-library/the-library.md) per questa risorsa. |
| **Categoria** | Utilizzato per [ordinare e gestire la risorsa](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) nella [libreria](../../interface/the-library/the-library.md). |
| **Etichetta** | Utilizzato per [ordinare e gestire la risorsa](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) nella [libreria](../../interface/the-library/the-library.md). |
| **Autore** | Utilizzato per [ordinare e gestire la risorsa](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) nella [libreria](../../interface/the-library/the-library.md). |
| **URL autore** | Utilizzato per [ordinare e gestire la risorsa](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) nella [libreria](../../interface/the-library/the-library.md). |
| **Tag** | Utilizzato per [ordinare e gestire la risorsa](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) nella [libreria](../../interface/the-library/the-library.md). |
| **Dati utente** | Dati aggiuntivi facoltativi, non utilizzati sulle grafiche vettoriali. |
| **Mostra nella libreria** | Determina se la risorsa SVG deve essere nascosta nella [visualizzazione Libreria.](../../interface/the-library/the-library.md) |
| **Qualità Grafica vettoriale** | Influisce sulla qualità del rendering. L&#39;intervallo non è lineare e si ottiene la migliore qualità a 0,5. |


## SVG authoring

Poiché in Designer è supportato solo un insieme limitato di funzionalità, è necessario prestare attenzione alle funzionalità visive in uso.

In generale, è vero quanto segue:

* Solo semplici forme e tracciati primitivi possono essere disegnati correttamente
* I tratti sono supportati, ma solo il tratto con larghezza di 1 pixel viene ignorato
* Gli stili di linea tratteggiata si interromperanno definitivamente
* È necessario convertire il testo in tracciati/contorni per eseguire il rendering
* Le seguenti funzionalità non sono supportate:
  * [Tracciati composti](https://helpx.adobe.com/ie/illustrator/desktop/manage-objects/reshape-transform-objects/create-compound-paths.html)
  * Funzioni avanzate, come le sfumature
  * Elementi di stile per le proprietà CSS


## Opzioni di esportazione consigliate

Le opzioni di esportazione sono leggermente diverse per ogni applicazione:

<table style="border: 0">
<tr style="border: 0">
<td width="70%" style="border: 0" valign="top">

### Adobe Illustrator

[Adobe Illustrator](https://www.adobe.com/it/products/illustrator.html) consente il massimo controllo sulle esportazioni di SVG se presti attenzione alle seguenti opzioni.

* **Salva con nome**, *non* &#39;Esporta come&#39;!
* **I tratti** non sono supportati. Utilizzare `Object > Path > Outline Stroke` per visualizzarli in modo affidabile.
* Il profilo **SVG** non ha molta importanza, anche se per lo più il profilo `Tiny` utilizzerà per impostazione predefinita le impostazioni sicuramente corrette
* **Font**: converti in contorno
* **Proprietà CSS:** Qualsiasi opzione *diversa da* &#39;Elementi stile&#39;
* **Mantieni funzionalità di modifica di Illustrator**: deselezionato
* **Reattivo**: deselezionato

L’immagine a destra mostra le opzioni di esportazione consigliate.

>[!IMPORTANT]
>
> Le tavole da disegno possono influire sul risultato del file SVG generato. Alcuni modelli di file Illustrator presentano più tavole da disegno.\
> Provate a fare in modo che una sola tavola da disegno sia ritagliata correttamente e a farla selezionare nella finestra della tavola da disegno quando viene salvata come SVG.

</td>
<td width="30%" style="border: 0" valign="top">

![Opzioni di esportazione di Illustrator SVG](vector-graphics-svg-resource.resources/svg-export-options-ai.jpg "Opzioni di esportazione di Illustrator SVG"){zoomable="yes" align="center"}
*Fare clic per ingrandire*

</td>
</tr>
</table>

### Inkscape

Inkscape viene salvato in modo nativo come SVG, ma con un minore controllo sul formato del file. I file Inkscape funzionano principalmente in modalità nativa nell’applicazione, ma con alcune limitazioni:

* I tratti vengono visualizzati solo con una larghezza di 1 px in Substance 3D Designer. Utilizza **Tracciato > Traccia tracciato** per ripristinarne il funzionamento.
* Il testo non funzionerà. Utilizzare **Percorso > Oggetto in percorso** per far funzionare il testo.

### Adobe Photoshop

Photoshop ha un&#39;esportazione SVG molto limitata (`File > Export > Export as..`) che al momento non è in grado di produrre risultati corretti per Substance 3D Designer. Potete ottenere le informazioni su forma e tracciato, ma Stile viene sempre salvato come Elementi, il che non è compatibile.

Può essere utilizzato per semplici maschere di forma in bianco e nero, in cui una soluzione consiste nell&#39;estrarre l&#39;Alpha dalle SVG utilizzando [Divisione Alpha](../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md).

In alternativa, un SVG esportato da Photoshop può essere [Importato](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md), che consente di [modificare le informazioni sullo stile in modo nativo all&#39;interno dell&#39;applicazione.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)

>[!TIP]
>
> È possibile importare **file Photoshop** (`.psd`) in Designer e i relativi livelli vengono estratti e convertiti in [risorse bitmap](../bitmap-resource/bitmap-resource.md).\
> Tutte le grafiche vettoriali presenti nei livelli vengono rasterizzate.
>
> Ulteriori informazioni sono disponibili nella pagina dedicata: [Importazione di file Photoshop](../psd-resource/psd-resource.md).



## Risorse bitmap da file Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ai-filetype-icon.png](vector-graphics-svg-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

È possibile importare file di Adobe Illustrator (`.ai`) in Designer. Le tavole da disegno incluse in questi file vengono estratte, rasterizzate e convertite in risorse bitmap.

Questo metodo prevede la rasterizzazione delle tavole da disegno con tutte le caratteristiche visive intatte (sfumature, tratti, pattern, effetti, ecc.) al costo di eliminare le informazioni vettoriali.

Ulteriori informazioni nella pagina dedicata: [Importazione di file Illustrator](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
