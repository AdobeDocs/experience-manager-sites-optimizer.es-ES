---
title: AEM Sites Optimizer Preflight
description: Obtenga información sobre las comprobaciones y las auditorías que ejecuta para evaluar la página antes de publicarla.
TQID: https://experienceleague.adobe.com/pZrPXBAaroTlpEsfSluFiLW2Noy4y5sD4dZHTsXgSfA
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '391'
ht-degree: 48%
---
# AEM Sites Optimizer Preflight

![Panel de resultados de comprobaciones](./assets/overview/hero.png){align="center"}

>[!NOTE]
>
>A partir de [AEM 2026.7.0 (versión 27083)](https://experienceleague.adobe.com/es/docs/experience-manager-cloud-service/content/release-notes/maintenance/2026/2026-7-0#release-27083), la comprobación preliminar está integrada en la barra de herramientas del Editor de páginas de AEM Sites. Consulte [Configuración de comprobaciones](./setup.md) para obtener más información.

Las comprobaciones en AEM Sites Optimizer le ayudan a validar y optimizar las páginas antes de que se publiquen, analizando el contenido y la estructura, y mostrando oportunidades con recomendaciones procesables. Está diseñado para autores, expertos en marketing y desarrolladores que deseen garantizar que las páginas sean de alta calidad, tengan un buen rendimiento y estén listas para publicar, a la vez que se reduce el trabajo de reelaboración.

Inicie la comprobación preliminar desde el entorno de creación y seleccione **Analizar página** para ejecutar sus auditorías. Una auditoría evalúa un aspecto de la página, como los metadatos, la estructura de encabezados o el contraste de color, y las auditorías relacionadas con los grupos de comprobaciones en categorías como **SEO** y **Accesibilidad**. A continuación, Preflight informa del porcentaje de auditorías que se han realizado para la página, junto con las oportunidades que encuentra: las cosas específicas que puede mejorar, cada una con una recomendación procesable.

## Introducción a Preflight

Empezar a utilizar Preflight es fácil. Configure las comprobaciones, ábralas en el entorno de creación, realice una auditoría en la página y las comprobaciones harán el resto.

1. [Configuración de la comprobación preliminar](./setup.md): aprenda a configurar la comprobación preliminar para su instancia de AEM
1. [Acceso a la comprobación preliminar](./access-preflight.md): descubra dónde aparece Preflight en su entorno de creación
1. [Ejecutar auditorías](./audits.md): obtenga información sobre cómo iniciar una auditoría de comprobación preliminar
1. [Resultados y oportunidades de auditoría](./audit-results.md): aprenda a interpretar los resultados de la auditoría

## Categorías de auditoría de comprobaciones

<!--
CARDS

* ./opportunities/accessibility.md
* ./opportunities/seo.md
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Preflight Accessibility Audits">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./opportunities/accessibility.md" title="Auditorías de accesibilidad de comprobaciones" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="opportunities/assets/accessibility/hero.png" alt="Auditorías de accesibilidad de comprobaciones"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./opportunities/accessibility.md" target="_blank" rel="referrer" title="Auditorías de accesibilidad de comprobaciones">Auditorías de accesibilidad de comprobación preliminar</a>
                    </p>
                    <p class="is-size-6">Obtenga información acerca de las auditorías de accesibilidad de comprobaciones en Sites Optimizer.</p>
                </div>
                <a href="./opportunities/accessibility.md" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                   <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Más información</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Preflight SEO Audits">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./opportunities/seo.md" title="Auditoría de SEO de comprobaciones" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="opportunities/assets/seo/hero.png" alt="Auditoría de SEO de comprobaciones"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./opportunities/seo.md" target="_blank" rel="referrer" title="Auditoría de SEO de comprobaciones">Auditorías de SEO de comprobaciones</a>
                    </p>
                    <p class="is-size-6">Obtenga información acerca de las auditorías SEO de comprobaciones en Sites Optimizer.</p>
                </div>
                <a href="./opportunities/seo.md" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                   <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Más información</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->
