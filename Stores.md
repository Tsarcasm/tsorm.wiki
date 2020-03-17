### Stores
A collection of Entities is called a Store. A store is equivalent to a database table.
Stores provide functionality to insert, read, update and delete entities. A given store can only persist one subclass of entity.


A store is an abstract collection of entities, subclasses of `Store` (e.g. `DatabaseStore`)
provide functionality specific to databases. Currently the only concrete store is a `SyncDatabaseStore`. However, you could write your own store that stores entities in
a csv file for example.


You should have a store instance for each type of entity you want to persist. 
On creation of a store, call `store.populate()`. This will load a store with entities from whatever source the store maps to, e.g. a database table.

When you instantiate an entity for the first time, pass it to `store.create(entity)` (for the appropriate store instance). This returns a copy of that entity with a new primary key. You should reference this entity in future by its PK. 

When you modify an entity, creating a new instance but keeping the PK the same, pass it to `store.save(entity)`. This persists the entity but does not modify it.

`store.get(pk)` will return the latest instance of an entity with a given PK. `getWhere(predicate)` will return the first entity matching a predicate.


You can obtain an immutable list of all entities in a store using `getAll()`, or `getAllWhere(predicate)` to match against a predicate.


### Database Stores 
Database stores map directly to a database table. This mapping is provided by a `DatabaseInterface` or **DBI**. 
Internally, they hold a HashMap for fast access of entities by their primary key. 
DatabaseStores cache an instance of all entities in a table. This is a tradeoff between memory usage and speed - calling `get()` **requires no database calls**. 


Calling `populate()` after store creation will load all entities from the database table. 

 