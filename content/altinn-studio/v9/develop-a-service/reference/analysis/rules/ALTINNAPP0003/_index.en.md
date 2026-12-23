---
draft: true
title: "ALTINNAPP0003: data model is not supported by the generated form data wrapper"
description: "A data model has a property the form data wrapper generator cannot read, so the app reads and writes it through reflection"
weight: 3
---

This diagnostic is reported when a data model named in `applicationmetadata.json` has a property
that the form data wrapper generator cannot read. At build time, the app libraries generate a form
data wrapper for each data model, which reads and writes the model's fields without reflection.
No wrapper is generated for this model, so the app reads and writes its data through reflection
instead. That works, but it is slower. The wrappers of the other data models are still generated.

The message names the model and the property. The cases reported are:

- a collection in a collection, such as `string[][]`, `List<int[]>` or `List<List<string>>`, or a
  multi-dimensional array, such as `int[,]` (`Multi-dimensional arrays, and arrays or lists in an
  array or a list, are not supported`). A list of `byte[]` is supported, and so are other arrays,
  such as `string[]`.
- a property with an `init` accessor, or a property with `[JsonInclude]` and a `get` or `set`
  accessor the generated code cannot reach, such as `private set`
  (`Properties with an init or non-public accessor are not supported`). Without `[JsonInclude]`,
  such a property is not form data, and the generator skips it.
- types nested more than 64 levels deep, as when a type contains itself
  (`Types nested more than 64 levels deep are not supported`)

Category `Metadata`, severity **warning**.

The warning is shown on the property. When the property is not in the app's own code, it is shown on
the data model in `applicationmetadata.json`.

Change the property so that the generator can read it: instead of a collection in a collection, use
an array or a list of objects that each hold an array or a list, and give the property a public `get`
and `set` accessor.

```csharp
// Reported: no form data wrapper is generated for the model
public string[][]? Groups { get; set; }

// Supported
public TagGroup[]? Groups { get; set; }

public class TagGroup
{
    public string[]? Tags { get; set; }
}
```

This changes the format of the data: each inner array becomes an object that holds it, in JSON and
in XML. Update the XSD and JSON schema, the layouts and anything else that reads the data, and
convert data that is already stored. When that is not worth it, keep the model as it is.

To keep reading a model through reflection on purpose, suppress the warning on the property:

```csharp
#pragma warning disable ALTINNAPP0003
public string[][]? Groups { get; set; }
#pragma warning restore ALTINNAPP0003
```
