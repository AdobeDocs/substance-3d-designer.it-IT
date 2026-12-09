---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/substance-compositing-graphs/exporting-bitmaps.html"
breadcrumb-title: ""
description: Scoprite come esportare texture e bitmap dai grafici di composizione delle Substance per utilizzarli in applicazioni e flussi di lavoro esterni.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting Bitmaps
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Esportazione di bitmap
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 2%
---

# Esportazione di bitmap

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Questa pagina spiega come Substance 3D Designer può esportare in molti formati di file Bitmap diversi e come esportare più porzioni UV in batch.Se si desidera [esportare nei file PSD](../exporting-psd-files/exporting-psd-files.md), è disponibile una pagina dedicata separata.

</td>
<td width="70%" style="border: 0;" valign="top">

![Esportazione semplificata](exporting-bitmaps.resources/exportflow.png "Esportazione semplificata")

</td>
</tr>
</table>


## Esportazione di concetti

Quando esportate una bitmap, tenete presente quanto segue:

* **esportate da un grafico**, non da un pacchetto. Un pacchetto non genera di per sé il contenuto dell’immagine.
* Il numero e la risoluzione delle bitmap esportate sono determinati dagli **Output** di un grafico.
* Tipo di file impostato per tutti gli output/bitmap.
* L&#39;esportazione è diversa dalla [pubblicazione](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md). Assicurati di aver compreso bene la differenza.

## Visualizzazione della finestra di dialogo &quot;Esporta output&quot;

Una volta che sei pronto per l’esportazione, puoi accedere alla finestra di dialogo Esporta in due modi:

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Nella finestra [Esplora risorse](../../interface/the-explorer-window/the-explorer-window.md), fare clic con il pulsante destro del mouse sul grafico da esportare e scegliere **&quot;Esporta output come bitmap&quot;**

![](exporting-bitmaps.resources/export-explorer.gif){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

Nella [vista Grafico](../../interface/the-graph-view/the-graph-view.md), facendo clic sul pulsante Strumenti ![](exporting-bitmaps.resources/tools-button.png) e scegliendo **&quot;Esporta output...&quot;**

![](exporting-bitmaps.resources/export-graph.gif){zoomable="yes"}

</td>
</tr>
</table>

## Esporta texture

Per impostazione predefinita, la finestra di dialogo &quot;Esporta output&quot; si apre con la scheda &quot;Texture&quot;, che consente di esportare l’output della texture tramite il grafico.
Presenta opzioni per personalizzare l’esportazione.

1. **Destinazione:** Posizione per tutti i file da salvare.
2. **Formato:** Tipo di file utilizzato per tutti i file esportati.
3. **Pattern:** metodo generico per generare i tipi di file in base alle parole chiave dei metadati. Di seguito è riportato un esempio di nome file basato sul primo output, per la verifica.\
   Di seguito sono elencate tutte le opzioni disponibili:
   * `$(graph)` - nome del grafico corrente
   * `$(identifier)` - identificatore dell&#39;output corrente
   * `$(description)` - descrizione dell&#39;output corrente
   * `$(label)` - etichetta dell&#39;output corrente
   * `$(user\_data)` - dati utente personalizzati dell&#39;output corrente
   * `$(group)` - Gruppo di output dell&#39;output corrente
   * `$(colorspace)` - spazio cromatico dell&#39;output corrente (disponibile solo per le modalità *OCIO* e *Adobe* [gestione colore](../../color-management/color-management.md))
4. **Output:** attiva o disattiva output e gruppi di output specifici dal grafico. I pulsanti attivano o disattivano tutto. È utile quando viene modificata una sola bitmap.
5. **Esportazione automatica:** pulsante di attivazione/disattivazione per consentire la riesportazione automatica degli output del grafico non appena viene apportata una modifica. Solo per il grafico corrente. Può essere pesante e lento a seconda delle impostazioni.
6. **Esporta:** consente di esportare con le impostazioni correnti o di chiudere la finestra di dialogo.

![Finestra di dialogo per l’esportazione degli output](exporting-bitmaps.resources/fromgraph-1.png "Finestra di dialogo per l’esportazione degli output"){align="center"}

>[!INFO]
> 
> Le texture vengono esportate alla risoluzione calcolata nel grafico, che spesso eredita dalla risoluzione principale del grafico. Vai alla pagina [Dimensioni output](../../compositing-graphs/output-size/output-size.md) per ulteriori informazioni su come viene calcolata la risoluzione dell’immagine nei grafici a Substance.

## Texture batch

Quando si lavora con le trame con porzioni UV in Designer, la finestra di dialogo Esporta può essere utilizzata in un modo leggermente diverso che consente l&#39;esportazione batch di più porzioni UV contemporaneamente. Assicurati di aver compreso questo flusso di lavoro e di aver assegnato correttamente un [grafico a Substance](../../compositing-graphs/substance-compositing-graphs.md) a uno o più riquadri UV.\
La scheda batch consente inoltre di esportare il grafico a una risoluzione diversa da quella di lavoro (principale).

Avvia la finestra di dialogo con gli stessi metodi descritti in precedenza, assicurandoti di fare clic con il pulsante destro del mouse su *sul grafico assegnato ai riquadri UV in Esplora risorse* o di avere *aperto il grafico assegnato ai riquadri UV* nella vista del grafico quando utilizzi il pulsante Strumenti.

1. **texture in batch:** Assicurarsi di selezionare questa scheda invece della scheda standard **Texture**. In caso contrario, le opzioni 2-3 non saranno disponibili.
2. **Porzioni UV:** come per gli output, consente di attivare o disattivare l&#39;esportazione di Porzioni UV specifiche.
3. **[Dimensioni output](../../compositing-graphs/output-size/output-size.md):** Ignora la risoluzione di esportazione, consentendoti di lavorare in modo più piccolo ed efficiente, esportando al massimo.

![Finestra di dialogo Output esportazione batch](exporting-bitmaps.resources/batch.png "Finestra di dialogo Output esportazione batch"){align="center"}

## MaterialX

Visitate la [pagina dedicata](../export-materialx/export-materialx.md) per informazioni sull&#39;esportazione degli output del grafico in [MaterialX](../../learning-tutorials/essentials/glossary/glossary.md#m).
