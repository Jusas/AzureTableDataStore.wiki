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

Inserts a new entity into table storage (and blobs to blob storage).
Usage is very simple:

```CS

public class MyEntityType
{
    [TableRowKey]
    public string Id { get; set; }

    [TablePartitionKey]
    public string Group { get; set; }

    public string Text { get; set; }
}


var myEntity = new MyEntityType() 
{
    Id = "test1",
    Group = "test",
    Text = "abcdef"
};

await store.InsertAsync(BatchingMode.None, myEntity);
```

Now let's say we have 150 entities we need to insert. Now batching starts to become useful:

```CS
var myEntities = Enumerable.Range(0,150).Select(x => new MyEntityType() 
{
    Id = $"test{x}",
    Group = "test",
    Text = "abcdef"
}).ToArray();

await store.InsertAsync(BatchingMode.Strong, myEntities);
```

What happens here is that the Strong batching mode combines these entities into batches of max 100 entities and there's only one API call made per batch (makes a total of 2 batches) so this is significantly faster than making 150 API calls to table storage.

Let's say our entity has a `LargeBlob` property in it, meaning that each entity's blob will need to be uploaded as well:


```CS
public class MyEntityType
{
    [TableRowKey]
    public string Id { get; set; }

    [TablePartitionKey]
    public string Group { get; set; }

    public string Text { get; set; }

    public LargeBlob ImageFile { get; set; }
}

var myEntities = Enumerable.Range(0, 150).Select(x => new MyEntityType() 
{
    Id = $"test{x}",
    Group = "test",
    Text = "abcdef",
    ImageFile = new LargeBlob("default.png", new FileStream("files/default.png", ...), "image/png")
}).ToArray();

// We must use loose batching if we want to use any batching here.
await store.InsertAsync(BatchingMode.Loose, myEntities);
```

So here we will perform the table insert operations as batched operations, again 2 table API calls will be made but we will also have to make 150 blob storage API calls - one per entity per LargeBlob. Internally each table API call is followed by the related blob API calls and the blob calls will only be made if the parent table operation succeeds. It may also be that some of the blob operations fail for some reason and you'll need to figure out what to do in those cases. But for now, let's just assume everything went ok.

# Replacing entities

So let's assume we have the previous 150 entities with blobs in the storage. Now we want to replace a few of those.

```CS
Task InsertOrReplaceAsync(BatchingMode batchingMode, params TData[] entities);
```

As the name implies we may insert or replace entities with this method. Contrary to the InsertAsync method, this one allows replacing existing entities. Replacing really works just like insert. It's worth noting that when you replace an entity, `LargeBlob` blobs will also get replaced. If you set a `LargeBlob` property to null, it effectively deletes the existing blob.

Again, when working with `LargeBlob` properties we have the options of `BatchingMode.None` or `BatchingMode.Loose`.

```CS
var myEntities = Enumerable.Range(0, 10).Select(x => new MyEntityType() 
{
    Id = $"test{x}",
    Group = "test",
    Text = $"value {x}",
    ImageFile = new LargeBlob($"entity.png", new FileStream($"files/entity{x}.png", ...), "image/png")
}).ToArray();

await store.InsertOrReplaceAsync(BatchingMode.Loose, myEntities);
```

# Merging (updating) entities

Entities can be updated either in full, or you can select only some properties to be updated. We can also use ETags to ensure we're updating the current version (optimistic concurrency). There are two overloads, one that takes the plain `TData` type entities and one that takes `DataStoreEntity<TData>` type entities. This DataStoreEntity wrapper class contains the `ETag` and `Timestamp` properties and that overload is to be used when you want to target specific ETags. Likewise the GetWithMetadataAsync, FindWithMetadataAsync, ListWithMetadataAsync and EnumerateWithMetadataAsync methods return entities wrapped into the `DataStoreEntity<TData>` class.

```CS
Task MergeAsync(BatchingMode batchingMode, Expression<Func<TData, object>> selectMergedPropertiesExpression, 
    LargeBlobNullBehavior largeBlobNullBehavior = LargeBlobNullBehavior.IgnoreProperty,
    params TData[] entities);

Task MergeAsync(BatchingMode batchingMode, Expression<Func<TData, object>> selectMergedPropertiesExpression, 
    LargeBlobNullBehavior largeBlobNullBehavior = LargeBlobNullBehavior.IgnoreProperty,
    params DataStoreEntity<TData>[] entities);
```

So to update the Text and ImageFile properties of some entities, using optimistic concurrency, we'd do:

```CS
// Returns IList<DataStoreEntity<MyEntityType>>
var existingEntities = await store.FindWithMetadataAsync(x => x.Id == "test1" || x.Id == "test2");

existingEntities[0].Value.Text = "updated";
existingEntities[0].Value.ImageFile = new LargeBlob("updated.png", new FileStream(...), "image/png");
existingEntities[1].Value.Text = "updated";
existingEntities[1].Value.ImageFile = null;

await store.MergeAsync(BatchingMode.Loose, entity => new { entity.Text, entity.ImageFile }, 
    LargeBlobNullBehavior.DeleteBlob /* one blob will get deleted */, existingEntities);
```

So in the above example we updated the Text and ImageFile properties of two entities and effectively deleted the blob of one entity since we set the property to null and called the MergeAsync method with `LargeBlobNullBehavior.DeleteBlob` behavior (if we had used the `LargeBlobNullBehavior.IgnoreProperty` behavior the null value would have been ignored). We also used the ETags (transparently) to make sure that we applied this update to the specific versions of the entities, i.e. if the entities had been updated in the meanwhile, this operation would fail.

# Retrieving entities

To get a single (or the first returned) entity that matches the query, use the GetAsync/GetWithMetadataAsync methods:

```CS
Task<TData> GetAsync(Expression<Func<TData, bool>> queryExpression, 
    Expression<Func<TData, object>> selectExpression = null);
Task<TData> GetAsync(Expression<Func<TData, DateTimeOffset, bool>> queryExpression, 
    Expression<Func<TData, object>> selectExpression = null);

Task<DataStoreEntity<TData>> GetWithMetadataAsync(Expression<Func<TData, bool>> queryExpression, 
    Expression<Func<TData, object>> selectExpression = null);
Task<DataStoreEntity<TData>> GetWithMetadataAsync(Expression<Func<TData, DateTimeOffset, bool>> queryExpression, 
    Expression<Func<TData, object>> selectExpression = null);
```

Examples:

```CS
// Get a single entity.
var test1 = await store.GetAsync(x => x.Id == "test1");

// Get a single entity with Timestamp and ETag.
var test1WithMetadata = await store.GetWithMetadataAsync(x => x.Id == "test1");

// Get a single entity whose Group is "test" and Timestamp is older than 2019-01-01
var someOldEntity = await store.GetAsync((x, timestamp) => x.Group == "test" && timestamp < DateTimeOffset.Parse("2019-01-01T00:00:00.000Z"));

// Get a single entity, but retrieve only the selected properties (Text).
var test2 = await store.GetAsync(x => x.Id == "test2", x => new { x.Text });
```

To find all (or a limited set of) matching entities, use the FindAsync and FindWithMetadataAsync methods:

```CS
Task<IList<TData>> FindAsync(Expression<Func<TData, bool>> queryExpression, 
    Expression<Func<TData, object>> selectExpression = null, int? limit = null);
Task<IList<TData>> FindAsync(Expression<Func<TData, DateTimeOffset, bool>> queryExpression, 
    Expression<Func<TData, object>> selectExpression = null, int? limit = null);

Task<IList<DataStoreEntity<TData>>> FindWithMetadataAsync(Expression<Func<TData, bool>> queryExpression, 
    Expression<Func<TData, object>> selectExpression = null, int? limit = null);
Task<IList<DataStoreEntity<TData>>> FindWithMetadataAsync(Expression<Func<TData, DateTimeOffset, bool>> queryExpression, 
    Expression<Func<TData, object>> selectExpression = null, int? limit = null);
```

Examples:

```CS
// Get 20 first entities with Group (PartitionKey) "test".
var test20 = await store.FindAsync(x => x.Group == "test", null, 20);

// Get all "old" entities, retrieve only the Text property, with ETags and Timestamps.
var oldTime = new DateTimeOffset(2019, 1, 1, 0, 0, 0, TimeSpan.Zero);
var oldOnes = await store.FindWithMetadataAsync((x, timestamp) => x.Group == "test" && timestamp < oldTime, 
    x => new { x.Text });
```

