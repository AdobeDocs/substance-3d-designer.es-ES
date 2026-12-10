---
title: superficie de intersección
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Operador > Superficie de intersección
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '106'
ht-degree: 3%
---

# superficie de intersección

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de superficie de intersección](./3d-sdf-op-intersection-surface.png "Superficie de intersección")

**En:** Función SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Devuelve la superficie de la parte de una forma SDF base que está intersecada por otra forma SDF, con thickness ajustable.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **SDF base** *Flotante* | Forma SDF en la que se basa la superficie resultante. |
| **SDF en intersección** *Flotante* | Forma SDF que intersecta con la forma SDF base. |
| **Thickness** *Flotante* | Thickness de la superficie resultante.<br><br><i>Valor predeterminado: 0,02</i> |
