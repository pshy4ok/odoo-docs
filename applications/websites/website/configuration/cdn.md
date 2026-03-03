> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/configuration/cdn.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/configuration/cdn.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/configuration/cdn.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/configuration/cdn.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/configuration/cdn.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/configuration/cdn.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/configuration/cdn.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/configuration/cdn.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/configuration/cdn.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/configuration/cdn.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/configuration/cdn.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/configuration/cdn.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/configuration/cdn.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/configuration/cdn.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/configuration/cdn.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/configuration/cdn.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/configuration/cdn.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/configuration/cdn.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/configuration/cdn.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/configuration/cdn.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/configuration/cdn.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../reporting.html)|
- [previous](spam_protection.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Set up a content delivery network (CDN)]()

# Set up a content delivery network (CDN)[](#set-up-a-content-delivery-network-cdn)

## Deploying with KeyCDN[](#deploying-with-keycdn)

A CDN or* content distribution network*, is a geographically distributed network of servers that provides high speed internet content. The CDN provides quick, high-quality content delivery for content-heavy websites.

This document will guide you through the setup of a[ KeyCDN](https://www.keycdn.com)account with an Odoo powered website.

### Create a pull zone in the KeyCDN dashboard[](#create-a-pull-zone-in-the-keycdn-dashboard)

On the KeyCDN dashboard, start by navigating to the Zones menu item on the left. On the form, give a value to the Zone Name, which will appear as part of the CDN’s URL. Then, set the Zone Status to active to engage the zone. For the Zone Type set the value to Pull, and then, finally, under the Pull Settings, enter the Origin URL— this address should be the full Odoo database URL.

Example

 Use` https://yourdatabase.odoo.com` and replace the* yourdatabase* subdomain prefix with the actual name of the database. A custom URL can be used, as well, in place of the Odoo subdomain that was provided to the database.

Under the General Settings heading below the zone form, click the Show all settings button to expand the zone options. This should be the last option on the page. After expanding the General Settings ensure that the CORS option is enabled.

Next, scroll to the bottom of the zone configuration page and Save the changes. KeyCDN will indicate that the new zone will be deployed. This can take about 10 minutes.

Note

 A new Zone URL has been generated for your Zone, in this example it is` pulltest-xxxxx.kxcdn.com`. This value will differ for each database.

Copy this Zone URL to a text editor for later, as it will be used in the next steps.

### Configure the Odoo instance with the new zone[](#configure-the-odoo-instance-with-the-new-zone)

In the Odoo Website app, go to the Settings and then activate the Content Delivery Network (CDN)setting and copy/paste the Zone URL value from the earlier step into the CDN Base URL field. This field is only visible and configurable when the[ developer mode](../../../general/developer_mode.html#developer-mode)is activated.

Note

 Ensure that there are two* forward slashes*(`//`) before the CDN Base URL and one forward slash (`/`) after the CDN Base URL.

Save the settings when complete.

Now the website is using the CDN for the resources matching the CDN filters regular expressions.

In the HTML of the Odoo website, the CDN integration is evidenced as working properly by checking the URL of images. The* CDN Base URL* value can be seen by using your web browser’s Inspect feature on the Odoo website. Look for it’s record by searching within the Network tab inside of devtools.

### Prevent security issues by activating cross-origin resource sharing (CORS)[](#prevent-security-issues-by-activating-cross-origin-resource-sharing-cors)

A security restriction in some browsers (such as Mozilla Firefox and Google Chrome) prevents a remotely linked CSS file to fetch relative resources on this same external server.

If the CORS option isn’t enabled in the CDN Zone, the more obvious resulting problem on a standard Odoo website will be the lack of* Font Awesome* icons because the font file declared in the* Font Awesome* CSS won’t be loaded from the remote server.

When these cross-origin resource issues occur, a security error message similar to the output below will appear in the web browser’s developer console:

`Font from origin'http://pulltest-xxxxx.kxcdn.com'has been blocked from loading/shop:1 by Cross-Origin Resource Sharing policy:No'Access-Control-Allow-Origin'header is present on the requested resource.Origin'http://yourdatabase.odoo.com'is therefore not allowed access.`

Enabling the CORS option in the CDN settings fixes this issue.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/configuration/cdn.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../reporting.html)|
- [previous](spam_protection.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Set up a content delivery network (CDN)]()