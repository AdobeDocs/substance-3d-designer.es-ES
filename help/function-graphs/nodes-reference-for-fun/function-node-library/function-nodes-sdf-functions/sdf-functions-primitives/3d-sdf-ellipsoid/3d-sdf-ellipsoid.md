---
title: Elipsoide
description: Designer > Gráficas de composición de Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Elipsoide
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '120'
ht-degree: 3%
---

# Elipsoide

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de elipsoide](./3d-sdf-ellipsoid.png "Elipsoid")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Función SDF de un elipsoide, que es una forma redondeada de radio tridimensional ajustable.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Radio** *Flotante3* | Radio del elipsoide en X, Y y Z.<br><br><i>Valor predeterminado: (0,35, 0,35, 0,5)</i> |
| **Posición central** *Flotante* | Posición del espacio de entorno del pivote del elipsoide.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
