---
title: Desplazamiento P
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Transformar > Desplazamiento P
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '144'
ht-degree: 2%
---

# Desplazamiento P

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de desplazamiento P](./3d-sdf-transform-offset-p.png "Desplazamiento P")

**En:** Función SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Desplaza el espacio del mundo a lo largo de un vector.<br>La posición de mundo transformada de salida se puede conectar a la entrada <b>P</b> de la mayoría de las Funciones SDF para definirlas en este espacio de mundo transformado.<br><br><i>Sugerencia:</i> Las transformes P se pueden encadenar, pero tenga en cuenta que los resultados dependen del orden de las operaciones.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Desplazamiento** *Flotante3* | La distancia del espacio del mundo se desplazará en las direcciones X, Y y Z. |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
