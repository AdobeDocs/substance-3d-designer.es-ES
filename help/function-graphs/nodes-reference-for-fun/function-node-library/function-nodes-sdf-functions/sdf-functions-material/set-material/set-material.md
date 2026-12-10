---
title: Establecer material
description: Establezca el color base, la rugosidad y la metalidad del material de una escena de SDF.
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '113'
ht-degree: 7%
---

# Establecer material

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Establecer icono de material](set-material.png "Establecer material")

<b>En:</b> Función 3D > Material

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Establezca el color base, la rugosidad y la metalidad del material de una escena de SDF.

Estos valores se pueden recuperar para todas las formas SDF salpicadas en los resultados de [Shape splatter v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md).

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
|----------------------------|----------------------------------|
| **Escena de SDF** *Flotante* | La escena SDF de entrada. |
| **Color base** *Flotante3* | Valor de color base del RGB que se va a establecer. |
| **Metalness** *Flotante* | Valor de metalness que se va a establecer. |
| **Rugosidad** *Flotante* | El valor de rugosidad que se va a establecer. |
