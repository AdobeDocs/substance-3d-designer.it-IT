---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/interface/the-main-toolbar.html"
breadcrumb-title: ""
description: Scopri la barra degli strumenti principale di Substance 3D Designer per accedere a strumenti e comandi comuni per il tuo flusso di lavoro.
helpx_creative_field: ""
helpx_description: Designer > Interface > Main toolbar
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Barra degli strumenti principale
user-guide-description: ""
user-guide-title: ""
source-git-commit: dc5c3de1463b822490c6c4270642b7f6fcbbafd3
workflow-type: tm+mt
source-wordcount: '876'
ht-degree: 3%
---

# Barra degli strumenti principale

![interface-main-toolbar.png](the-main-toolbar.resources/interface-main-toolbar.png)

La barra degli strumenti principale di Designer nella parte superiore della finestra principale è composta da due parti: il menu principale e i pulsanti di accesso rapido. È possibile accedere a tutte le funzioni dei pulsanti di accesso rapido anche dai menu **File** e **Modifica**.

>[!NOTE]
>
> In *macOS*, il menu principale viene spostato nella barra dei menu di macOS.


## Pulsanti di accesso rapido

| Icona | Azione | Descrizione |
|:--|:--|:--|
| ![](the-main-toolbar.resources/newsubstance.png) | **Nuovo grafico Substance** | Apre la finestra [Nuovo grafico](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md). |
| ![](the-main-toolbar.resources/open.png) | **Apri** | Aprire un [pacchetto Substance esistente (.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md). |
| ![](the-main-toolbar.resources/saveall.png) | **Salva tutto** | Salva tutti i pacchetti elencati in [Explorer](../../interface/the-explorer-window/the-explorer-window.md). |
| ![](the-main-toolbar.resources/undo.png) | **Annulla** | Annullare l&#39;ultima operazione. |
| ![](the-main-toolbar.resources/redo.png) | **Ripeti** | Ripetere l&#39;ultima operazione annullata. |

## File

| Azione | Descrizione |
|:--|:--|
| **Nuovo** | Apre un sottomenu per creare un grafico o un pacchetto. <ul><li><b>Nuovo grafico Substance:</b> Visualizza la finestra <a href="../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md">Nuovo grafico</a> che consente di impostare un nuovo <a href="../../compositing-graphs/substance-compositing-graphs.md">grafico Substance</a></li><li><b>Nuovo grafico della funzione Substance:</b> Crea un nuovo pacchetto con un <a href="../../function-graphs/function-graphs.md">grafico della funzione</a></li><li><b>Vuoto:</b> crea un pacchetto vuoto.</li></ul> |
| **Apri** | Aprire un [pacchetto Substance esistente (.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md). |
| **Pacchetti recenti** | Visualizza un elenco dei pacchetti aperti di recente. Fare clic su una voce per aprirla. |
| **Aprire i pacchetti dell&#39;ultima sessione** | Apre tutti i pacchetti aperti al termine o alla chiusura dell&#39;ultima sessione. |
| **Salva tutto** | Salva tutti i pacchetti aperti, inclusi quelli caricati in background. |
| **Chiudi tutti** | Chiude tutti i pacchetti aperti. |
| **Ricarica risorse** | Forza il ricaricamento di [tutte le risorse, inclusi bitmap e dati SVG](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md). |
| **Esci** | Chiudete Substance 3D Designer. |

## Modifica

| Azione | Descrizione |
|:--|:--|
| **Annulla** | Annulla l&#39;ultima operazione. |
| **Ripeti** | Ripeti l&#39;ultima operazione annullata. |
| **Preferenze** | Apre le [Preferenze](../preferences-window/preferences-window.md). |

## Strumenti

| Azione | Descrizione |
|:--|:--|
| **Annulla rendering** | Interrompe il funzionamento corrente del motore di Substance. Può essere utilizzato per interrompere operazioni pesanti e indesiderate. |
| **Sospendi motore** | Sospende il motore di Substance. Ciò consente di velocizzare la modifica di [grafici Substance](../../compositing-graphs/substance-compositing-graphs.md) complessi. |
| **Cambia motore** | Apre una finestra per selezionare il motore di rendering. Le opzioni disponibili includono:<ul><li><b>Motori GPU:</b> DirectX (Windows)/OpenGL (macOS, Linux).</li><li><b>Motori CPU:</b> NEON (Apple Silicon) / SSE (Tutti gli altri)</li></ul> |
| **Substance Player** | Gestire l&#39;integrazione di Designer con Substance Player: <ul><li><b>Individua lettore:</b> comunicare a Designer dove è installato Windows Media Player.</li><li><b>Scarica lettore:</b> Apre la pagina <a href="https://helpx.adobe.com/substance-3d-player/home.html"> della documentazione della Substance Player</a>, in cui è possibile scaricare il lettore.</li></ul> |
| **Gestione plug-in** | Apre la finestra [Gestione plug-in](../../scripting/plugin-manager/plugin-manager.md), in cui è possibile installare, caricare e scaricare [Plug-in Python per Substance 3D Designer.](../../scripting/scripting.md) |


## Windows

| Azione | Descrizione |
|:--|:--|
| **Nuovo Esplora risorse** | Apre un nuovo ancoraggio di Esplora risorse. È possibile aprire più dock di Esplora risorse. |
| **Nuovo vista 3D** | Apre un nuovo ancoraggio di vista 3D. È possibile aprire più dock di vista 3D. |
| **Nuova visualizzazione libreria** | Apre un nuovo ancoraggio libreria. È possibile aprire più ancoraggi libreria. |
| **Editor Python** | Apre l&#39;editor Python utilizzato per [valutare e creare script](../../scripting/scripting.md). |
| **Ripristina layout** | Ripristina il layout predefinito dell&#39;area di lavoro. Tutte le finestre verranno riorganizzate e alcune potrebbero essere nuovamente nascoste. Utilizzare in caso di problemi con il layout del programma. |
| **Annulla ingrandimento finestra** | Quando un pannello è *ingrandito*, questa opzione lo rende ingrandito e ripristina il layout com&#39;era *prima* che la finestra fosse ingrandita |
| **Esplora risorse** | Mostra/Nascondi [Esplora risorse](../the-explorer-window/the-explorer-window.md). |
| **Grafico** | Mostra/Nascondi [finestre grafico](../../interface/the-graph-view/the-graph-view.md). |
| **Parametri** | Mostra/Nascondi [Proprietà](../properties/properties.md). |
| **Console** | Mostra/Nasconde la finestra Console. |
| **vista 3D** | Mostra/Nascondi [vista 3D](../../interface/3d-view/3d-view.md). |
| **Gestione dipendenze** | Mostra/Nascondi [Gestione dipendenze](../../interface/dependency-manager/dependency-manager.md). |
| **Visualizzazioni 2D** | Mostra/Nascondi [vista 2D](../2d-view/2d-view.md). |
| **Libreria** | Mostra/Nascondi la [finestra Libreria.](../../interface/the-library/the-library.md) |
| **Barra degli strumenti principale** | Mostra/Nasconde la barra degli strumenti principale (solo pulsanti di accesso rapido). |

>[!NOTE]
>
> Per ulteriori informazioni sulla gestione dei pannelli di Designer e sulle sue funzioni di personalizzazione e ottimizzazione dei flussi di lavoro, visitate la pagina [Personalizzazione dell&#39;area di lavoro](../../interface/customizing-your-wor/customizing-your-workspace.md) di questa documentazione.

## Aiuto

| Azione | Descrizione |
|:--|:--|
| **Tutorials** | Apre il sito Web [Esercitazioni per Substance 3D](https://substance3d.adobe.com/tutorials/) (in precedenza Substance Academy). |
| **Note sulla versione** | Apre una finestra con il log delle modifiche della versione più recente. |
| **Requisiti tecnici** | Mostra i requisiti tecnici per eseguire l&#39;applicazione. |
| **Documentazione** | Apre il browser Web predefinito in [questa documentazione](https://www.adobe.com/go/Substance-3D-doc-Designer_it). |
| **Documentazione di scripting** | Apre il browser Web nei documenti API Python locali. |
| **Forum** | Apre il browser Web nel forum della [community di supporto](https://forum.substance3d.com/) per mettersi in contatto con la community e porre domande. |
| **Segnala un bug** | Aprire la finestra di segnalazione dei bug. |
| **Esporta registro** | Esporta i file di registro correnti in un file compresso (zip) da fornire al supporto tecnico. |
| **Invia feedback** | Apre il browser Web nella home page della [Community di supporto](https://www.adobe.com/go/Substance-3D-feedback-Designer_it) di Adobe. |
| **Risorse Substance 3D** | Sfoglia [contenuti 3D premium](https://substance3d.adobe.com/assets) per gli abbonati (in precedenza Substance Source). |
| **Risorse della community di Substance 3D** | Consente di sfogliare [risorse della community gratuite](https://substance3d.adobe.com/community-assets/) (in precedenza Substance share). |
| **Gestione account** \* | Apre la pagina Web per l&#39;account di Adobe. |
| **Accedi/Esci** \* | Consente di accedere/uscire dal tuo account Adobe. |
| **Schermata Home** | Visualizza la finestra di dialogo [Schermata iniziale](../../interface/home-screen/home-screen.md). |
| **Novità** | Visualizza una schermata che evidenzia le funzioni aggiunte all’ultima versione di Designer |
| **Schermata introduttiva** \* | Visualizza la schermata a che guida i nuovi utenti attraverso lo scopo di Designer e la sua posizione nell&#39;[ecosistema Substance 3D](https://helpx.adobe.com/it/substance-3d.html) |
| **Partner** | Consente di accedere alle esclusioni di garanzia e agli avvisi per integrazioni di terze parti dei nostri partner in Designer. |
| **Informazioni su Substance 3D Designer** | Visualizza informazioni sull&#39;applicazione e i relativi componenti, ad esempio il numero di versione. |

\*: queste opzioni sono disponibili solo nella versione di Designer installata tramite [Adobe Creative Cloud Desktop](https://creativecloud.adobe.com/en/apps/download/creative-cloud), che richiede un abbonamento a [Substance 3D](https://www.adobe.com/it/creativecloud/plans.html?amp%3Bplan=individual#filter=3dar).
