---
title: Scala
description: Designer > Substance grafici composizione > Nodi riferimento per Substance grafici composizione > Libreria nodi > Funzione SDF > Trasforma > Scala
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 4%
---

# Scala

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Ridimensionamento](./3d-sdf-transform-scale.png "Ridimensionamento")

**In:** Funzione SDF > Trasforma

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Ridimensionare in modo uniforme una forma SDF.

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
| **Scala** *Virgola mobile* | Fattore di scala uniforme.<br><br><i>Impostazione predefinita: 1</i> |
| **Posizione dei punti cardini** *Virgola mobile 3* | Posizione dello spazio globale del fulcro locale della forma SDF, in cui (0, 0, 0) posiziona il fulcro al centro della forma SDF. <br>Definisce l&#39;origine del ridimensionamento.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
