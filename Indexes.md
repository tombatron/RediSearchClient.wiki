# Indexes

## Creating an Index

Static class called `RediSearchClient.Indexes.RediSearchIndex` which contains two static factory methods...

### `OnHash()`

This method returns an instance of the `RediSearchClient.Indexes.RediSearchHashIndexBuilder` which is used to create a hash-based index specification command that can be sent to Redis.

### `OnJson()`

This method returns an instance of the `RediSearchClient.Indexes.RediSearchJsonIndexBuilder` which is used to create an JSON-based index specification command that can be sent to Redis.

### Index Builder Methods

#### `ForKeysWithPrefix(string prefix)`

This method allows for specifying a key pattern that will be used by RediSearch when building your index. By default RediSearch will consider all keys within the keyspace.

__Parameters__

- `prefix` [string]: A "glob-style" string describing the key prefixes that should be considered using index creation.

### Sending the Index to Redis

### Examples




## Updating an Index

## Deleting an Index

## Index Aliases