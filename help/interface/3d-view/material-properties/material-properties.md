---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/interface/3d-view/material-properties.html"
breadcrumb-title: ""
description: Configura le proprietà del materiale nella vista 3D per visualizzare in anteprima e regolare l'aspetto dei materiali Substance sugli oggetti 3D.
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D View > Material properties
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Proprietà dei materiali
user-guide-description: ""
user-guide-title: ""
source-git-commit: 8c00de634e31b4f71866b51f65904f33d032fe70
workflow-type: tm+mt
source-wordcount: '1403'
ht-degree: 28%
---

# Proprietà dei materiali

[vista 3D](../../../interface/3d-view/3d-view.md) esegue il rendering della superficie dei modelli utilizzando un programma denominato *shader*. Lo shader definisce il materiale
applicato al modello utilizzando un elenco di proprietà che influiscono su vari aspetti dell&#39;aspetto del modello.

Il menu **Materiali** dei vista 3D consente di controllare lo shader utilizzato per ciascuno dei materiali della scena.

## OpenPBR

Per impostazione predefinita, Designer utilizza il modello di materiale [OpenPBR](https://academysoftwarefoundation.github.io/OpenPBR/), che supporta diversi effetti complessi, ad esempio l&#39;anisotropia,
trasmissione e fuzz.

I [modelli di grafici](../../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md#graph-templates) predefiniti e i [campioni di materiale](../../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md#material-samples) inclusi in Designer sono tutti basati sul modello di OpenPBR.

Le proprietà di questo shader seguono il [riferimento al parametro OpenPBR](https://academysoftwarefoundation.github.io/OpenPBR/#parameterreference) e sono *condivise* attraverso il rasterizzatore,
Tracciatore percorso GPU e [rendering 3D](../3d-renderers/3d-renderers.md) OpenGL.

+++ UV

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Affiancamento | `tiling` | A virgola mobile | 1.0 | Quantità di ripetizioni di texture in una cella UV, dove un valore più alto<br/>determina un numero maggiore di ripetizioni di texture. |
| Abilita dimensioni fisiche da grafico | N.D. | Booleano | False | Regola automaticamente l&#39;Affiancamento in base alla [Dimensioni fisiche](../../../compositing-graphs/graph-parameters/graph-parameters.md)<br/>del grafico per rappresentare il materiale alla scala appropriata. |
| Scala UV | `uvScale` | Float2 | 1.0, 1.0 | Regola la scala dell&#39;Affiancamento in base a un fattore separato per U e V, dove <br/>un valore più elevato genera un numero maggiore di ripetizioni di texture. |

+++

+++ Base

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Spessore | `baseWeight` | A virgola mobile | 1.0 | Moltiplicatore sull&#39;intensità del riflesso dalla base diffusa e metallica. |
| Colore | `baseColor` | Virgola mobile3 (RGB) | 0.8, 0.8, 0.8 | Colore del riflesso dalla base diffusa e metallica. |
| Metallicità | `metalness` | A virgola mobile | 0.0 | Consente di specificare l’aspetto metallico del materiale di base. (Quadra la base dal dielettrico puro al metallo puro) |
| Rugosità diffusa | `diffuseRoughness` | A virgola mobile | 0.0 | Rugosità della riflessione diffusa. Più alti sono i valori, più piatta apparirà la superficie. |

+++

+++ Speculare

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Spessore | `specularWeight` | A virgola mobile | 1.0 | Moltiplica la riflettanza speculare. |
| Colore | `specularColor` | Virgola mobile3 (RGB) | 1.0, 1.0, 1.0 | Colore del riflesso dello specular. (Controlla la tinta dei bordi fisica per i metalli,<br/>e una tinta complessiva non fisica per i dielettrici) |
| Ruvidità | `specularRoughness` | A virgola mobile | 0.3 | Rugosità del riflesso specular. I numeri più bassi producono riflessi più netti, mentre quelli più alti producono riflessi più sfocati.<br/> |
| Anisotropia | `specularAnisotropy` | A virgola mobile | 0.0 | La distorsione direzionale della rugosità della base metallica/dielettrica, risultante<br/>in luci sempre più allungamento lungo la direzione tangente. |
| IOR | `specularIOR` | A virgola mobile | 1.5 | Indice di rifrazione della base dielettrica. |

+++

+++ Trasmissione

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Spessore | `transmissionWeight` | A virgola mobile | 0.0 | Peso della miscela tra la base dielettrica trasparente e opaca.<br/>Maggiore è il valore, maggiore sarà la trasparenza del materiale. |
| Colore | `transmissionColor` | Virgola mobile3 (RGB) | 1.0, 1.0, 1.0 | Controlla il colore della base trasparente dovuto all&#39;assorbimento volumetrico<br/>della legge della birra sotto la superficie. |
| Profondità | `transmissionDepth` | A virgola mobile | 0.0 | Specifica la distanza di percorrenza della luce all&#39;interno della base trasparente prima che <br/> diventi esattamente `transmission_color` in base alla legge di Beer. |
| A dispersione | `transmissionScatter` | Virgola mobile3 (RGB) | 0.0, 0.0, 0.0 | Controlla il colore della luce distribuita volumetricamente all’interno della base trasparente. |
| Anisotropia | `transmissionAnisotropy` | A virgola mobile | 0.0 | Quantità di distorsione direzionale, o anisotropia, della dispersione volumetrica<br/>nella base trasparente. |
| Scala di dispersione | `transmissionDispersionScale` | A virgola mobile | 0.0 | Scala in modo lineare la quantità di dispersione. |
| Numero Abbe | `transmissionAbbeNumber` | A virgola mobile | 20.0 | Numero Abbe fisico del mezzo dielettrico, che descrive quanto<br/>l&#39;indice dielettrico di rifrazione varia a seconda delle lunghezze d&#39;onda. |

+++

+++ Sottosuperficie

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Spessore | `subsurfaceWeight` | A virgola mobile | 0.0 | Peso della miscela che regola la base dielettrica opaca tra <br/>riflessione diffusa e dispersione sottosuperficiale. |
| Colore | `subsurfaceColor` | Virgola mobile3 (RGB) | 0.8, 0.8, 0.8 | Colore del riflesso osservato del mezzo di dispersione della sottosuperficie. |
| Raggio | `subsurfaceRadius` | A virgola mobile | 1.0 | Scala di lunghezza del percorso libero medio di dispersione della sottosuperficie. |
| Scala raggio | `subsurfaceRadiusScale` | Virgola mobile3 (RGB) | 1.0, 0.5, 0.25 | Moltiplicatore RGB a subsurface_radius, che fornisce la dispersione per canale<br/>percorsi medi liberi. |
| Anisotropia | `subsurfaceAnisotropy` | A virgola mobile | 0.0 | Controlla la funzione di fase della dispersione del sottosuolo, dove zero<br/>dispersione la luce in modo uniforme, i valori positivi dispersione in avanti e i valori negativi<br/>dispersione all&#39;indietro. |

+++

+++ Rivestimento

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Spessore | `coatWeight` | A virgola mobile | 0.0 | Il peso della presenza di uno strato riflettente trasparente sopra il materiale.<br/>Usare per materiali come pitture per auto o uno strato oleoso. |
| Colore | `coatColor` | Virgola mobile3 (RGB) | 1.0, 1.0, 1.0 | Colore della trasparenza dello strato di rivestimento, dovuto all&#39;assorbimento nel rivestimento. |
| Ruvidità | `coatRoughness` | A virgola mobile | 0.0 | Rugosità dei riflessi del rivestimento trasparente.<br/>Più basso è il valore, più nitido sarà il riflesso. |
| Anisotropia | `coatAnisotropy` | A virgola mobile | 0.0 | Distorsione direzionale della rugosità del livello del rivestimento trasparente,<br/>risultante in luci sempre più allungamento lungo la direzione della tangente del pelo. |
| IOR | `coatIOR` | A virgola mobile | 1.6 | Indice di rifrazione dello strato riflettente trasparente. |
| Oscuramento | `coatDarkening` | A virgola mobile | 1.0 | Modula l’effetto fisico di scurimento del rivestimento. |

+++

+++ Fuzz

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Spessore | `fuzzWeight` | A virgola mobile | 1.0 | Spessore della presenza di uno strato di fuzz che può essere utilizzato per approssimare microfibre,<br/>per tessuti quali velluto e satinato nonché grani dust. |
| Colore | `fuzzColor` | Virgola mobile3 (RGB) | 1.0, 1.0, 1.0 | Il colore del livello Fuzz. |
| Ruvidità | `fuzzRoughness` | A virgola mobile | 0.5 | Rugosità del livello Fuzz. |

+++

+++ Emissione

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Luminanza | `emissionLuminance` | A virgola mobile | 0.0 | Quantità di luce emessa, indicata come luminanza in nit. |
| Colore | `emissionColor` | Virgola mobile3 (RGB) | 1.0, 0.0, 0.0 | Il colore della luce emessa. |

+++

+++ Pellicola sottile

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Spessore | `thinFilmWeight` | A virgola mobile | 0.0 | Peso di copertura del film sottile.<br/>Usare per materiali quali pitture per auto multicolore o bolle di sapone. |
| Spessore | `thinFilmThickness` | A virgola mobile | 0.5 | Il thickness dello strato sottile sulla base. (in micrometri) |
| IOR | `thinFilmIOR` | A virgola mobile | 1.4 | L&#39;indice di rifrazione della pellicola sottile. |

+++

+++ Geometria

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Opacità | `opacity` | A virgola mobile | 1.0 | Opacità dell&#39;intero materiale. |
| Con pareti sottili | `thinWalled` | Booleano | False | Se è true, la superficie è a due lati e rappresenta un guscio infinitesimalmente sottile.<br/>Ideale per oggetti estremamente geometricamente sottili come foglie o carta. |
| Normale | `normal` | Virgola mobile3 (RGB) | 0.5, 0.5, 1.0 | Immettete una normale geometrica per la superficie. |
| Tangente | `tangent` | Virgola mobile3 (RGB) | 1.0, 0.5, 0.0 | Immettete una tangente geometrica. |
| Rivestimento normale | `coatNormal` | Virgola mobile3 (RGB) | 0.5, 0.5, 1.0 | Inserite la normale per lo strato di rivestimento. |
| Tangente rivestimento | `coatTangent` | Virgola mobile3 (RGB) | 1.0, 0.5, 0.0 | Immettete una tangente geometrica per il livello di rivestimento. |
| Altezza | `height` | A virgola mobile | 0.5 | Quantità di Spostamento (o rilievo) nella direzione della normale.<br/>Quando il height è uguale al livello del height, non si verifica spostamento.<br/>Lo Spostamento è un cambiamento scalare nella posizione della superficie verso una superficie normale non perturbata<br/>fusa.<br/>Nei casi in cui lo spostamento tassellato non è possibile o desiderato, è possibile implementare <br/>il height come mappa di rilievo. |
| Livello di altezza | `heightLevel` | A virgola mobile | 0.5 | Valore del height corrispondente all&#39;assenza di spostamento (valore di livello zero).<br/>Il livello del Height sposta (ma non ridimensiona né capovolge) lo spostamento rispetto<br/>alla superficie dell&#39;oggetto non spostato.<br/>Se il livello del height è 0, lo spostamento è superiore.<br/>Se il livello del height è 1, tutto lo spostamento si trova sotto la superficie, ma mantiene comunque<br/>la stessa scala e direzione. |
| Scala altezza | `heightScale` | A virgola mobile | 1.0 | Scala dello spostamento o del rilievo nelle unità di spazio della scena.<br/>L&#39;ampiezza e la direzione della scala sono indipendenti dal valore del livello del height. |

+++

### Compatibilità con i grafici esistenti

Alcune proprietà dei materiali OpenPBR hanno identificatori di utilizzo diversi rispetto ad altri modelli inclusi in Designer.
Designer rileva automaticamente alcuni identificatori per garantire la compatibilità con OpenPBR come modello predefinito.

+++ Mapping da legacy a utilizzo OpenPBR

| Precedente | OpenPBR |
|---|---|
| metallico | metallicità |
| specularEdgeColor | specularColor |
| ruvidità | specularRoughness |
| anisotropiaLivello | specularRoughnessAnisotropy |
| IOR | specularIOR |
| absorptionColor | transmissionColor |
| absorptionDistance | transmissionDepth |
| traslucidità | subsurfaceWeight |
| scatteringColor | subsurfaceColor |
| scatteringDistance | subsurfaceRadius |
| scatteringDistanceScale | subsurfaceRadiusScale |
| coatOpacity | coatWeight |
| sheenOpacity | fuzzWeight |
| sheenColor | fuzzColor |
| sheenRoughness | fuzzRoughness |
| con emissioni | emissionColor |

+++

### Occlusione ambientale

La proprietà di occlusione ambientale è *non* parte del modello di OpenPBR, ma è ancora supportata per l&#39;ombreggiatura di materiali di OpenPBR nei **Rasterizer** e nei **OpenGL** [moduli di rendering 3D](../3d-renderers/3d-renderers.md).

| Parametro | Identificatore di utilizzo | Tipo | Predefinito | Descrizione |
|---|---|---|---|---|
| Occlusione ambientale | `ambientOcclusion` | A virgola mobile | 1.0 | Mappa di Occlusione ambientale per scurire le aree occluse.<br/>Bianco (1,0) significa completamente illuminato, nero (0,0) significa completamente occluso. |

### Ulteriore lettura

Per ulteriori informazioni su OpenPBR, ecco alcune risorse:

* [Adobe di blog](https://blog.adobe.com/en/publish/2023/08/08/openpbr-strengthens-interoperability-enabling-enhanced-creativity)
* [White paper](https://academysoftwarefoundation.github.io/OpenPBR/)
* [OpenPBR BSDF su GitHub](https://github.com/adobe/openpbr-bsdf)
* [Designer 16.0: supporto di OpenPBR](../../../release-notes/version-16-0/version-16-0.md#openpbr-support)

<a name="adobe-standard-material"></a>

## Materiale standard Adobe

Il modello di Adobe Standard Material (ASM) è stato introdotto in Designer 11.2 ed è lo shader predefinito di Designer
fino alla versione 15.1

Mentre Designer viene spostato in OpenPBR come nuovo modello predefinito, ASM è ancora incluso e le sue proprietà sono condivise
attraverso il rasterizzatore, il tracciatore del percorso GPU e i [rendering 3D](../3d-renderers/3d-renderers.md) OpenGL.

Modello documentato [qui](https://experienceleague.adobe.com/it/docs/substance-3d/general-knowledge/asm/adobe-standard-material).

<a name="usdpreviewsurface"></a>

## UsdPreviewSurface

Lo scopo del modello UsdPreviewSurface è l&#39;anteprima dei materiali con un set di funzionalità di base che promuova la compatibilità
tra moduli di rendering che includono USD e/o Hydra.

In Designer, questo modello di materiale è supportato solo dai [moduli di rendering 3D](../3d-renderers/3d-renderers.md) di Rasterizer e GPU Path Tracer.

Modello documentato [qui](https://openusd.org/dev/spec_usdpreviewsurface.html).
