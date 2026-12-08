---
title: Plano infinito
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Plano infinito
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '138'
ht-degree: 2%
---

# Plano infinito

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de plano infinito](./3d-sdf-infinite-plane.png "Plano infinito")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Una Función SDF para un plano infinito de orientación y posición ajustables.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Normal** *Flotante3* | El vector normal del espacio del mundo del plano infinito, que controla su orientación.<br>El vector está normalizado.<br><br><i>Valor predeterminado: (0, 0, 1)</i> |
| **Posición central** *Flotante* | Posición espacial mundial del pivote del plano, como distancia del origen mundial a lo largo de la normal del plano.<br><br><i>Predeterminado: 0</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
