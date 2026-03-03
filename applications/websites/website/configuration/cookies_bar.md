> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/configuration/cookies_bar.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/configuration/cookies_bar.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/configuration/cookies_bar.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/configuration/cookies_bar.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/configuration/cookies_bar.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/configuration/cookies_bar.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/configuration/cookies_bar.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/configuration/cookies_bar.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/configuration/cookies_bar.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/configuration/cookies_bar.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/configuration/cookies_bar.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/configuration/cookies_bar.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/configuration/cookies_bar.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/configuration/cookies_bar.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/configuration/cookies_bar.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/configuration/cookies_bar.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/configuration/cookies_bar.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/configuration/cookies_bar.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/configuration/cookies_bar.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/configuration/cookies_bar.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/configuration/cookies_bar.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](translate.html)|
- [previous](google_search_console.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Cookies bar]()

# Cookies bar[](#cookies-bar)

**Cookies** are small text files sent to your device when you visit a website. They are processed and stored by your browser and record visitor information like login details, preferences, and browsing history.**Essential cookies** are necessary for the website to function, while** optional cookies** are used to analyze behavior or display ads.

Data protection laws require notifying visitors about data collection methods and purposes.**Cookies bar** fulfill this obligation by informing visitors on their first visit and allowing them to decide whether to store all or only essential cookies on their device.

Note

- 

 Cookies bars are required to obtain visitors’ consent for optional cookies only. Consent is not required for essential cookies.

- 

Odoo is compliant with[ Google consent mode v2](https://support.google.com/tagmanager/answer/13695607).

## Configuration[](#configuration)

To add a cookies bar on your website, go to Website ‣ Configuration ‣ Settings and enable Cookies Bar in the Tracking & SEO section. This activates Block tracking 3rd-party services by default, including social media, video hosting platforms, and Google services. Click Add domains to the block list to include other external websites. These services remain blocked on your website until visitors accept optional cookies.

Note

 Using third-party cookies without a cookies bar does not prevent them from being triggered. Only the presence of a cookie bar** and** the visitor’s refusal ensure that these cookies are blocked.

## Cookies policy[](#cookies-policy)

When you enable the cookies bar for your website, Odoo creates the** Cookie Policy** page (`/cookie-policy`) containing a list of cookies set by default, with their purpose and examples.
 | 

Category
 | 

 Role
 | 

 Name
 | 

 Essential - Session & Security
 | 

 Authenticate visitors, protect visitor data and allow the website to deliver the services visitors expects, such as maintaining the content of their cart, or allowing file uploads. The website will not work properly without these cookies.
 | 

session_id (Odoo)
 | 

Essential - Preferences
 | 

 Remember information about the preferred look or behavior of the website, such as the preferred language or region. The website will continue to function without these cookies, but the visitor’s experience may be affected.
 | 

frontend_lang (Odoo)
 | 

Optional - Interaction History
 | 

 Collect information about your interactions with the website, the pages you’ve seen, and any specific marketing campaign that brought you to the website. The website will work without these cookies, but some features or services may not perform optimally.
 | 

im_livechat_previous_operator (Odoo), utm_campaign (Odoo), utm_source (Odoo), utm_medium (Odoo)
 | 

Optional - Advertising & Marketing
 | 

 Make advertising more engaging to visitors and more valuable to publishers and advertisers, such as providing more relevant ads when you visit other websites that display ads or to improve reporting on ad campaign performance. Note that some third-party services may install additional cookies on your browser in order to identify you.
 | 

__gads (Google), __gac (Google)
 | 

Optional - Analytics
 | 

 Understand how visitors engage with the website, via Google Analytics. The website will still work without these cookies.
 | 

_ga (Google), _gat (Google), _gid (Google), _gac_* (Google)

Note

 It is not possible to let visitors customize or select which optional cookies they want to allow.

Tip

 You could add a link to this page in your website’s footer, for example.

### Edit the Cookies policy page[](#edit-the-cookies-policy-page)

To access it, click the Cookie Policy hyperlink in the cookies bar or open the page from Website ‣ Site ‣ Pages.

To adapt the content of the page according to your needs, click the Edit button.

Note

 You have to list every cookie you added yourself on the`/cookie-policy` page including their name, role, category and duration.

Tip

 To check the duration of cookies, use your browser’s developer tools.

See also

[ Pages](../structure/pages.html)

## Customization[](#customization)

To adapt the display of the cookies bar on your website, click Edit on the website editor, go to the Invisible Elements section at the bottom of the panel, and click Cookies Bar. You can modify the Layout and Size of the cookies bar, and enable Backdrop to gray out the page in the background when the cookies bar is displayed on the screen.

Click anywhere in the building block to further customize the appearance of the cookies bar using Block,Column and/or Inline Text customization options.

To edit the contents of the cookies bar (i.e., the consent message), click directly in the building block.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/configuration/cookies_bar.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](translate.html)|
- [previous](google_search_console.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Cookies bar]()