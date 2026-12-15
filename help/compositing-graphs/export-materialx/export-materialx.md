---
title: Esporta in MaterialX
description: Designer > Substance grafici composizione > Esporta in materialeX
source-git-commit: 6f3e9950e0e1c167d959d40cd07d9994c03c0f8a
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 1%
---

# Esporta in MaterialX


<table style="border: 0;">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Designer può esportare gli output dei grafici Substance in file MaterialX.

MaterialX è uno standard per descrivere l’aspetto di una superficie o di un volume in un formato portatile e scambiabile, utilizzato dai moduli di rendering 3D per l’ombreggiatura.\
L&#39;aspetto viene definito da un grafico con una libreria standard di nodi che è possibile espandere.

Utilizza il formato [XML](../../learning-tutorials/essentials/glossary/glossary.md#x) ed è supportato in molte applicazioni e moduli di rendering, tra cui Autodesk Maya, Pixar RenderMan e NVIDIA Omniverse.

Ulteriori informazioni: [Sito Web ufficiale](https://materialx.org/)

</td>
<td width="25%" style="border: 0;" valign="top">

![Logo MaterialX](export-materialx.resources/materialx-logo.png){width="256"}

</td>
</tr>
</table>


## Come esportare in MaterialX

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

L&#39;esportazione in MaterialX viene eseguita dalla finestra di dialogo [Esporta output](../exporting-bitmaps/exporting-bitmaps.md#displaying-the-export-outputs-dialog).\
È possibile accedere direttamente alla scheda `MaterialX` da un&#39;azione dedicata in Esplora risorse.

Gli output del grafico selezionati verranno inclusi nel file MaterialX esportato, a condizione che soddisfino *tutti* dei seguenti requisiti:

1. L&#39;output è abilitato
2. L’output è collegato a un nodo nel grafico
3. L&#39;output ha almeno un utilizzo definito incluso nella definizione del materiale di destinazione
4. L’output fornisce un valore il cui tipo è supportato dal suo utilizzo nella definizione del materiale di destinazione

Vengono generati avvisi per gli output abilitati che non soddisfano questi requisiti. Passa un’avvertenza per ulteriori informazioni sul problema.

I requisiti 3 e 4 sono spiegati più dettagliatamente nella sezione seguente.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-explorer.png" alt="Opzione di esportazione MaterialX in Esplora risorse" />

</td>
</tr>
</table>

### Finestra di dialogo Esporta

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

La scheda `MaterialX` della finestra di dialogo **Esporta output** consente di impostare l&#39;esportazione degli output del grafico selezionati in un file MaterialX.

Le opzioni di esportazione sono elencate di seguito.

Nella sezione `Outputs` sono elencati gli output del grafico, nidificati sotto il relativo gruppo.\
Ogni output è elencato in base all’identificatore e accanto a esso viene visualizzata un’icona di avviso per ogni output che non soddisfa i requisiti elencati sopra. Passa il mouse sull&#39;icona per ulteriori informazioni sul problema.

Se non è selezionato alcun output o nessun output soddisfa i requisiti, il pulsante `Export MaterialX` verrà disabilitato.

Analogamente alle schede `Textures` e `Batch textures`, le impostazioni vengono salvate nel file SBS che ospita il grafico, in modo che le opzioni di esportazione vengano mantenute per tutte le sessioni e i sistemi.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-dialog.png" alt="Finestra di dialogo di esportazione di MaterialX" />

</td>
</tr>
</table>

| Opzione | Descrizione |
|:--|:--|
| **File MaterialX** | Percorso del file MaterialX da esportare.<br><br>Il campo può essere modificato manualmente e genera un errore se il percorso non è valido e disattiva il pulsante `Export MaterialX`.<br>L&#39;estensione `.mtlx` viene aggiunta automaticamente al nome del file. |
| **Cartella Mappe** | Nome della cartella in cui verranno esportate le mappe texture.<br>Se lasciato vuoto, per impostazione predefinita prende il nome dal file MaterialX.<br><br>Questo percorso è *relativo* e supporta gli operatori seguenti:<br>`/` per passare alla gerarchia delle cartelle,<br>`../` per passare alla gerarchia delle cartelle,<br>`.` per specificare il percorso corrente.<br><br>Se il percorso specificato non esiste, verrà creato automaticamente.<br>Un percorso non valido genera un errore e disabilita il pulsante `Export MaterialX`. |
| **Formato** | Formato di file delle mappe texture esportate. Assicuratevi di selezionare un formato che supporti la precisione richiesta per la texture. |
| **Pattern** | Pattern utilizzato per denominare le mappe texture esportate.<br><br>Le macro sono disponibili facendo clic sul pulsante freccia del campo.<br><br>La macro `{usages}` impostata per impostazione predefinita aggiunge tutti gli utilizzi di output, separati da un carattere di sottolineatura `_`.<br><br>Il campo **Pattern** sottostante fornisce un&#39;anteprima del nome della texture esportata senza estensione. Selezionate un output per visualizzarne l’anteprima del nome file. |

## Aderenza alla definizione del materiale di destinazione

Per garantire la compatibilità con il modulo di rendering di destinazione, il file MaterialX esportato deve definire le proprietà del materiale che rispettano una definizione di materiale specificata.

Questo viene applicato controllando quanto segue per ogni output:

>[!INFO]
>
>Attualmente, Designer *only* supporta [OpenPBR](../../learning-tutorials/essentials/glossary/glossary.md#o) come definizione di materiale per l&#39;esportazione di MaterialX.

### Utilizzi

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

[I nodi di output](../nodes-reference-for-com/atomic-nodes/output/output.md) dispongono di un attributo `Usages` che definisce le proprietà del materiale a cui deve essere connesso l&#39;output.

Ad OpenPBR, gli identificatori di utilizzo di queste proprietà sono elencati [qui](../../interface/3d-view/material-properties/material-properties.md#openpbr).

Ad esempio, per poter collegare un output alla proprietà &#39;anisotropia rugosità Specular&#39; di un materiale OpenPBR, è necessario che sia utilizzato `specularRoughnessAnisotropy`.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-usages.png" alt="Usi di output nella finestra di dialogo di esportazione di MaterialX" />

</td>
</tr>
</table>

Se un output ha *più* utilizzi supportati, sarà connesso a tutte le proprietà corrispondenti nel file MaterialX esportato, a condizione che il tipo del suo valore sia compatibile. (Vedi di seguito)\
Se un output ha *nessun* utilizzi supportati, l&#39;output sarà completamente assente nel file MaterialX esportato.

Se più output hanno lo *stesso* utilizzo, solo il *primo* verrà connesso alla proprietà corrispondente nel file MaterialX esportato.\
L&#39;ordine degli output è definito nelle [proprietà del grafico](../graph-parameters/graph-parameters.md#outputs).

### Tipi di valore

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Il valore di un output è definito dal nodo a cui è connesso.

Il tipo di questo valore deve essere *compatibile* con il tipo delle proprietà del materiale a cui è connesso l&#39;output.\
Ad OpenPBR, questi tipi sono elencati [qui](../../interface/3d-view/material-properties/material-properties.md#openpbr).

Per le immagini, i valori sono mappabili ai seguenti tipi:
* Colore: `float3`, `vector3`
* Scala di grigi: `float`

Per i valori non elaborati (ad esempio da un nodo [Costante](../nodes-reference-for-com/node-library/values/constant.md)), il tipo viene applicato rigorosamente così come è.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-value-type.png" alt="Tipi di valore di output nell&apos;esportazione di MaterialX" />
<i>Tipi di valori di output nell'esportazione MaterialX: <code>Color</code> è mappabile al tipo di Colore di base, <code>float</code> corrisponde al tipo di metalness, <code>Color</code> non può essere mappato al tipo di rugosità dello Specular e genera un avviso.</i>

</td>
</tr>
</table>


## Specifiche tecniche

Designer utilizza MaterialX **versione 1.38**.

Il materiale è definito nel ramo `surfaceshader` di un elemento radice `surfacematerial`.

Il ramo utilizza un nodo `SurfaceShader_ND_open_pbr_surface_surfaceshader` per descrivere un materiale OpenPBR.\
Lo Spostamento è definito in un ramo `displacementshader` dedicato dello stesso elemento radice `surfacematerial`, [vedi di seguito](#displacement).

+++ Esempio di radice di materiale di superficie

```
<surfacematerial name="Material" type="material">
  <input name="surfaceshader" type="surfaceshader" nodename="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
  <input name="displacementshader" type="displacementshader" nodename="geometry_height_displacement" />
</surfacematerial>
```

+++

### Texture e valori

Gli output del grafico sono collegati agli input del nodo in base al relativo [utilizzo](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md#attributes). Per un elenco della mappatura tra usi e proprietà dei materiali OpenPBR, vedere [questa pagina](../../interface/3d-view/material-properties/material-properties.md#openpbr).

Se l&#39;output del grafico è fornito con una *texture*, tale input è connesso a un nodo `UsdUVTexture` in un grafico secondario `SurfaceShader_ND_open_pbr_surface_surfaceshader` che fa riferimento a tale texture.

+++ Texture esempio di input

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_color" type="color3" output="rgb" nodename="base_color_ImageTexture" />
  <input name="base_metalness" type="float" output="r" nodename="base_metalness_ImageTexture" />
  <input name="geometry_coat_tangent" type="vector3" nodename="geometry_coat_tangent_tangentmap" />
  <input name="geometry_normal" type="vector3" nodename="geometry_normal_normalmap" />
  <input name="geometry_tangent" type="vector3" nodename="geometry_tangent_tangentmap" />
  <input name="specular_roughness" type="float" output="r" nodename="specular_roughness_ImageTexture" />
</open_pbr_surface>
```

+++

Se l&#39;output del grafico è fornito con un *valore raw*, tale input è stato fornito direttamente con una costante.

+++ Esempio di input di valore

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_metalness" type="float" value="0.65" />
  <input name="geometry_coat_normal" type="vector3" value="0.5, 0.5, 1" />
</open_pbr_surface>
```

+++

### Spostamento

Se un grafico ha un output con utilizzo `height` e il suo valore è una *texture*, il &#39;Materiale&#39; `surfacematerial` utilizzerà il suo input `displacementshader` per descrivere lo spostamento.

L&#39;input è connesso a un nodo `geometry_height_displacement` (definizione: `ND_displacement_float`), che fornisce gli output dei grafici **Height** (utilizzo: `height`) e **Scala Height** (utilizzo: `heightScale`).
Questi output sono connessi rispettivamente agli input `displacement` e `scale` del nodo.

+++ Spostamento input esempio

```
<displacement name="geometry_height_displacement" type="displacementshader" nodedef="ND_displacement_float">
  <input name="displacement" type="float" nodename="geometry_height_subtract" />
  <input name="scale" type="float" value="2.5" />
</displacement>
```

+++

L&#39;input `displacement` (texture height) è connesso a un nodo `geometry_height_subtract` (definizione: `ND_subtract_float`), che sottrae l&#39;output del grafico **livello Height** (utilizzo: `heightLevel`) alla texture height.
Se nel grafico non è presente un output con tale utilizzo, viene utilizzato il valore predefinito di 0,5.

+++ Esempio di sottrazione height

```
<subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
  <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
  <input name="in2" type="float" value="0.5" />
</subtract>
```

+++

>[!INFO]
> 
> Se il grafico presenta un output &#39;Height&#39;, il ramo `displacementshader` sarà presente nel file MaterialX.
> 
> Tuttavia, gli output &#39;Scala Height&#39; e &#39;Livello Height&#39; sono *non necessari* per l&#39;esportazione dello spostamento.\
> Nei seguenti casi verranno utilizzati i valori predefiniti rispettivamente di 1,0 e 0,5:
>
> * Il grafico non ha output con un utilizzo `heightScale` / `heightLevel`.
> * Il grafico ha output con gli utilizzi previsti, ma il valore è una *texture*, che al momento non è supportata.

Di seguito è riportato un esempio di output di grafici che impostano in modo esplicito le impostazioni di spostamento tramite gli utilizzi `height`, `heightScale` e `heightLevel`:

![materialx-export-height-outputs.png](export-materialx.resources/materialx-export-height-outputs.png){align="center" width="80%" zoomable="yes"}\
*Si noti che l&#39;utilizzo di `heightScale` è impostato nell&#39;output &#39;Scala di Height&#39;.*

### Gestione del colore

Per garantire coerenza visiva tra i moduli di rendering, i file MaterialX esportati da Designer definiscono gli spazi colore per texture e valori.

#### Spazio cromatico di lavoro

Viene definito nell’intestazione e viene utilizzato per tutti gli input che non specificano uno spazio colore esplicito.

```
<materialx version="1.38" colorspace="lin_rec709_scene">
```

#### Spazi cromatici per texture e valori

Nella maggior parte dei casi, gli input definiranno un attributo `colorspace` per specificare lo spazio colore del valore o della texture.\
Questo attributo sostituisce lo spazio colore di lavoro definito nell&#39;intestazione.

Per **texture**, è definito al livello di input `UsdUVTexture` accanto al percorso del file.

```
# Base color
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
  <input name="file" type="filename" value="openPBRCoat/baseColor.tif" colorspace="srgb_rec709_scene" />
  <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
(...)
# Metalness
<UsdUVTexture name="base_metalness_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openPBRCoat/metalness_metallic.tif" colorspace="raw" />
      <input name="st" type="vector2" nodename="base_metalness_PrimvarReader" />
    </UsdUVTexture>
```

Per **valori**, è definito al livello di input `surfaceshader` accanto al valore costante e solo per *colori sottoposti a rendering*. Ad esempio, lo spazio colore `raw` è omesso.

```
<open_pbr_surface name="Surface" type="surfaceshader">
  <input name="base_color" type="color3" value="0.2, 0.35, 0.6" colorspace="srgb_rec709_scene" />
  <input name="base_metalness" type="float" value="0.65" />
```

#### Spazi cromatici e sistemi di gestione del colore

Per le texture e i valori vengono utilizzati due spazi colore principali, a seconda che rappresentino *dati grezzi* (ad esempio normale, rugosità, metallizzazione) o *colori renderizzati* (ad esempio colore di base, colore di emissione).\
Sebbene `raw` sia sempre utilizzato per i dati raw, lo spazio cromatico per i colori sottoposti a rendering dipende dal sistema di gestione del colore (CMS) utilizzato in Designer.

Riepilogo degli spazi colore utilizzati nei file MaterialX esportati:

| CMS | Spazio cromatico di lavoro | Input di dati | Ingressi colore |
|:--|:--|:--|:--|
| **Precedente** | `lin_rec709_scene` | `raw` | `srgb_rec709_scene` |
| **OCIO** | Da file di configurazione | `raw` | Da file di configurazione |
