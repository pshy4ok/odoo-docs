> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/configuration/google_search_console.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/configuration/google_search_console.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/configuration/google_search_console.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/configuration/google_search_console.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/configuration/google_search_console.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/configuration/google_search_console.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/configuration/google_search_console.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/configuration/google_search_console.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/configuration/google_search_console.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/configuration/google_search_console.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/configuration/google_search_console.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/configuration/google_search_console.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/configuration/google_search_console.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/configuration/google_search_console.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/configuration/google_search_console.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/configuration/google_search_console.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/configuration/google_search_console.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/configuration/google_search_console.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/configuration/google_search_console.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/configuration/google_search_console.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/configuration/google_search_console.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](cookies_bar.html)|
- [previous](address_autocomplete.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Google Search Console]()

# Google Search Console[](#google-search-console)

Google Search Console is a free web service provided by Google that allows website owners to monitor, maintain, and troubleshoot their site’s presence in Google Search results. It offers valuable insights into how Google views and interacts with your site, helping you optimize its performance.

To enable Google Search Console for your website, go to[ Google Search Console](https://search.google.com/search-console/welcome). Then, select the property type[ Domain property](#gsc-domain)or[ URL prefix property](#gsc-url-prefix).

## Domain property[](#domain-property)

A domain property in Search Console tracks all versions of your website, including subdomains and protocols (http/https). This comprehensive view allows you to analyze your overall website’s search performance and make informed decisions to optimize its visibility. Enter the domain, e.g.,`example.com` and click Continue.

Note

- 

 The domain property type can only be verified via[ DNS record](https://support.google.com/webmasters/answer/9008080?hl=en#domain_name_verification&zippy=%2Chtml-tag).

- 

Google suggests creating at least one domain property to represent your site, as it is the most complete view of your website information.

## URL prefix property[](#url-prefix-property)

This type of verification is usually simpler as you have multiple verification methods, such as using your existing Google Analytics or Tag Manager account. It also makes sense to view a section of your website separately. For example, if you work with a consultant on a specific part of your website, you might want to verify this part separately to limit access to your data. Enter the URL, e.g.,`https://example.odoo.com/`and click Continue.

## Site ownership verification[](#site-ownership-verification)

Before using Google Search Console for your website, you must verify your site ownership. This verification process is a security measure that protects both you and Google. It ensures that only authorized users have access to sensitive data and that you have control over how your website is treated in Google Search.

Five methods are available to do this:

- 

[HTML file upload](#gsc-html-file-upload)

- 

[DNS record](https://support.google.com/webmasters/answer/9008080?hl=en#domain_name_verification&zippy=%2Chtml-tag)

- 

[HTML tag](https://support.google.com/webmasters/answer/9008080?hl=en#meta_tag_verification&zippy=%2Chtml-tag)

- 

[Google Analytics tracking code](https://support.google.com/webmasters/answer/9008080?hl=en#google_analytics_verification)

- 

[Google Tag Manager container snippet](https://support.google.com/webmasters/answer/9008080?hl=en#google_tag_manager_verification)

Note

 The best method for you depends on your comfort level and technical expertise. For beginners, using a file upload or HTML tag might be easiest. Those options are convenient if you already use[ Google Analytics](../reporting/analytics.html#analytics-google-analytics)or[ Google Tag Manager](../reporting/analytics.html#analytics-google-tag-manager). You need to access your domain registrar’s settings for domain verification.

### HTML file upload[](#html-file-upload)

This method involves uploading an HTML file provided by Google containing the verification code you have to put in your Odoo’s Website Settings. Google verifies ownership by checking for this code.

- 

Once you added your website URL under the URL prefix option and clicked continue, expand the HTML file section where you find a download** button.

- 

Download your HTML verification file and copy the verification code (e.g.,`google123abc.html`).

- 

In your Odoo database, go to Website ‣ Configuration ‣ Settings, and enable Google Search Console in the SEO section. Paste the verification code (e.g.,`google123abc.html`) in the dedicated field.

- 

In Google Search Console, click Verify. If you perform the steps above correctly, verification should be done immediately.

### HTML tag[](#website-google-search-console-html-tag)

This method involves copying a meta tag provided by Google and pasting it into your Odoo website. To verify your site ownership using an HTML tag, follow these instructions:

- 

Expand the HTML tag section.

- 

Copy the HTML tag to clipboard.

- 

On your Odoo website, click Edit in the upper-right corner, go to the Theme tab, scroll down to the Advanced section, then click<head> and </body>next to Code Injection. Paste the copied tag into the first field (<head>), and click Save.

- 

Return to GSC and click Verify.

See also

[ Domain names](domain_names.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/configuration/google_search_console.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](cookies_bar.html)|
- [previous](address_autocomplete.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Google Search Console]()