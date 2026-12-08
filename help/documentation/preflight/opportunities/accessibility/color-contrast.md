---
title: Auditoría de contraste de color de comprobación preliminar
description: Obtenga información acerca de la auditoría de contraste de color en Comprobación preliminar para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprobación preliminar - Accesibilidad" type="Caution" url="../accessibility.md" tooltip="Comprobación preliminar - Accesibilidad"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '856'
ht-degree: 0%
---
# Comprobación preliminar - Auditoría de contraste de color

La auditoría **Contraste de color** identifica el texto que no tiene suficiente contraste con su fondo y los vínculos dentro del texto que sólo tienen un color similar se diferencia del texto adyacente.

## Por qué es importante

El texto con bajo contraste es difícil de leer para personas con problemas de visión o daltonismo, para lectores mayores y para cualquier persona que lea con luz brillante o en una pantalla de baja calidad. Los vínculos que difieren del texto que los rodea sólo por el color no los pueden encontrar personas que no puedan diferenciar los colores. Un contraste suficiente y una señal visual más allá del color hacen que el contenido sea legible para todos.

## Lo que comprueba la auditoría

La auditoría informa de una oportunidad para cada uno de los problemas siguientes:

* **Contraste de texto insuficiente:** texto cuya relación de contraste con respecto al fondo es inferior a 4.5:1, o inferior a 3:1 para texto grande (al menos 24 píxeles, o al menos unos 18,7 píxeles cuando está en negrita). La lista de elementos que se deben corregir muestra la relación de contraste medida, los colores de primer plano y de fondo, el tamaño y el peso de la fuente y la proporción esperada.
* **Vínculos que solo se distinguen por el color:** vínculos dentro de un párrafo u otro bloque de texto que no tenga subrayado u otra señal visual y cuyo color tenga una relación de contraste inferior a 3:1 con respecto al texto que lo rodea.

La auditoría cubre los siguientes criterios de éxito de WCAG: 1.4.1 Uso del color; 1.4.3 Contraste (mínimo).

## Cómo se comprueba la página

* La auditoría comprueba la página a medida que se procesa sin el editor, en una ventana de explorador de tamaño de escritorio (1920 × 1080 píxeles).
* Se comprueba toda la página, incluido el contenido de la plantilla de página, como el encabezado, la navegación y el pie de página, y el contenido que los scripts agregan a la página, como un banner de cookie.
* El contenido dentro de marcos (`<iframe>`), como vídeos incrustados, formularios y mapas, no está marcado.
* El contraste se mide a partir de los colores con los que se procesa la página, tanto de las hojas de estilos como de los estilos en línea.

## Sugerencias

Cada oportunidad incluye una **descripción** del problema, la **regla WCAG** relacionada, que se vincula a la explicación del W3C del criterio de éxito, y su **nivel WCAG**. Debajo de ellos, una lista como **Corregir cualquiera de los siguientes** explica qué cambiar. La auditoría de contraste de color no genera sugerencias de IA.

## Si un elemento marcado le parece correcto

Si una oportunidad no coincide con lo que espera, suele ser por una de las siguientes razones:

* **El color proviene del tema o de un componente compartido.** Los colores del texto y de los vínculos se suelen definir en las hojas de estilos del sitio, por lo que el mismo problema aparece en todas las páginas que los utilicen. La corrección del estilo resuelve el problema en todas partes.
* **El texto forma parte de un logotipo o es puramente decorativo.** WCAG no requiere contraste para logotipos y texto decorativo, pero la auditoría no puede distinguirlos de otros textos. Si el texto es un logotipo o un elemento decorativo, puede dejarlo tal cual.

## Limitaciones conocidas

* **Solo comprobaciones automatizadas:** la auditoría encuentra problemas que se pueden detectar automáticamente. Una página sin oportunidades no es necesariamente totalmente accesible, por lo que debe probarla también manualmente, por ejemplo, con un teclado y un lector de pantalla.
* **Texto sobre imágenes, degradados o elementos superpuestos:** cuando el color de fondo no se puede determinar automáticamente, el resultado necesita revisión y la comprobación preliminar no lo informa. Compruebe manualmente el contraste de dicho texto.
* **Texto en imágenes:** el texto que forma parte de una imagen no está marcado.
* **Otros estados:** solo se comprueba el aspecto de la página cuando se carga. Los colores al pasar el ratón por encima, al enfocar y en otros estados no lo son.
* **Fotogramas:** el contenido dentro de los fotogramas (`<iframe>`) no está marcado.
* **Resalte de editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto del elemento o el selector de CSS para localizarlo.

## Cómo resolver

1. En el panel de resultados, expanda **Accesibilidad** y seleccione **Contraste de color** para revisar sus oportunidades.
1. Revise la descripción, la regla WCAG y la lista de qué corregir. Utilice el navegador de instancias para recorrer cada elemento afectado.
1. Busque el elemento con **Resaltar en la página** o con el texto o el selector de CSS mostrado en la sección **Elemento**.
1. Actualice el contenido, el componente o la plantilla de la página responsable del problema:
   * **Contraste de texto insuficiente:** oscurezca el texto o ilumine su fondo, o al revés, hasta que la relación de contraste alcance la proporción esperada. Cuando el color provenga de la temática, cámbiela allí.
   * **Los vínculos sólo se distinguen por el color:** subrayan los vínculos dentro del texto o agregan otra señal visual que no dependa del color.
1. Ejecute **Volver a analizar** para volver a comprobar la página después de realizar los cambios.

El funcionamiento de **Resaltar en la página** depende de dónde ejecute la comprobación preliminar:

* **Edge Delivery Services:** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza hasta el elemento y lo describe.
* **Editor de páginas de AEM Sites y Managed Services de Adobe (AMS):** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza al elemento y lo describe. El resaltado requiere **Editar modo**.
* **Editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto o el selector de CSS de la sección **Element** para encontrar el elemento.

Para obtener más información, consulte [Resaltar en la página](../../audit-results.md#highlight-on-page).

Para obtener información sobre cómo revisar y resolver oportunidades, consulte [Resultados de auditoría en comprobaciones](../../audit-results.md).
