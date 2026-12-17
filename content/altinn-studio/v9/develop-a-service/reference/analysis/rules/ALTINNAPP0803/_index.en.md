---
draft: true
title: "ALTINNAPP0803: the PDF uses authContext"
description: "An authContext expression is on a page or in a component that the PDF shows"
weight: 83
---

The build reports this warning when an `authContext` expression is on a page or in a component that a PDF shows,
or in `hideAppNameInPdf` in the PDF task's `Settings.json` or in `ui/Settings.json`.

`["authContext", "<action>"]` answers whether the person viewing the form may perform the action. The app creates
PDFs as the service owner, so in a PDF the expression answers for the service owner, not for the user who moved the
process on. A component that only the user should see can be missing from the PDF, and a component for the service
owner can be included.

The preview of a form task is created for the user who opens it. There the expression answers for that user, so the
preview can differ from the PDF the app stores. When you preview the PDF task, the expression answers for the service
owner, if you are allowed to read the instance's PDFs.

The rule looks at the same pages and components as
[ALTINNAPP0802]({{< relref "/altinn-studio/v9/develop-a-service/reference/analysis/rules/ALTINNAPP0802" >}}), the
top-level subforms that the automatic PDF shows despite `excludeFromPdf` included.

Category `Authorization`, severity **warning**.

Base the content on the form data or the process instead, or leave the component out of the PDF with
`components.excludeFromPdf` in its UI folder.

In the automatic PDF, this does not work on a top-level `Subform` component: the PDF shows its entries anyway. Leave out
the component in the subform's own UI folder when the expression is there. When the expression is on the `Subform`
component itself, such as in `entryDisplayName` or `hidden`, change it there. Or create the PDF from a page with
`pdfLayoutName`, and leave out every table column that uses it.

See [The app creates the PDF as the service owner]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}#the-app-creates-the-pdf-as-the-service-owner).
