---
draft: true
title: "ALTINNAPP0605: Rename allowedContributers to allowedContributors"
description: "A data type in applicationmetadata.json has allowedContributers, a misspelt property the app no longer supports"
weight: 65
---

This diagnostic is reported when a data type in `applicationmetadata.json` has the property
`allowedContributers`, whatever its value, even an empty list. The property is a misspelling of
`allowedContributors`, and this version of the app backend no longer supports it. The message
names the data type.

The app does not start if `allowedContributers` has values. Otherwise the app would ignore the
restriction on who may create and change data of the data type. An empty list restricts nothing,
so you can remove it.

Category `Deprecation`, severity **error**. The rule therefore stops the build.

Rename the property to `allowedContributors`: `"allowedContributers": ["app:owned"]` becomes
`"allowedContributors": ["app:owned"]`. If the data type has both properties, merge the values
into `allowedContributors` and remove `allowedContributers`. `studioctl app upgrade v9` renames
the property for you. If the data type has different lists in the two properties, the tool
reports it, and you merge them yourself.

See the [values in allowedContributors](/nb/altinn-studio/v9/develop-a-service/data/attachments/reference/datatype/#verdier-i-allowedcontributors)
and the [guide to upgrading from v8 to v9](/nb/altinn-studio/v9/new-in-v9/upgrade/)
(documentation available in Norwegian only).
