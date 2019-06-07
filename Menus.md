# Menus

* [Menu Locations](#menu-locations)
* [Adding Menus to WP REST API](#adding-menus-to-wp-rest-api)
* [Adding Menus to Gridsome](#adding-menus-to-gridsome)
* [Displaying Menus in Gridsome](#displaying-menus-in-gridsome)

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

## Adding Menus to WP REST API
To add menus to the WP REST API the [WP API Menus](https://wordpress.org/plugins/wp-api-menus/) plugin can be used installed and activated. The plugin adds the following routes:
* `/menus` list of every registered menu.
* `/menus/<id>` data for a specific menu.
* `/menu-locations` list of all registered theme locations.
* `/menu-locations/<location>` data for menu in specified menu in theme location.

## Adding Menus to Gridsome
Displaying menus in Gridsome requires adding the data to the GraphQL layer. You can fetch additional data and add it to GraphQL in the `gridsome.server.js` file. Create the file if it doesn't exist already.

```javascript
const axios = require('axios')

module.exports = function (api) {


  api.loadSource(async store => {

    const { data } = await axios.get('https://mag.hatcherydev.com/wp-json/wp-api-menus/v2/menu-locations/main_menu')

    const contentType = store.addContentType({
      typeName: 'Menu',
      route: '/menu/:slug'
    })


    for (const item of data) {
      contentType.addNode({
        id: item.ID,
        title: item.title,
        url: item.url,
        target: item.target,
        classes: item.classes,
        children: item.children
      })
    }

  })
}
```



