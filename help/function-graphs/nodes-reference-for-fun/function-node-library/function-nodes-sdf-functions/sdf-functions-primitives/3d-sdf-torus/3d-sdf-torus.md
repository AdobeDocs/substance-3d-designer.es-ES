---
title: Toro
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Toro
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 3%
---

# Toro

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de Torus](./3d-sdf-torus.png "Torus")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Función SDF de un toro, que es una forma formada por un círculo menor a lo largo de un círculo mayor.<i>Ambos círculos tienen radios ajustables.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Radio principal** *Flotante* | Radio del círculo a lo largo del cual se arrastra el disco secundario para formar la superficie del toro.<br><br><i>Valor predeterminado: 0,5</i> |
| **Radio menor** *Flotante* | Radio del círculo que se está barriendo a lo largo del círculo principal para formar la superficie del toro.<br><br><i>Valor predeterminado: 0,2</i> |
| **Posición central** *Flotante* | Posición del espacio mundial del pivote del toro.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
