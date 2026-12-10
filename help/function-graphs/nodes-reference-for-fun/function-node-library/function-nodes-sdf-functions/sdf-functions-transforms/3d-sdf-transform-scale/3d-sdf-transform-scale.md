---
title: Escala
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance de composición > Biblioteca de nodos > Función SDF > Transformar > Escala
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 4%
---

# Escala

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de escala](./3d-sdf-transform-scale.png "Escala")

**En:** Función SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Escalar de manera uniforme una forma SDF.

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
| **Escala** *Flotante* | Factor de escala uniforme.<br><br><i>Valor predeterminado: 1</i> |
| **Posición de pivote** *Flotante3* | Posición del espacio mundial del pivote local de la forma SDF, donde (0, 0, 0) coloca el pivote en el centro de la forma SDF. <br>Define el origen de la escala.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
