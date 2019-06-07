# Menus

* Menu Locations
* Adding Menus to Gridsome
* Displaying Menus in Gridsome

## Menu Locations
Menu locations should be defined in the WordPress theme using the `register_nav_menus()` function.

```php
function register_custom_nav_menus() {
  register_nav_menus( array(
    'main_menu' => 'Main Menu',
    'footer_menu' => 'Footer Menu',
  ) );
}
add_action( 'after_setup_theme', 'register_custom_nav_menus' );
```