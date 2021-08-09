## Object's accessible & writable properties
When a Notion-API object is instantiated, it has these properties:

`current_database` == The current database ID. Null when unset

---

## Constructor
```php
new Notion($api_key = $REQUIRED, $database = null)
```
### Parameters
To instantiate a Notion-API object, an API-key is required, and optionally a database_id.
- `api_key`* = Your Notion integration's API key
- `database` = Database ID for `this` object

### Returns
A `Notion` object on success. Exception if missing API key. Does not check for if key is valid.

---

## get_database() - Get properties of a database
```php
get_database($id = $REQUIRED)
```
### Parameters
- `id`* = the database's ID to get its properties from. When `null` then `$this->current_database` object property will be used. If `$this->current_database` is also `null`, Exception is thrown

### Returns
[Database object](https://developers.notion.com/reference-link/database). [Payload Reference](https://developers.notion.com/reference/get-database)

---

## get_databases() - Retrieve an array of databases
```php
get_databases($start_cursor = null, $num_items = 100)
```
### Parameters
- `start_cursor` = a pointer to the next first item after `num_items`-th item
- `num_items`:int = number of items to retrieve. Defaults to `100` which is also the maximum

### Returns
JSON object containing all databases. [Payload Reference](https://developers.notion.com/reference/get-databases)

---

## get_pages() - Retrieve pages from database
```php
get_pages($id = $REQUIRED, $filter = null, $sorts = null, $start_cursor = null, $num_items = 100)
```
### Parameters
- `id`* = the database ID to retrieve. When `null` then `$this->current_database` object property will be used. If `$this->current_database` is also `null`, Exception is thrown
- `filter` = [an array of filter](https://developers.notion.com/reference/post-database-query#post-database-query-filter) to query to the database
- `sorts` = [an array of sorts](https://developers.notion.com/reference/post-database-query#post-database-query-sort) to query to the database
- `start_cursor` = a pointer to the next page after `num_items`-th item
- `num_items`:int = number of pages to retrieve from the database. Defaults to `100`

---

## get_block_children() - Retrieve the blocks from a page
```php
get_page_blocks($id = $REQUIRED, $filter = null, $sorts = null, $start_cursor = null, $num_items = 100)
```
### Parameters
- `id`* = the page ID to retrieve. When `null`, Exception is thrown
- `filter` = [an array of filter](https://developers.notion.com/reference/post-database-query#post-database-query-filter) to query to the database
- `sorts` = [an array of sorts](https://developers.notion.com/reference/post-database-query#post-database-query-sort) to query to the database
- `start_cursor` = a pointer to the next page after `num_items`-th item
- `num_items`:int = number of pages to retrieve from the database. Defaults to `100`

