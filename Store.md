# Store
There's multiple stores. Each node can hold many stores. A store can be stored on many different
node. This is controlled by the replication factor. Each node will have a maximum of (maybe) 64mb.

## Content
A store contains mutliple range of data.

## Metadata
All store's metadata should be enough to be able locate any entry in the cluster.

## Transformation
Those transformations can be applied on a store
- `addRange(range)`
- `seal()`

## Seal
Sealing a store will seal all its ranges. A sealed store shouldn't accept new data.

# Range
A range contains a table name, a key interval and a timestamp interval. Those intervals don't
need to have an upper limit.

## Seal
Sealing a range should put the upper limits on the key interval and the timestamp interval. By
putting the upper limit as `currentTimestamp + maximumSkew` it shouldn't interfere with other
opertions.

Rather than sealing a range/store, we could merge and split stores like cockroach.
