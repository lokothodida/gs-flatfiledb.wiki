# Public methods
## Database methods
These methods allow you to scaffold your database.

### `FlatFileDB::__construct($db_name): FlatFileDB`
Instantiate database, with the directory name relative to `data/other`). If you want to be able to manage your database from the Database Manager UI in the administration panel, prefix your database name with `flatfile_db/`.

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

## `drop(bool $force = false): bool`
Drop/delete an entire database. By default, if there are records this will fail. Set `$force` to true to purge existing records first.

```php
// Purge all records and remove database
$drop = $db->drop(true);
```

# Record methods
These methods allow you to interact with the records in your database.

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
  'pubdate' => time(),
));
```

### `update(string $id, array|object $data): bool`
Update an existing record in the database

```php
$update = $db->update('my-first-entry', array(
  'title'   => 'My first entry [updated]',
  'content' => 'Welcome to my blog!',
  'pubdate' => time(),
));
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
Simple querying for records in the database. Records whose `id` is prefixed with `_` are excluded from the query. Array returned has the following properties:

* `results: array` - query results
* `total: int` - total # of results

```php
$entries = $db->query(array(
  // Select entries published more than 24 hours ago
  'where' => function($entry) {
    $yesterday = time() - (1000 * 60 * 60 * 24);
    return $entry->pubdate > $yesterday;
  },

  // Order by publish date
  'orderby' => function($e1, $e2) {
    return $e1->pubdate - $e2->pubdate;
  },

  // Show at most 10 entries
  'limit' => 10,

  // Skip the first 5 entries
  'offset' => 5,

  // Auto-filter entries whose id starts with "test"
  // (check is done before the $entry data is loaded into memory)
  '_id' => function($entry_id) {
    return strpos('test', $entry_id) !== 0;
  },
));

foreach ($entries['results'] as $entry) {
  // ...
}
```