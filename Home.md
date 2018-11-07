# Dashboard Wiki

This wiki contains additional development information and links to projects, apps and sites using [@userappstore/dashboard](https://github.com/userappstore/dashboard). For all code-related documentation, please refer to the bundled documentation in repository or download.

## Introduction

Writing a web application typically includes writing a way to create accounts and manage account data and eventually ways to administrate that data too.  Dashboard handles these things for you so you can focus on building your application.

### Technical details

Dashboard is written in [NodeJS](https://nodejs.org) and uses [Redis](https://redis.io) for data storage.  The project code is structured into three groups:

    1.  `Internal API` is an interface for the Redis database
    2.  `Private API` is an interface for user and administrator data powered by the `Internal API`
    3.  `Web UI` provides an interface for users and administrators powered by the `Private API`

The `Private API` is both a NodeJS interface and HTTP endpoints, that can be accessible only to your application or available for browser extensions to complete the `Web UI`.

### How to use Dashboard

After installing Redis and NodeJS (8.1.4+) you can start using Dashboard by [downloading the repository](https://github.com/userappstore/dashboard) or cloning it:

    $ git clone https://github.com/userappstore/dashboard.git
    $ cd dashboard
    $ npm install
    $ node main.js

The dashboard software will now be running at `http://localhost:8080` and if you open that URL in your web browser you will see a 'blank application'.

#### For NodeJS developers

You can run Dashboard directly within your application to share the server and database:

    $ npm install @userappstore/dashboard

In your NodeJS:

    const dashboard = require('@userappstore/dashboard')
    dashboard.start(__dirname)

#### For all other developers

You can provide Dashboard a (secret) URL to your application server in an ENV variable.  Your application server may be on the same machine on a different port, or a remote URL:

    APPLICATION_SERVER="http://127.0.0.1:1234"
    APPLICATION_SERVER="https://something-something-1234.herokuapps.com"

When Dashboard's web server receives a request it recognizes for itself it will handle the response.  All other URLs will be passed to your application server along with account and session information, then Dashboard serves the combined response.  The combined response can be only your content, only Dashboard content, or a mixture of Dashboard and your content.