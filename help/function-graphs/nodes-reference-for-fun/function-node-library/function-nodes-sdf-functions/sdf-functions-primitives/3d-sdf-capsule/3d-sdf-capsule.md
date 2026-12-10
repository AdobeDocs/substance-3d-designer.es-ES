---
title: Cápsula
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Cápsula
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# Cápsula

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de la cápsula](./3d-sdf-capsule.png "Cápsula")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Una Función SDF para una cápsula de longitud y radio ajustables.<br>La cápsula es el resultado de unir dos esferas.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **Inicio** *Flotante3* | Posición de la esfera de inicio.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **Fin** *Flotante3* | Posición de la esfera final.<br><br><i>Valor predeterminado: (0, 0, 1)</i> |
| **Radio** *Flotante* | El radio de las esferas inicial y final.<br><br><i>Valor predeterminado: 0,25</i> |
| <b>Iniciar o finalizar en la sugerencia</b> *Booleano* | Controla si las posiciones <b>Inicio</b> y <b>Fin</b> deben estar en los extremos de las esferas.<br>Es decir, controla si el height de la cápsula debe incluir el radio de las esferas.<br><br><i>Valor predeterminado: False</i> |
| **Posición central** *Flotante* | Posición del espacio mundial del pivote de la cápsula.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
