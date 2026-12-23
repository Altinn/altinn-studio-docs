---
draft: true
title: "ALTINNAPP0003: property is not supported by the generated form data wrapper"
description: "A data model has a property the form data wrapper generator cannot handle, so paths into it throw an exception"
weight: 3
---

This diagnostic is reported when a data model named in `applicationmetadata.json` has a property
that the form data wrapper generator cannot handle. At build time, the app libraries generate a form
data wrapper for each data model, which reads and writes the model's fields without reflection.
The model still gets its wrapper, but not for this property:

- Reading, setting or removing data at a path into the property throws `NotSupportedException`, for
  example when a layout, an expression or a validation uses it.
- Copies of the data keep the property's value. A multi-dimensional array, such as `int[,]`, is the
  exception: the copy goes through JSON, which cannot hold it, so copying the data throws
  `NotSupportedException` when the property has a value. The app copies the data on most requests.

Category `Metadata`, severity **warning**.

The message names the property, and says why the generator cannot handle it:

- a collection in a collection, such as `string[][]`, `List<int[]>` or `List<List<string>>`, or a
  multi-dimensional array, such as `int[,]` (`Multi-dimensional arrays, and arrays or lists in an
  array or a list, are not supported`). A list of `byte[]` is supported, and so are other arrays,
  such as `string[]`.
- a property with an `init` accessor (`Properties with an init accessor are not supported`)
- a property with `[JsonInclude]` and a `get` or `set` accessor the generated code cannot reach,
  such as `private set` (`Properties with a non-public accessor are not supported`). Without
  `[JsonInclude]`, such a property is not form data, and the generator skips it.
- a type that contains itself, or types nested more than 64 levels deep (`Types that contain
  themselves are not supported`, `Types nested more than 64 levels deep are not supported`)

The warning is shown on the property. When the property is not in the app's own code, it is shown on
the data model in `applicationmetadata.json`.

Change the property so that the generator can handle it: give it a public `get` and `set` accessor,
and instead of a collection in a collection, use an array or a list of objects that each hold an
array or a list.

```csharp
// Reported: paths into Groups throw NotSupportedException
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
convert data that is already stored. When that is not worth it, and nothing in the app reads or
writes the property through a path, keep the model as it is and suppress the warning on the
property. Suppressing it doesn't change the generated code, so a multi-dimensional array with a
value still makes copies fail, and needs to be changed:

```csharp
#pragma warning disable ALTINNAPP0003
public string[][]? Groups { get; set; }
#pragma warning restore ALTINNAPP0003
```
