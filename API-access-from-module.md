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

An example script to use the Dashboard API in your module:

     req.query = req.query || {}
     req.query.accountid = accountid
     const account = await global.api.user.Account.get(req)
     req.query.all = true
     const organizations = await global.api.user.organizations.Organizations.get(req)
