---
title: Giro (inexacto)
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Transformar > Giro (inexacto)
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '175'
ht-degree: 2%
---

# Giro (inexacto)

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de giro (inexacto)](./3d-sdf-transform-twist.png "Giro (inexacto)")

**En:** Función SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Gire una forma SDF alrededor de su eje Z local entre un punto inicial y un punto final, en un ángulo ajustable.<br><br><i>Nota:</i>Como esta función de transformación no es exacta, pueden aparecer artefactos al procesarla.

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
| **Ángulo** *Flotante* | Ángulo, por turnos, de la rotación aplicada al final del giro. |
| **Iniciar** *Flotante* | Posición del mundo en el eje Z donde comienza la torsión. No se retuerce todo el volumen de abajo. |
| **Finalizar** *Flotante* | Posición del mundo en el eje Z donde termina la torsión. Todo el volumen anterior se gira uniformemente en el ángulo especificado. |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
