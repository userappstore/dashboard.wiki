Dashboard and its official modules are all completely API-driven.  You can access the complete API for each component on these links:

| Package | API |
| ----------|------|
| Dashboard | https://github.com/userdashboard/dashboard/blob/master/api.md |
| Organizations | https://github.com/userdashboard/organizations/blob/master/api.md |
| Stripe Subscriptions | https://github.com/userdashboard/stripe-subscriptions/blob/master/api.md |
| Stripe Connect | https://github.com/userdashboard/stripe-connect/blob/master/api.md |
| Maxmind Geoip | https://github.com/userdashboard/maxmind-geoip/blob/master/api.md |

These APIs are simultaneously available in [NodeJS for module development](https://github.com/userdashboard/dashboard/wiki/Creating-modules-for-Dashboard) and to your application server via HTTP.  An optional [Dashboard configuration setting](https://github.com/userdashboard/dashboard/wiki/Configuring-Dashboard) exposes the API publicly to access via browser JavaScript.

You must configure your Dashboard server to expose the API publicly.  This does not enable CORS for other websites.

     PUBLIC_API=true

Requesting most routes from the API will require a user account and session id.  You will need to expose this information to your browser JavaScript.

An example script to use the Dashboard server's API in-browser:

    var accountURL = '/api/user/account?accountid=' + accountid
    return dashboardServer('GET', accountURL, null, function (error, account) {
      var organizationsURL = '/api/user/organizations/organizations?all=true&accountid=' + accountid
      return dashboardServer('GET', organizationsURL, null, function (error, organizations) {
        console.log('user', account, 'organizations', organizations)
      })
    })

    function dashboardServer(method, url, data, callback) {
      var postData
      if (data) {
        postData = new FormData()
        for (var key in data) {
          postData.append(key, data[key])
        }
      }
      var x
      if (window.useXMLHttpRequest || typeof XMLHttpRequest !== 'undefined') {
        window.useXMLHttpRequest = true
        x = new window.XMLHttpRequest()
      } else if (window.compatibleActiveXObject !== null) {
        x = new window.ActiveXObject(window.compatibleActiveXObject)
      } else {
        var xhrversions = ['MSXML2.XmlHttp.5.0', 'MSXML2.XmlHttp.4.0', 'MSXML2.XmlHttp.3.0', 'MSXML2.XmlHttp.2.0', 'Microsoft.XmlHttp']
        for (var i = 0, len = xhrversions.length; i < len; i++) {
          try {
            x = new window.ActiveXObject(xhrversions[i])
            window.compatibleActiveXObject = xhrversions[i]
          } catch (e) { }
        }
      }
      x.open(method, url, true)
      x.onreadystatechange = function () {
        if (x.readyState !== 4) {
          return
        }
        if (!x.responseText) {
          return callback()
        }
        switch (x.status) {
          case 200:
            var json
            try {
              json = JSON.parse(x.responseText)
              return callback(null, json)
            } catch (error) {
              return callback(error)
            }
          case 500:
            var json
            try {
              json = JSON.parse(x.responseText)
              return callback(new Error(json.message))
            } catch (error) {
              return callback(error)
            }
        }
      }
      x.send(postData)
    }
