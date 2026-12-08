---
title: Cono tapado 2 puntos
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Cono cerrado de 2 puntos
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 2%
---

# Cono tapado 2 puntos

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de cono cerrado de 2 puntos](./3d-sdf-capped-cone-2-points.png "Cono cerrado de 2 puntos")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Función SDF de un cono cerrado definido por las posiciones de su base y superior.<br>La base y la parte superior tienen radios ajustables.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Base de posición** *Flotante3* | Posición de la base del cono cerrado.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **Posición superior** *Flotante3* | Posición de la parte superior del cono cerrado.<br><br><i>Valor predeterminado: (0, 0, 1)</i> |
| **Base de radio** *Flotante* | Radio de la base del cono cerrado.<br><br><i>Valor predeterminado: 0,5</i> |
| **Radio superior** *Flotante* | Radio de la parte superior del cono cerrado.<br><br><i>Valor predeterminado: 0,2</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
