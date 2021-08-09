## Object's accessible & writable properties
When a Notion-API object is instantiated, it has these properties:

`current_database` == The current database ID. Null when unset

---

## Constructor
```php
new Notion(api_key: $YOUR_API_KEY_HERE[, database: $DATABASE_ID])
```
### Parameters
To instantiate a Notion-API object, an API-key is required, and optionally a database_id.


### Returns
A `Notion` object on success. Exception if missing API key. Does not check for if key is validit.

---

## get_databases() - Retrieve an array of databases
```php
get_databases()
```
### Parameters
No arguments


### Returns
An array of [databases](https://developers.notion.com/reference/get-databases)

---

## get_pages() - Retrieve pages from database
```php
get_rows(id: $DATABASE_ID, filter: $FILTER_ARRAY, sorts: $SORTS_ARRAY, start_cursor: $START_CURSOR, num_pages: $NUM_OF_ROWS_TO_GET)
```
### Parameters
- `id` = the database ID to retrieve. When `null` then `current_database` object property will be used. If `$this->current_database` is also `null`, Exception is thrown
- `filter` = [an array of filter](https://developers.notion.com/reference/post-database-query#post-database-query-filter) to query to the database
- `sorts` = [an array of sorts](https://developers.notion.com/reference/post-database-query#post-database-query-sort) to query to the database
- `start_cursor` = a pointer to the next first item (row) in the next page of the database
- `num_pages` = number of items to retrieve from the database. Defaults to `100`