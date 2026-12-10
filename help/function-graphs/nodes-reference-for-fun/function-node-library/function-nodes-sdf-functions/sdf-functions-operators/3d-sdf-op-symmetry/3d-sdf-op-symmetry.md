---
title: Simetría
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Operador > Simetría
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '184'
ht-degree: 3%
---

# Simetría

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de Simetría](./3d-sdf-op-symmetry.png "Simetría")

**En:** Función SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Voltea y duplica una forma SDF en un plano simétrico y, a continuación, devuelve la unión de la forma SDF base y sus duplicados.<br>La Simetría se puede aplicar en cualquier eje simultáneamente.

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
| **Posición de plano de espejo** *Flotante3* | La posición espacial mundial del centro del plano especular.<br>Todos los planos espejo comparten esta posición si la simetría se aplica en varios ejes.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **Eje de simetría** *entero* | Establece los ejes de simetría deseados.<br><br>Por ejemplo, (1, 0, 0) aplicará la simetría en el eje X.<br><br><i>Valor predeterminado: (1, 0, 0)</i> |
| **Voltear eje** *entero* | Establece los ejes que se deben voltear.<br><br>Por ejemplo, (1, 0, 0) volteará la dirección de simetría en el eje X.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **Desplazamiento previo** *Flotante3* | El desplazamiento en los ejes X, Y, Z se aplica a la forma antes de aplicar el operador de simetría. |
