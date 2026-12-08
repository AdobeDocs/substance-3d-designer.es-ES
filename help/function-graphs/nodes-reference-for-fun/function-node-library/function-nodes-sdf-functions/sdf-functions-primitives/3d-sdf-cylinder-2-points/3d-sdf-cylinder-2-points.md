---
title: Cilindro 2 puntos
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Cilindro 2 puntos
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 2%
---

# Cilindro 2 puntos

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de cilindro de 2 puntos](./3d-sdf-cylinder-2-points.png "Cilindro de 2 puntos")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Función SDF de un cilindro de radio ajustable definido por las posiciones de sus discos de inicio y fin.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Inicio** *Flotante3* | Posición del disco de inicio del cilindro.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **Fin** *Flotante3* | Posición del disco final del cilindro.<br><br><i>Valor predeterminado: (0, 0, 1)</i> |
| **Radio** *Flotante* | El radio del cilindro.<br><br><i>Valor predeterminado: 0,25</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
