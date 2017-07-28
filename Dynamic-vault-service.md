## Description
Service provides opportunity to communicate between different adaptation attributes.

### IDynamicVault reference
Dynamic data vault service interface
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Query</td>
    <td>Query stored data from vault.
      <dl>
        <dt>key : object</dt>
        <dd>Data key.</dd>
        <dt>Out value : object</dt>
        <dd>Stores data value instance if exist.</dd>
        <dt>Returns : bool</dt>
        <dd>A return value indicates whether the data with specified key was stored.</dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Store</td>
    <td>Store data in the vault.
      <dl>
        <dt>key : object</dt>
        <dd>Data key.</dd>
        <dt>value : object</dt>
        <dd>Data value.</dd>
        <dt>Returns : object</dt>
        <dd>Data value for fluent interaction.</dd>
      </dl>
    </td>
  </tr>
</table>

## Requirements
* [PS.Build](https://www.nuget.org/packages/PS.Build/) nuget package reference

## Key
```csharp
typeof(PS.Build.Services.IDynamicVault)
```

## Example
Store random information in vault
```csharp
[Designer("PS.Build.Adaptation")]
public sealed class PreBuildAttribute : Attribute
{
    #region Members

    void PreBuild(IServiceProvider provider)
    {
        var vault = (IDynamicVault)provider.GetService(typeof(IDynamicVault));
        var value = vault.Store(typeof(Guid), Guid.Empty);
        
        Debug.WriteLine(string.Join(",", "Stored", value));
    }

    #endregion
}
```
Receive stored information from vault
```csharp
[Designer("PS.Build.Adaptation")]
public sealed class PostBuildAttribute : Attribute
{
    #region Members

    void PostBuild(IServiceProvider provider)
    {
        var vault = (IDynamicVault)provider.GetService(typeof(IDynamicVault));
        object value;
        if (vault.Query(typeof(Guid), out value)) Debug.WriteLine(string.Join(",", "Received", value));
        else Debug.WriteLine("Value not found");
    }

    #endregion
}
```