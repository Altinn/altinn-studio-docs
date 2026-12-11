---
title: Integrere Altinn-app med Varsling
linktitle: Varsling
description: Slik sender du e-post og SMS til brukere fra en Altinn-app.
weight: 110
toc: true
tags: [Reviewed]
---

En app kan sende varsler til brukere med [Altinn Varslinger-API-et]({{< relref "/notifications" >}}). `Altinn.App.Core` har grensesnittet `INotificationOrderClient` for dette.

Vil du varsle instanseieren når du oppretter en instans gjennom API-et? Se [Varsling ved instansiering]({{< relref "/altinn-studio/v9/develop-a-service/reference/api/notifications" >}}).

{{<children />}}
