# Configuring Dashboard
There are three ways to configure Dashboard.

## Adding content
Add HTML and NodeJS files in your `/src/www`.  Anything in `/administrator` and `/api/administrator` will only be accessible to administrators.  Anything in `/public` will be accessible to everyone.

        HTML:  /src/www/account/my-page.html
        NodeJS: /src/www/account/my-page.js
        URL: /account/my-page

When Dashboard starts it scans the root directory, modules and itself to construct a single sitemap showing the combined `/src/www`.  There are [content template settings](https://github.com/userdashboard/dashboard/wiki/Content-template-settings) you can specify in your HTML.

## Environment variables 
These control individual settings and can be configured in your ENV:

| Variable | Description |
|----------|-------------|
| APPLICATION_SESSION_KEY | Signs session keys for all users|
| MINIMUM_USERNAME_LENGTH | Minimum username length| 
| MINIMUM_PASSWORD_LENGTH | Minimum username length|
| MINIMUM_RESET_CODE_LENGTH | Minimum reset code length|
| BCRYPT_FIXED_SALT | Usernames and some data require a fixed salt|
| BCRPYT_WORKLOAD_FACTOR | The amount of processing time to use |
| NODE_ENV | The node environment |
| DOMAIN | Web domain if used |
| DASHBOARD_NAME| Text placed in dashboard header |
| ALLOW_PUBLIC_API | Allows HTTP access to /api/ |
| UUID_INCREMENT | Account and other IDs are encoded integers |
| UUID_SEED | Starting number for IDs |
| UUID_ENCODING_CHARACTERS | Characters to encode with |
| DELETE_DELAY | Amount of time to schedule deleting accounts |
| PROFILE_FIELDS | Comma-delimited list of POST fields to allow |
| MAXIMUM_PROFILE_FIELD_LENGTH | Maximum length of any profile field |
| PAGE_SIZE | Rows of data to return per page |

## Package.json configuration 
Dashboard is a NodeJS application so it has a `package.json` configuring certain information and Dashboard shares it for its own configuration.  The configuration falls into three groups:

1) Modules that are downloaded via `npm install` need to be explicitly included:
2) Page, Template and Server handlers [modify content and requests](https://github.com/userdashboard/dashboard/wiki/Server-Request-Lifecycle)
3) Menu links for users and administrators

        "dashboard": {
          "modules": [
            "@userdashboard/stripe-subcriptions"
          ],
          "content": [
            "/src/modify-page-or-template-content.js"
          ],
          "server": [
            "/src/modify-requests-prior-to-completion.js","
          ],
          "menus": {
            "account": [
              {
                "href": "/account",
                "text": "My account",
                "object": "link"
              },
              {
                "href": "/account/signout",
                "text": "Sign out",
                "object": "link"
              }
            ],
            "administrator": [
              {
                "href": "/administrator",
                "text": "Dashboard administration",
                "object": "link"
              }
            ]
          }
        }