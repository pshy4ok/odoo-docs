> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/configuration/translate.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/configuration/translate.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/configuration/translate.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/configuration/translate.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/configuration/translate.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/configuration/translate.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/configuration/translate.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/configuration/translate.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/configuration/translate.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/configuration/translate.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/configuration/translate.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/configuration/translate.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/configuration/translate.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/configuration/translate.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/configuration/translate.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/configuration/translate.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/configuration/translate.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/configuration/translate.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/configuration/translate.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/configuration/translate.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/configuration/translate.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](multi_website.html)|
- [previous](cookies_bar.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Translations]()

# Translations[](#translations)

Your website can be translated into multiple languages, allowing visitors to view its content in their preferred language.

## Configuration[](#configuration)

Before translating a website into one or more languages,[install them on the database](../../../general/users/language.html). To do so:

- 

Go to Website ‣ Configuration ‣ Settings.

- 

Under the General section, click** Install new languages.

- 

In the dialog box, select one or more Languages from the dropdown menu, click Add, then Close.

Next, add the installed language(s) to the website by selecting them under the Languages field and clicking Save.

Tip

 To remove a language from a website, click the**(Delete)icon next to it.

## Language selector[](#language-selector)

Once another language is added to a website, the language selector is displayed in the website’s header and footer, allowing visitors to switch between languages.

Tip

- 

 Refresh your browser if the language selector or a language option does not appear.

- 

If the visitor’s browser language is not available, the website will use the website’s default language. To edit it, go to Website ‣ Configuration ‣ Settings. Under the General section, select the language using the Default field.

To hide or customize the appearance of one of the language selectors, open the website in the default language, click Edit, then select the language selector.

- 

To edit the header’s language selector:

  - 

In the sidebar, scroll down to the Language Selector section.

  - 

Set the Style to Dropdown or Inline.

  - 

Set the Label to Text,Flag,Flag and Text,Code, or Flag and Code.

  - 

Click Save.

Tip

 To hide the language selector in the header, go to the Show/Hide Elements section and click the**(Language selector) button next to the Actions field.

- 

To edit the footer’s language selector:

  - 

Set the Language selector field to Dropdown,Inline, or None.

  - 

Set the Label to Text,Flag,Flag and Text,Code, or Flag and Code.

  - 

Click Save.

Tip

 You can[ display or hide website elements](../web_design/visibility.html#website-visibility-conditions)based on the website’s language.

## Translate a page[](#translate-a-page)

To translate a website page, switch to the language to translate and click Edit ‣ Translate in the top-right corner to activate the translation mode.

Note

- 

 In this mode, only translatable text can be edited. Any other type of modification with the website builder must be carried out while using the default language.

- 

Depending on the language added, some default content may already be translated. However, the content you added manually should be translated using the Translate feature.

- 

When text is highlighted in green, it indicates that it has already been translated (manually or automatically). When text is highlighted in yellow, it indicates that it has not been translated.

Click the green button next to the Translated to field to automatically translate all text highlighted in yellow. You can also manually translate or adapt text, whether it is highlighted in green or yellow, by selecting it and editing it. Click Save when you are done translating.

Tip

- 

 The core URL structure remains consistent across languages, while specific elements like product names or categories are translated. For example,`https://www.mywebsite.com/shop/product/my-product-1` is the default version of a product page, while` https://www.mywebsite.com/fr/shop/product/mon-produit-1` is the translated version of the same product page. The structure (`/shop/product/`) remains unchanged, but the product name (`my-product`) is translated (`mon-produit`).

- 

Some elements can also be translated from the backend (e.g., product names).

### Translate SEO-related elements[](#translate-seo-related-elements)

To translate an[ image’s alt tag](../structure/seo.html#seo-images)(i.e., the image’s Description field) and title tag (i.e., the image’s Tooltip field), switch to the language to translate, click Edit ‣ Translate, and select the image. In the Translate Attribute box, enter the translation for the alt and/or the title tags.

To add translated[ meta tags](../structure/seo.html#seo-meta-tags), go to Website ‣ Site ‣ Optimize SEO. In the Keywords section, select the language and add the keywords.

Note

 When viewing a website in its default language, all keywords are displayed, regardless of their language. However, when viewing a website in another language, only the keywords relevant to that language are displayed.

See also

[ Search Engine Optimization](../structure/seo.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/configuration/translate.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](multi_website.html)|
- [previous](cookies_bar.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Configuration](../configuration.html)»
- [Translations]()