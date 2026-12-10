---
title: chaflán de unión
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Operador > Chaflán de unión
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# chaflán de unión

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de chaflán de unión](./3d-sdf-op-union-chamfer.png "chaflán de unión")

**En:** Función SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Devuelve los volúmenes agregados de dos formas SDF, con un volumen adicional de radio ajustable a lo largo de los bordes de su intersección.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| <b>SDF 1</b> *Flotante* | La primera forma de SDF. |
| <b>SDF 2</b> *Flotante* | La segunda forma SDF. |
| **Radio** *Flotante* | Radio del volumen agregado a lo largo de los bordes de la intersección de las formas.<br><br><i>Valor predeterminado: 0</i> |
