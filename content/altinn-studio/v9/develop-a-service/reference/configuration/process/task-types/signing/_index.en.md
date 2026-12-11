---
draft: true
title: Signing task
description: Defining signing process tasks
tags: [altinn-apps, process, bpmn, task, sign, signing]
toc: true
aliases:
  - /altinn-studio/v9/develop-a-service/reference/process/tasks/signing/
---

{{% panel theme="warning" %}}
Signing task require version 8.0.0 or newer of app-libs
{{% /panel %}}

Setting up a signing task in the process file requires a bit more work than a regular data, confirm or feedback task.

This page will walk you through what you need to configure and how that is connected to other parts of the configuration.

## Defining and configuring a signing task

A signing task in its simples format looks something like this:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:task id="Task_2" name="Signing">
    <bpmn:incoming>Flow_1enq1lu</bpmn:incoming>
    <bpmn:outgoing>Flow_0ybpfuh</bpmn:outgoing>
    <bpmn:extensionElements>
        <altinn:taskExtension>
            <altinn:taskType>signing</altinn:taskType>
            <altinn:actions>
                <altinn:action>sign</altinn:action>
            </altinn:actions>
            <altinn:signatureConfig>
                <altinn:dataTypesToSign>
                    <altinn:dataType>Model</altinn:dataType>
                </altinn:dataTypesToSign>
                <altinn:signatureDataType>signature</altinn:signatureDataType>
                <altinn:runDefaultValidator>true</altinn:runDefaultValidator>
            </altinn:signatureConfig>
        </altinn:taskExtension>
    </bpmn:extensionElements>
</bpmn:task>
```

### Making sign an available action

As for confirmation steps we need to define the actions available, to generate a signing object the user needs to be able to perform the sign action:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<altinn:actions>
    <altinn:action>sign</altinn:action>
</altinn:actions>
```

The sign action can be the only option or in combination with other actions like `confirm` and/or `reject`, based on the needs of each application.

### Configure what dataelements to sign

Once a user performs a sign action the config from `<altinn:signatureConfig>` will be used to create a signature object.

Currently the app developer defines what data elements are going to be a part of the signature object by defining a list of dataTypes. This can be form data, attachments or pdfs.

The dataTypes are defined in the `App/config/applicationmetadata.json` file. 

The example signing task above defines that alle dataelements connected to the dataType Model should be a part of the signature.

If the application also has a datatype with attachments  named `attachments` where the user provides additional files that the developer wants to be a part of the signature object the `<altinn:signatureConfig>` should look like this:

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<altinn:signatureConfig>
    <altinn:dataTypesToSign>
        <altinn:dataType>Model</altinn:dataType>
        <altinn:dataType>attachmetns</altinn:dataType>
    </altinn:dataTypesToSign>
    <altinn:signatureDataType>signature</altinn:signatureDataType>
</altinn:signatureConfig>
```

### Configure where to store the signature object

A signature object also requires a dataType where it should be stored once generated. This is defined in the `<altinn:signatureDataType>` and also needs to be defined in `App/config/applicationmetadata.json`

Example of a applicationmetadata.json with a signature datatype named signature:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "id": "ttd/vga-dev-v8",
  "org": "ttd",
  "title": {
    "nb": "vga-dev-v8",
    "en": "vga-dev-v8"
  },
  "dataTypes": [
    {
      "id": "ref-data-as-pdf",
      "allowedContentTypes": [
        "application/pdf"
      ],
      "maxCount": 0,
      "minCount": 0
    },
    {
      "id": "Model",
      "allowedContentTypes": [
        "application/xml"
      ],
      "appLogic": {
        "autoCreate": true,
        "classRef": "Altinn.App.Models.Model",
        "allowAnonymousOnStateless": false,
        "autoDeleteOnProcessEnd": false
      },
      "taskIds": ["Task_1"],
      "maxCount": 1,
      "minCount": 1
    },
    {
      "id": "signature",
      "allowedContentTypes": [
        "application/json"
      ],
      "allowedContributors": ["app:owned"],
      "actionRequiredToRead": "signature-access",
      "actionRequiredToWrite": "signature-access",
      "taskIds": ["Task_2"],
      "maxSize": 25,
      "maxCount": 1,
      "minCount": 1
    }
  ],
  "partyTypesAllowed": {
    "bankruptcyEstate": false,
    "organisation": false,
    "person": false,
    "subUnit": false
  },
  "autoDeleteOnProcessEnd": false,
  "created": "2022-10-21T07:30:47.2710111Z",
  "createdBy": "appdeveloper",
  "lastChanged": "2022-10-21T07:30:47.2710121Z",
  "lastChangedBy": "appdeveloper"
}
```

### Require a signature in the task

Set `<altinn:runDefaultValidator>` to `true` in `<altinn:signatureConfig>`, as in the first example. The default validator then runs. It checks that everyone who is to sign has signed, and that the number of signatures is at least `minCount` on the signature data type. Set `minCount` to the number of signatures the task needs, at least 1. `maxCount` must be 0, which means no upper limit, or at least as high as `minCount`. The default validator also requires each signature to carry a national identity number or an organisation number. A signature from a system user carries neither. If the task only needs a number of signatures, for example because a system user signs, set `runDefaultValidator` to `false` and list the task in `taskIds` on the signature data type instead. If other tasks use the same signature data type, list them too. `minCount` then applies in the task without the default validator.

If the task requires no signature, the build fails with the error [ALTINNAPP1031]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1031" >}}).

### Keep the signatures to the app

The signature data type must require an action to read and to write. Set `actionRequiredToRead` and `actionRequiredToWrite` to `signature-access`, as in the example above, and [grant the action to the service owner](#give-the-service-owner-access-to-the-signatures) in `App/config/authorization/policy.xml`. The app then keeps the signatures to itself. The same applies to the data type in `<altinn:signeeStatesDataTypeId>`, if the task has one.

Users still see who has signed. The [SigneeList]({{< relref "/altinn-studio/v9/develop-a-service/components/SigneeList" >}}), [SigningActions]({{< relref "/altinn-studio/v9/develop-a-service/components/SigningActions" >}}) and [SigningDocumentList]({{< relref "/altinn-studio/v9/develop-a-service/components/SigningDocumentList" >}}) components get their data from the app, which reads it as the service owner.

The stored data holds national identity numbers. If users are to read the data itself, for example to download it from an [AttachmentList]({{< relref "/altinn-studio/v9/develop-a-service/components/AttachmentList" >}}) or through your own code, set `actionRequiredToRead` to another action. Grant that action to those users and to the service owner. `actionRequiredToWrite` stays an action only the service owner has.

If the data type lacks either field, the build fails with the error [ALTINNAPP1032]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1032" >}}). The data type must also have `allowedContributors` set to `["app:owned"]`. Otherwise the build fails with the error [ALTINNAPP1016]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1016" >}}).

The app reads and writes the signatures as the service owner, with the [Maskinporten client](/nb/altinn-studio/v9/develop-a-service/integration/maskinporten/) (documentation available in Norwegian only) that every v9 app has. You do not need to set it up yourself.

### Design layout for the signing step

The signing step requires a layout that defines what should be displayed to the user. You create it in the folder for the signing process step (`Task_2` in our example).

Create a folder in `App/ui/` with a name that exactly matches the ID of the process step, for example `Task_2`. In this folder, create the file `Settings.json` and a folder named `layouts`. In `Settings.json`, set `defaultDataType` to the data type the pages should use. Without `defaultDataType`, the app shows an error when it displays the signing step.

In the `layouts` folder, create the files that define how the pages should look. A signing layout must have a component that lets the user sign: either [`SigningActions`](/en/altinn-studio/v9/develop-a-service/components/signingactions/), which shows the **Signer** button itself, or an [`ActionButton`](/en/altinn-studio/v9/develop-a-service/components/actionbutton/) with `"action": "sign"`. With `ActionButton`, the process moves on as soon as the user signs. With `SigningActions`, the user signs first, and the process moves on when someone with `write` clicks **Send inn skjemaet** after everyone has signed. If the task signs form data bound to the task itself, the user can sign only with an `ActionButton`, as in [Signer og send inn](/nb/altinn-studio/v9/develop-a-service/process/signing/how-to/sign-and-submit/) (documentation available in Norwegian only).

An example of a simple layout with a read-only text field and a signing button may look like this:


{{< code-title >}}
App/ui/Task_2/layouts/{page}.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinncdn.no/toolkits/altinn-app-frontend/4/schemas/json/layout/layout.schema.v1.json",
  "data": {
    "layout": [
      {
        "id": "name-readonly-input",
        "type": "Input",
        "dataModelBindings": {
          "simpleBinding": "Name"
        },
        "readOnly": true,
        "required": true
      },
      {
        "id": "sign-button",
        "type": "ActionButton",
        "textResourceBindings": {
          "title": "Sign"
        },
        "action": "sign",
        "buttonStyle": "primary"
      }
    ]
  }
}
```

### Define authorization rule that gives the user signing rights

To allow users to sign, a rule must be defined in `App/config/authorization/policy.xml` that grants users the rights to sign in the given process step.

Users who will sign need `read` and `sign` on the step. With `SigningActions`, only users with `write` see the **Send inn skjemaet** button after signing.

An example of an authorization rule granting these permissions for the _DAGL_ role on the process step with the ID _Task_2_ could look like this:

{{< code-title >}}
App/config/authorization/policy.xml
{{< /code-title >}}

```xml
<xacml:Rule RuleId="urn:altinn:example:ruleid:7" Effect="Permit">
    <xacml:Description>Rule that defines that user with role DAGL can read, write and sign for [ORG]/[APP] when it is in Task_2</xacml:Description>
    <xacml:Target>
        <xacml:AnyOf>
            <xacml:AllOf>
                <xacml:Match MatchId="urn:oasis:names:tc:xacml:3.0:function:string-equal-ignore-case">
                    <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">DAGL</xacml:AttributeValue>
                    <xacml:AttributeDesignator AttributeId="urn:altinn:rolecode" Category="urn:oasis:names:tc:xacml:1.0:subject-category:access-subject" DataType="http://www.w3.org/2001/XMLSchema#string" MustBePresent="false"/>
                </xacml:Match>
            </xacml:AllOf>
        </xacml:AnyOf>
        <xacml:AnyOf>
            <xacml:AllOf>
                <xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
                    <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">[ORG]</xacml:AttributeValue>
                    <xacml:AttributeDesignator AttributeId="urn:altinn:org" Category="urn:oasis:names:tc:xacml:3.0:attribute-category:resource" DataType="http://www.w3.org/2001/XMLSchema#string" MustBePresent="false"/>
                </xacml:Match>
                <xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
                    <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">[APP]</xacml:AttributeValue>
                    <xacml:AttributeDesignator AttributeId="urn:altinn:app" Category="urn:oasis:names:tc:xacml:3.0:attribute-category:resource" DataType="http://www.w3.org/2001/XMLSchema#string" MustBePresent="false"/>
                </xacml:Match>
                <xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
                    <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">Task_2</xacml:AttributeValue>
                    <xacml:AttributeDesignator AttributeId="urn:altinn:task" Category="urn:oasis:names:tc:xacml:3.0:attribute-category:resource" DataType="http://www.w3.org/2001/XMLSchema#string" MustBePresent="false"/>
                </xacml:Match>
            </xacml:AllOf>
        </xacml:AnyOf>
        <xacml:AnyOf>
            <xacml:AllOf>
                <xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
                    <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">read</xacml:AttributeValue>
                    <xacml:AttributeDesignator AttributeId="urn:oasis:names:tc:xacml:1.0:action:action-id" Category="urn:oasis:names:tc:xacml:3.0:attribute-category:action" DataType="http://www.w3.org/2001/XMLSchema#string" MustBePresent="false"/>
                </xacml:Match>
            </xacml:AllOf>
            <xacml:AllOf>
                <xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
                    <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">write</xacml:AttributeValue>
                    <xacml:AttributeDesignator AttributeId="urn:oasis:names:tc:xacml:1.0:action:action-id" Category="urn:oasis:names:tc:xacml:3.0:attribute-category:action" DataType="http://www.w3.org/2001/XMLSchema#string" MustBePresent="false"/>
                </xacml:Match>
            </xacml:AllOf>
            <xacml:AllOf>
                <xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
                    <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">sign</xacml:AttributeValue>
                    <xacml:AttributeDesignator AttributeId="urn:oasis:names:tc:xacml:1.0:action:action-id" Category="urn:oasis:names:tc:xacml:3.0:attribute-category:action" DataType="http://www.w3.org/2001/XMLSchema#string" MustBePresent="false"/>
                </xacml:Match>
            </xacml:AllOf>
        </xacml:AnyOf>
    </xacml:Target>
</xacml:Rule>
```

### Give the service owner access to the signatures

Grant the action `signature-access` to the service owner, and only to the service owner, in `App/config/authorization/policy.xml`. It is the action the data types for signatures and signee states require to read and to write.

{{% insert "content/altinn-studio/v9/develop-a-service/process/signing/how-to/runtime-delegated-signing/backend-manual/add-process-task-code-04.en.md" %}}

### Configure unique signatures

If an application has multiple signing steps it is possible to ensure that one person cannot sign both steps even if they have the necessary roles.

Example if two members of the board should sign, but the same person cannot perform both signing steps.

Unique signatures work together with `actionRequiredToRead` on the signature data types from version [[FIX BEFORE MERGE: first version of Altinn.App after 9.0.0-preview.17, with the fix from altinn-studio#22200]] of the app.

To configure this we need to add the first signature dataobject to the list in `<altinn:uniqueFromSignaturesInDataTypes>` for signing task two

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:task id="Task_2" name="Signing">
    <bpmn:incoming>Flow_1enq1lu</bpmn:incoming>
    <bpmn:outgoing>Flow_0ybpfuh</bpmn:outgoing>
    <bpmn:extensionElements>
        <altinn:taskExtension>
            <altinn:taskType>signing</altinn:taskType>
            <altinn:actions>
                <altinn:action>sign</altinn:action>
            </altinn:actions>
            <altinn:signatureConfig>
                <altinn:dataTypesToSign>
                    <altinn:dataType>Model</altinn:dataType>
                </altinn:dataTypesToSign>
                <altinn:signatureDataType>signature</altinn:signatureDataType>
                <altinn:runDefaultValidator>true</altinn:runDefaultValidator>
            </altinn:signatureConfig>
        </altinn:taskExtension>
    </bpmn:extensionElements>
</bpmn:task>
<bpmn:task id="Task_3" name="Second Signing">
    <bpmn:incoming>Flow_1enadsf</bpmn:incoming>
    <bpmn:outgoing>Flow_0yadsfh</bpmn:outgoing>
    <bpmn:extensionElements>
        <altinn:taskExtension>
            <altinn:taskType>signing</altinn:taskType>
            <altinn:actions>
                <altinn:action>sign</altinn:action>
            </altinn:actions>
            <altinn:signatureConfig>
                <altinn:dataTypesToSign>
                    <altinn:dataType>Model</altinn:dataType>
                </altinn:dataTypesToSign>
                <altinn:signatureDataType>signature2</altinn:signatureDataType>
                <altinn:uniqueFromSignaturesInDataTypes>
                    <altinn:dataType>signature</altinn:dataType>
                </altinn:uniqueFromSignaturesInDataTypes>
                <altinn:runDefaultValidator>true</altinn:runDefaultValidator>
            </altinn:signatureConfig>
        </altinn:taskExtension>
    </bpmn:extensionElements>
</bpmn:task>
```

In the example the signing object for Task_2 is stored in the dataType signature, and in signature2 for Task_3. 

You need the data type `signature2` in `App/config/applicationmetadata.json` as well as `signature`, with the same settings:

{{< code-title >}}
App/config/applicationmetadata.json
{{< /code-title >}}

```json
{
  "id": "signature2",
  "allowedContentTypes": [
    "application/json"
  ],
  "allowedContributors": ["app:owned"],
  "actionRequiredToRead": "signature-access",
  "actionRequiredToWrite": "signature-access",
  "taskIds": ["Task_3"],
  "maxSize": 25,
  "maxCount": 1,
  "minCount": 1
}
```

In addition Task_3s `<altinn:signatureConfig>` has defined that it should be unique from all signature objects stored in dataType `signature`.

{{< code-title >}}
App/config/process/process.bpmn
{{< /code-title >}}

```xml
<altinn:uniqueFromSignaturesInDataTypes>
    <altinn:dataType>signature</altinn:dataType>
</altinn:uniqueFromSignaturesInDataTypes>
```

### Enable the signer to decline signing

If it should be possible to decline signing and, for example send the instance back to the previous step, this can be done by adding a `reject` action to this process step.

You also add the action to the authorization rule. If the layout uses `SigningActions`, the component shows the **Avbryt signering** button to users who have `reject`. If you do not use `SigningActions`, you must add an `ActionButton` with `"action": "reject"`.

See [Controlling process flow](/nb/altinn-studio/v9/develop-a-service/reference/configuration/process/flowcontrol/) (in Norwegian) for more information.


### Signing object stored when user signs

Once the user performs the sign action a signature object will be stored as dataType signature. The signature object will look something like this:

```json
{
    "id": "ab5b8d43-64a5-482d-bfab-99e5ae6b2f55",
    "instanceGuid": "5267dc93-aa7d-4af9-934b-b0cf5b97d86e",
    "signedTime": "2023-06-16T12:16:36.6250698Z",
    "signeeInfo": {
        "userId": "1337",
        "personNumber": "01039012345",
        "organisationNumber": null
    },
    "dataElementSignatures": [
        {
            "dataElementId": "c71177df-e74d-44a2-976c-0443c98756ba",
            "sha256Hash": "cee2a288ccc273e85f9bdbbc2de52b02d0f0caac80a62e0352bd72689b283286",
            "signed": true
        }
    ]
}
```

If multiple dataElements are signed they will be added to the `dataElementSignatures` list.

The field `sha256Hash` contains a hexadecimal encoded SHA256 hash generated from the data stored in Altinn at the time of signing.
The `signeeInfo` object holds the information about who performed the signing.

### Verifying the SHA256 hash
The hash value, also referred to as a `digest`, is the output from the SHA256 hashing method. In the example above, the digest has been produced from a file belonging to a specific data element. In other words: the fingerprint of the file the user has signed.

To verify the signature, an independent SHA256 hash of the same file should be produced and then compared to the stored value. If the two values are identical, the file remains unchanged and the signature is valid.

Additional information regarding Altinn's implementation of the SHA256 hashing algorithm and digest can be found on [Github](https://github.com/Altinn/altinn-storage/blob/afa8f921231afc485c17b8f4226f6d8e2333b3dd/src/Storage/Services/DataService.cs#L57). In essence, the digest is a SHA256 hash of the file in question, formatted as a lowercase hexadecimal string without delimiters. 
