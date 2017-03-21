# Hooks
## Global hooks
### `flatfile-db-admin-header`
Executes in the header of the admin panel. Use this to run code in the header (before the rest of the page loads).

### `flatfile-db-admin-footer`
Executes in the footer of the admin panel

### `flatfile-db-add-custom-field`
Registers a new (custom) field to be available in the **Fields** section of the admin panel.

```html+php
add_action('flatfile-db-add-custom-field', 'flatfile_db_add_custom_field', array(
  // Field name
  'my_field_name',

  // Function for rendering the field
  function($field) {
    // This example just renders a text field
    ?>
    <input type="text" name="<?php echo $field->name; ?>" value="<?php echo $field->value; ?>" />
    <?php
  }
));
```

## Database-specific hooks
These hooks allow you to change database-specific pages of the admin panel.

### `flatfile-db-admin-header-view-$dbname`
Header of the View Database page.

### `flatfile-db-admin-footer-view-$dbname`
Footer of the View Database page.

### `flatfile-db-admin-header-create-record-$dbname`
Header of the Create Record page.

### `flatfile-db-admin-header-create-record-$dbname`
Footer of the Create Record page.

### `flatfile-db-admin-header-update-record-$dbname`
Header of the Update Record page.

### `flatfile-db-admin-footer-update-record-$dbname`
Footer of the Update Record page.

### `flatfile-db-admin-header-delete-record-$dbname`
Header of the Delete Record page.

### `flatfile-db-admin-footer-delete-record-$dbname`
Footer of the Delete Record page.

### `flatfile-db-admin-header-fields-$dbname`
Header of the Update Fields page.

### `flatfile-db-admin-footer-fields-$dbname`
Footer of the Update Fields page.

# Filters
## Global filters
### `flatfile-db-admin-view`
The array of available databases. Use this to filter the list down (e.g. prevent some databases from showing in the admin panel)

```php
add_filter('flatfile-db-admin-view', function($databases) {
  // Restrict users to only seeing the 'blog' and 'articles' databases
  return array_filter($databases, function($database) {
    return $database === 'blog' || $database === 'articles';
  };
});
```

## Database-specific data filters
### `flatfile-db-admin-permissions-$dbname`
An object of pages that the current user is allowed to access. Use this to restrict the available pages for a user.

#### Options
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

### `flatfile-db-admin-create-record-$dbname`
Object data of a record when it is created. Use this for custom validation, and return `false` for the save to fail.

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

### `flatfile-db-admin-update-record-$dbname`
Object data of a record when it is updated. Same functionality as [`flatfile-db-admin-update-record-$dbname`](#flatfile-db-admin-update-record-$dbname).

## Page-specific filters
This filters allow you to modify text and data on specific pages of the admin panel.

### `flatfile-db-admin-view-page-$dbname`
Page data for viewing records in a database. Use this to modify the information on the page (e.g. custom page title, hiding records, etc...)

* `page_title: string` - Page Title
* `records: array` - The records in the database
* `nav: array` - Navigation. Use this to add/remove elements from the navigation menu. Each element has the properties:
  * `url: string` - Page URL
  * `title: string` - Link title
  * `target: string` - Anchor target
  * `classes: string` - Extra CSS classes for the anchor

```php
add_filter('flatfile-db-admin-view-page-blog', function($data) {
  $data->page_title = 'View Blog Entries';

  // The item to add to the menu
  $item = new StdClass();
  $item->url   = '//your/url/';
  $item->title = 'Your Label';

  // Add the item to the list
  $data->nav[] = $item;

  return $data;
});
```

### `flatfile-db-admin-fields-page-$dbname`
Fields page.

* `page_title: string` - Page Title
* `nav: array` - Navigation

```php
add_filter('flatfile-db-admin-fields-page-blog', function($data) {
  $data->page_title = 'Modify blog fields';

  return $data;
});
```

### `flatfile-db-admin-create-record-page-$dbname`
Create Record page.

* `page_title: string` - Page Title, with parameters `%db_name%`
* `nav: array` - Navigation

```php
add_filter('flatfile-db-admin-create-record-page-blog', function($data) {
  $data->page_title = 'Create a new blog entry';

  return $data;
});

```
### `flatfile-db-admin-update-record-page-$dbname`
Update Record page.

* `page_title: string` - Page Title, with parameters `%record_id%`, `%db_name%`
* `nav: array` - Navigation

```php
add_filter('flatfile-db-admin-update-record-page-blog', function($data) {
  $data->page_title = 'Update entry "%record_id%"';

  return $data;
});
```

### `flatfile-db-admin-delete-record-page-$dbname`
Delete Record page.

* `page_title: string` - Page Title, with parameters `%record_id%`, `%db_name%`
* `nav: array` - Navigation

```php
add_filter('flatfile-db-admin-delete-record-page-blog', function($data) {
  $data->page_title = 'Delete blog entry "%record_id%"';

  return $data;
});
```