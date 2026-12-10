---
title: Plano
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Plano
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '156'
ht-degree: 3%
---

# Plano

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de plano](./3d-sdf-plane.png "Plano")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Una Función SDF para un plano de orientación, posición y tamaño ajustables.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Normal** *Flotante3* | El espacio del mundo vector normal del plano, que controla su orientación.<br>El vector está normalizado.<br><br><i>Valor predeterminado: (0, 0, 1)</i> |
| **Tamaño** *Flotante2* | El tamaño del plano en X e Y.<br><br><i>Valor predeterminado: (1, 1)</i> |
| **Thickness** *Flotante* | El thickness del plano, aplicado en todas las direcciones.<br>El plano se redondea al aumentar el thickness.<br><br><i>Valor predeterminado: 0</i> |
| **Posición central** *Flotante* | Posición del espacio de entorno del giro del plano.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
