# Batching overview

Azure Table Storage supports batch operations (entity group transactions) for insert, replace and merge. They're very convenient when you're working on large sets of rows, as collecting entities to batches can reduce the amount of required table API calls significantly. There are however limitations with batching:

- Azure Table Storage natively supports up to 100 entities per batch, or 4 MB of payload. We can overcome these by splitting the set of entities into multiple batches.
- We cannot mix different operations within one batch. This is not a limitation of Azure Table Storage as it allows mixing insert, update and merge operations but the TableDataStore does not provide an interface that would allow collecting the different types of requests together.
- An entity can only exist once in a batch.
- Operations within a batch are processed atomically; that is, all operations in the change set either succeed or fail.

The full description of batches, or entity group transactions, can be found in the [MSFT docs](https://docs.microsoft.com/en-us/rest/api/storageservices/performing-entity-group-transactions).

Since the TableDataStore needs to support batching operations for more complex cases, it was decided to explicitly implement different batching modes that act as described.

# No batching

No batching, or `BatchingMode.None` executes all operations separately. Each table operation is followed by related blob operations, if there are any.