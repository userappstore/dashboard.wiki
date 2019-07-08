# Server Request Lifecycle
When a request to Dashboard is made the following things happen:

1) 'beforeAuthentication' request handlers run, these are configured in your `package.json` server handlers
2) Authenticate the user based on cookies
3) 'afterAuthentication' request handlers run, these are configured in your `package.json` server handlers
4) Verify the URL permission, eg /api/administrator requires a signed-in Administrator
5) 'before route handler if present
6) 'verb' route handler;
7) 'page' processors run on the rendered page
8) 'template' processors run on the merged template and page content 

Within your `package.json` you can configure handlers by adding their `/src/path/file.js` in any of the arrays:

    {
      "dashboard": {
        "server": [
          /src/server-handler.js
          // module.exports.before = function (req) { }
          // module.exports.after = function (req) { }
        ],
        "content": [
          // /src/content-handler.js
          // module.exports.page = function (req, res, doc) { }
          // module.exports.template = function (req, res, templateDoc) { }
        ]
      }
    }