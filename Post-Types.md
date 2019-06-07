# Post Types

* [Single Templates](#single-templates)
* [Routing](#routing)

## Single Templates
* Single templates in gridsome are made in the `/templates` folder.
* The naming conventions is `WordPressPostType.vue`. Ex: `WordPressPost.vue`, `WordPressEvent.vue`, `WordPressPage.vue`

```vue
<!-- WordPressPage.vue example -->
<template>
  <Layout>
    <h1 v-html="$page.wordPressPage.title"/>
    <p>This is a page.</p>
    <img
      v-if="$page.wordPressPage.featuredMedia"
      :src="$page.wordPressPage.featuredMedia.sourceUrl"
      :width="$page.wordPressPage.featuredMedia.mediaDetails.width"
      :alt="$page.wordPressPage.featuredMedia.altText"
    />
    <div v-html="$page.wordPressPage.content"/>
  </Layout>
</template>

<page-query>
query Post ($path: String!) {
  wordPressPage (path: $path) {
    title
    content
    featuredMedia {
      sourceUrl
      altText
      mediaDetails {
        width
      }
    }
  }
}
</page-query>
```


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