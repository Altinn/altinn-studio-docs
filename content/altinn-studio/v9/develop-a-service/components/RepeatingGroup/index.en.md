---
draft: true
title: RepeatingGroup
---

## Validation messages in rows

A row with visible validation messages has a separate icon beside its actions. The icon shows the highest severity in the row: error, warning, information, then success. A success icon requires an explicit success message. A row without visible messages has no icon.

Select the icon to read all visible messages for the row, including messages from nested groups and fields edited directly in the table. Select a field name in the message list to open the relevant row and focus the field. The messages also remain beside the fields. Errors remain in the page's error summary.

Validation does not replace the edit button's text or pencil icon. The button keeps the text configured through `textResourceBindings.editButtonOpen` and `editButtonClose`, or the default text when no override is configured. This is the standard behaviour in v9 and requires no configuration flag.

## Properties

{{< component-props "RepeatingGroup" >}}
