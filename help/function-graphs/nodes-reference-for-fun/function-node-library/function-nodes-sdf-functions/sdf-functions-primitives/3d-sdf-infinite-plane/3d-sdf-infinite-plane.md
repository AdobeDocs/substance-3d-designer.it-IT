---
title: Piano infinito
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Primitivo > Piano infinito
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '138'
ht-degree: 2%
---

# Piano infinito

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Piano infinito](./3d-sdf-infinite-plane.png "Piano infinito")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Funzione SDF per un piano infinito con orientamento e posizione regolabili.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Normale** *Virgola mobile 3* | Il vettore normale dello spazio mondo del piano infinito, che ne controlla l&#39;orientamento.<br>Il vettore è normalizzato.<br><br><i>Impostazione predefinita: (0, 0, 1)</i> |
| **Posizione centrale** *Virgola mobile* | Posizione nello spazio mondo del perno del piano, come distanza dall&#39;origine del mondo lungo la normale del piano.<br><br><i>Impostazione predefinita: 0</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
