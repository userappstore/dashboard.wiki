# Creating modules for Dashboard

Dashboard modules can provide additional APIs and content integrated with Dashboard when it scans the `/src/www` to create the sitemap.  A module is a NodeJS application with Dashboard as its dependency.

      $ mkdir my-module
      $ cd my-module
      $ npm install @userdashboard/dashboard
      # create main.js
      # create index.js exporting your internal API
      # add your content or API endpoints or whatever your module is
      $ npm publish

The main.js file: 

        const dashboard = require('@userdashboard/dashboard')
        dashboard.start(__dirname)

Your module can then be used by installing it and including it in the `package.json` configuration:

      $ mkdir app-using-my-module
      $ cd app-using-my-module
      $ npm install my-module
      # create main.js (same as above)
      # add my-module to package.json
      $ node main.js

The package.json configuration:

        {
            dashboard: {
                modules: [ "my-module" ]
            }
        }

## Folder structure

If you're adding to the APIs or the UIs these paths have special significance: 

| Path                               | Description  |
|------------------------------------|--------------|
| /src                               | Internal API |
| /src/server                        | Server request handlers |
| /src/template                      | Template content processors |
| /src/page                          | Page content processors
| /src/www                           | Website root |
| /src/www/public/MODULE/            | Publicly accessible static assets |
| /src/www/api/user/MODULE/          | Private API for users  |
| /src/www/api/administrator/MODULE/ | Private API for administrators |
| /src/www/account/MODULE/           | Any additions to the Account UI |
| /src/www/administrator/MODULE/     | Any additions to the Administrator UI |

## Content HTML page

Dashboard renders page content on the server-side using a DOM-interface and JSON-representation of the HTML.  HTML files will be served as static HTML if they are not accompanied by a NodeJS handler.

## Content NodeJS file

Content handlers may export `before`, `get` and `post` methods for &lt;FORM&gt; submissions.

        {
            auth: false,
            template: false,
            before: (req),
            get: (req, res),
            post: (req, res)
        }

## API NodeJS endpoints

Endpoints export may export route configuration and methods for HTTP requests:

        {
            auth: false, // allow guest access to this endpoint
            before: (req),
            delete: (req),
            get: (req),
            patch: (req),
            post: (req),
            put: (req)
        }
