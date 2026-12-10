---
title: Pirámide cuadrada
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance de composición > Biblioteca de nodos > Función SDF > Primitiva > Cuadrado piramidal
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '140'
ht-degree: 2%
---

# Pirámide cuadrada

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de cuadrado de pirámide](./3d-sdf-pyramid-square.png "Cuadrado de pirámide")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Una Función SDF para una pirámide con una base cuadrada, con height ajustable y posición base.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Height** *Flotante* | El height Z-up del ápice de la pirámide desde su base.<br><br><i>Valor predeterminado: 1</i> |
| **Tamaño base** *Flotante* | La longitud de los bordes base de la pirámide.<br>Todos los bordes tienen la misma longitud.<br><br><i>Valor predeterminado: 1</i> |
| **Posición base** *Flotante3* | Posición del espacio mundial de la base de la pirámide.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
