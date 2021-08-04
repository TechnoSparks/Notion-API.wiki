In the page intended to use the Notion API, include the PHP file that contains the class first.
```php
require_once path/to/dir/Notion.php;
```

Then instantiate a Notion-API object. An API-key is a **requirement **to pass through the constructor.
```php
$notion = new Notion($API_key);
```

---
Refer to "Method Reference" page to see the methods this PHP object provides and their parameters, requirements, and return types