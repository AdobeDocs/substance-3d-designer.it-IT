---
hold: true
title: Importazione di file Photoshop
description: Designer > Risorse > Importazione di file Photoshop
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 0%
---

# Importazione di file Photoshop

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="psd-resource.resources/psd-filetype-icon.png" alt="Icona del file Adobe Illustrator">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer supporta l&#39;estrazione dell&#39;area di lavoro e dei livelli dei file Adobe Photoshop (`.psd`) in [risorse bitmap](../../resources/bitmap-resource/bitmap-resource.md).

[I livelli](https://helpx.adobe.com/it/photoshop/desktop/create-manage-layers/get-started-layers/layers-overview.html) sono il singolo componente di un disegno in un file Photoshop. Ogni livello viene estratto in una risorsa bitmap separata.

</td>
</tr>
</table>


## Importazione dei livelli

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

L’estrazione dei livelli può essere attivata da:
* Eliminazione del file `.psd` in un pacchetto o in una cartella in Esplora risorse
* Rilascio del file `.psd` in un grafico a Substance
* Utilizzo dell&#39;azione **Collegamento > Bitmap** nel menu di scelta rapida di un pacchetto o di una cartella in Esplora risorse

Viene visualizzata la finestra di dialogo **Seleziona immagini**, che consente di selezionare i livelli da estrarre nelle risorse bitmap.\
L’elemento superiore del file di Photoshop è l’area di lavoro, che è la versione ridotta a livello singolo della grafica. Gli altri elementi sono i singoli livelli.

L&#39;opzione **fotogramma intero** consente di estrarre i livelli all&#39;interno dei limiti dell&#39;area di lavoro completa, anziché il rispettivo rettangolo di selezione discreto.\
Ciò è utile per mantenere le posizioni relative dei livelli che raggiungono i limiti dell’area di lavoro.

>[!INFO]
> 
> L&#39;estrazione del livello viene eseguita da uno strumento dedicato denominato `psdparse`. Viene chiamato durante il caricamento di un file `.psd` e verrà elencato nei processi in esecuzione nel sistema.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-import-dialog.png" alt="Estrazione dei livelli nella finestra di dialogo &quot;Seleziona immagini&quot;">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Da livello a risorsa bitmap

Le risorse bitmap verranno create in una cartella denominata in base al file `.psd` con un&#39;icona dedicata e prenderanno il nome dai livelli nel file Photoshop.

Ogni risorsa bitmap è una [rasterizzazione](../../learning-tutorials/essentials/glossary/glossary.md#r) del livello corrispondente, alla sua risoluzione. Ad esempio, i vettori e il testo vengono riprodotti in pixel.\
Questo vale anche per l&#39;area di lavoro con unico livello, che prende il nome dal file `.psd`.

Quando utilizzate le risorse bitmap in un grafico a Substance come [nodi bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), potete utilizzare il parametro **Modalità di ridimensionamento** dei nodi per controllare il modo in cui i livelli vengono mappati alle texture con risoluzioni a potenza di due.

Il nodo Bitmap viene creato automaticamente con la risoluzione minima di due che può essere contenuta nel livello e il relativo parametro **Modalità ridimensionamento** è impostato su `Stretch` per impostazione predefinita.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-explorer.png" alt="estrazione dei livelli nella finestra di dialogo &quot;Seleziona immagini&quot;">

</td>
</tr>
</table>

>[!NOTE]
> 
> Se il file Photoshop utilizza *font* non installati nel sistema, i livelli verranno rasterizzati con glifi mancanti.\
> In tal caso potrebbe essere necessario installare i font o rasterizzare il testo in pixel in Photoshop prima dell’importazione.

### File di livello come identificatore

La risorsa bitmap punta alla versione rasterizzata del livello in base al suo nome file. E.g. la risorsa bitmap fa riferimento a un livello `my_layer` con il percorso `<psd_file_path>/my_layer.png`.

Ciò significa che queste risorse funzionano come le normali risorse bitmap e il riordinamento dei livelli nel file `.psd` non interrompe il collegamento con le risorse bitmap corrispondenti.

Consulta la sezione [Aggiornamento automatico](#auto-refresh) riportata di seguito per ulteriori informazioni su come Designer gestisce le modifiche al file `.psd`.


## Aggiornamento automatico

Quando il file di origine `.psd` viene modificato e salvato in Photoshop, i relativi livelli vengono automaticamente riestratti e le risorse bitmap corrispondenti vengono aggiornate automaticamente.

Tuttavia, le modifiche alla quantità o ai nomi dei livelli non vengono prese in considerazione. Più precisamente:
* I nomi delle risorse bitmap vengono impostati durante l&#39;importazione iniziale e non vengono aggiornati quando i nomi dei livelli cambiano.
* I livelli eliminati o rinominati generano un avviso di `Linked file not found` sulle risorse bitmap corrispondenti. La risorsa può comunque essere eliminata manualmente.
* I livelli aggiunti non vengono importati automaticamente. È possibile reimportare il file `.psd` per estrarre i nuovi livelli nelle risorse bitmap.

## File Photoshop nella libreria

I file Photoshop possono essere elencati nella libreria di Designer se presenti in una posizione [aggiunta alla libreria](../../interface/preferences-window/project-settings/project-settings.md#library) e un filtro Libreria è [impostato per renderli individuabili](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

I livelli del file Photoshop vengono inoltre elencati se l&#39;impostazione **Mostra livelli nei documenti Photoshop** si trova sopra l&#39;elenco delle posizioni aggiunte nelle impostazioni del progetto.
