---
title: Auditoría de búsqueda de término de comprobación preliminar
description: Descubra cómo la auditoría Búsqueda de términos en Comprobación preliminar encuentra palabras y frases configuradas y recomienda reemplazos antes de publicar.
badgePreflightSEO: label="Comprobación preliminar - SEO" type="Caution" url="../seo.md" tooltip="Comprobación preliminar - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '692'
ht-degree: 1%
---
# Comprobación preliminar - Auditoría de búsqueda de términos

La auditoría **Búsqueda de términos** encuentra palabras y frases que su organización o sitio ha configurado para su revisión antes de la publicación. Por ejemplo, puede marcar texto de marcador de posición como `TBD`, un nombre de producto obsoleto o una terminología que su organización desea que los autores reemplacen. Cada término puede tener un reemplazo opcional recomendado.

## Por qué es importante

Los nombres obsoletos, las copias no terminadas y la terminología incoherente pueden llegar a los lectores a través de más de la página visible. También pueden aparecer en los resultados de búsqueda, en las vistas previas de uso compartido en medios sociales, en las descripciones de imágenes y en las etiquetas de accesibilidad. La búsqueda de términos le ayuda a encontrar estos casos mientras sigue editando la página.

## Antes de comenzar

Administre los términos de búsqueda y los reemplazos opcionales recomendados en la página **Configuración de comprobaciones** de AEM Sites Optimizer. Consulte [Configuración de auditoría de comprobaciones](../../audit-settings.md#term-search-search-terms) para obtener instrucciones de configuración, límites, permisos y cómo se combinan los términos del sitio y de la organización.

No hay términos de búsqueda integrados. Cuando la auditoría está habilitada pero ni su organización ni su sitio tienen términos configurados, Comprobaciones muestra que se ha realizado correctamente. Este resultado significa que no había nada que buscar, ni que la página se contrastara con una lista predeterminada.

## Lo que comprueba la auditoría

La auditoría busca en el HTML de creación de la página actual. Comprueba lo siguiente:

* Texto de página, incluidos encabezados, párrafos, vínculos, listas y celdas de tabla.
* Atributos de texto orientados al usuario, como texto alternativo de imagen, etiquetas y descripciones de accesibilidad, marcadores de posición de campos de formulario e información sobre herramientas.
* El título de la página.
* Metadatos de texto, como la metadescripción y los títulos, descripciones y texto alternativo de imagen para compartir en redes sociales.

El contenido que está oculto o marcado como oculto de las tecnologías de asistencia se sigue comprobando, ya que puede mostrarse más adelante, por ejemplo, en un menú o cuadro de diálogo. Los scripts, los estilos, el contenido de la plantilla y los campos de entrada ocultos no están marcados.

## Coincidencia del texto

El texto de búsqueda se trata como texto literal, no como una expresión regular o un patrón comodín.

* **Mayúsculas y minúsculas:** coincidencias omiten las diferencias en mayúsculas y minúsculas. Por ejemplo, `TBD` también coincide con `tbd`.
* **Palabras completas:** Para los idiomas que utilizan espacios entre palabras, un término no coincide dentro de una palabra más larga. Por ejemplo, `Ford` no coincide con `Afford` o `Stanford`.
* **Frases:** las palabras de una frase configurada pueden estar separadas por espacios, saltos de línea o elementos HTML, o no pueden tener espacios en blanco entre ellas. Por ejemplo, `Old Product` también coincide con `OldProduct`.
* **Los idiomas sin espacios de palabras:** los términos de scripts como chino y japonés pueden coincidir dentro del texto sin espacios alrededor del término.

La auditoría informa de ubicaciones coincidentes, en lugar de un recuento de cada repetición dentro del mismo texto. Un término puede tener varias instancias en la página y un elemento puede contener más de un término configurado.

## Cómo resolver

1. [Ejecutar comprobación preliminar](../../audits.md) en la página que está editando.
1. Expanda **SEO** en el panel de resultados y, a continuación, seleccione **Búsqueda de términos** cuando informe de oportunidades.
1. Use **Instancia anterior** y **Instancia siguiente** para revisar las ubicaciones coincidentes.
1. Compruebe **Detalles** para el término configurado que se encontró. **Recomendación** muestra el reemplazo configurado o le pide que revise el texto cuando no se proporcionó ningún reemplazo. La sección **Element** muestra el texto o selector afectado.
1. Select **Resaltar en la página** donde esté disponible para localizar el elemento afectado.
1. Edite el contenido en el entorno de creación. Revise la recomendación en contexto antes de reemplazar o quitar el texto, especialmente en las descripciones de imágenes, etiquetas de accesibilidad y metadatos.
1. Select **Volver a analizar** para comprobar la página actualizada.

La búsqueda de términos solo proporciona recomendaciones. No reemplaza texto automáticamente ni aplica una reescritura generada por IA. Para obtener más información acerca de cómo navegar por los resultados, vea [Resultados de auditoría en comprobaciones](../../audit-results.md).

## Limitaciones conocidas

* **Solo términos configurados:** un resultado pasado no descarta otro texto de marcador de posición o terminología inadecuada que no esté en la lista configurada.
* **Resaltar en la página:** es posible que los títulos de página, los metadatos y el contenido oculto no tengan un elemento visible que resaltar. Use **Detalles** y la sección **Elemento** para localizar y editar el contenido.
* **Conjuntos de resultados grandes:** la auditoría enumera hasta 10 000 ubicaciones que coinciden en todos los términos de una página. Si los resultados son limitados, **Detalles** indica cuántos hallazgos se enumeran para el término afectado. Actualice el contenido coincidente y vuelva a ejecutar la auditoría para ver los resultados restantes.
