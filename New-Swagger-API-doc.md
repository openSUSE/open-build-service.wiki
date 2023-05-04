## New OBS API Documentation

We are rewriting our documentation using Swagger.

As a guide, we are using: https://swagger.io/docs/specification/about/

The main configuration file is here: https://github.com/openSUSE/open-build-service/blob/master/src/api/public/apidocs-new/OBS-v2.10.50.yaml

### How to test it

Start the development environment and point your browser to http://localhost:3000/apidocs-new/index.html

If you introduce any change in the documentation and then refresh the page, you might not see the changes applied. That is related to cache and this is our workaround:

<img src="https://user-images.githubusercontent.com/2581944/193795881-bd7294b7-a7c3-4d74-b7a4-bdd54d524c24.png" width="60%"/>

### How to update

- Download the latest .tar.gz file from https://github.com/swagger-api/swagger-ui/tags .
- Repeat the [installation instructions](https://github.com/swagger-api/swagger-ui/blob/master/docs/usage/installation.md#plain-old-htmlcssjs-standalone), overwriting the files from the `dist/` folder of the tar file into `src/api/public/apidocs-new/`
- Don't forget, inside the `swagger-initializer.js` file:
  - replace the URL with `url: "OBS-v2.10.50.yaml",`, and
  - prevent from showing the file explorer, replacing `layout: "StandaloneLayout"` with `showExplorer: false,`, and
  - disable the validator, adding: `validatorUrl: "none",`
- Create the pull request. Take this one as example: https://github.com/openSUSE/open-build-service/pull/10957

#### CAVEATS

Some people experience problems with Swagger and Rails, specially when a file get changed, either Rails doesn't reload it or browser caches it. To the second issue, normally running the browser in incognito/private mode helps. In Chrome, disabling the cache under the _Network_ tab in the developer tools also helps.

 