---
draft: true
title: "ALTINNAPP1033: task signs its own form data, which has shadow fields"
description: "A task signs a data model bound to the task itself, and the data model has shadow fields in appLogic.shadowFields"
weight: 133
---

This diagnostic is reported when a task in `config/process/process.bpmn` signs a data model
bound to the task itself, and the data model has shadow fields. That applies to a data model
that is listed in `<altinn:dataTypesToSign>` on the task, has the task in `taskIds` and has
`appLogic.shadowFields` with a `prefix`. It happens when the user fills in and signs the form in
the same task, as in [Signer og send inn](/nb/altinn-studio/v9/develop-a-service/process/signing/how-to/sign-and-submit/)
(documentation available in Norwegian only). The message names the task and the data type. The
rule checks only tasks an instance can reach.

The app removes shadow fields when the task ends. Signed data must stay as it was when the user
signed, or it no longer matches the signature. The app therefore cannot remove shadow fields from
data the task has signed.

Category `Process`, severity **error**. The rule therefore fails the build.

You fix it in one of two ways:

- Remove the shadow fields and `appLogic.shadowFields` from the data model. Keep data the form
  only needs along the way in a separate data model that the task does not sign. That data model
  may have shadow fields.
- Have the user sign in a separate signing task after they have filled in the form. The app then
  removes the shadow fields when the task with the form ends, before the user signs.

In the examples, `Task_1` signs the data model `model`.

Wrong:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "id": "model",
  "taskIds": ["Task_1"],
  "appLogic": {
    "autoCreate": true,
    "classRef": "Altinn.App.Models.Model",
    "shadowFields": {
      "prefix": "HF_"
    }
  }
}
```

Right, with the shadow fields in the data model `helpers`:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "id": "model",
  "taskIds": ["Task_1"],
  "appLogic": {
    "autoCreate": true,
    "classRef": "Altinn.App.Models.Model"
  }
},
{
  "id": "helpers",
  "taskIds": ["Task_1"],
  "appLogic": {
    "autoCreate": true,
    "classRef": "Altinn.App.Models.Helpers",
    "shadowFields": {
      "prefix": "HF_"
    }
  }
}
```

See [Hjelpefelter i skjemadata](/nb/altinn-studio/v9/develop-a-service/reference/configuration/shadowfields/)
(documentation available in Norwegian only).
