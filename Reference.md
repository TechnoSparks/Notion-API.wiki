## Object's accessible & writable properties
When a Notion-API object is instantiated, it has these properties:

`current_database` == The current database ID. Null when unset



## Constructor
```php
new Notion($api_key[, $database_id])
```
### Parameters
To instantiate a Notion-API object, an API-key is required, and optionally a database_id


### Returns
A `Notion` object



## get_databases() - Retrieve an array of databases
```php
get_databases()
```
### Parameters
No arguments


### Returns
An array of [databases](https://developers.notion.com/reference/get-databases)



## get_rows() - Retrieve "rows" from database
```php
get_rows($id = null, $filter = null, $sorts = null, $start_cursor = null, $num_rows = 100)
```
### Parameters
- `id` = the database ID to retrieve. Pass `null` then `current_database` object property will be used. If `current_database` is also null, Exception is thrown
- `filter` = [an array of filter](https://developers.notion.com/reference/post-database-query#post-database-query-filter) to query to the database
- `sorts` = [an array of sorts](https://developers.notion.com/reference/post-database-query#post-database-query-sort) to query to the database
- `start_cursor` = a pointer to the next first item (row) in the next page of the database
- `num_rows` = number of items to retrieve from the database. Defaults to `100`