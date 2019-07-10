[Dashboard](https://github.com/userappstore/dashboard) is a reusable interface for user account management with modules for more.  It runs separately to your web application, as users browse your Dashboard server they receive content from itself or your application server combined into a single website.  When Dashboard proxies an application server it includes user account and session information in the request.

Dashboard is a NodeJS web server.  Your application server can be written in any language.

## General requirements

  1.  The signed-in entry page is always `/home` for Dashboard.

  2.  Serve static assets from `/public` because Dashboard serves that folder without authenticating the user.  This matters a lot if you have many static assets.

  3.  When occupying an IFRAME your HTML markup will be served to the user in an IFRAME srcdoc. Care must be taken to use " instead of ' in your HTML markup so the srcdoc can inline your page.

     srcdoc='<html><head>title> only use " </title></head><body></html>'

  3.  You may occupy the entire page instead of an IFRAME, allow guest access to pages and manipulate the template via your HTML with [content template settings](https://github.com/userdashboard/dashboard/wiki/Content-template-settings).

     <html template="false">
     <html auth="false" />
     <template id="head">
        <script src="https://...."></script>
     <template>

## Part one: Set up your Dashboard server

Make a new NodeJS project for your Dashboard server, then install Dashboard via NPM.  Customize your Dashboard server in the [package.json configuration](https://github.com/userdashboard/dashboard/wiki/Configuring-Dashboard).  In the startup configuration your Dashboard server is linked to your web application listening on a different port.

     $ mkdir dashboard
     $ cd dashboard
     $ npm init
     $ npm install @userdashboard/dashboard
     # make a main.js
     $ APPLICATION_SERVER=http://localhost:3000 \
       APPLICATION_SERVER_TOKEN="my shared secret" \
       DASHBOARD_SERVER=http://localhost:8000 \
       node main.js

     # main.js will start your Dashboard server
     const dashboard = require('@userdashboard/dashboard')
     dashboard.start(__dirname)

## Part two:  Set up your application server

This example will use NodeJS to create an application server.  Yours can be in any programming language.  This server is going to provide a basic landing page and signed-in home page.

Your application needs to be served from /home and and you can link to other URLs on your server and the user will click those links and Dashboard will serve its own content or yours.  CSS, JavaScript, images and page requests will all pass through to your server so you can serve files to the user.  When the user submits forms the d form data and uploaded files will be passed along to your server too.

    const fs = require('fs')
    const http = require('http')
    const path = require('path')

    const server = http.createServer(receiveRequest)
    server.listen(3000, '127.0.0.1')

    async function receiveRequest(req, res) {
      const urlPath = req.url.split('?')[0]
      let filename
      switch (urlPath) {
        case '/':
          filename = 'index.html'
          res.setHeader('content-type', 'text/html')
          break
        case '/home':
          filename = 'home.html'
          res.setHeader('content-type', 'text/html')
          break
      }
      if (!filename) {
        res.statusCode = 404
        return res.end()
      }
      res.statusCode = 200
      const fileContents = fs.readFileSync(path.join(`${__dirname}/src/www`, filename))
      return res.end(fileContents)
    }


## Part three:  Accepting and verifying requests from your Dashboard server

Your application server will not be accessed directly by the user, all users will sign in on your Dashboard server and as they request URLs the requests will be passed to your application server.  In the request headers the user's account id and session id will be provided along with a signature created using the `APPLICATION_SERVER_TOKEN` which both servers need to know.

Example verification code:

    function compareDashboardHash(req, callback) {
      if (!req.headers['x-dashboard-server']) {
        return callback(null, req)
      }
      if (req.headers['x-dashboard-server'] !== process.env.DASHBOARD_SERVER) {
        return callback(null, req)
      }
      let expected
      if (!req.headers['x-accountid']) {
        expected = process.env.APPLICATION_SERVER_TOKEN
      } else {
        expected = `${process.env.APPLICATION_SERVER_TOKEN}/${req.headers['x-accountid']}/${req.headers['x-sessionid']}`
      }
      const sha = crypto.createHash('sha256')
      const expectedHash = sha.update(expected).digest('hex')
      return bcrypt.compare(expectedHash, req.headers['x-dashboard-token'], (error, match) => {
        if (match) {
          req.verified = true
        }
        return callback(null, req)
      })
    }

## Part three:  Identifying the user, their organizations, their subscriptions

Whenever a request is received from your Dashboard server you can view the user's account id received in the headers['x-accountid'].  You will also receive the uesr's session id.   Your APPLICATION_SERVER_TOKEN and these credentials permit access to [Dashboard's API](https://github.com/userdashboard/dashboard/blob/master/api.md).  

If you are using Dashboard's modules for [Organizations](https://github.com/userdashboard/organizations) or [Stripe Subscriptions](https://github.com/userdashboard/stripe-subscriptions) you can access more information about the user and use that information to mark data ownership, access rights, quotas etc.

An example script to use the Dashboard server's API

     const account = await dashboardServer('GET', `/api/user/account?accountid=${accountid}`, null, accountid, sessionid)
     const organizations = await dashboardServer('GET', `/api/user/organizations/organizations?accountid=${accountid}&all=true`, null, accountid, sessionid)

    const dashboardServer = util.promisify((method, path, data, accountid, sessionid, callback) => {
      const baseURLParts = process.env.DASHBOARD_SERVER.split('://')
      let host, port
      const colon = baseURLParts[1].indexOf(':')
      if (colon > -1) {
        port = baseURLParts[1].substring(colon + 1)
        host = baseURLParts[1].substring(0, colon)
      } else if (baseURLParts[0] === 'https') {
        port = 443
        host = baseURLParts[1]
      } else if (baseURLParts[0] === 'http') {
        port = 80
        host = baseURLParts[1]
      }
      let token, hashText
      if (accountid) {
        hashText = `${process.env.APPLICATION_SERVER_TOKEN}/${accountid}/${sessionid}`
      } else {
        hashText = process.env.APPLICATION_SERVER_TOKEN
      }
      if (hashCache[hashText]) {
        token = hashCache[hashText]
      } else {
        const salt = bcrypt.genSaltSync(4)
        token = hashCache[hashText] = bcrypt.hashSync(hashText, salt)
        hashCacheItems.unshift(hashText)
        if (hashCacheItems > 10000) {
          hashCacheItems.pop()
        }
      }
      const requestOptions = {
        host,
        path,
        port,
        method,
        headers: {
          'x-application-server': process.env.APPLICATION_SERVER,
          'x-dashboard-token': token
        }
      }
      if (accountid) {
        requestOptions.headers['x-accountid'] = accountid
        requestOptions.headers['x-sessionid'] = sessionid
      }
      const protocol = baseURLParts[0] === 'https' ? https : http
      const proxyRequest = protocol.request(requestOptions, (proxyResponse) => {
        let body = ''
        proxyResponse.on('data', (chunk) => {
          body += chunk
        })
        return proxyResponse.on('end', () => {
          if (!body) {
            return callback()
          }
          if (proxyResponse.statusCode === 200) {
            if (proxyResponse.headers['content-type'] === 'application/json') {
              return callback(null, JSON.parse(body))
            } else {
              return callback(null, body)
            }
          }
          if (body && proxyResponse.headers['content-type'] === 'application/json') {
            body = JSON.parse(body)
            return callback(new Error(body.error))
          }
          return callback(new Error('dashboard-error'))
        })
      })
      proxyRequest.on('error', (error) => {
        return callback(error)
      })
      if (data) {
        proxyRequest.write(querystring.stringify(data))
      }
      return proxyRequest.end()
    })

### Part four:  Your web application now

When you open your Dashboard server at `http://localhost:8000` you will see your work-in-progress landing page and after registering you will see your application.

The first account to register is the website owner with special administrative access.

### Integration case studies 

`Hastebin` is an open source pastebin web application.  It started as a service for anonymous guests only, and was transformed with Dashboard and modules into a web application for registered users, with support for sharing posts with organizations and paid subscriptions.

- [Hastebin - free web application](https://github.com/userdashboard/integration-examples/blob/master/hastebin/hastebin-saas-free.md)
- [Hastebin - subscription web application](https://github.com/userdashboard/integration-examples/blob/master/hastebin/hastebin-saas-subscription.md)