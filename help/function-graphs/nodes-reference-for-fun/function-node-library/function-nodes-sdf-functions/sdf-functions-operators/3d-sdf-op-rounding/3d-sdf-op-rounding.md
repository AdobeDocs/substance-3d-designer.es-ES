---
title: Redondeo
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Operador > Redondeo
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '87'
ht-degree: 4%
---

# Redondeo

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de redondeo](./3d-sdf-op-rounding.png "Redondeo")

**En:** Función SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Expande una forma SDF, la infla y suaviza sus bordes duros.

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
| **Radio** *Flotante* | El radio de los arcos redondeados aplicados a los bordes de la forma.<br><br><i>Nota:</i> los bordes duros pueden aparecer donde se cruzan los radios de redondeo.<br><br><i>Valor predeterminado: 0,05</i> |
