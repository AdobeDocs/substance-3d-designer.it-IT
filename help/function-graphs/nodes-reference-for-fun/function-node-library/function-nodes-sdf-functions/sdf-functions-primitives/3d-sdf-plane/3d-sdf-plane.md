---
title: Piano
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Di base > Piano
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '156'
ht-degree: 3%
---

# Piano

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona piano](./3d-sdf-plane.png "Piano")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Funzione SDF per un piano di orientamento, posizione e dimensione regolabili.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Normale** *Virgola mobile 3* | Il vettore normale dello spazio mondo del piano, che ne controlla l&#39;orientamento.<br>Il vettore è normalizzato.<br><br><i>Impostazione predefinita: (0, 0, 1)</i> |
| **Dimensioni** *Virgola mobile 2* | Dimensione del piano in X e Y.<br><br><i>Impostazione predefinita: (1, 1)</i> |
| **Thickness** *Virgola mobile* | Thickness del piano, applicato in tutte le direzioni.<br>Il piano viene arrotondato quando si aumenta il thickness.<br><br><i>Impostazione predefinita: 0</i> |
| **Posizione centrale** *Virgola mobile 3* | Posizione dello spazio globale del perno del piano.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
