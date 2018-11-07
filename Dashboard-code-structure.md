# Dashboard code structure

Dashboard code is partitioned into three groups, the `Internal API`, the `Private API` and the `Web UI`.

## Internal API

These NodeJS files are only accessible to the dashboard code. They provide the basic CRUD database operations for Accounts, Profiles, Sessions, Reset Codes and an interface for the Redis database.

The `Internal API` is accessible to your and module code if you require the dashboard module or index file:

const dashboard = require('@userappstore/dashboard')
const account = await dashboard.Account.load(accountid)

## Private / Public HTTP API

These NodeJS files are only accessible to dashboard modules and code running on your server. They compose operations out of the `Internal API` and other parts of the `Private API` for user and administrator operations.

The `Private API` can be exposed to HTTP requests by client-side JavaScript and user's web browser extensions. These requests are authenticated by the web browser cookie created when signing in, the same as when a user is opening pages in their browser.

        process.env.ALLOW_PUBLIC_API = true

The `Private API` is accessible to your and module code, remapped to a NodeJS global object that recieves a HTTPClient req object or similar and returns data or performs operations.

        const req = {
          body: { 
            username: 'my-username',
            password: 'a-password'
          }
        }
        const account = await global.api.user.CreateAccount.post(req)

## Web UI

These HTML pages are paired with a NodeJS handler that responds to HTTP requests on GET and POST requests. The user and administrator Web UI are both formed out of these pages.