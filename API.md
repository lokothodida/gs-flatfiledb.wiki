# Public methods
## Database methods
These methods allow you to scaffold your database.

### `__construct(string $db_name, bool $query_cache = false): FlatFileDB`
Instantiate database, with the directory name relative to `data/other`). If you want to be able to manage your database from the Database Manager UI in the administration panel, prefix your database name with `flatfile_db/`. Note: this does not initialize/create the database (`init` must be called; see below).

```php
$db = new FlatFileDB('your-blog'); // database is in /data/other/your-blog
```

### `exists(): bool`
Checks if the database exists

```php
if ($db->exists()) {
  // Do your query...
}
```

### `init(int $mode = 0755, $perms = 'Deny from all'): bool`
Initializes the database's flatfile directory with a folder whose permissions are set by `$mode` and whose htaccess rights are given by `$perms`.

```php
if (!$db->exists()) {
  $db->init();

  // ...
}
```

### `rename(string $new_name): bool`
Rename the database.

```php
$rename = $db->rename('a-different-blog');
```

### `drop(bool $force = false): bool`
Drop/delete an entire database. By default, if there are records this will fail. Set `$force` to true to purge existing records first.

```php
// Purge all records and remove database
$drop = $db->drop(true);
```

## Field methods
These methods allow you to define fields for your database. This isn't strictly necessary for interacting with your records: these simply allow you to use the Database Manager's UI to edit records from the administration panel.

### `alter(array|object $fields): bool`
Sets the field information. `$fields` should be `key=>value` mappings where the `key` is the field's name and the `value` is an `array` that dictates the field's properties. For full information on the field properties, go to [Field Properties](#).

```php
$db->alter(array(
  'title'   => array('type' => 'text'),
  'content' => array('type' => 'textarea'),
  'pubdate' => array('type' => 'date'),
));
```

### `fields(): object` 
Returns the field information.

```php
$fields = $db->fields();

foreach ($fields as $name => $field) {
  echo 'Field ' . $name . ' is has the type ' . $field->type;
}
```

## Record methods
These methods allow you to interact with the records in your database. The following record IDs are reserved:

* `_table`
* `_fields`
* `_records`
* `_routes`
* `_cache`
* `_index`
* `_meta`
* `_manifest`

### `exists(string $id): bool`
Checks if a record with a given ID exists

```php
$exists = $db->exists('my-first-entry');
```

### `create(string $id, array|object $data): bool`
Create a new record in the database

```php
$create = $db->create('my-first-entry', array(
  'title'   => 'My first entry',
  'content' => 'Lorem ipsum',
  'pubdate' => strftime('%c', time()),
));
```

### `update(string $id, array|object $data): bool`
Update an existing record in the database

```php
$update = $db->update('my-first-entry', array(
  'title'   => 'My first entry [updated]',
  'content' => 'Welcome to my blog!',
  'pubdate' => strftime('%c', time()),
));
```

### `rename(string $old_id, string $new_id): bool`
Rename an existing record.

```php
$rename = $db->rename('my-first-entry', 'my-first-entry-updated');
```

### `get(string $id): object`
Get an existing record. Object returned has an `_id` property which is simply `$id`.

```php
$entry = $db->get('my-first-entry');

echo '<h1>' . $entry->title . '</h1>';
echo '<p>' . $entry->content . '</p>';
```

### `delete(string $id): bool`
Delete an existing record in the database

```php
$delete = $db->delete('my-first-entry');
```

### `query(array $params = array()): array`
Simple querying for records in the database. Records whose `id` is prefixed with `_` are excluded from the query.

`$params` has the following options:

* `where: function (optional)` - function to filter results
* `orderby: function (optional)` - function to sort results
* `limit: int (optional)` - limit the number of results returned (applied after sorting)
* `offset: int (optional)` - skip the first `offset` entries
* `_id: function (optional)` - function to filter results with a matched `id` before loading their data into memory

Array returned has the following properties:

* `results: array` - query results
* `total: int` - total # of results

```php
// Suppose that we are querying the blog for entries published in the last 24 hours
$yesterday = time() - (1000 * 60 * 60 * 24);

$entries = $db->query(array(
  // Select entries published more than 24 hours ago
  'where' => function($entry) use ($yesterday) {
    return strtotime($entry->pubdate) > $yesterday;
  },

  // Order by publish date (latest first)
  'orderby' => function($e1, $e2) {
    return strtotime($e2->pubdate) - strtotime($e2->pubdate);
  },

  // Stop after finding 10 entries
  'limit' => 10,

  // Skip the first 5 entries
  'offset' => 5,

  // Auto-filter entries whose id starts with "test"
  '_id' => function($entry_id) {
    return strpos('test', $entry_id) !== 0;
  },
));

foreach ($entries['results'] as $entry) {
  // ...
}
```