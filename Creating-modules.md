# Creating modules

Dashboard modules can provide additional APIs and content integrated with Dashboard when it scans the `/src/www` to create the sitemap.  A module is a NodeJS application with Dashboard as its dependency.

      $ mkdir my-module
      $ cd my-module
      $ npm install @userappstore/dashboard
      # create main.js
      # create index.js exporting your internal API
      # add your content or API endpoints or whatever your module is
      $ npm publish

The main.js file: 

        const dashboard = require('@userappstore/dashboard')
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
            lock: true, // require authorization
            before: (req),
            delete: (req),
            get: (req),
            patch: (req),
            post: (req),
            put: (req)
        }

### Authorization locks

When you are modifying account data, or sensitive data, or important data, it is very simple to require the user enter their credentials before committing the change.

When specifying `lock: true` in an API endpoint Dashboard will copy the POST data to Redis and lock the session until the user has authorized the change.  When the change is authorized the POST data is restored and applied.

The `before` handler will run prior to copying the POST data to Redis so you can verify or modify the data prior to storage.  The `verb` handler will run on the next API request if the user has to authenticate.  

Dashboard will automatically run the `verb` handler on the same API request if a prior authorization is still in effect, but the user may redirect to the authorization page then back to the previous URL.

Your `Web UI` content handler should check for the completed authorization before both GET and POST requests, or in the `before` handler:

      if (req.session.lockURL === req.url && req.session.unlocked) {
        await global.api.user.MODULE.createThing.post(req)
      }