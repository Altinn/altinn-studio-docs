---
draft: true
title: "ALTINNAPP0802: the PDF shows data that needs an action to read"
description: "A PDF shows data from a data type with actionRequiredToRead, but the PDF data type does not require the same action"
weight: 82
---

The build reports this warning when a PDF shows data from a data type with `actionRequiredToRead`, and the PDF data
type `ref-data-as-pdf` does not require the same action.

The app creates PDFs as the service owner and stores them as `ref-data-as-pdf`. Everyone who can read that data type
sees the whole PDF. When a data type needs its own action to read, such as `sensitiveDataRead`, only those with that
action see the data in the form. When `App/config/authorization/policy.xml` gives the org that action, the PDF shows
the data to everyone who can read the instance's PDFs. Otherwise the app refuses the service owner the data, and the
PDF can lack it or the PDF task can fail.

The rule looks at what the PDF shows:

- the pages of the tasks in `autoPdfTaskIds`, or the page that `pdfLayoutName` names, and for a `subformPdf` service
  task the pages of its `subformUiFolder`, or the page its `pdfLayoutName` names. `pages.excludeFromPdf` leaves pages
  out of the automatic PDF. `components.excludeFromPdf` in a UI folder leaves its components out, with everything
  inside them, wherever the PDF shows them, summaries included. A page with `hidden: true` leaves out its components
  the same way.
- in the automatic PDF, every top-level subform in the tasks' UI folders, also when its page or the component is in
  `excludeFromPdf`, or it or its page is hidden
- what the `Summary2`, `Summary` and `Subform` components on those pages show, without what a `Summary2` hides with
  `overrides`, also in the subform entries it shows, and without the children a `Summary` leaves out with
  `excludedChildren`. A subform on the `pdfLayoutName` page, in a `Summary`, or with `display: table` in a `Summary2`,
  shows only its table columns.
- data model bindings, `dataModel` expressions, texts with `dataModel` variables, upload components and
  `AttachmentList`. An `AttachmentList` without `dataTypeIds` shows attachments of every attachment data type except
  PDFs, and with `include-all` the PDFs too.

A component or page that an expression hides counts, since the expression may show it.

Category `Authorization`, severity **warning**.

Leave the data out of the PDF, for example with `components.excludeFromPdf` in the UI folder that has the component,
or give `ref-data-as-pdf` the same `actionRequiredToRead` in `config/applicationmetadata.json`. That action then applies
to every PDF on the instance, from all `pdf` and `subformPdf` tasks: everyone without it, the user who submitted
included, can no longer read them. When the PDF shows data from data types that need different actions, leave some of
it out, since `ref-data-as-pdf` can require only one action.

In the automatic PDF, this does not work on a top-level `Subform` component: the PDF shows its entries anyway.
Leave out the components in the subform's own UI folder instead, change `entryDisplayName`, or create the PDF
from a page with `pdfLayoutName`.

See [The app creates the PDF as the service owner]({{< relref "/altinn-studio/v9/develop-a-service/process/pdf" >}}#the-app-creates-the-pdf-as-the-service-owner).
