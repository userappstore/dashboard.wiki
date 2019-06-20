# Dashboard Wiki

This wiki contains additional development information and links to projects, apps and sites using [@userappstore/dashboard](https://github.com/userappstore/dashboard). For all code-related documentation, please refer to the bundled documentation in repository or download.

## Introduction

Writing a web application typically includes writing a way to create accounts and manage account data and eventually ways to administrate that data too.  Dashboard provides a reusable package to accompany your web application with an interface and APIs for your users to sign in and manage their account, and administration tools.

### Technical details

Dashboard is written in [NodeJS](https://nodejs.org) and uses local file system, [PostgreSQL](https://www.postgresql.org/), [Redis](https://redis.io), or [Amazon S3](https://s3.amazonaws.com)-compatible backends for data storage.  The project code is structured into three groups:

    1.  `Internal API` provides helpers and an interface for the nominated storage
    2.  `Private API` provides user- and administrator-access to data and data changes
    3.  `Web UI` provides an interface for users and administrators powered by the `Private API`

The `Private API` is both a NodeJS interface and HTTP endpoints, that can be accessible only to your application or available for browser extensions to complete the `Web UI`.

### How to use Dashboard

After installing NodeJS (8.12.0+) you can start using Dashboard by creating a new NodeJS project and importing the software.

    $ mkdir project
    $ cd project
    $ npm init
    $ npm install @userappstore/dashboard --only=production

To start the software you will need to create a script:
    $ echo "require("@userappstore/dashboard").start(__dirname)" > main.js
    $ node main.js

The dashboard software will now be running at `http://localhost:8080` and if you open that URL in your web browser you will see a 'blank application' that you can register, sign in to, administrate.  All that is left is populating your signed in home page with your own application content, provided by your own application server.

#### Application servers

You can provide Dashboard a (secret) URL to your application server in an ENV variable.  Your application server may be on the same machine on a different port, or a remote URL:

    APPLICATION_SERVER="http://127.0.0.1:1234"
    APPLICATION_SERVER="https://something-something-1234.herokuapps.com"

When Dashboard's web server receives a request it recognizes for itself it will handle the response.  All other URLs will be passed to your application server along with account and session information, then Dashboard serves the combined response.  The combined response can be only your content, only Dashboard content, or a mixture of Dashboard and your content.

A shared-secret allows private access from your application server to the dashboard server for retrieving or modifying information via the APIs.

    APPLICATION_SERVER_TOKEN="a shared secret"