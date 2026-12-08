---
title: Allungato
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Trasforma > Allunga
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '134'
ht-degree: 2%
---

# Allungato

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona allungamento](./3d-sdf-transform-elongate.png "Allungamento")

**In:** Funzione SDF > Trasforma

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Allungare una forma SDF da una posizione regolabile.<br>In modo efficace e lineare, estende il volume di una forma SDF partendo da una sezione regolabile.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **SDF** *Virgola mobile* | Forma SDF di input. |
| **Allungamento** *Virgola mobile 3* | Lunghezza dell’allungamento sugli assi X, Y e Z. |
| **Posizione centrale** *Virgola mobile 3* | Posizione dello spazio mondo da cui verrà allungata la forma.<br>Ad esempio, la posizione della sezione allungata. |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
