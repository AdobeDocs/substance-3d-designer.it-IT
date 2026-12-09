---
title: Torsione (inesatta)
description: Designer > Substance grafici composizione > Nodi riferimento per Substance grafici composizione > Libreria nodi > Funzione SDF > Trasforma > Torsione (inesatta)
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '175'
ht-degree: 2%
---

# Torsione (inesatta)

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Torsione (inesatta)](./3d-sdf-transform-twist.png "Torsione (inesatta)")

**In:** Funzione SDF > Trasforma

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Ruota una forma SDF attorno all&#39;asse Z locale tra un punto iniziale e un punto finale, a un angolo regolabile.<br><br><i>Nota:</i>Poiché questa funzione di trasformazione non è esatta, è possibile che vengano visualizzati artefatti durante il rendering.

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
| **Angolo** *Virgola mobile* | Angolo, in giri, della rotazione applicata alla fine della torsione. |
| **Inizio** *Virgola mobile* | Posizione del mondo sull&#39;asse Z in cui inizia la torsione. Tutto il volume sottostante non è distorto. |
| **Fine** *Virgola mobile* | Posizione del mondo sull&#39;asse Z in cui termina la torsione. Tutto il volume di cui sopra viene ruotato in modo uniforme all’angolo specificato. |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
