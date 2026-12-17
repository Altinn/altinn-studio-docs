---
draft: true
title: PDF
linktitle: PDF
description: How to set up PDF generation as a service task
tags: [altinn-apps, process, bpmn, task, service task, pdf, systemoppgave]
weight: 20
---

## Overview

The app generates PDFs through a **service task** that you add as a step in the process. The task defines which content the PDF should contain and where in the process it is generated.

The PDF task takes its content from one of two places:

- If the task's UI folder sets `pdfLayoutName` in `Settings.json`, the PDF is that page. The app then ignores `autoPdfTaskIds`.
- Otherwise, the app generates the PDF automatically from the tasks you list in `autoPdfTaskIds`. It skips blank entries, tasks without a UI folder of their own and the PDF task itself.

The pages in `pages.order` are never part of the PDF. They are waiting pages the user sees while the task runs.

The build checks the setup:

- If the task has no `pdfLayoutName`, and `autoPdfTaskIds` is missing or lists only blank entries, the build fails with [ALTINNAPP1000]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1000" >}}).
- If `pdfLayoutName` names a page that does not exist in the task's UI folder, the build fails with [ALTINNAPP1026]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1026" >}}).
- If `autoPdfTaskIds` lists an entry that adds nothing to the PDF, the build reports the warning [ALTINNAPP1002]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP1002" >}}). That applies to the PDF task itself, tasks without a UI folder of their own, and blank entries next to other entries.

The app also checks for the two errors when it starts, and does not start with such a PDF task.

To generate PDFs of subforms, there is a separate service task. See [PDF generation for subforms](/nb/altinn-studio/v9/develop-a-service/look-and-feel/subform/subform-pdf/) (documentation available in Norwegian only).

{{% notice info %}}
Images in this guide show Norwegian GUI elements, as Altinn Studio Designer is only available in Norwegian.
{{% /notice %}}

## The app creates the PDF as the service owner

The app creates the PDF with the service owner's rights, not with those of the user who submitted. The PDF shows what the service owner can see, and everyone who can read the instance's PDFs sees the same. This holds also when the PDF task runs right after the user submits.

For most forms, the PDF matches what the user saw. Three things can still change its content:

- **Data that needs its own action to read.** When a data type has `actionRequiredToRead`, only those with that action see the data in the form. Data from the data models the PDF's pages bind to comes with anyway, whether `App/config/authorization/policy.xml` gives the org that action or not. Subform entries that a `Subform` component or a summary shows, and attachments, come with only when `policy.xml` gives the org the action. Otherwise the PDF lacks them or the PDF task fails. Everyone who can read the instance's PDFs sees what the PDF shows. Leave the data out of the PDF, or give `ref-data-as-pdf` the same `actionRequiredToRead` in `applicationmetadata.json`. That action then applies to every PDF on the instance, from all `pdf` and `subformPdf` tasks: everyone without it, the user who submitted included, can no longer read them. When the PDF shows data from data types that need different actions, leave some of it out, since `ref-data-as-pdf` can require only one action.
- **`authContext` in expressions.** In a PDF, `["authContext", ...]` answers for the service owner, not for the user. Base the content on the form data or the process instead.
- **Code that requires a logged-in user.** The app runs `ProcessDataRead` and options providers also when it creates the PDF. Code that requires a user, such as `UserHelper.GetUserContext`, then fails, and the PDF task fails with it. Check the caller first, also in the methods this code calls. The build warning looks only at the method itself.

When you preview a PDF task, the app creates the preview as the service owner, as it does with the PDF it stores. Choose the PDF task under **Forhåndsvis PDF** in the developer tools (`Ctrl + Shift + K`, or `Cmd + Shift + K` on Mac). If you are not allowed to read the instance's PDFs (`ref-data-as-pdf`), the preview is created with your own rights.

The preview of a form task, such as with `PDFPreviewButton`, and the form opened with `pdf=1`, are always created with the rights of the user who opens them. They can show content the stored PDF does not, and miss content or errors that come from the service owner's rights.

The build warns about each of these: [ALTINNAPP0802]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0802" >}}), [ALTINNAPP0803]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0803" >}}) and [ALTINNAPP0804]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0804" >}}).

## Setup

You can use the **Prosess** tab in Altinn Studio to add a PDF service task.

![Add PDF service task](add-pdf-step.png "Add PDF service task")

Drag and drop the PDF service task to where in the process you want to generate a PDF, often right after a data task.

Once you have placed the task, a configuration panel opens on the right side of the screen.
There you choose between two approaches: standard or custom PDF.

{{% expandlarge id="auto-generated-pdf" header="Standard PDF based on previous tasks" %}}

If you select this option, you specify which previous tasks should be included in the PDF. The content is based on the components in the selected tasks, displayed in summary mode.

![Example setup standard PDF](auto-pdf.png "Example setup standard PDF")

Altinn Studio inserts a service task into `process.bpmn`. The result may differ slightly from the example below.

{{< code-title >}}
  App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:serviceTask id="Pdf" name="PDF">
    <bpmn:extensionElements>
        <altinn:taskExtension>
            <altinn:taskType>pdf</altinn:taskType>
            <altinn:pdfConfig>
                <altinn:filenameTextResourceKey>pdfFileName</altinn:filenameTextResourceKey>
                <altinn:autoPdfTaskIds>
                    <altinn:taskId>Task_Utfylling1</altinn:taskId>
                </altinn:autoPdfTaskIds>
            </altinn:pdfConfig>
        </altinn:taskExtension>
    </bpmn:extensionElements>
    <bpmn:incoming>Flow_0er70tq</bpmn:incoming>
    <bpmn:outgoing>Flow_19ikt1z</bpmn:outgoing>
</bpmn:serviceTask>
```

{{% /expandlarge %}}

{{% expandlarge id="custom-pdf-layout" header="Custom PDF with custom content" %}}

If you select this option, you decide the content of the PDF yourself with a page of its own in the PDF service task's UI folder. The page is the one `pdfLayoutName` names.

You first provide a name for the PDF service task and then choose a data model as the default model. You can, for example, choose the model of one of the tasks included in the PDF.

![Example setup custom PDF](manual-pdf.png "Example setup custom PDF")

Altinn Studio inserts a service task into `process.bpmn` and creates the task's UI folder with an empty `PdfLayout.json`.

{{< code-title >}}
  App/config/process/process.bpmn
{{< /code-title >}}

```xml
<bpmn:serviceTask id="Pdf" name="PDF">
    <bpmn:extensionElements>
        <altinn:taskExtension>
        <altinn:taskType>pdf</altinn:taskType>
        <altinn:pdfConfig>
            <altinn:filenameTextResourceKey>pdfFileName</altinn:filenameTextResourceKey>
        </altinn:pdfConfig>
        </altinn:taskExtension>
    </bpmn:extensionElements>
    <bpmn:incoming>SequenceFlow_0c458hu</bpmn:incoming>
    <bpmn:outgoing>SequenceFlow_5assd2s</bpmn:outgoing>
</bpmn:serviceTask>
```

### Folder structure and files

The PDF service task needs its own UI folder holding the page that becomes the PDF. If you add the task in the **Prosess** tab, Altinn Studio creates the folder for you. You then only need to edit the content in `PdfLayout.json`.

The files and folder structure should look approximately like this:

```text
App/ui/
├── Task_Utfylling1/
│   ├── Settings.json
│   └── layouts/
│       └── ...
└── Pdf/
    ├── Settings.json
    └── layouts/
        └── PdfLayout.json
```

#### Settings.json

{{< code-title >}}
  App/ui/Pdf/Settings.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layoutSettings.schema.v1.json",
  "defaultDataType": "model",
  "pages": {
    "pdfLayoutName": "PdfLayout",
    "taskNavigation": [
      {
        "taskId": "Task_Utfylling1",
        "name": "Utfylling"
      },
      {
        "type": "receipt"
      }
    ],
    "order": []
  }
}
```

#### PdfLayout.json

In this file, you define the content of the PDF. You typically use the Summary2 component, either against individual components or against entire pages and process tasks.

{{< code-title >}}
  App/ui/Pdf/layouts/PdfLayout.json
{{< /code-title >}}

```json
{
  "$schema": "https://altinn.studio/designer/app-dist/{{< app-dist-version-v9 >}}/schemas/json/layout/layout.schema.v1.json",
  "data": {
    "layout": [
      {
        "id": "InstanceInformation",
        "type": "InstanceInformation"
      },
      {
        "id": "SummaryTaskUtfylling1",
        "type": "Summary2",
        "target": {
          "type": "layoutSet",
          "taskId": "Task_Utfylling1"
        }
      }
    ]
  }
}
```

#### Waiting page

Altinn Studio creates no waiting page. While the PDF is being generated, the user sees the ordinary loading view, and if generation fails, the app shows its own failure page with a **Prøv igjen** button. To show a page of your own while the task runs, add it to `pages.order`. It never becomes part of the PDF. See [What the user sees while a service task runs](/nb/altinn-studio/v9/develop-a-service/process/service-tasks/visning/) (documentation available in Norwegian only).

{{% /expandlarge %}}

## Filename

Including `<altinn:filenameTextResourceKey>` is optional. Here you specify a text resource key to use as the filename, with support for languages and variables. If you omit it, the PDF uses the application name as the filename.

{{< code-title >}}
App/config/texts/resource.{language}.json
{{< /code-title >}}

```json
{
  "id": "pdfFileName",
  "value": "My filename {0}",
  "variables": [
    {
      "key": "DataModelFieldName",
      "dataSource": "dataModel.model"
    }
  ]
}
```

{{<notice warning>}}
  When using standard PDF, you cannot use `dataModel.default`. You must use the actual ID of the data model, e.g. `dataModel.model`.
{{</notice>}}

## Testing

Fill out the form and proceed. When you reach the PDF service task in the workflow, the app generates the PDF and automatically proceeds to the next step in the process, for example the receipt.

## Troubleshooting

If you get an error message that the service task failed during PDF generation, you can open the form in the app and add the query parameter `pdf=1`. You will then see the pages the PDF shows, and any error messages. The page is created with your rights, not the service owner's, so content and errors that depend on who reads can differ. When the task succeeds, check the PDF it created on the instance.
