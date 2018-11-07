# Contributing to Dashboard
It is important Dashboard itself focuses on a very small set of responsibilities.  Contributions that add functionality such as resetting account access by email or text message should [be created as modules](#modules).

All contributions will be Public Domain; and MIT License in countries that don't have a Public Domain.

## Goals of this project:
- freeze the functionality
- improve code quality
- improve test coverage
- improve documentation
- improve developer tooling

Your contribution should:
- be donated to Public Domain
- maintain StandardJS formatting
- include updated test coverage
- include documentation updating where applicable
- probably not use internal APIs
- include an updated sitemap.txt
- include an updated tests.txt

Your contribution should not:
- add browser javascript
- add node_modules
- add dependencies
- add build processes

# Modules

Dashboard modules allow you to extend the Dashboard and APIs and Web UI with additional content and functionality.

| Name | Description | Package   | Repository |
|------|-------------|-----------|------------|
| MaxMind GeoIP | IP address-based geolocation | @dashboard/maxmind-geoip | [github](https://github.com/userappstore/maxmind-geoip) |
| Organizations | User created groups | @dashboard/organizations | [github](https://github.com/userappstore/organizations) |
| Stripe Subscriptions | SaaS functionality | @dashboard/stripe-subscriptions | [github](https://github.com/userappstore/stripe-subscriptions) |
| Stripe Connect | Marketplace functionality | @dashboard/stripe-connect | [github](https://github.com/userappstore/stripe-connect)

When Dashboard is configured to use modules it unifies the `src` directory from Dashboard, modules and the root application to create a combined sitemap.   That requires modules to use the same folder structure as Dashboard.

## Optional ideals for modules you write

- be donated to Public Domain
- maintain StandardJS formatting for consistency when people explore our code
- include test coverage
- include documentation
- continue the `Internal API`, `Private API`, `Web UI` structure
- include a sitemap.txt showing your module running with Dashboard
- include a tests.txt showing your completed suite
- added to Dashboard's wiki