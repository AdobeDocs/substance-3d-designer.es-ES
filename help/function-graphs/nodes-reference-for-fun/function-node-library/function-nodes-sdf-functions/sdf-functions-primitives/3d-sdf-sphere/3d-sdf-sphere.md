---
title: Esfera
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Esfera
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '105'
ht-degree: 5%
---

# Esfera

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de esfera](./3d-sdf-sphere.png "Esfera")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Una Función SDF para una esfera simple.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Radio** *Flotante* | El radio de la esfera.<br><br><i>Valor predeterminado: 0,5</i> |
| **Posición central** *Flotante* | Posición del espacio de entorno del giro de la esfera.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
