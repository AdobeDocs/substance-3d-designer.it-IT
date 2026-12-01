---
hold: true
title: Importazione di file Illustrator
description: Designer > Risorse > Importazione di file Illustrator
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 0%
---

# Importazione di file Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="ai-artboard-resource.resources/ai-filetype-icon.png" alt="Icona del file Adobe Illustrator">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer supporta l&#39;estrazione delle tavole da disegno dei file Adobe Illustrator (`.ai`) in [risorse bitmap](../../resources/bitmap-resource/bitmap-resource.md).

[Le tavole da disegno](https://helpx.adobe.com/it/illustrator/desktop/create-manage-artboards/add-edit-artboards/introduction-to-artboards.html) sono le singole aree di lavoro in un file Illustrator. Ogni tavola da disegno viene estratta in una risorsa bitmap separata.

</td>
</tr>
</table>

>[!NOTE]
>
> Questa funzione non è disponibile su Linux.\
> Su tale piattaforma, `.ai` file vengono importati come risorse generiche e i pacchetti esistenti che fanno riferimento alle tavole da disegno verranno caricati con risorse bitmap che generano avvisi di `Linked file not found`.

## Importazione delle tavole da disegno

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

L’estrazione della tavola da disegno può essere attivata da:
* Eliminazione del file `.ai` in un pacchetto o in una cartella in Esplora risorse
* Rilascio del file `.ai` in un grafico a Substance
* Utilizzo dell&#39;azione **Collegamento > File Illustrator** nel menu di scelta rapida di un pacchetto o di una cartella in Esplora risorse

Viene visualizzata la finestra di dialogo **Seleziona immagini**, che consente di selezionare le tavole da disegno da estrarre nelle risorse bitmap.

>[!INFO]
> 
> L&#39;estrazione della tavola da disegno viene eseguita da uno strumento dedicato denominato `aiserver`. Viene chiamato durante il caricamento di un file `.ai` per la prima volta in una sessione e verrà elencato nei processi in esecuzione nel sistema.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-import-dialog.png" alt="Estrazione della tavola da disegno nella finestra di dialogo &quot;Seleziona immagini&quot;">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Da tavola da disegno a risorsa bitmap

Le risorse bitmap verranno create in una cartella denominata in base al file `.ai` con un&#39;icona dedicata e prenderanno il nome dalle tavole da disegno nel file Illustrator.

Ogni risorsa bitmap è una [rasterizzazione](../../learning-tutorials/essentials/glossary/glossary.md#r) della tavola da disegno corrispondente, alla risoluzione della tavola da disegno. Ad esempio, i vettori vengono renderizzati in pixel.

Quando si utilizza la risorsa in un grafico a Substance come [nodo bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), è possibile utilizzare il parametro **Modalità ridimensionamento** del nodo per controllare il modo in cui la tavola da disegno viene mappata a una texture in una risoluzione massima di due elementi.

Il nodo Bitmap viene creato automaticamente con la risoluzione minima di due che può essere adattata alla tavola da disegno e il relativo parametro **Modalità ridimensionamento** è impostato su `Stretch` per impostazione predefinita.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-explorer.png" alt="Estrazione della tavola da disegno nella finestra di dialogo &quot;Seleziona immagini&quot;">

</td>
</tr>
</table>

>[!NOTE]
> 
> Se il file di Illustrator utilizza *font* non installati nel sistema, le tavole da disegno verranno rasterizzate con glifi mancanti.\
> In tal caso potrebbe essere necessario installare i font o convertire il testo in contorni in Illustrator prima dell&#39;importazione.

### Indicizza come identificatore

La risorsa bitmap punta alla tavola da disegno nel file `.ai` in base al relativo indice.\
Questo significa due cose:
* Se si rinomina la tavola da disegno nel file Illustrator, il nome della risorsa bitmap in Designer non cambia.
* Se si riordinano o eliminano le tavole da disegno nel file `.ai`, le risorse bitmap verranno indirizzate a tavole da disegno diverse, il che può creare confusione, in quanto i nomi delle risorse bitmap non verranno modificati.

Consulta la sezione [Aggiornamento automatico](#auto-refresh) riportata di seguito per ulteriori informazioni su come Designer gestisce le modifiche al file `.ai`.

## Aggiornamento automatico

Quando il file di origine `.ai` viene modificato e salvato in Illustrator, le tavole da disegno vengono automaticamente riestratte e le risorse bitmap corrispondenti vengono aggiornate automaticamente.

Tuttavia, le modifiche alla quantità o ai nomi delle tavole da disegno non vengono prese in considerazione. Più precisamente:
* I nomi delle risorse bitmap vengono impostati durante l&#39;importazione iniziale e non vengono aggiornati quando vengono modificati i nomi delle tavole da disegno.
* Le tavole da disegno eliminate generano un avviso di `Linked file not found` sulle risorse bitmap corrispondenti. La risorsa può comunque essere eliminata manualmente.
* Le tavole da disegno aggiunte non vengono importate automaticamente. Puoi reimportare il file `.ai` per estrarre le nuove tavole da disegno nelle risorse bitmap.

## File Illustrator nella libreria

I file Illustrator possono essere elencati nella libreria di Designer se presenti in una posizione [aggiunta alla libreria](../../interface/preferences-window/project-settings/project-settings.md#library) e un filtro libreria è [impostato per renderli individuabili](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

Le tavole da disegno del file Illustrator vengono inoltre elencate se l&#39;impostazione **Mostra livelli nei documenti Photoshop** è sopra l&#39;elenco delle posizioni aggiunte nelle impostazioni del progetto.
