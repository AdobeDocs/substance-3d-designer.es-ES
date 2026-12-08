---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/function-node-library/function-nodes-random/hash-functions.html"
breadcrumb-title: ""
description: Utilice funciones hash en gráficos de funciones para generar valores aleatorios determinísticos basados en coordenadas de entrada.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function node library > Random > Hash
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Funciones Hash
user-guide-description: ""
user-guide-title: ""
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '156'
ht-degree: 2%
---

# Funciones Hash

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Nodo hash: icon](hash-functions.resources/hash-icon.png "Nodo hash: icon"){width="200px"}

<b>En:</b> Funciones > Aleatorio

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Calcula un valor pseudoaleatorio entre 0 y 1, basado en un valor de entrada utilizado como semilla.

El número del título muestra el tipo de valor de entrada y salida. Por ejemplo: Hash 23 toma un valor float2 como entrada y emite un valor float3.

</td>
</tr>
</table>

Cuando un nodo Hash genera un valor de varios componentes, cada componente tiene un valor pseudoaleatorio diferente.

Versiones disponibles, con su tipo de entrada y tipo de salida:

<table style="border: 0">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Hash 1:</b> Flotante → Flotante

<b>Hash 14:</b> Flotante → Flotante4

<b>Hash 21:</b> Flotante2 → Flotante

<b>Hash 22:</b> Flotante2 → Flotante2

</td>
<td style="border: 0;" valign="top">

<b>Hash 24:</b> Flotante2 → Flotante4

<b>Hash31:</b> Flotante3 → Flotante

<b>Hash 32:</b> Flotante3 → Flotante2

</td>
</tr>
</table>

## Conectores de entrada

| Nombre | Descripción |
| :-- | :-- |
| **Entrada** | Valor utilizado como semilla para calcular la salida pseudoaleatoria. |

## Ejemplos

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

![Hash 14 ejemplo](hash-functions.resources/hash14-example.png "Hash 14 ejemplo"){zoomable="yes"}

</td>
<td width="50%" style="border: 0;" valign="top">


![Hash 32 ejemplo](hash-functions.resources/hash32-example.png "Hash 32 ejemplo"){zoomable="yes"}

</td>
</tr>
</table>
