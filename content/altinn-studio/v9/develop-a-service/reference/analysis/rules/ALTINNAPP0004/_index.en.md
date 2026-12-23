---
draft: true
title: "ALTINNAPP0004: form data wrapper generator failed for a data model"
description: "The form data wrapper generator failed for a data model, so the app reads and writes that model through reflection"
weight: 4
---

This diagnostic is reported when the form data wrapper generator fails with an exception for a data
model named in `applicationmetadata.json`. At build time, the app libraries generate a form data
wrapper for each data model, which reads and writes the model's fields without reflection. No
wrapper is generated for this model, so the app reads and writes its data through reflection
instead. That works, but it is slower. The wrappers of the other data models are still generated.

Category `Metadata`, severity **warning**.

The warning is shown on the data model in `applicationmetadata.json`. The message names the model
and the exception, such as `InvalidOperationException: ...`.

This is a bug in the app libraries, not in your app. Report it to Altinn Studio support or as an
issue in [altinn-studio](https://github.com/Altinn/altinn-studio/issues), with the message and the
data model class. Until it is fixed, the app works as it is. To build with `TreatWarningsAsErrors`,
suppress the warning in the project file:

```xml
<PropertyGroup>
  <NoWarn>$(NoWarn);ALTINNAPP0004</NoWarn>
</PropertyGroup>
```
