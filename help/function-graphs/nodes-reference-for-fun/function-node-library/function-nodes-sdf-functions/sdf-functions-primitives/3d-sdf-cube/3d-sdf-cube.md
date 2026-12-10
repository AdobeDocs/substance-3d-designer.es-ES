---
title: Cubo
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Cubo
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '173'
ht-degree: 3%
---

# Cubo

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de cubo](./3d-sdf-cube.png "Cubo")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Una Función SDF para un cubo, con tamaño XYZ ajustable y redondeo de bordes.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Tamaño** *Flotante3* | Tamaño del cubo en X, Y y Z.<br><br><i>Valor predeterminado: (1, 1, 1)</i> |
| **Redondeando** *Flotante* | El radio de los arcos redondeados aplicados a los bordes del cubo.<br><br><i>Nota:</i> los bordes duros pueden aparecer donde se cruzan los radios de redondeo.<br><br><i>Valor predeterminado: 0</i> |
| **Posición de pivote (local)** *Flotante3* | Posición del espacio de entorno del giro local del cubo, donde (0, 0, 0) coloca el giro en el centro del cubo.<br><br><i>Valor predeterminado: (0, 0, -0,5)</i> |
| **Posición central** *Flotante* | Posición del espacio de entorno de la tabla dinámica del cubo.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
