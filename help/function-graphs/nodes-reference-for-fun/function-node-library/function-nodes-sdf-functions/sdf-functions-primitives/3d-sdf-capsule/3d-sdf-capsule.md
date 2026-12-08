---
title: Capsula
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Di base > Capsula
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# Capsula

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Capsula](./3d-sdf-capsule.png "Capsula")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Una Funzione SDF per una capsula di lunghezza e raggio regolabili.<br>La capsula è il risultato del collegamento di due sfere.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Inizio** *Virgola mobile 3* | Posizione della sfera iniziale.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **Fine** *Virgola mobile 3* | Posizione della sfera finale.<br><br><i>Impostazione predefinita: (0, 0, 1)</i> |
| **Raggio** *Virgola mobile* | Raggio delle sfere iniziale e finale.<br><br><i>Impostazione predefinita: 0.25</i> |
| <b>Inizio/fine alla punta</b> *Booleano* | Controlla se le posizioni <b>Inizio</b> e <b>Fine</b> devono essere alle estremità delle sfere.<br>Controlla ad esempio se il height della capsula deve includere il raggio delle sfere.<br><br><i>Impostazione predefinita: False</i> |
| **Posizione centrale** *Virgola mobile 3* | Posizione nello spazio globale del perno della capsula.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
