### Sitemap and URL structure

Dashboard generates a [sitemap.txt](https://github.com/userappstore/dashboard/blob/master/sitemap.txt) each time you start showing the exact configuration for your application.  

Some URL paths have special significance:

1) `/account/` is for all user account pages
2) `/administrator/` is for all administration pages and requires administrator-permission
3) `/api/user/` is the `Private API` for all user data and operations
4) `/api/administrator/` is the `Private API` for all administrator data and operations and requires administrator-permission
5) `/public/` is for static, guest-accessible files