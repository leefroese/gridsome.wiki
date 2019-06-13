* [Deploying Live](#deploying-live)
* [Previewing from WordPress](#previewing-from-wordpress)
* [Deploying Changes from WordPress](#deploying-changes-from-wordpress)

## Deploying Live

Deploying to Netlify is very simple. Netlify is connected to our BitBucket account and from there you can select which repo to use for a site. Netlify detected that the site uses Gridsome and adjusted the settings outlined [here](https://gridsome.org/docs/deploy-to-netlify) automatically.

During setup, you can choose which branch to use for deployments. So each time a commit is made to that branch, Netlify will run the build process and re-generate the site automatically.

## Previewing from WordPress

**TBD**

A possible solution is to have a server with node running, gridsome installed, and a repo cloned in. Gridsome develop could be running on the server. Then the preview post button in WordPress would be linked to this site for previews.

## Deploying changes from WordPress

Justin Hall has a [plugin](https://github.com/justinwhall/littlebot-netlify) that may work to connect WordPress and Netlify to re-generate a build. Here's the [full blog](https://justinwhall.com/headless-wordpress-gatsby-netlify-continous-deployment/) post he wrote with his plugin and Gatsby and Netlify.

[https://www.netlify.com/docs/webhooks/](https://www.netlify.com/docs/webhooks/)