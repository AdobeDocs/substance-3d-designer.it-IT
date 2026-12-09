---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/resources/bitmap-resource.html"
breadcrumb-title: ""
description: Scoprite come importare, creare e utilizzare le risorse bitmap in Substance 3D Designer per la creazione di materiale basato su texture.
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Risorsa bitmap
user-guide-description: ""
user-guide-title: ""
source-git-commit: 321f200d947104d22d1df19522750b4cb060bbf0
workflow-type: tm+mt
source-wordcount: '545'
ht-degree: 1%
---

# Risorsa bitmap

Una risorsa bitmap è una risorsa in un [pacchetto](../../learning-tutorials/essentials/glossary/glossary.md#p).

Può essere utilizzato nei grafici a Substance attraverso il [nodo Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), alimentato come input nei [baker](../../bakers/bakers.md), applicato direttamente come texture nella [vista 3D](../../interface/3d-view/3d-view.md), ...


## Storage

Le bitmap sono in genere le risorse più grandi gestite da Designer. Ecco perché è utile comprendere come Designer gestisce questi file con i suoi due tipi di file principali.

### Nei file Substance 3D (SBS)

La modalità di archiviazione delle bitmap nell&#39;SBS dipende da se le si [collega o le si importa](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md), accertarsi innanzitutto di avere familiarità con il concetto.\
Le bitmap create o importate possono essere modificate utilizzando gli [strumenti di pittura bitmap](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

A differenza delle risorse SVG (Grafica vettoriale), le bitmap vengono sempre memorizzate esternamente:
* **Alle bitmap collegate** viene fatto riferimento sul posto nella posizione corrente sul disco e Designer mantiene un riferimento a tale posizione nei dati del pacchetto.
* **Le bitmap create o importate** in nuovi pacchetti vengono mantenute in una posizione temporanea fino a quando il file del pacchetto non viene salvato su disco. Una volta salvate su disco, le bitmap vengono archiviate in una cartella `<package_name>.resources` accanto al pacchetto.

### In risorse Substance 3D (SBSAR)

In [file SBSAR](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md), le bitmap attivamente coinvolte nel risultato dei grafici sono *incorporate* nel file. Ciò significa che hanno un grande impatto sulla dimensione finale dei file SBSAR.

>[!TIP]
>
> Per ulteriori informazioni su questo impatto, consulta la pagina [Linee guida per la riduzione del file](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) nella sezione [Procedure consigliate](../../learning-tutorials/essentials/best-practices/best-practices.md).\
> La pagina offre consigli per ridurre al minimo le dimensioni dei file delle bitmap incorporate nei file SBSAR.


## Tipo di file, metodo colore e risoluzione

Sono supportati molti tipi di file di immagine, tuttavia è preferibile sceglierne uno adatto alle proprie esigenze.\
I criteri pertinenti comprendono:
* **Compressione:** senza perdita di dati rispetto a perdita di dati e effetto sulla dimensione dei file.
* **Profondità di bit:** supporto per sfumature omogenee, precisione a virgola mobile e immagini HDR.
* **Metodo colore:** RGB, RGBA, scala di grigi.


## Attributi

Le risorse bitmap in un pacchetto hanno una serie di attributi che è possibile personalizzare.\
La maggior parte degli attributi non ha uno scopo principale e sono utilizzati per i filtri libreria, anche se una minoranza influenza le dimensioni dei file.

| Nome | Descrizione |
| :-- | :-- |
| **Identificatore** | Utilizzato per fare riferimento alla risorsa bitmap in un pacchetto, deve essere univoco. |
| **Percorso file** | Percorso su disco della bitmap a cui fa riferimento la risorsa. |
| **Descrizione** | Descrizione visualizzata nelle descrizioni comandi [Esplora risorse](../../interface/the-explorer-window/the-explorer-window.md) e [Libreria](../../interface/the-library/the-library.md) per questa risorsa. |
| **Categoria** | Utilizzato per [ordinare e gestire la risorsa](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) nella [libreria](../../interface/the-library/the-library.md). |
| **Etichetta** | Utilizzato per [ordinare e gestire la risorsa](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) nella [libreria](../../interface/the-library/the-library.md). |
| **Autore** | Utilizzato per [ordinare e gestire la risorsa](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) nella [libreria](../../interface/the-library/the-library.md). |
| **URL autore** | Utilizzato per [ordinare e gestire la risorsa](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) nella [libreria](../../interface/the-library/the-library.md). |
| **Tag** | Utilizzato per [ordinare e gestire la risorsa](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) nella [libreria](../../interface/the-library/the-library.md). |
| **Dati utente** | Dati aggiuntivi opzionali, non utilizzati sulle bitmap. |
| **Mostra nella libreria** | Determina se la bitmap deve essere nascosta in [visualizzazione Libreria.](../../interface/the-library/the-library.md) |
| **Formato bitmap** | Raw o Jpeg, ha un grande effetto sulla dimensione del file SBSAR. Per ulteriori informazioni, consulta le [linee guida per la riduzione del file](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md). |
| **Qualità di compressione bitmap** | Ha effetto solo con la compressione Jpeg e determina il bilanciamento tra qualità e dimensione dei file. |


## Risorse bitmap da file Photoshop e Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![psd-filetype-icon.png](bitmap-resource.resources/psd-filetype-icon.png){width="64"}
![ai-filetype-icon.png](bitmap-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

È possibile importare in Designer file di Adobe Photoshop (`.psd`) e Adobe Illustrator (`.ai`). I livelli e le tavole da disegno inclusi in questi file vengono estratti e convertiti in risorse bitmap.

Ulteriori informazioni sono disponibili nelle pagine dedicate:
* [Importazione di file Photoshop](../psd-resource/psd-resource.md)
* [Importazione di file Illustrator](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
