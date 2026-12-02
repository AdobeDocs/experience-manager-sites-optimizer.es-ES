---
title: Auditoría de texto alternativo de comprobación preliminar
description: Obtenga información acerca de la auditoría de texto alternativo en Comprobación preliminar para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprobación preliminar - Accesibilidad" type="Caution" url="../accessibility.md" tooltip="Comprobación preliminar - Accesibilidad"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: a5675957ff4ff7d7097d4c301c991a529fb43010
workflow-type: tm+mt
source-wordcount: '1423'
ht-degree: 0%
---
# Comprobación preliminar - auditoría de texto alternativo

La auditoría **Texto alternativo** identifica las imágenes de la página cuyo texto alternativo falta o necesita atención, para que pueda solucionarlo antes de publicarlo.

## Por qué es importante

El texto alternativo proporciona un texto equivalente al contenido y al propósito de una imagen, lo que permite a las personas que dependen de los lectores de pantalla comprender el contenido visual y navegar por la página de forma eficaz. Sin ella, las imágenes informativas pueden crear barreras de accesibilidad significativas. El texto alternativo también ayuda a los motores de búsqueda a comprender e indexar imágenes, mejorando la capacidad de detección de contenido y el rendimiento de la búsqueda.

## Lo que comprueba la auditoría

La auditoría revisa las imágenes con un atributo `alt` que falta o está vacío. Evalúa la función y relevancia de cada imagen dentro de la página para determinar si necesita un texto alternativo descriptivo o si debe marcarse como decorativo, de acuerdo con las [Directrices de accesibilidad al contenido web (WCAG)](https://www.w3.org/TR/WCAG21/).

* **Imágenes informativas:** las imágenes que transmiten información necesitan texto alternativo que describa su contenido y propósito en contexto. Se ha notificado una imagen informativa con un atributo `alt` vacío o que falta.
* **Imágenes decorativas:** las imágenes que no transmiten información deben tener un atributo `alt` vacío (`alt=""`) para que los lectores de pantalla las omitan. No se informa de ninguna imagen decorativa que ya tenga `alt=""` o que esté oculta a los lectores de pantalla. Con la sugerencia `alt=""` se muestra una imagen decorativa sin atributo `alt`, ya que de lo contrario los lectores de pantalla podrían anunciar su nombre de archivo. Algunas imágenes decorativas sin un atributo `alt` no se incluyen en el informe; consulte [Limitaciones conocidas](#known-limitations).
* **Imágenes que son el único contenido de un vínculo:** el texto alternativo de la imagen le da nombre al vínculo, por lo que la comprobación preliminar nunca sugiere `alt=""` para él. Cuando una imagen de este tipo no tiene el atributo `alt` y parece decorativa, Comprobaciones la comunica sin sugerencias y le pide que describa adónde va el vínculo, por ejemplo, &quot;Inicio&quot;.

Cada oportunidad muestra una **descripción** del problema, la **regla WCAG** relacionada, [1.1.1 Contenido no textual](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) y su **nivel WCAG**, A. Aparece una miniatura de la imagen afectada en la sección **Elemento: Imagen**. Utilice el navegador de instancias para revisar las imágenes que requieren atención.

## Cómo se comprueban las imágenes

La auditoría lee la página que está editando y comprueba cada elemento `<img>`. Una imagen tiene **falta** texto alternativo cuando no tiene el atributo `alt` y **vacío** texto alternativo cuando su atributo `alt` no tiene valor (`alt=""`).

Un atributo `alt` vacío no marca una imagen como decorativa. Para determinar si una imagen es decorativa, la auditoría tiene en cuenta las siguientes señales:

* **Marcado de accesibilidad:** `aria-hidden="true"`, `role="presentation"` o `role="none"` en la imagen o en un elemento que lo contiene.
* **Imágenes de diseño y seguimiento:** píxeles de seguimiento y señalizaciones, mosaicos de mapas e iconos pequeños dentro de la navegación.
* **Redundancia con texto cercano:** un encabezado, pie de ilustración, etiqueta o texto de vínculo que ya transmite el significado de la imagen. Por ejemplo, un pequeño icono dentro de un vínculo cuyo texto ya nombra el destino no agrega nada para los usuarios del lector de pantalla.
* **Función de imagen:** si la imagen es necesaria para entender o usar la página, por ejemplo, como el único contenido de un vínculo.
* **Contenido visual y contexto de página:** cuando están disponibles, el análisis visual de IA examina la imagen y el contenido que la rodea para determinar si transmite información o si sólo proporciona un estilo visual, como un espaciador o un patrón de fondo.

## Sugerencias

Para cada problema identificado, la comprobación preliminar puede sugerir un texto alternativo descriptivo para la imagen. Utiliza modelos de visión de IA para analizar la imagen y generar una descripción que refleje su contenido y función dentro de la página, o reutiliza la descripción existente del recurso de los AEM Assets cuando hay una disponible. Cuando está disponible, la sección **Sugerencia** muestra este texto alternativo sugerido e incluye una justificación que explica la recomendación.

Para una imagen decorativa sin atributo `alt`, la sugerencia es `alt=""`, con una breve explicación.

Las recomendaciones están pensadas para ser concisas, relevantes y estar alineadas con las prácticas recomendadas de accesibilidad. Revise cada sugerencia y edite el texto según sea necesario antes de aplicarlo en el entorno de creación. Asegúrese de que el texto describa con precisión el propósito de la imagen en el contexto de página. Incluya palabras clave relevantes solo cuando se ajusten de forma natural y evite el relleno de palabras clave.

### Progreso de sugerencias

La auditoría **Texto alternativo** aparece en el panel de resultados en cuanto la comprobación preliminar encuentra las imágenes, mientras se siguen generando sugerencias. Hasta que estén listos, la auditoría muestra **Comprobando...**; ábralo para seguir el progreso. Cada oportunidad muestra **Generando sugerencia...** hasta que su sugerencia esté lista.

Las comprobaciones generan sugerencias dentro de un límite de tiempo para la página. Cuando una sugerencia no está disponible, la sección **Sugerencia** explica por qué, por ejemplo:

* La sugerencia no se pudo generar a tiempo.
* No se pudo descargar la imagen ni acceder a ella.
* La imagen es demasiado grande o su formato no es compatible.
* No se ha encontrado ninguna sugerencia adecuada, por ejemplo porque el texto generado no cumplía los controles de calidad.
* No se han podido generar sugerencias para ninguna imagen de la página.

Si el análisis juzga que una imagen es decorativa mientras la está viendo, se actualiza la oportunidad. Una imagen con texto alternativo vacío ya no es una oportunidad porque `alt=""` ya es correcto. Una imagen sin atributo `alt` muestra la sugerencia de agregar `alt=""`.

## Limitaciones conocidas

* **Elementos de imagen:** solo se comprueban `<img>` elementos. Las imágenes de fondo CSS, los elementos en línea `<svg>` y los elementos que no son `<img>` con `role="img"` no están marcados.
* **Ubicaciones y formatos de imagen:** solo se comprueban los archivos JPEG, PNG, GIF, WebP, BMP, TIFF y SVG, y las direcciones URL de imagen sin extensión de archivo. Las imágenes de otros formatos, como AVIF, las imágenes incrustadas como URI de datos y las imágenes servidas desde bibliotecas de cliente de AEM (`/etc.clientlibs/` o `/etc/designs/`) no se comprueban.
* **Archivos SVG:** Los archivos de imagen SVG a los que hacen referencia `<img>` elementos se analizan como otras imágenes. Se informa de una referencia de sprite de SVG que señala a un símbolo de un archivo más grande, como `icons.svg#cart`, sin sugerencia.
* **Imágenes ocultas:** imágenes ocultas por estilos CSS en línea reconocidos o clases ocultas admitidas, en la imagen o en un elemento que la contiene, se omiten. Las imágenes ocultas de otras maneras, por ejemplo, mediante una regla de hoja de estilo o el atributo `hidden`, se pueden seguir mostrando.
* **Las imágenes decorativas sin texto alternativo:** los iconos pequeños dentro de la navegación y algunas imágenes de icono, logotipo y miniatura reconocidas por su nombre de archivo se tratan como decorativas y no se incluyen en los informes, aunque no tengan el atributo `alt`, a menos que la imagen sea el único contenido de un vínculo. Asegúrese de que estas imágenes tengan `alt=""`.
* **Vínculos cuya única imagen tiene texto alternativo vacío:** cuando una imagen que es el único contenido de un vínculo tiene `alt=""` y se considera decorativa, no se informa de ella, aunque el vínculo no tenga nombre para los usuarios del lector de pantalla. Compruebe que estos vínculos tengan un texto alternativo que describa adónde van.
* **Imágenes repetidas:** se notifica la misma dirección URL de imagen como máximo una vez por página, incluso cuando aparece en varios lugares. Revise el texto alternativo en cada ocurrencia para asegurarse de que se ajuste a ese contexto.
* **Texto alternativo existente:** las imágenes que ya tienen texto alternativo no vacío no se comprueban por su calidad o precisión. Tampoco se incluye en el informe el texto alternativo que contiene solo espacios. Revise ese texto manualmente para asegurarse de que transmite el contenido y el propósito de la imagen.
* **GIF:** el análisis de animación no es compatible actualmente. Hasta que sea compatible, la auditoría trata las imágenes con una extensión de archivo .gif como decorativas y las excluye de los resultados, independientemente de su contenido, a menos que GIF no tenga el atributo `alt` y sea el único contenido de un vínculo. WCAG 1.1.1 se aplica a todo el contenido no textual, animado o no. Revise los GIF manualmente y proporcione un texto alternativo descriptivo para aquellos que transmiten información. Use `alt=""` solo para GIF puramente decorativos.

## Cómo resolver

1. En el panel de resultados, expanda **Accesibilidad** y seleccione **Texto alternativo** para revisar sus oportunidades.
1. Revise la cuestión y cualquier texto alternativo sugerido. Use **Resaltar en la página** para localizar la imagen afectada. Si el resaltado no está disponible, use la miniatura en la sección **Elemento: Imagen** para identificarlo.
1. Actualice el texto alternativo de la imagen en el entorno de creación:
   * Para una imagen informativa, añada una descripción concisa que transmita el contenido y el propósito de la imagen en el contexto de la página.
   * Para una imagen decorativa, agregue un atributo `alt` vacío (`alt=""`).
   * Para una imagen que sea el único contenido de un vínculo, describa adónde va el vínculo.
1. Ejecute **Volver a analizar** para volver a comprobar la página después de realizar los cambios.

En el Editor de páginas de AEM Sites y en Adobe Managed Services, para resaltar se requiere **Editar modo**. En el editor universal, la imagen debe formar parte del contenido editable; si la imagen en sí no es directamente editable, la comprobación preliminar resalta su bloque editable más cercano. Para obtener más información, consulte [Resaltar en la página](../../audit-results.md#highlight-on-page).

Para obtener información sobre cómo revisar y resolver oportunidades, consulte [Resultados de auditoría en comprobaciones](../../audit-results.md). Para ver la oportunidad de todo el sitio web en Sites Optimizer y su flujo de trabajo de optimización, consulte [Falta la oportunidad de texto alternativo](/help/documentation/opportunities/missing-alt-text.md).
