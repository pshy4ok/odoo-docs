> Source: https://www.odoo.com/documentation/19.0/developer/howtos/website_themes/translations.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/website_themes/translations.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/website_themes/translations.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/website_themes/translations.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/website_themes/translations.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/website_themes/translations.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/website_themes/translations.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/website_themes/translations.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/website_themes/translations.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/website_themes/translations.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/website_themes/translations.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/website_themes/translations.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/website_themes/translations.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/website_themes/translations.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/website_themes/translations.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/website_themes/translations.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/website_themes/translations.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/website_themes/translations.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/website_themes/translations.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/website_themes/translations.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/website_themes/translations.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](going_live.html)|
- [previous](forms.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Translations]()

# Translations[](#translations)

With Odoo, you can translate your website into different languages.

In this chapter, you will learn how to:

- 

Translate the content of a module.

- 

Import and export translations.

- 

Integrate translations to a module.

## Frontend[](#frontend)

To translate your pages with the Website Builder, go to your website and click on the language selector to switch to it. If your website was never translated to the target language, click Add a language…, select it in the pop-up window, and click Add.

Click Translate to start translating. Depending on the language, some text is automatically translated and highlighted in green, while everything that should be translated manually is highlighted in yellow.

However, you have to understand what’s happening under the hood when you translate something through the Website Builder.

### Default pages[](#default-pages)

Odoo creates a base view once the Website is installed. If you edit the page with the Builder, a duplicated view will be created and all your modifications will be saved into this one (and your translations also). The only exception concerns the homepage (by default, Odoo creates a base and duplicated view even before you’ve edited anything).

We recommend to be very careful about the order in which you will carry out translations or modifications in the source language, either if you created the page through the Website Builder or through the source code with a record. Note that every single modification of the source language (`Edit master`) will break the link between the source language and the existing translations. In other words, you’ll have to re-create the translations if you edit the source language.

### Translatable strings[](#translatable-strings)

#### t-att- / t-attf-[](#t-att-t-attf)

If you want to set a translatable string, use preferably` t-attf-`instead of` t-att-`whenever possible.

**Example**

 To write “Hello* username*”, you can do it in the following way:

```
<div t-attf-title="Hello #{user.name}" />

```

Warning

 You could also achieve the same result with an` t-att-title` like the example below. However, the result won’t be considered natively as a translatable string:

```
<div t-att-title="'Hello' + user.name" />

```

#### Exception: t-value / t-valuef[](#exception-t-value-t-valuef)

`t-value` and` t-valuef` are a bit different. None of them are explicitly translatable, so you could write something like this:

```
<t t-set=”additional_title”>My Page Title Shown in the Browser Tab</t>

```

As we are writing XML context, text located between two XML tags are translatable.

#### Mixing translatable and non-translatable[](#mixing-translatable-and-non-translatable)

In a situation where we need to set a translatable text in only one single place:

```
<t t-set=”title”>Foo</t>

```

And then we need to call it in different locations:

```
<div t-att-title=”label” />
...
<nav t-att-title=”label” />

```

Here we just called the translatable content into a non-translatable attribute (`t-att-title`). So the` t-att-title` is not translatable but the casted variable is.

## Backend[](#backend)

Translating pages directly from the backend allows you to translate several languages at the same time. To do so, go to Settings ‣ Technical ‣ User Interface: Views, search for the name of the page you want to translate, and click the Edit Translations button.

## Export[](#export)

Once you are done translating, you need to export the translations to integrate them into your module. To export everything at once, open your database, activate[ developer mode](../../../applications/general/developer_mode.html#developer-mode), and go to Settings ‣ Translations ‣ Export Translation. Select the Language you translated,*PO File* under File Format, and* website_airproof* as the Apps To Export.

Download the file and move it to the` i18n` folder. If needed, you can manually edit the`.po` file afterward.

## PO file[](#po-file)

You can translate directly by editing a`.po` file or creating the file yourself. Check out the[ translating modules documentation](../translations.html)to write your translations.
`/website_coconuts/i18n/fr_BE.po`[](#id1)

```
#. module: website_airproof
#: model_terms:ir.ui.view,arch_db:website_airproof.s_custom_snippet
msgid "..."
msgstr "..."

```

## Import[](#import)

To import your translation files into Odoo, go to Settings ‣ Translations ‣ Import Translation and upload them.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/website_themes/translations.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](going_live.html)|
- [previous](forms.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Translations]()