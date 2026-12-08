---
title: Auditoría de idioma y título de página de comprobación preliminar
description: Obtenga información acerca de la auditoría de idioma y título de la página en Comprobación preliminar para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprobación preliminar - Accesibilidad" type="Caution" url="../accessibility.md" tooltip="Comprobación preliminar - Accesibilidad"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '747'
ht-degree: 0%
---
# Comprobación preliminar: auditoría de idioma y título de la página

La auditoría **Idioma y título de la página** comprueba que la página tiene un título y que el idioma de la página y de cualquier parte en otro idioma están identificados correctamente.

## Por qué es importante

Los lectores de pantalla utilizan el idioma de una página para elegir cómo pronunciar su texto. Un idioma que falta o que no es correcto puede hacer que el contenido se lea con un acento incorrecto o que sea imposible de entender. El título de la página es lo primero que anuncia un lector de pantalla e identifica la página en las pestañas del explorador, los marcadores y los resultados de búsqueda.

## Lo que comprueba la auditoría

La auditoría informa de una oportunidad para cada uno de los problemas siguientes:

* **Falta el título de página:** la página no tiene ningún elemento `<title>` o está vacía.
* **Falta el idioma de la página:** el elemento `<html>` no tiene el atributo `lang`.
* **Idioma no válido:** un atributo `lang` en el elemento `<html>` o en otro elemento no es un código de idioma válido, por ejemplo `lang="english"` en lugar de `lang="en"`.
* **Idiomas en conflicto:** los atributos `lang` y `xml:lang` del elemento `<html>` nombran idiomas diferentes.

La auditoría cubre los siguientes criterios de éxito del WCAG: 2.4.2 Página titulada; 3.1.1 Idioma de la página; 3.1.2 Idioma de las partes.

## Cómo se comprueba la página

* La auditoría comprueba la página a medida que se procesa sin el editor, en una ventana de explorador de tamaño de escritorio (1920 × 1080 píxeles).
* Se comprueba toda la página, incluido el contenido de la plantilla de página, como el encabezado, la navegación y el pie de página, y el contenido que los scripts agregan a la página, como un banner de cookie.
* El contenido dentro de marcos (`<iframe>`), como vídeos incrustados, formularios y mapas, no está marcado.

## Sugerencias

Cada oportunidad incluye una **descripción** del problema, la **regla WCAG** relacionada, que se vincula a la explicación del W3C del criterio de éxito, y su **nivel WCAG**. Debajo de ellos, una lista como **Corregir cualquiera de los siguientes** explica qué cambiar. La auditoría de idioma y título de la página no genera sugerencias de IA.

## Si un valor marcado le parece correcto

El título de página y el elemento `<html>` provienen de las propiedades o metadatos de página y de la plantilla de página del sitio, no del contenido de la página. Si el valor tiene el aspecto correcto en las propiedades de página, compruebe cómo la plantilla lo escribe en la página.

## Limitaciones conocidas

* **Solo comprobaciones automatizadas:** la auditoría encuentra problemas que se pueden detectar automáticamente. Una página sin oportunidades no es necesariamente totalmente accesible, por lo que debe probarla también manualmente, por ejemplo, con un teclado y un lector de pantalla.
* **Calidad del título:** la auditoría comprueba que la página tiene título, no que sea descriptiva o única. La auditoría [Metatags](../seo/metatags.md) revisa la longitud del título.
* **Precisión de idioma:** no se detecta ningún código de idioma válido que no coincida con el contenido, por ejemplo `lang="en"` en una página escrita en francés.
* **Se comprueban los elementos de otro idioma:** solo se comprueban los atributos de `lang` que están presentes. No se ha detectado texto en otro idioma que no tenga el atributo `lang`.
* **Resalte de editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto del elemento o el selector de CSS para localizarlo.

## Cómo resolver

1. En el panel de resultados, expanda **Accesibilidad** y seleccione **Idioma y título de la página** para revisar sus oportunidades.
1. Revise la descripción, la regla WCAG y la lista de qué corregir. Utilice el navegador de instancias para recorrer cada elemento afectado.
1. Busque el elemento con **Resaltar en la página** o con el texto o el selector de CSS mostrado en la sección **Elemento**.
1. Actualice el contenido, el componente o la plantilla de la página responsable del problema:
   * **Título de página:** asigne a la página un título que describa su contenido en las propiedades de la página.
   * **Idioma de la página:** establece el idioma de la página para que el elemento `<html>` tenga un atributo `lang` válido, como `en` o `fr-CA`.
   * **Las partes de otro idioma:** utilizan un código de idioma válido en el atributo `lang` del elemento que las contiene.
   * **Idiomas en conflicto:** hace que los atributos `lang` y `xml:lang` nombren el mismo idioma o quita `xml:lang`.
1. Ejecute **Volver a analizar** para volver a comprobar la página después de realizar los cambios.

El funcionamiento de **Resaltar en la página** depende de dónde ejecute la comprobación preliminar:

* **Edge Delivery Services:** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza hasta el elemento y lo describe.
* **Editor de páginas de AEM Sites y Managed Services de Adobe (AMS):** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza al elemento y lo describe. El resaltado requiere **Editar modo**.
* **Editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto o el selector de CSS de la sección **Element** para encontrar el elemento.

Para obtener más información, consulte [Resaltar en la página](../../audit-results.md#highlight-on-page).

Para obtener información sobre cómo revisar y resolver oportunidades, consulte [Resultados de auditoría en comprobaciones](../../audit-results.md).
