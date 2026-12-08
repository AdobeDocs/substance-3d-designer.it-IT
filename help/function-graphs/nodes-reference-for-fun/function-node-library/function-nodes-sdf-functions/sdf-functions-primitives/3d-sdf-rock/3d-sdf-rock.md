---
title: Rock
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Di base > Rock
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 2%
---

# Rock

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Rock](./3d-sdf-rock.png "Rock")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Una Funzione SDF per una forma rocciosa parametrica e casuale, costruita con Funzioni SDF.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| <b>Max. facet</b> *Numero intero* | Numero massimo di sfaccettature della roccia (fino a 32).<br><br><i>Impostazione predefinita: 8</i> |
| **Smoothness** *Virgola mobile* | Raggio degli archi arrotondati applicato ai bordi della roccia.<br><br><i>Impostazione predefinita: 0</i> |
| **Casualità** *Virgola mobile* | Modifica l&#39;orientamento e la distanza delle facce rispetto al centro.<br>Di conseguenza, valori maggiori producono una roccia più piccola.<br><br><i>Impostazione predefinita: 0</i> |
| **Valore di inizializzazione** *Virgola mobile* | Valore di inizializzazione per il parametro <b>Casualità</b>.<br><br><i>Impostazione predefinita: 0</i> |
| **Scala** *Virgola mobile* | Scala globale della forma della roccia.<br>Applicato dopo <b>Casualità</b> e prima di <b>Smoothness</b>.<br><br><i>Impostazione predefinita: 0.5</i> |
| **Posizione centrale** *Virgola mobile 3* | Posizione dello spazio globale del perno della roccia.<br><br><i>Impostazione predefinita: (0, 0, 0.5)</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
