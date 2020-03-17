### Database Interfaces

A database interface is where database queries are implemented and executed. Tsorm is designed to provide an abstract wrapper to hide boilerplate, but at some point you have to write queries. DatabaseInterfaces are where that happens. 

You should create a concrete DatabaseInterface for every entity class you create.

This wiki will focus on a MySQL database example and the `JavaSqlDBI` class, but any query language supporting [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operations is supported. 


The `DatabaseInterface` interface requires implementations of
 * Insert(entity) - create an row in the database, populate it from an entity and return an entity with the new primary key
 * Load(pk)       - load an row from the database (with specified primary key) and return a new entity instance
 * Update(entity) - update the row in the database for an existing entity ("save" the state of the entity)
 * Delete         - remove a row from the database*

Note that delete functionality is optional, but this must be by design.

Database Interfaces may also provide an implementation for `refreshRelations(entity)`. This enables one-to-many relation collections to be updated. 


### JavaSqlDBI

This class provides a wrapper around `DatabaseInterface` by caching a `DataSource` and a `getConnection` method. Subclass this if you want to write your own DatabaseInterfaces using SQL.