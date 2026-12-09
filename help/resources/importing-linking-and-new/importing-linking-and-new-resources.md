---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/resources/importing-linking-and-new-resources.html"
breadcrumb-title: ""
description: Scopri come importare, collegare e creare nuove risorse in Substance 3D Designer per i tuoi progetti di materiali.
helpx_creative_field: ""
helpx_description: Designer > Resources > Importing, linking and new resources
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Importazione, collegamento e nuove risorse
user-guide-description: ""
user-guide-title: ""
source-git-commit: 69c74526c4f4c672e998f67d950ec2a63ada08ae
workflow-type: tm+mt
source-wordcount: '643'
ht-degree: 1%
---

# Importazione, collegamento e nuove risorse

Designer supporta 3 modalità di inserimento o creazione di risorse da utilizzare nei progetti.

È possibile accedere a tutti i metodi dal menu di scelta rapida di un pacchetto o di un elemento di cartella in Esplora risorse.

È inoltre possibile eliminare [le risorse supportate](../resources.md#resource-types) in un pacchetto per attivare il processo di importazione.
Se è possibile importare la risorsa, verrà richiesto di selezionare la modalità di importazione. In caso contrario, la risorsa verrà collegata.

I file che non sono risorse supportate o che non supportano [estrazione](#extracted-resources) sono collegati come [risorse generiche](../resources.md#resource-types).


## Nuove risorse

Per creare una nuova risorsa si intende che una risorsa nel pacchetto verrà creata da zero.

tra cui bitmap, grafica vettoriale e risorse per scene 3D. La nuova risorsa viene creata nel pacchetto e può essere modificata in Designer.

Le bitmap e la grafica vettoriale create funzionano in modo identico alle risorse importate. Per le bitmap, Designer crea un file in un `<package_name>.resources` accanto al pacchetto.

È possibile creare risorse per scene 3D dal vista 3D utilizzando l’azione `Scene > Create 3D resource from current scene`.\
Tale risorsa risiede solo nei dati del pacchetto come descrizione della scena, che può fare riferimento a file esterni come scene e texture 3D.


## Risorse importate

L&#39;importazione di una risorsa indica che il file di origine viene copiato accanto al file SBS in una cartella `<package_name>.resources` (bitmap) o serializzato direttamente nei dati del pacchetto (grafiche vettoriali).
La copia viene quindi utilizzata come risorsa nel pacchetto.

Una bitmap importata può essere modificata in Designer utilizzando [gli strumenti di pittura bitmap](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) nel vista 2D. Lo stesso vale per i file SVG importati utilizzando [gli strumenti di modifica vettoriale](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Le risorse importate **non sono più collegate** ai file di origine originali: le modifiche apportate al file di origine non vengono trasferite alla copia importata.

Nel caso di [file AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md), la procedura è un po&#39; più complessa; i grafici di Substance e le risorse bitmap vengono creati dal pacchetto AxF. Tuttavia, tutti questi elementi possono ancora essere modificati nei rispettivi editor: vista Grafico o Vista 2D.

>[!WARNING]
>
> Per i nuovi pacchetti, le risorse importate e nuove risorse non vengono salvate su disco finché il pacchetto non viene salvato. Fino ad allora, tutto vive in una posizione temporanea e si perde quando Designer viene chiuso.


## Risorse collegate

Collegare una risorsa significa che Designer farà riferimento al file sorgente nella posizione originale sul disco. Il file di origine è **di sola lettura**, indicato da un&#39;icona a forma di lucchetto nella risorsa.

Le risorse collegate sono **sincronizzate** con i relativi file di origine: se il file di origine viene modificato, Designer ricaricherà e aggiornerà automaticamente la risorsa nel pacchetto.

Di conseguenza, una bitmap in fase di edited in Photoshop, una grafica vettoriale in fase di modifica in Illustrator o una scena 3D in fase di modifica in un’applicazione 3D possono essere collegate al pacchetto e vengono aggiornate automaticamente in Designer durante il salvataggio del file sorgente.


## Risorse estratte

Alcuni file possono essere importati in Designer e il loro contenuto estratto in risorse che possono essere utilizzate nel pacchetto.

Queste comprendono:

* [File Photoshop (PSD)](../../resources/psd-resource/psd-resource.md): risorse bitmap dai livelli.
* [File Illustrator (AI)](../../resources/ai-artboard-resource/ai-artboard-resource.md): risorse bitmap dalle tavole da disegno.
* [File AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md): Substance grafici e risorse bitmap dai dati dei materiali e dalla texture.


## Eliminazione delle risorse

Quando si elimina una risorsa da un pacchetto, viene visualizzata la finestra di dialogo **Conferma rimozione elemento**. Se alcuni elementi in fase di rimozione sono *referenziati da altre risorse*, ad esempio [istanze di grafici](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) e [risorse bitmap](../../resources/bitmap-resource/bitmap-resource.md) utilizzate in [Substance grafici](../../compositing-graphs/substance-compositing-graphs.md), la finestra di dialogo includerà un *avviso ed elenco* di questi elementi.

>[!WARNING]
>
> Designer non è in grado di tenere traccia dei riferimenti alle risorse in altri pacchetti *non caricati*.
>
> Si consiglia pertanto di prestare attenzione all&#39;eliminazione delle risorse e di intraprendere azioni per evitare di interrompere le dipendenze in altri pacchetti.
> Queste azioni includono *la rimozione di tutti gli utilizzi* di queste risorse prima dell&#39;eliminazione.

![&quot;Risorsa eliminata in uso&quot; avviso](importing-linking-and-new-resources.resources/confirm-item-removal.png "&quot;Risorsa eliminata in uso&quot; avviso"){width="512px" align="center" zoomable="yes"}
