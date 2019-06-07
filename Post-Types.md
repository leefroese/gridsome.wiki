# Post Types

* [Single Templates](#single-templates)
* [Routing](#routing)

## Single Templates
* Single templates in gridsome are made in the `/templates` folder.
* The naming conventions is `WordPressPostType.vue`. Ex: `WordPressPost.vue`, `WordPressEvent.vue`, `WordPressPage.vue`

**could add an example template here**

## Routing
* After a vue template has been created, you can add the post type to gridsome's routing.
* Edit the `gridsome.config.js` file and add to the `routes`.

```javascript
routes: {
  post: '/:year/:month/:day/:slug',
  page: '/:slug',
  tour: '/tour/:slug'
}
```