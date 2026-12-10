---
title: Cilindro
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Cilindro
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# Cilindro

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono del cilindro](./3d-sdf-cylinder.png "Cilindro")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Una Función SDF para un cilindro de height ajustable, radio y redondeo de bordes.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Height** *Flotante* | El height Z-up del cilindro desde su base.<br><br><i>Valor predeterminado: 1</i> |
| **Radio** *Flotante* | El radio del cilindro.<br><br><i>Valor predeterminado: 0,5</i> |
| **Redondeando** *Flotante* | El radio de los arcos redondeados aplicados a los bordes del cilindro.<br><br><i>Nota:</i> los bordes duros pueden aparecer donde se cruzan los radios de redondeo.<br><br><i>Valor predeterminado: 0</i> |
| **Posición de pivote (local)** *Flotante3* | Posición del espacio mundial del pivote local del cilindro, donde (0, 0, 0) coloca el pivote en el centro del cilindro.<br><br><i>Valor predeterminado: (0, 0, -0,5)</i> |
| **Posición central** *Flotante* | Posición del espacio de entorno del pivote del cilindro.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
