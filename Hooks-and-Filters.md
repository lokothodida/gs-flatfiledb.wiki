# Hooks
# Global hooks
## `flatfile-db-admin-header`
Executes in the header of the admin panel

```php
add_action('flatfile-db-admin-header', function() {
  
});
```

## `flatfile-db-admin-footer`
Executes in the footer of the admin panel

# Database-specific hooks
These hooks allow you to change database-specific pages of the admin panel. These are particularly helpful for implementing your own database-specific custom fields (e.g. setting a plain text field type and then enhancing it with JavaScript).

## `flatfile-db-admin-header-view-$dbname`
Header of the View Database page.

## `flatfile-db-admin-footer-view-$dbname`
Footer of the View Database page.

## `flatfile-db-admin-header-create-record-$dbname`
Header of the Create Record page.

## `flatfile-db-admin-header-create-record-$dbname`
Footer of the Create Record page.

## `flatfile-db-admin-header-update-record-$dbname`
Header of the Update Record page.

## `flatfile-db-admin-footer-update-record-$dbname`
Footer of the Update Record page.

## `flatfile-db-admin-header-delete-$dbname`
Header of the Delete Record page.

## `flatfile-db-admin-footer-delete-$dbname`
Footer of the Delete Record page.

## `flatfile-db-admin-header-fields-$dbname`
Header of the Update Fields page.

## `flatfile-db-admin-footer-fields-$dbname`
Footer of the Update Fields page.

# Filters
## `flatfile-db-dbs`
The array of available databases. Use this to filter the list down (e.g. prevent some databases from showing in the admin panel)

```php
add_filter('flatfile-db-dbs', function($databases) {
  // Restrict users to only seeing the 'blog' and 'articles' databases
  return array_filter($databases, function($database) {
    return $database === 'blog' || $database === 'articles';
  };
});
```

## `flatfile-db-admin-permissions-$dbname`
An object of pages that the current user is allowed to access. Use this to restrict the available pages for a user.

### Options
* `view: bool` - View database
* `fields: bool` - View/update fields page
* `create: bool` - Create record page
* `update: bool` - Update record page
* `delete: bool` - Delete record page

```php
// Only allow user to view and create the blog entries 
add_filter('flatfile-db-admin-permissions-blog', function($permissions) {
  $permissions->view   = true;
  $permissions->fields = false;
  $permissions->create = true;
  $permissions->update = false;
  $permissions->delete = false;

  return $permissions;
});
```

## `flatfile-db-admin-record-$dbname`
Object data of a record when it is created/updated. Use this for custom validation, and return `false` for the save to fail.

```php
// Disallows blog titles being empty and sets slug to the title
add_filter('flatfile-db-admin-record-blog', function($entry) {
  if (empty(trim($entry->title))) {
    return false;
  }

  $entry->slug = clean_url($entry->title);

  return $entry;
});
```