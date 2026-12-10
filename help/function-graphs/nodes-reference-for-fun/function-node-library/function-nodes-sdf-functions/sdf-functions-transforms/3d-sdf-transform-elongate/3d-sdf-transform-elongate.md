---
title: Alargar
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance de composición > Biblioteca de nodos > Función SDF > Transformar > Alargar
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '134'
ht-degree: 2%
---

# Alargar

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de alargar](./3d-sdf-transform-elongate.png "alargar")

**En:** Función SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Alargar una forma SDF desde una posición ajustable.<br>Extiende linealmente de manera efectiva el volumen de una forma SDF a partir de un sector ajustable.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **SDF** *Flotante* | Forma SDF de entrada. |
| **Alargamiento** *Flotante3* | Longitud de alargamiento en los ejes X, Y, Z. |
| **Posición central** *Flotante* | Posición del espacio mundial desde la que se alargará la forma.<br>Es decir, la posición del sector que se alarga. |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
