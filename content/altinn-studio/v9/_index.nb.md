---
title: Altinn Studio
linktitle: Altinn Studio
breadcrumbText: V9 (release candidate)
description: Altinn Studio - Ditt verktøy for utvikling av digitale tjenester til innbyggere og næringsliv
weight: 1
toc: false
layout: designsystemet
# v9 er ikke gjeldende versjon og skal ikke stå i sitemapen eller indekseres av søkemotorer.
# Fjern sitemap- og noindex-linjene når v9 blir gjeldende versjon.
sitemap:
  disable: true
noindex: true
cascade:
  # Alle v9-sider bruker rammen med Designsystemet (layouts/_default/designsystemet-docs.html).
  layout: designsystemet-docs
  sitemap:
    disable: true
  params:
    noindex: true
    # Stripen om at v9 ikke er gjeldende versjon (version-banner.html). prerelease er preview eller rc, currentVersion er mappen til gjeldende versjon.
    # Fjern begge når v9 blir gjeldende versjon.
    prerelease: rc
    currentVersion: v8
    product: product_studio
---

{{< studio-landing >}}
