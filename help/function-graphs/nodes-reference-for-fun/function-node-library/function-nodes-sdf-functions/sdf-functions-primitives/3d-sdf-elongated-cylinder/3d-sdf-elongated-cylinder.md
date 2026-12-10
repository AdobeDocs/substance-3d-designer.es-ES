---
title: Cilindro extendido
description: Designer > Gráficas de composición de Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Cilindro alargado
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '198'
ht-degree: 2%
---

# Cilindro extendido

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de cilindro alargado](./3d-sdf-elongated-cylinder.png "Cilindro alargado")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Función SDF para un cilindro alargado de longitud ajustable, radio y redondeo de bordes.<br>El cilindro alargado es el resultado de unir dos cilindros.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Height** *Flotante* | El height Z-up de los cilindros inicial y final desde su base.<br><br><i>Predeterminado: 0,5</i> |
| **Radio** *Flotante* | Radio de los cilindros inicial y final.<br><br><i>Valor predeterminado: 0,5</i> |
| **Redondeando** *Flotante* | El radio de los arcos redondeados aplicados a los bordes del cilindro alargado.<br><br><i>Nota:</i> los bordes duros pueden aparecer donde se cruzan los radios de redondeo.<br><br><i>Valor predeterminado: 0</i> |
| **Posición central** *Flotante* | Posición del espacio de entorno del pivote del cilindro alargado.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **Distancia de prolongación** *Flotante* | Distancia a lo largo de la cual se alarga el cilindro inicial.<br>Es decir. la distancia entre los centros de los cilindros inicial y final.<br><br><i>Valor predeterminado: 0,5</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
