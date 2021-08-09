## Download

Get to a tag in Releases, then simply raw download the `Notion.php` file

---

## Using

In the page intended to use the Notion API, include the `Notion.php` file.
```php
require_once path/to/dir/Notion.php;
```

Then instantiate a Notion-API object. An API-key is a **requirement** to pass through the constructor.
```php
$notion = new Notion($API_key);
```

---

## Get pages from a database

Refer to "Method Reference" page to see the methods this PHP object provides and their parameters, requirements, and return types