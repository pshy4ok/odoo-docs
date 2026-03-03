> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/configuration/multi_website.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/configuration/multi_website.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/configuration/multi_website.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/configuration/multi_website.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/configuration/multi_website.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/configuration/multi_website.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/configuration/multi_website.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/configuration/multi_website.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/configuration/multi_website.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/configuration/multi_website.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/configuration/multi_website.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/configuration/multi_website.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/configuration/multi_website.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/configuration/multi_website.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/configuration/multi_website.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/configuration/multi_website.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/configuration/multi_website.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/configuration/multi_website.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/configuration/multi_website.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/configuration/multi_website.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/configuration/multi_website.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](spam_protection.html)|
- [previous](translate.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Multiple websites]()

# Multiple websites[](#multiple-websites)

Odoo allows you to create multiple websites from the same database. This can be useful, for example, if you have multiple brands operating under your organization, or to create separate websites for different products/services, or different audiences. In these cases, having different websites can help avoid confusion and make it easier to tailor your digital outreach strategies and reach your target audience.

Each website can be designed and configured independently with its own[ domain name](domain_names.html),[theme](../web_design/themes.html),[pages](../structure/pages.html),[menus](../structure/header_footer.html),[languages](translate.html),[products](../../ecommerce/configuration/products.html), assigned sales team, etc. They can also[ share content and pages](#multi-website-website-content).

Tip

 Duplicate content (i.e., pages and content shared between multiple websites) can have a negative impact on[ Search Engine Optimization (SEO)](../structure/seo.html).

## Website creation[](#website-creation)

To create a new website, proceed as follows:

- 

Go to Website ‣ Configuration ‣ Settings.

- 

Click+ New Website.

- 

Specify the Website Name and Website domain. Each website must be published under its own[ domain](domain_names.html).

- 

Adapt the Company name,Languages and Default language if needed.

- 

Click the Create button.

You can then start building your new website.

Note

 By default, all website-related apps that you have installed (e.g.**eCommerce**,**Forum**,**Blog**, etc.) and their related website pages are also available on the new website. You can remove them by amending the website’s menu.

## Switching websites[](#switching-websites)

To switch from one website to another, click the menu next to the+New button in the top right corner and select the website you want to switch to.

Note

 When you switch websites, you are redirected to the homepage of the other website.

## Website-specific configuration[](#website-specific-configuration)

Most website settings are website-specific, which means they can be enabled/disabled per website. To adapt the settings for a website, go to Website ‣ Configuration ‣ Settings. Select the desired website in the field Settings of Website at the top of the Settings page, in the** yellow** banner. Then, adapt the options for that specific website.

Note

- 

 Websites are created with the default settings; the settings are not copied from one website to the other.

- 

In a[ multi-company environment](../../../general/companies.html), each website can be linked to a specific company in your database so that only company-related data (e.g., products, jobs, events, etc.) is displayed on the website. To display company-specific data, set the desired company in the Company field.

### Content availability[](#content-availability)

By default, pages, products, events, etc. created from the frontend (using the+New button) are only available on the website from which it was created. Records created from the backend, however, are made available on all websites by default. The content’s availability can be changed in the backend, in the Website field. For example, for products, go to eCommerce ‣ Products, then select the product and go to the Sales tab. For forums, go to Configuration ‣ Forums, then select the forum.

Records and features can be made available:

- 

On all websites: leave the Website field empty;

- 

Only on one website: set the Website field accordingly;

- 

On some websites: in this case, you should duplicate the item and set the Website field.

#### Website pages[](#website-pages)

To modify the website on which a page is to be published, proceed as follows:

- 

Go to Website ‣ Site ‣ Pages.

- 

Open the search panel and select the website on which the page is currently published.

- 

Tick the check box next to the page(s) you want to change.

- 

Click the Website field and select the website, or empty it to publish the page on all websites.

Note

 Each website must have its own homepage; you may not use the same homepage for several websites.

## eCommerce features[](#ecommerce-features)

eCommerce features such as products, eCommerce categories, pricelists, discounts, payment providers, etc. can be restricted to[ a specific website](#website-field).

### Customer accounts[](#customer-accounts)

You can[ allow your customers to use the same account](../../ecommerce/configuration/customer_accounts.html)on all of your websites by enabling the Shared Customer Accounts check box in the website settings.

### Pricing[](#pricing)

Products can be priced differently based on the website using[ pricelists](../../ecommerce/configuration/prices.html#ecommerce-prices-selectable-pricelists). The following configuration is required:

- 

Go to Website ‣ Configuration ‣ Settings.

- 

Scroll down to the Shop - Products section and select the Pricelists option Multiple prices per product.

- 

Click Pricelists to define new pricelists or edit existing ones.

- 

Select the pricelist or click New to create a new one, then select the Configuration tab and set the Website field.

## Reporting[](#reporting)

### Analytics[](#analytics)

Each website has its own[ analytics](../reporting/analytics.html#analytics-plausible). To switch between websites, click the buttons in the upper right corner.

### Other reporting data[](#other-reporting-data)

Other reporting data such as eCommerce dashboard data, online sales analyses and visitors can be grouped by website if necessary. Open the search panel and select Group by –> Website.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/configuration/multi_website.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](spam_protection.html)|
- [previous](translate.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Multiple websites]()