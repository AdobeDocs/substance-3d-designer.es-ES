---
title: Voltear
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance de composición > Biblioteca de nodos > Función SDF > Transformar > Voltear
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '121'
ht-degree: 4%
---

# Voltear

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Voltear icono](./3d-sdf-transform-flip.png "Voltear")

**En:** Función SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Aplica un transforme simétrico a la forma SDF de entrada.<br>Básicamente realiza una escala negativa en los ejes seleccionados.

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
| **Eje de simetría** *entero* | Use un entero3 para establecer el eje de simetría deseado.<br>P.ej. (1, 0, 0) reflejará el eje X.<br><br><i>Valor predeterminado: (1, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
