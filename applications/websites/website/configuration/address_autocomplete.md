> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/configuration/address_autocomplete.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/configuration/address_autocomplete.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/configuration/address_autocomplete.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/configuration/address_autocomplete.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/configuration/address_autocomplete.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/configuration/address_autocomplete.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/configuration/address_autocomplete.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/configuration/address_autocomplete.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/configuration/address_autocomplete.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/configuration/address_autocomplete.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/configuration/address_autocomplete.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/configuration/address_autocomplete.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/configuration/address_autocomplete.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/configuration/address_autocomplete.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/configuration/address_autocomplete.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/configuration/address_autocomplete.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/configuration/address_autocomplete.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/configuration/address_autocomplete.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/configuration/address_autocomplete.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/configuration/address_autocomplete.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/configuration/address_autocomplete.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](google_search_console.html)|
- [previous](domain_names.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Address autocomplete]()

# Address autocomplete[](#address-autocomplete)

You can use the Google Places API on your website to ensure that your users’ delivery addresses exist and are understood by the carrier. The Google Places API allows developers to access detailed information about places using HTTP requests. The autocompletion predicts a list of places when the user starts typing the address.

See also

- 

[ Google Maps Platform](https://mapsplatform.google.com/maps-products)

- 

[Google Developers Documentation: Google Places API](https://developers.google.com/maps/documentation/places/web-service/autocomplete)

To do so, go to Website ‣ Configuration ‣ Settings and enable Address Autocomplete in the SEO section.

Insert your Google Places API key in the API Key field. If you don’t have one, create yours on the[ Google Cloud Console](https://console.cloud.google.com/getting-started)and follow these steps.

## Step 1: Enable the Google Places API[](#step-1-enable-the-google-places-api)

**Create a New Project:**To enable the** Google Places API**, you first need to create a project. To do so, click Select a project in the top left corner,New Project, and follow the prompts to set up your project.

**Enable the Google Places API:**Go to the Enabled APIs & Services and click+ ENABLE APIS AND SERVICES.Search for“Places API”and select it. Click on the“Enable”button.

Note

 Google’s pricing depends on the number of requests and their complexity.

## Step 2: Create API Credentials[](#step-2-create-api-credentials)

Go to[ APIs & Services –> Credentials](https://console.cloud.google.com/apis/credentials).

**Create credentials:**To create your credentials, go to Credentials, click Create Credentials, and select API key.

Restrict the API Key (Optional)

For security purposes, you can restrict the usage of your API key. You can go to the API restrictions section to specify which APIs your key can access. For the Google Places API, you can restrict it to only allow requests from specific websites or apps.

Important

- 

 Save Your API Key: copy your API key and securely store it.

- 

Do not share it publicly or expose it in client-side code.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/configuration/address_autocomplete.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](google_search_console.html)|
- [previous](domain_names.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Address autocomplete]()