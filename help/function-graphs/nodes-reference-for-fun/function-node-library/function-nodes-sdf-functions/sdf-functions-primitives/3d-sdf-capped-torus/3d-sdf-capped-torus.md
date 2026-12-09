---
title: Toro chiuso
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Primitivo > Toro con limiti
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '236'
ht-degree: 1%
---

# Toro chiuso

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona toro con copertura](./3d-sdf-capped-torus.png "Toro con copertura")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Funzione SDF per un toro con cappuccio, in cui l&#39;apertura del cerchio minore lungo un cerchio principale può essere chiusa da un angolo.<br>Entrambi i cerchi hanno raggi regolabili.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Raggio maggiore** *Virgola mobile* | Raggio del cerchio principale lungo il quale viene effettuato lo sweep del cerchio secondario per formare la superficie del toro.<br><br><i>Impostazione predefinita: 0.5</i> |
| **Raggio secondario** *Virgola mobile* | Raggio del cerchio minore che viene trascinato lungo il cerchio principale per formare la superficie del toro.<br><br><i>Impostazione predefinita: 0.2</i> |
| **Angolo** *Virgola mobile* | Angolo centrale, in giri, che definisce l&#39;arco di rifilatura del cerchio principale lungo il quale il cerchio secondario non verrà spostato.<br><br><i>Impostazione predefinita: 0.75</i> |
| **Scostamento angolo** *Virgola mobile* | Offset lungo il raggio principale dell&#39;arco di rifilatura lungo il quale il cerchio secondario non verrà spostato.<br><br><i>Impostazione predefinita: 0</i> |
| **Simmetrico** *Booleano* | Controlla se l&#39;arco di rifilo deve essere disegnato in una o due direzioni.<br><br><i>Impostazione predefinita: True</i> |
| **Posizione centrale** *Virgola mobile 3* | Posizione nello spazio globale del perno del toro con cappuccio.<br><br><i>Impostazione predefinita: (0, 0, 0,5)</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
