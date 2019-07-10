Dashboard and its official modules are all completely API-driven.  You can access the complete API for each component on these links:

| Package | API |
| ----------|------|
| Dashboard | https://github.com/userdashboard/dashboard/blob/master/api.md |
| Organizations | https://github.com/userdashboard/organizations/blob/master/api.md |
| Stripe Subscriptions | https://github.com/userdashboard/stripe-subscriptions/blob/master/api.md |
| Stripe Connect | https://github.com/userdashboard/stripe-connect/blob/master/api.md |
| Maxmind Geoip | https://github.com/userdashboard/maxmind-geoip/blob/master/api.md |

These APIs are simultaneously available in [NodeJS for module development](https://github.com/userdashboard/dashboard/wiki/Creating-modules-for-Dashboard) and to your application server via HTTP.  An optional [Dashboard configuration setting](https://github.com/userdashboard/dashboard/wiki/Configuring-Dashboard) exposes the API publicly to access via browser JavaScript.


Requesting most routes from the API will require a user account and session id.  Your application server receives this data each time your Dashboard server requests content on behalf of a user.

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