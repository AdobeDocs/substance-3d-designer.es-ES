---
title: Curvar (inexacto)
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Transformar > Curvar (inexacto)
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '174'
ht-degree: 2%
---

# Curvar (inexacto)

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de curva (inexacta)](./3d-sdf-transform-bend.png "Curvar (inexacta)")

**En:** Función SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Dobla una forma SDF alrededor de su eje Y local entre un punto inicial y final en ángulo.<br><br><i>Nota:</i>Como esta función de transformación no es exacta, pueden aparecer artefactos al procesarla.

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
| **Ángulo** *Flotante* | Ángulo, por turnos, de la rotación aplicada al final del plegado. |
| **Iniciar** *Flotante* | Posición del mundo en el eje Z donde comienza el plegado. No se dobla todo el volumen inferior. |
| **Finalizar** *Flotante* | Posición del mundo en el eje Z donde termina el plegado. Todo el volumen anterior se gira uniformemente en el ángulo especificado. |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
