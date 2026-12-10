---
title: Desplazamiento
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance de composición > Biblioteca de nodos > Función SDF > Transformar > Desplazamiento
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 5%
---

# Desplazamiento

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de desplazamiento](./3d-sdf-transform-offset.png "Desplazamiento")

**En:** Función SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Desplazar una forma SDF a lo largo de un vector.

</td>
</tr>
</table>

| Nombre | Descripción |
| :--- | :--- |
| **SDF** *Flotante* | Forma SDF de entrada. |
| **Desplazamiento** *Flotante3* | La distancia a la que se desplaza la forma SDF en las direcciones X, Y, Z.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
