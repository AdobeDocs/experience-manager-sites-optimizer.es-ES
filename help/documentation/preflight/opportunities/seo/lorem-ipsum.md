---
title: Auditoría de IPSUM de Lorem de comprobación preliminar
description: Obtenga información acerca de la auditoría Lorem ipsum en Comprobación preliminar para AEM Sites Optimizer.
badgePreflightSEO: label="Comprobación preliminar - SEO" type="Caution" url="../seo.md" tooltip="Comprobación preliminar - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 1%
---
# Comprobación preliminar - Lorem ipsum audit

La auditoría **Lorem ipsum** detecta el texto de marcador de posición que ha quedado en el contenido de la página.

>[!NOTE]
>
>La auditoría Lorem ipsum está en desuso. En su lugar, use la [auditoría de búsqueda de términos](./term-search.md). La búsqueda de términos debe estar habilitada para su sitio antes de que pueda utilizarla. Configure `lorem ipsum` como término de búsqueda para continuar comprobando esta frase de marcador de posición. Aunque ambas auditorías están habilitadas, cada ubicación coincidente se notifica en **Lorem ipsum** y **Term search**, hasta que se elimine la auditoría Lorem ipsum.

## Por qué es importante

La publicación de una página con texto de marcador de posición hace que los lectores no tengan la apariencia final. Los motores de búsqueda pueden indexar el texto del marcador de posición y mostrarlo en los resultados de búsqueda, y las plataformas sociales pueden mostrarlo en las vistas previas de los vínculos. El texto de marcador de posición suele ocultarse, por ejemplo, en el texto alternativo de la imagen o en las etiquetas de accesibilidad. Cuando lo es, las personas que utilizan lectores de pantalla u otras tecnologías de asistencia pueden escucharlo, aunque no aparezca en la página.

## Lo que comprueba la auditoría

La auditoría informa de cada lugar de la página donde aparece el texto de marcador de posición. Comprueba el texto visible de la página, además de varios lugares en los que puede que no sea visible inmediatamente o en absoluto:

* texto alternativo de imagen
* etiquetas y descripciones de accesibilidad
* marcadores de posición de campo de formulario
* información sobre herramientas
* el título de la página
* metadatos, como la metadescripción y las etiquetas de uso compartido en redes sociales

El código que no se presenta a los usuarios, como scripts y estilos, no está marcado.

## Coincidencia del texto

La auditoría busca la frase &quot;lorem ipsum&quot; en cualquier combinación de letras mayúsculas y minúsculas. También encuentra la frase cuando las palabras se dividen entre líneas o elementos, o no tienen espacio entre ellos. Si la frase aparece más de una vez en el mismo elemento o atributo, ese lugar se comunica una vez.

## Limitaciones conocidas

* **Solo &quot;lorem ipsum&quot;:** no se detecta ningún otro texto de marcador de posición, como &quot;TBD&quot; u otras palabras de relleno latino sin &quot;lorem ipsum&quot;. Para buscar palabras y frases configuradas, use la [auditoría de búsqueda de términos](./term-search.md).
* **Resaltar en la página:** no está disponible para el título de página o los metadatos, ya que no aparecen en la página. Use **Detalles** y el cuadro **Elemento** para encontrar el texto.

## Cómo resolver

Comprueba **Detalles** para ver la ubicación del texto, como un título de página, texto alternativo o encabezado. **Recomendación** explica cómo corregirla, y el cuadro **Elemento** muestra el texto dentro de su etiqueta.

Use **Resaltar en la página** donde esté disponible. Un elemento oculto puede aparecer en otros tamaños de pantalla o en un menú o diálogo.

Reemplace o quite el texto del marcador de posición. Para el texto alternativo y las etiquetas de accesibilidad, describa la imagen o el control. Consulte [Resultados de auditoría en Comprobación preliminar](../../audit-results.md) para obtener más información.
