---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/bakers.html"
breadcrumb-title: ""
description: Scoprite come utilizzare i baker Substance 3D Designer per calcolare le informazioni basate su mesh nei file texture.
helpx_creative_field: ""
helpx_description: Designer > Bakers
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Baker
user-guide-description: ""
user-guide-title: ""
source-git-commit: d570940b578528008f7924aa66dc339fb468e76a
workflow-type: tm+mt
source-wordcount: '597'
ht-degree: 0%
---

# Baker

La esegue i baking fa riferimento all&#39;azione di **trasferimento delle informazioni basate sulla trama nelle texture**. Queste informazioni vengono quindi lette dagli shader e/o dai filtri Substance per generare effetti o texture più avanzati.

>[!NOTE]
>
> Per ulteriori informazioni sulla esegue i baking, consulta la [Documentazione di Esegue i baking](https://experienceleague.adobe.com/it/docs/substance-3d/bakers/home).

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

È possibile accedere alla finestra di esegue i baking tramite il file mesh nella finestra [Esplora risorse](../interface/the-explorer-window/the-explorer-window.md). Fate clic con il pulsante destro del mouse sul nome della trama e scegliete &quot;**Esegue i baking informazioni modello**&quot; per aprire la finestra di esegue i baking.

</td>
<td width="30.00%" style="border: 0;" valign="top">

Opzione &quot;Esegue i baking informazioni modalità&quot; di ![&#x200B; nel menu contestuale della risorsa scena 3D](bakers.resources/sd-mesh-right-click.png " opzione &quot;Esegue i baking informazioni modalità&quot; nel menu contestuale della risorsa scena 3D")

</td>
</tr>
</table>

![Finestra Eseguita i baking](bakers.resources/sd-window-overview.png "Finestra Eseguita i baking")

## Panoramica

La finestra eseguente i baking di è suddivisa in diversi pannelli descritti di seguito.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Elementi da eseguire i baking

Questo pannello controlla quale parte della trama a basso poli verrà utilizzata per eseguire la esegue i baking.

Elenca la geometria trovata all&#39;interno del file mesh low-poly. Per impostazione predefinita, l’elenco si basa sui singoli materiali presenti nel file, ma può essere sostituito da sottoreti, se necessario. Potete deselezionare gli elementi che devono essere ignorati durante la esegue i baking.

</td>
<td style="border: 0;" valign="top">

![](bakers.resources/sd-mesh-selection.png)

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Output

Questo pannello controlla la posizione della texture eseguita i baking.

</td>
<td style="border: 0;" valign="top">

![](bakers.resources/sd-output.png)

</td>
</tr>
</table>

| *Parametro* | *Descrizione* |
| --- | --- |
| **Metodo** | Controlla la modalità di memorizzazione delle texture eseguite i baking con il pacchetto di Substance.Valori possibili:<ul data-preserve-html="true"><li data-preserve-html="true"><strong>Incorporata</strong>: la texture eseguita i baking viene archiviata in una sottocartella accanto al pacchetto di Substance con un nome specifico.</li><li data-preserve-html="true"><strong>Collegata</strong> (impostazione predefinita): la texture eseguita i baking viene archiviata nella cartella definita e quindi viene fatto riferimento alla Substance inserita nel pacchetto.</li></ul> |
| **Cartella** | Posizione delle texture eseguite i baking al momento del salvataggio. Fai clic sul pulsante con tre punti per aprire una finestra di dialogo e scegli la cartella di esportazione. A destra sarà visibile un segno di spunta che indica se la cartella esiste effettivamente o meno. |
| **Nome** | Convenzione di denominazione delle texture eseguite i baking. Fate clic sul pulsante con tre punti per aprire un menu a discesa e inserire altri segnaposto (nome di backup, personalizzato, materiale, trama). |
| **Esempio** | Simulare un nome di file per verificare la convenzione di denominazione. |
| **Inserire la risorsa in una cartella specifica della trama** | Se questa opzione è attivata, le texture eseguite i baking verranno salvate in una cartella denominata file mesh. |

### Trame ad alta definizione

Questo pannello controlla l’elenco delle trame a poli alti e le relative impostazioni. Per ulteriori informazioni, vedere [parametri comuni](https://experienceleague.adobe.com/it/docs/substance-3d/bakers/bakers-settings/common-parameters).

![Trame ad alta definizione](bakers.resources/sd-high.png "Trame ad alta definizione")

### Valori predefiniti

Per ulteriori informazioni, vedere [parametri comuni](https://experienceleague.adobe.com/it/docs/substance-3d/bakers/bakers-settings/common-parameters).

![Valori predefiniti](bakers.resources/sd-default-values.png "Valori predefiniti")

### Elenco e impostazioni di rendering dei baker

L&#39;elenco di rendering di **Baker** consente di scegliere la texture eseguita i baking da generare. Per impostazione predefinita, l’elenco è vuoto.

* **Aggiunta nuovo baker:** Fare clic sul pulsante &quot;Aggiungi Baker&quot;.
* **Rimozione di un baker:** Selezionare il baker nell&#39;elenco, quindi fare clic sul pulsante &quot;Elimina baker&quot;.
* **Spostamento di un baker all&#39;inizio:** Selezionare il baker nell&#39;elenco, quindi fare clic sul pulsante &quot;Pull to top&quot;.
* **Spostamento verso il basso di un baker:** Selezionare il baker nell&#39;elenco, quindi fare clic sul pulsante &quot;Premere verso il basso&quot;.

Per impostazione predefinita, ogni baker nell’area eredita i valori predefiniti (vedi sopra). È possibile, ad esempio, ignorare le dimensioni (risoluzione) facendo clic sulla cella sulla riga del baker. Questo vale per le altre impostazioni della riga.

Quando si fa clic su un baker nell&#39;elenco, la vista Parametri Baker viene aggiornata con i relativi parametri specifici.

Per ulteriori informazioni sui parametri specifici, vedere: [Impostazioni Baker](https://experienceleague.adobe.com/it/docs/substance-3d/bakers/bakers-settings/bakers-settings).

![Elenco di rendering Baker](bakers.resources/sd-baker-list.png "Elenco di rendering Baker")
