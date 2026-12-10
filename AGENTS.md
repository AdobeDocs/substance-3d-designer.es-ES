---
source-git-commit: cf20f309f28927258bf28a9cef3123650eb55c4a
workflow-type: tm+mt
source-wordcount: '795'
ht-degree: 0%
---
# AGENTS.md

Este archivo es la fuente compartida de orientación del repositorio para los agentes de inteligencia artificial y los asistentes de código.

## Documentación de Substance 3D Designer

Este repositorio contiene la documentación de Substance 3D Designer, escrita en Markdown y publicada en [Adobe Experience League](https://experienceleague.adobe.com/docs/substance3d-designer.html?lang=en). No hay ningún paso de generación de la aplicación. Las pequeñas utilidades de creación de Python y sus pruebas unitarias se incluyen junto con el contenido.

## Estructura del repositorio

* `help/`: páginas de documentación, inclusiones reutilizables y medios.
* `help/guide/TOC.md`: la tabla de contenido. Las entradas de página utilizan vínculos relativos a la raíz del repositorio (`/help/...`); las entradas de agrupamiento pueden ser etiquetas sin formato con anclajes de sección. `TOC.md` también lleva metadatos de árbol de páginas (`user-guide-title`, `breadcrumb-title`, `nudge`).
* `help/assets/`: activos compartidos, incluidos iconos y plantillas, además de imágenes heredadas. Coloque nuevos medios específicos de página en la carpeta `.resources` de la página de uso, no aquí; conservar los activos compartidos y sus referencias.
* `help/learning-tutorials/essentials/glossary/glossary.md`: el glosario, organizado alfabéticamente con delimitadores de encabezados de letras como `#a` y `#m`.
* `help/_includes/snippets.md`: fragmentos reutilizables, incluidas las filas de catálogo de ejemplo a las que se hace referencia con `{{sample-<slug>}}`.
* `metadata.md`: materia frontal de nivel de repositorio (nube/solución/ID de producto, `git-repo`, etc.) heredado por cada `TOC.md`. Editar esto solo para cambios de metadatos en todo el repositorio; los metadatos específicos de la página pertenecen a la propia materia principal de la página.
* `redirects.csv`, `linkcheckexclude.json`, `markdownlint_custom.json`, `pipeline.opts`: configuración de canalización de publicación (redirecciones, excepciones de comprobación de vínculos, anulaciones de reglas de lint, opciones de canalización).
* `.agents/skills/` — habilidades de creación local del repositorio para páginas de marcado de Experience League y de referencia de nodos.
* `scripts/generate-sample.py`: utilidad Python que agrega o reemplaza un fragmento de muestra, inserta su referencia de catálogo y copia su descarga e ilustración en la carpeta de recursos del catálogo.
* `tests/test_generate_sample.py`: pruebas unitarias para el generador de muestra.
* `fix-image-names.py`: utilidad única que cambia el nombre de `help/assets` imágenes con sufijos entre paréntesis (p. ej. `foo(1).png` → `foo_1.png`) y reescribe cada referencia de Markdown para que coincida. No forma parte de ningún flujo de trabajo normal; ejecutar manualmente sólo cuando vuelvan a aparecer esos nombres de archivo.

## Convención de carpeta/índice

Siga el diseño de carpeta de la sección existente en lugar de derivar rutas de etiquetas de TDC. Algunos directorios existentes utilizan nombres abreviados o históricos, y algunas páginas viven directamente dentro de una carpeta de sección.

* Las nuevas páginas independientes normalmente usan `<page-name>/<page-name>.md`, con nombres de casos de kebab.
* Las páginas de referencia de nodo utilizan la convención de carpetas por nodo más estricta que se describe a continuación.
* Los medios específicos de la página (imágenes, GIF, vídeos) viven junto al archivo de marcado en `<md-file-name>.resources/`.

Al agregar o mover una página navegable, actualice `help/guide/TOC.md` y los vínculos internos afectados de forma conjunta. Las inclusiones reutilizables no son páginas de navegación. Marque `redirects.csv` al cambiar la ruta de acceso de una página publicada existente.

## Páginas de referencia de nodos

Los árboles de la biblioteca de nodos (p.ej. `help/compositing-graphs/nodes-reference-for-com/node-library/<category>/<node>/<node>.md`) son un tipo de página distinto con su propio diseño coherente: una tabla de HTML de iconos/descripciones, seguida de `## Inputs` / `## Outputs` / `## Parameters` tablas ancladas (`#inputs`/`#outputs`/`#parameters`) y una galería de `## Examples`. Utilizan la **materia frontal mínima** (solo `title` + `description`), no el bloque de página de contenido normal que aparece a continuación (modelado en `.../texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md`). Los medios incrustados (icono, imágenes de ejemplo/GIF) se encuentran en una carpeta del mismo nivel `<node-name>.resources/` junto a la página, a la que se hace referencia relativamente. Utilice la aptitud `generate-node-documentation` (si existe) para la plantilla de creación completa.

## Page front matter

Conserva el aspecto principal de las páginas existentes a menos que la tarea requiera un cambio de metadatos. Las páginas más recientes solo pueden usar `title` y `description`; muchas páginas de contenido normal conservan este bloque heredado:

```yaml
---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/<section>/<page>.html"
breadcrumb-title: ""
description: <one/two sentence SEO description>
helpx_creative_field: ""
helpx_description: Designer > <Section> > <Page>
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: <Page title>
user-guide-description: ""
user-guide-title: ""
---
```

Mantén `description` preciso y conciso: se usa para fragmentos de SEO y búsqueda.

## Reglas de creación de contenido

* El inglés es la fuente de la verdad; todos los demás idiomas se traducen desde él.
* Todos los vínculos a otras páginas de documentación deben ser vínculos **relativos**; todos los vínculos a recursos externos deben ser vínculos **absolutos**.
* El contenido se escribe en el marcado con sabor a GitHub con las extensiones/gotchas personalizadas de Experience League, documentadas [aquí](https://experienceleague.adobe.com/es/docs/contributor/contributor-guide/writing-essentials/markdown). Lea `.agents/skills/write-experience-league-markdown/SKILL.md` antes de editar páginas en `help/`; leer también `.agents/skills/generate-node-documentation/SKILL.md` para cambios de referencia de nodo.
* Cada cambio enviado pasa por comprobaciones automatizadas de pelusa y validación de vínculos en CI (véase a continuación): compruebe `markdownlint_custom.json` y `linkcheckexclude.json` antes de asumir que se aplica una regla o que es necesario corregir un vínculo.

## Validación / IC

* `.github/workflows/validate-articles.yml` se ejecuta en relaciones públicas que tienen como destino `main`, se envía a `main`, se envía manualmente y se envían comentarios de relaciones públicas que contienen `retest`, y se llama al flujo de trabajo reutilizable compartido de `Adobe-Enterprise-Docs/workflows` para depurar los vínculos de marcado y validación. No hay un script equivalente local para publicar la validación en este repositorio: CI es la fuente de confianza para estas comprobaciones.
* Para realizar cambios en el generador de ejemplo, ejecute `python3 -m unittest discover -s tests -p 'test_generate_sample.py'` desde la raíz del repositorio. El generador y sus pruebas requieren PyYAML (`import yaml`); no hay manifiesto de dependencia. Estas pruebas son independientes del flujo de trabajo de validación de artículos.
* `.github/workflows/mirror.yml` duplica `main` en el repositorio público al insertarlo; se trata de infraestructura, no de algo que los cambios de contenido deban tocar.
* `markdownlint_custom.json` extiende el conjunto de reglas de `markdownlint.json` compartidas y deshabilita varias reglas (MD005, MD007, MD018, MD032, MD033, MD034, MD037, MD040) que entran en conflicto con las extensiones de marcado personalizadas de Experience League (por ejemplo, HTML en línea, énfasis no estándar). No &quot;arregle&quot; el contenido para cumplir estas reglas deshabilitadas.
* `linkcheckexclude.json` listas blancas con patrones de vínculos (actualmente `example.com`/`example-end.com`) que el verificador de vínculos debe omitir.

## Convenciones de trabajo

* Esta es una documentación con muchas notas de la versión: las notas de la versión están activas en `help/release-notes/`, una carpeta por versión (p. ej. `version-16-0`), más `all-changes` y `old-versions` páginas de agregación. Siga la carpeta de la versión existente como plantilla al añadir una nueva versión.
* Para agregar una muestra con la utilidad, ejecute `python3 scripts/generate-sample.py <sample.yml>`. YAML requiere campos de cadena no vacíos `Title`, `File` (`.sbs` o `.zip`), `Description`, `Illustration` (`.png`, `.jpg` o `.jpeg`) y `Minimum version` (`<int>.<int>.<int>`). Las rutas de acceso de recursos se resuelven en relación con el archivo YAML. La utilidad se muestra en pantalla antes de reemplazar los ejemplos o activos existentes.
* Mantenga sincronizadas las definiciones de ejemplo en `help/_includes/snippets.md`, las referencias en `help/learning-tutorials/all-samples/all-samples.md` y los recursos de su directorio `all-samples.resources/`. Conservar el marcador de inserción `<!-- sample-item -->`.
