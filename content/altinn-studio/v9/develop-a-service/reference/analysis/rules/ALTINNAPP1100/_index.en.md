---
draft: true
title: "ALTINNAPP1100: ValidationIssue sets Field without DataElementId or RowIndexes without ComponentId"
description: "A validation issue lacks the property that says where its field or row is, and validation fails when the app runs"
weight: 200
---

This diagnostic is reported when C# code creates a `ValidationIssue` that sets `Field` without
`DataElementId`, or `RowIndexes` without `ComponentId`. The message names the property that is set
and the one that is missing.

Validation fails with status 500 when a validator returns such an issue:

- `Field` is a path in one of the instance's data elements, so the app must know which.
- `RowIndexes` are the rows of the component in `ComponentId`, so they mean nothing without it.

An issue with `ComponentId` and no `DataElementId` is allowed. The component is then in the layout
of the task.

Category `Validation`, severity **warning**.

Set the missing property:

```csharp
new ValidationIssue
{
    Severity = ValidationIssueSeverity.Error,
    Field = "Name",
    DataElementId = dataElement.Id,
    CustomTextKey = "validation.name",
};

new ValidationIssue
{
    Severity = ValidationIssueSeverity.Error,
    ComponentId = "nameInput",
    RowIndexes = [row],
    CustomTextKey = "validation.name",
};
```

The rule only checks the object initializer. When the code sets the property later on the same
variable in the same method, it is not reported. When the code sets it in a helper method or on a
copy, it is reported anyway, and you can ignore the warning.

In a file with an `IFormDataValidator` or `IDataElementValidator`, the rule does not report `Field`
without `DataElementId`. The app sets the data element these validators check on their issues.
`RowIndexes` without `ComponentId` is still reported there.

See [validation in C#](/nb/altinn-studio/v9/develop-a-service/data/validation/csharp/)
(documentation available in Norwegian only).
