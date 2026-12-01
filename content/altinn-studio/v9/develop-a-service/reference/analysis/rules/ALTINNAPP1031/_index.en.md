---
draft: true
title: "ALTINNAPP1031: signing task requires no signature"
description: "A signing task requires no signature, because neither runDefaultValidator nor minCount on the signature data type applies in the task"
weight: 131
---

This diagnostic is reported when a signing task in `config/process/process.bpmn` requires no
signature. The message names the task, says what is missing and how to fix it. The rule checks
only signing tasks an instance can reach.

A signing task requires a signature when the default validator runs and has something to
require. The default validator checks that everyone who is to sign has signed, and that the
number of signatures is at least `minCount` on the signature data type.

Category `Process`, severity **warning**. It is a warning because the app may have a validator of
its own that requires the signatures.

You fix it like this:

- Set `<altinn:runDefaultValidator>` to `true` in `<altinn:signatureConfig>`.
- Set `minCount` on the signature data type to the number of signatures the task needs, at least 1, and `maxCount` to at least as many.

If a validator of the app's own requires the signatures, you can suppress the warning.

When you add a signing task in Altinn Studio Designer, Designer sets up both for you.

Correct:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<altinn:signatureConfig>
  <altinn:dataTypesToSign>
    <altinn:dataType>model</altinn:dataType>
  </altinn:dataTypesToSign>
  <altinn:signatureDataType>signatures</altinn:signatureDataType>
  <altinn:runDefaultValidator>true</altinn:runDefaultValidator>
</altinn:signatureConfig>
```

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "id": "signatures",
  "allowedContentTypes": ["application/json"],
  "allowedContributors": ["app:owned"],
  "actionRequiredToRead": "signature-access",
  "actionRequiredToWrite": "signature-access",
  "minCount": 1
}
```

See the [signing task reference]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/task-types/signing" >}}).
