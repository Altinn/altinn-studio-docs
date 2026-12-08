---
draft: true
title: "ALTINNAPP1032: signing data type must require an action to read and write"
description: "A data type for signatures or signee states lacks actionRequiredToRead or actionRequiredToWrite"
weight: 132
---

This diagnostic is reported when a task in `config/process/process.bpmn` has a data type for
signatures or signee states that lacks `actionRequiredToRead`, `actionRequiredToWrite` or both.
That applies to the data types in

- `signatureDataType` in `<altinn:signatureConfig>`, both in signing tasks and in other tasks
  that have `<altinn:signatureConfig>`
- `signeeStatesDataTypeId` in `<altinn:signatureConfig>` in signing tasks

The message names the task, the data type and what the data type lacks.

When the data type requires an action to read and to write, and only the service owner has that
action, the app keeps the signatures and signee states to itself. The app then reads and writes
them as the service owner, with the Maskinporten client that every v9 app has.

Category `Process`, severity **error**. The rule therefore fails the build.

To fix it:

1. Set `actionRequiredToRead` and `actionRequiredToWrite` on the data type to an action, such as
   `signature-access`.
2. Grant the action to the service owner, and only to the service owner, in
   `App/config/authorization/policy.xml`.

Users still see who has signed. The [SigneeList]({{< relref "/altinn-studio/v9/develop-a-service/components/SigneeList" >}}), [SigningActions]({{< relref "/altinn-studio/v9/develop-a-service/components/SigningActions" >}})
and [SigningDocumentList]({{< relref "/altinn-studio/v9/develop-a-service/components/SigningDocumentList" >}})
components get their data from the app, which reads it as the service owner.

The stored data holds national identity numbers. If users are to read the data itself, for
example to download it from an [AttachmentList]({{< relref "/altinn-studio/v9/develop-a-service/components/AttachmentList" >}})
or through your own code, set `actionRequiredToRead` to another action. Grant that action to
those users and to the service owner. `actionRequiredToWrite` stays an action only the service
owner has.

If the app uses version [[FIX BEFORE MERGE: first version of Altinn.App after 9.0.0-preview.16, with the fix from altinn-studio#22200]] or later, Altinn Studio Designer sets the
action on the data types when you add a signing task, provided `policy.xml` grants the service
owner the action for the task. If no rule grants it already, Designer adds a rule that does.
Designer does not check whether anyone other than the service owner has the action in existing
rules, so you need to check that yourself. If the app uses an earlier version, or Designer does
not set the action, follow the steps above.

The data type for the signatures:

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

The rule that grants the action to the service owner:

{{% insert "content/altinn-studio/v9/develop-a-service/process/signing/how-to/runtime-delegated-signing/backend-manual/add-process-task-code-04.en.md" %}}

See the [signing task reference]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/process/task-types/signing" >}})
and the [guide to restricted data]({{< relref "/altinn-studio/v9/develop-a-service/data/restricted-data" >}}).
