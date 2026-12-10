---
draft: true
title: "ALTINNAPP1031: signing task requires no signature"
description: "A signing task requires no signature, because no minCount above 0 on the signature data type applies in the task, or because the task shares its signature data type with an earlier task"
weight: 131
---

This diagnostic is reported when a signing task in `config/process/process.bpmn` requires no
signature. The message names the task, says what is missing and how to fix it. The rule checks
only signing tasks an instance can reach.

A signing task requires a signature when `minCount` on the signature data type is at least 1,
and that `minCount` applies in the task. It applies in the task when

- `<altinn:runDefaultValidator>` is `true` in `<altinn:signatureConfig>`, or
- `taskIds` on the signature data type lists the task

The rule also reports a signing task that uses the same signature data type as an earlier task.
An earlier task is

- a signing task that an instance can move on from to this one without rejecting it, or
- a task of another type with an `<altinn:signatureConfig>` that an instance can move on from to
  this one

An earlier task does not count when `taskIds` on the signature data type lists other tasks but
not that one. A sequence flow that a gateway right after a signing task takes only on `reject`
(`["equals", ["gatewayAction"], "reject"]`) does not count. Two alternative signing tasks that
both send the instance back to the form on `reject` can therefore share a signature data type.

The rule differs slightly in v8. There it checks every signing task in
`config/process/process.bpmn`, and `minCount` applies in the task when
`<altinn:runDefaultValidator>` is `true`, or when `taskId` on the signature data type is the task.
The rule also reports a signing task whose
`<altinn:signatureDataType>` is empty or names an id that is not the id of a data type in
`config/applicationmetadata.json`, when `<altinn:runDefaultValidator>` is not `true`. You then set
`<altinn:signatureDataType>` to the id of the data type the task keeps its signatures in.

Category `Process`, severity **warning**. It is a warning because the app may have a validator of
its own that requires the signatures.

You fix it like this:

- Set `<altinn:runDefaultValidator>` to `true` in `<altinn:signatureConfig>`.
- Set `minCount` on the signature data type to the fewest signatures the task needs, at least 1. `maxCount` must be 0, which means no upper limit, or at least as high as `minCount`.
- Give the task a signature data type of its own if it shares one with an earlier task.

When you add a signing task in Altinn Studio Designer, Designer sets `runDefaultValidator` and
`minCount` for you, and gives the task a signature data type of its own.

If a validator of the app's own requires the signatures of every signing task, you can suppress
the warning. Add `ALTINNAPP1031` to `NoWarn` in the project file. `NoWarn` turns the rule off for
the whole app, so do it only when every signing task is covered. Check this again whenever you
change the process:

{{< code-title >}}
App/App.csproj
{{< /code-title >}}

```xml
<PropertyGroup>
  <NoWarn>$(NoWarn);ALTINNAPP1031</NoWarn>
</PropertyGroup>
```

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
