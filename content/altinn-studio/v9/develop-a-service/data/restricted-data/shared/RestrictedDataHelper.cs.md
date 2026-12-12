---
headless: true
hidden: true
---

{{< code-title >}}
App/logic/RestrictedDataHelper.cs
{{< /code-title >}}

{{< highlight csharp "linenos=false, hl_lines=55 67 75" >}}
/// <summary>
/// Note: The logic in this service assumes a single data element of a given data type.
/// </summary>
public class RestrictedDataHelper(IDataClient dataClient)
{
  /// <summary>
  /// Retrieves an existing data element of the specified type or creates a new one if it doesn't exist.
  /// </summary>
  public async Task<(T data, DataElement element)> GetOrCreateData<T>(
    string dataTypeName,
    Instance instance
  )
    where T : class, new()
  {
    var dataElement = instance.Data.FirstOrDefault(x => x.DataType == dataTypeName);

    // Create a new data element
    if (dataElement is null)
    {
      var newData = new T();
      dataElement = await CreateDataElement(newData, dataTypeName, instance);

      // Track the newly created data element with the instance
      instance.Data.Add(dataElement);

      return (newData, dataElement);
    }

    // Data element already exists, retrieve it
    var existingData = await GetModelData<T>(dataElement, instance);

    return (existingData, dataElement);
  }

  /// <summary>
  /// Updates an existing data element of the specified type or creates a new one if it doesn't exist.
  /// </summary>
  public async Task<DataElement> UpdateOrCreateData<T>(T data, string dataTypeName, Instance instance)
    where T : class, new()
  {
    var dataElement = instance.Data.FirstOrDefault(x => x.DataType == dataTypeName);

    // Create a new data element
    if (dataElement is null)
    {
      dataElement = await CreateDataElement(data, dataTypeName, instance);

      // Track the newly created data element with the instance
      instance.Data.Add(dataElement);

      return dataElement;
    }

    // Data element already exists, update it
    return await dataClient.UpdateFormData(instance, data, dataElement, StorageAuthenticationMethod.ServiceOwner());
  }

  private Task<DataElement> CreateDataElement(
    object data,
    string dataTypeName,
    Instance instance
  ) =>
    dataClient.InsertFormData(
      instance,
      dataTypeName,
      data,
      StorageAuthenticationMethod.ServiceOwner()
    );

  private async Task<T> GetModelData<T>(DataElement dataElement, Instance instance)
    where T : class =>
    await dataClient.GetFormData(
      instance,
      dataElement,
      StorageAuthenticationMethod.ServiceOwner()
    ) as T
    ?? throw new InvalidCastException($"Data element {dataElement.Id} is not of type {typeof(T)}");
}
{{< /highlight >}}
