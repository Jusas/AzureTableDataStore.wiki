# Overview

This page is acts as a guide to all the operations the **TableDataStore** provides, a sort of tutorial that should cover pretty much everything.

# Constructors

There are two constructors for `TableDataStore<TData>`, one that takes connection strings and another that takes `StorageCredentials` and `StorageSharedKeyCredential`. You can also define whether you want automatic creation of storage table and blob container if they do not yet exist. You may also name the instance and define the RowKey and PartitionKey properties for the entity data model which is required when the data model properties are not explicitly marked with the `TableRowKey` and `TablePartitionKey` attributes.

Examples below:

```CS
var storageConnStr = "DefaultEndpointsProtocol=https;AccountName=...";
var tableName = "mytable";
var containerName "myblobs";

new TableDataStore<MyEntityType>(
    tableStorageConnectionString: storageConnStr, 
    blobStorageConnectionString: storageConnStr,
    tableName: tableName, 
    createTableIfNotExist: true, 
    blobContainerName: containerName,
    createContainerIfNotExist: true,
    storeName: "default",
    partitionKeyProperty: "UserGroup",
    rowKeyProperty: "UserId"
);

var tableCreds = new StorageCredentials("mytablestorage", "...");
var blobCreds = new StorageSharedKeyCredential("mytablestorage", "...");

new TableDataStore<MyEntityType>(
    tableStorageCredentials: tableCreds, 
    blobStorageCredentials: blobCreds,
    tableName: tableName, 
    createTableIfNotExist: true, 
    blobContainerName: containerName,
    createContainerIfNotExist: true,
    storeName: "default",
    partitionKeyProperty: "UserGroup",
    rowKeyProperty: "UserId"
);

```


# Dependency Injection

The TableDataStore implements the interfaces `ITableDataStore<TData>` and `INamedTableDataStore`.
Commonly instances are injected with DI, and this can be easily achieved. In your standard ASP.NET Core use case:

```CS
public void ConfigureServices(IServiceCollection services)
{
    var storageConnStr = "DefaultEndpointsProtocol=https;AccountName=...";
    var tableName = "mytable";
    var containerName "myblobs";

    services.AddTransient<ITableDataStore<MyEntityType>>(serviceProvider =>
        new TableDataStore<MyEntityType>(
            tableStorageConnectionString: storageConnStr, 
            tableName: tableName, 
            createTableIfNotExist: true, 
            blobContainerName: containerName,
            createContainerIfNotExist: true));
}
```

Now, let's say you have multiple instances of the same type that you want to inject, perhaps targeting another storage. To identify them you can use the store name:

```CS
services.AddTransient<ITableDataStore<MyEntityType>>(serviceProvider =>
        new TableDataStore<MyEntityType>(
            storeName: "store1",
            tableStorageConnectionString: storageConnStr, 
            tableName: tableName, 
            createTableIfNotExist: true, 
            blobContainerName: containerName,
            createContainerIfNotExist: true));

services.AddTransient<ITableDataStore<MyEntityType>>(serviceProvider =>
        new TableDataStore<MyEntityType>(
            storeName: "store2",
            tableStorageConnectionString: storageConnStr2, 
            tableName: tableName, 
            createTableIfNotExist: true, 
            blobContainerName: containerName,
            createContainerIfNotExist: true));
```

...and in the constructor where you want to use them, you'll need to inject the `IEnumerable<ITableDataStore<MyEntityType>>`. You can also leverage an extension method for choosing the named instance:

```CS
public class MyClass
{
    private ITableDataStore<MyEntityType> _tds;

    public MyClass(IEnumerable<ITableDataStore<MyEntityType>> tableDataStores)
    {
        _tds = tableDataStores.NamedInstance("store2");
    }
}
```

# Inserts

```CS
Task InsertAsync(BatchingMode batchingMode, params TData[] entities);
```

Inserts a new 