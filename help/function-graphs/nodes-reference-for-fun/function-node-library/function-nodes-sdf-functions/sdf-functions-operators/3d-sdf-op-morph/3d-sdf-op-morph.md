---
title: Transformar
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Operador > Transformar
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '104'
ht-degree: 3%
---

# Transformar

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de transformación](./3d-sdf-op-morph.png "Cambio")

**En:** Función SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Devuelve la interpolación lineal entre una forma de SDF base y una forma de SDF de destino de acuerdo con un factor de mezcla ajustable.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **SDF base** *Flotante* | Forma SDF base. |
| **SDF de destino** *Flotante* | Forma de SDF de destino. |
| **Factor de mezcla** *Flotante* | El factor de mezcla utilizado para transformar las formas de entrada, donde 0 es la forma base y 1 la forma de destino. |
