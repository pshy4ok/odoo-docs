> Source: https://www.odoo.com/documentation/19.0/developer/howtos/website_themes.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/website_themes.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/website_themes.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/website_themes.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/website_themes.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/website_themes.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/website_themes.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/website_themes.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/website_themes.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/website_themes.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/website_themes.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/website_themes.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/website_themes.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/website_themes.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/website_themes.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/website_themes.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/website_themes.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/website_themes.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/website_themes.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/website_themes.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/website_themes.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](website_themes/setup.html)|
- [previous](frontend_owl_components.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [How-to guides](../howtos.html)»
- [Website themes]()

# Website themes[](#website-themes)

The Odoo Website Builder is an excellent tool for creating a website fully integrated with other Odoo apps. Using the theme’s options and building blocks is easy and allows you to personalize your web presence the way you want. However, you can take things even further.

In this documentation, you will learn to completely customize your website without touching Odoo’s core files, and this way, preserve the editing options of the Website Builder.

The information compiled in this documentation is based on our past experiences - both failures and successes. We invite you to use it as a base to build your own website and adapt it to your needs.

- [Setup](#)
  - [Install](website_themes/setup.html#install)
  - [Databases](website_themes/setup.html#databases)
  - [Getting started](website_themes/setup.html#getting-started)
- [Theming](#)
  - [Theme module](website_themes/theming.html#theme-module)
  - [Default options](website_themes/theming.html#default-options)
  - [Assets](website_themes/theming.html#assets)
- [Layout](#)
  - [Default](website_themes/layout.html#default)
  - [XPath](website_themes/layout.html#xpath)
  - [QWeb](website_themes/layout.html#qweb)
  - [Custom fields](website_themes/layout.html#custom-fields)
  - [Background](website_themes/layout.html#background)
  - [Header](website_themes/layout.html#header)
  - [Footer](website_themes/layout.html#footer)
  - [Copyright](website_themes/layout.html#copyright)
  - [Drop zone](website_themes/layout.html#drop-zone)
  - [Responsive](website_themes/layout.html#responsive)
- [Navigation](#)
  - [Default](website_themes/navigation.html#default)
  - [Menu item](website_themes/navigation.html#menu-item)
  - [Dropdown menu](website_themes/navigation.html#dropdown-menu)
  - [Mega menu](website_themes/navigation.html#mega-menu)
- [Pages](#)
  - [Default pages](website_themes/pages.html#default-pages)
  - [Theme pages](website_themes/pages.html#theme-pages)
- [Media](#)
  - [Images](website_themes/media.html#images)
  - [Videos](website_themes/media.html#videos)
  - [Icons](website_themes/media.html#icons)
- [Building blocks](#)
  - [File structure](website_themes/building_blocks.html#file-structure)
  - [Layout](website_themes/building_blocks.html#layout)
  - [Compatibility system](website_themes/building_blocks.html#compatibility-system)
  - [Custom snippet](website_themes/building_blocks.html#custom-snippet)
- [Shapes](#)
  - [Background shapes](website_themes/shapes.html#background-shapes)
- [Gradients](#)
  - [Standard](website_themes/gradients.html#standard)
  - [Custom](website_themes/gradients.html#custom)
- [Animations](#)
  - [On appearance](website_themes/animations.html#on-appearance)
  - [On scroll](website_themes/animations.html#on-scroll)
  - [On hover](website_themes/animations.html#on-hover)
- [Forms](#)
  - [Default form](website_themes/forms.html#default-form)
  - [Actions](website_themes/forms.html#actions)
  - [Success](website_themes/forms.html#success)
- [Translations](#)
  - [Frontend](website_themes/translations.html#frontend)
  - [Backend](website_themes/translations.html#backend)
  - [Export](website_themes/translations.html#export)
  - [PO file](website_themes/translations.html#po-file)
  - [Import](website_themes/translations.html#import)
- [Going live](#)
  - [Module import](website_themes/going_live.html#module-import)
  - [What’s next?](website_themes/going_live.html#what-s-next)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/website_themes.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](website_themes/setup.html)|
- [previous](frontend_owl_components.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [How-to guides](../howtos.html)»
- [Website themes]()