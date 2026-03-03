> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/google_merchant_center.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/google_merchant_center.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/google_merchant_center.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/google_merchant_center.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/google_merchant_center.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/google_merchant_center.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/google_merchant_center.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/google_merchant_center.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/google_merchant_center.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/google_merchant_center.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/google_merchant_center.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/google_merchant_center.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/google_merchant_center.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/google_merchant_center.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/google_merchant_center.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/google_merchant_center.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/google_merchant_center.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/google_merchant_center.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/google_merchant_center.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/google_merchant_center.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/google_merchant_center.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../elearning.html)|
- [previous](performance.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [eCommerce](../ecommerce.html)»
- [Google Merchant Center]()

# Google Merchant Center[](#google-merchant-center)

Google Merchant Center is a tool that allows e-commerce retailers to manage and submit product data to Google. It serves as a central hub for uploading and maintaining product details, such as images, prices, and descriptions so that products can appear across Google’s platforms.

Note

 Google Merchant Center is only available for physical products and does not support services.

Tip

 We recommend using the tool alongside other Google services, such as[ Google Search Console](../website/configuration/google_search_console.html),[Google Analytics](../website/reporting/analytics.html#analytics-google-analytics)or[ Google Tag Manager](../website/reporting/analytics.html#analytics-google-tag-manager)to obtain detailed reports on product listing issues, improve marketing strategies, increase your products’ online visibility, and enhance overall sales performance.

## Google Merchant Center setup[](#google-merchant-center-setup)

To connect your e-commerce with the GMC platform, proceed as follows:

- 

Create or sign in to a Google account using the following link:[https://business.google.com/us/merchant-center](https://business.google.com/us/merchant-center).

- 

Indicate that you sell products online, and enter Your store’s website.

- 

Click Continue, then click Continue to Merchant Center.

- 

Enter your business details by adding the Business name and the Registered country, then click the Continue to Merchant Center button.

- 

Add the relevant information and click Continue, or click Do it later to skip this step for now.

- 

Go to the Business info tab in the left menu, and click Confirm online store.

- 

[Verify your website’s ownership](https://support.google.com/merchants/answer/11586344?hl=en&visit_id=638883410905570193-1093311043&p=help_11586344&rd=1)in one of the following ways:

  - 

Via[ HTML tag](../website/configuration/google_search_console.html#website-google-search-console-html-tag)or[ HTML file](../website/configuration/google_search_console.html#gsc-html-file-upload)

  - 

Via[ Google Tag Manager](../website/reporting/analytics.html#analytics-google-tag-manager)

  - 

Via[ Google Analytics](../website/reporting/analytics.html#analytics-google-analytics)

Tip

 You can also verify your website’s ownership from Google Merchant Center’s dashboard by navigating to Settings ‣ Business Info in the left menu.

- 

Return to GMC, click Verify your online store, and Continue.

See also

[ Google Merchant Center Help](https://support.google.com/merchants/answer/12564959?hl=en)

## Linking Odoo to GMC[](#linking-odoo-to-gmc)

Important

 To use the GMC integration in your Odoo database, at least one[ pricelist](configuration/prices.html#ecommerce-prices-pricelists)must be assigned to the website.

- 

Navigate to Website ‣ Configuration ‣ Settings, scroll to the Tracking & SEO section, enable Google Merchant Center, and Save.

Note

 By enabling the Google Merchant Center option, your website will generate a dynamic`/gmc.xml` feed containing essential product information and availability.

- 

Click Manage feeds.

- 

In the Product Feeds pop-up window, select a[ pricelist](configuration/prices.html#ecommerce-prices-pricelists), a[ language](../../general/users/language.html#language-add), and[ categories](configuration/categories_variants.html#ecommerce-categories-variants-categories), and Save.

Note

 You must first enable the corresponding[ language](../../general/users/language.html)in the website’s settings and/or create a[ pricelist](configuration/prices.html#ecommerce-prices-pricelists)in the foreign currency with the[ Selectable](configuration/prices.html#ecommerce-prices-selectable-pricelists)option enabled.

- 

Once done, click Copy URL on the corresponding feed.

- 

Go to the GMC dashboard, navigate to the Products & store ‣ Products tab in the left menu, and click Add products.

- 

Choose Add products from a file and paste the URL of the copied file.

Important

 Make sure to select all the countries where you intend to sell your products. You are not able to proceed without selecting at least one target country. If necessary, enter a feed label as well.

- 

Click Continue.

Tip

- 

 It is also possible to connect Odoo eCommerce to other platforms such as[ TikTok](https://ads.tiktok.com/help/article/create-manage-catalogs?lang=en),[Facebook, and Instagram](https://www.facebook.com/business/help/125074381480892?id=725943027795860). To do so, copy the GMC the product feed URL and add it to the relevant section of the selected platform.

- 

To manually change the currency of the feed, go to the Products tab in GMC, click Manage product sources, and choose a Products source. Navigate to the Data source setup tab, click Show advanced options, and choose a Currency.

- 

Create as many feeds as needed, and on the GMC dashboard, create several Product sources. To do so, expand the** Products & store menu, go to Products, click the** Add products dropdown menu, and select Add another product source.

See also

- 

[ Google Merchant Center Product Feed Specifications](https://support.google.com/merchants/answer/7052112)

- 

[Amazon Connector](../../sales/sales/amazon_connector.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/google_merchant_center.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../elearning.html)|
- [previous](performance.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [eCommerce](../ecommerce.html)»
- [Google Merchant Center]()