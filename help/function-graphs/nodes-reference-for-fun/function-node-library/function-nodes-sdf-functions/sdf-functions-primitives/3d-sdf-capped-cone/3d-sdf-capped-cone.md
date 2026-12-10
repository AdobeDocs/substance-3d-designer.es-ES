---
title: Cono tapado
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Cono cerrado
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '145'
ht-degree: 2%
---

# Cono tapado

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de cono cerrado](./3d-sdf-capped-cone.png "Cono cerrado")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Una Función SDF para un cono tapado de base ajustable y radios superiores.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Base de radio** *Flotante* | Radio de la base del cono cerrado.<br><br><i>Valor predeterminado: 0,5</i> |
| **Radio superior** *Flotante* | Radio de la parte superior del cono cerrado.<br><br><i>Valor predeterminado: 0,2</i> |
| **Height** *Flotante* | El height Z-up del cono tapado desde su base.<br><br><i>Valor predeterminado: 1</i> |
| **Posición central** *Flotante* | Posición del espacio de entorno del pivote del cono cerrado.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
