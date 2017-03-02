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
These hooks allow you to change database-specific pages of the admin panel. These are particularly helpful for implementing your own database-specific custom fields (e.g. setting a plain field type and then enhancing it with JavaScript).

## `flatfile-db-admin-view-$dbname`
## `flatfile-db-admin-create-record-$dbname`
## `flatfile-db-admin-update-record-$dbname`
## `flatfile-db-admin-delete-$dbname`
## `flatfile-db-admin-fields-$dbname`


# Filters
## `flatfile-db-all`
The array of available databases. Use this to filter the list down (e.g. prevent some databases from showing in the admin panel)

## `flatfile-db-admin-permissions-$dbname`
An object of pages that the current user is allowed to access. Use this to restrict the available pages for a user.

### Options
* `view: bool` - View database
* `fields: bool` - View/update fields
* `create: bool` - Create record
* `update: bool` - Update record
* `delete: bool` - Delete record

```php
// Only allow user to view and create the blog entries 
add_action('flatfile-db-admin-permissions-blog', function($permissions) {
  $permissions->view   = true;
  $permissions->fields = false;
  $permissions->create = true;
  $permissions->update = false;
  $permissions->delete = false;

  return $permissions;
});
```