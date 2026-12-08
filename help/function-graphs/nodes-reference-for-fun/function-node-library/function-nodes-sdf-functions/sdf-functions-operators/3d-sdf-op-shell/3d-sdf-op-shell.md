---
title: Concha
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance de composición > Biblioteca de nodos > Función SDF > Operador > Shell
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 6%
---

# Concha

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de shell](./3d-sdf-op-shell.png "Shell")

**En:** Función SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Hace que una forma SDF sea hueca, con thickness ajustable para su envolvente resultante.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :-- | :-- |
| **SDF** *Flotante* | Forma SDF de entrada. |
| **Thickness** *Flotante* | El thickness de la cáscara, aplicado tanto hacia dentro como hacia fuera.<br>El shell se redondea al aumentar el thickness.<br><br><i>Valor predeterminado: 0,02</i> |
