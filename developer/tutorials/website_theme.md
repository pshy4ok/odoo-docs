> Source: https://www.odoo.com/documentation/19.0/developer/tutorials/website_theme.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/tutorials/website_theme.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/tutorials/website_theme.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/tutorials/website_theme.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/tutorials/website_theme.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/tutorials/website_theme.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/tutorials/website_theme.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/tutorials/website_theme.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/tutorials/website_theme.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/tutorials/website_theme.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/tutorials/website_theme.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/tutorials/website_theme.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/tutorials/website_theme.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/tutorials/website_theme.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/tutorials/website_theme.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/tutorials/website_theme.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/tutorials/website_theme.html)

- [Master](https://www.odoo.com/documentation/master/developer/tutorials/website_theme.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/tutorials/website_theme.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/tutorials/website_theme.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/tutorials/website_theme.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](website_theme/01_theming.html)|
- [previous](pdf_reports.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [Tutorials](../tutorials.html)»
- [Build a website theme]()

# Build a website theme[](#build-a-website-theme)
For this project, we’ll collaborate on creating a custom website theme fully integrated with Odoo.
Our client, Airproof, has provided their latest design for their waterproof drone e-commerce, which we’ll replicate.

To start, you must have[ installed Odoo locally](../../administration/on_premise/source.html). You will also need some knowledge in:

- 

XML

- 

 JavaScript (not mandatory)

- 

Bootstrap 5.1.3

- 

 SCSS

- 

 QWeb (Odoo’s own templating system)

- 

OWL (JavaScript framework, not mandatory)
**Goal**
 Replicate the Airproof design.
In the` README.md` of the[ Airproof module](https://github.com/odoo/tutorials/blob/19.0/website_airproof), you can find the various Airproof designs that you will replicate throughout the different exercises in this tutorial.
You can also find all the code necessary for creating the Airproof website there. You should also obtain this by the end of the tutorial. It is recommended to try solving the exercices first without looking at the solution!
**Don’t go too fast!**
Follow the exercises step by step and you will reach the final design at the end of the tutorial.

Throughout this tutorial, you will find “See also” sections leading to parts of the[ How-to guide: Website themes](../howtos/website_themes.html)documentation. Be sure to read this documentation thoroughly each time! With it, you will find the solution to every exercise.

Ready? Let’s get started!

- [Chapter 1 - Theming](#)
  - [Setup](website_theme/01_theming.html#setup)
  - [Build your module structure](website_theme/01_theming.html#build-your-module-structure)
  - [Declare Odoo variables](website_theme/01_theming.html#declare-odoo-variables)
  - [Declare Bootstrap variables](website_theme/01_theming.html#declare-bootstrap-variables)
  - [Define presets](website_theme/01_theming.html#define-presets)
- [Chapter 2 - Build your website](#)
  - [Create a page](website_theme/02_build_website.html#create-a-page)
  - [Add a media](website_theme/02_build_website.html#add-a-media)
  - [Add building blocks](website_theme/02_build_website.html#add-building-blocks)
  - [Navigation](website_theme/02_build_website.html#navigation)
- [Chapter 3 - Customisation, Part I](#)
  - [Add custom SCSS](website_theme/03_customisation_part1.html#add-custom-scss)
  - [Add custom JS](website_theme/03_customisation_part1.html#add-custom-js)
  - [Create a custom header](website_theme/03_customisation_part1.html#create-a-custom-header)
  - [Create a custom footer](website_theme/03_customisation_part1.html#create-a-custom-footer)
  - [Create your custom building blocks](website_theme/03_customisation_part1.html#create-your-custom-building-blocks)
  - [Create a new dynamic snippets template](website_theme/03_customisation_part1.html#create-a-new-dynamic-snippets-template)
- [Chapter 4 - Customisation, Part II](#)
  - [Create a custom background shape](website_theme/04_customisation_part2.html#create-a-custom-background-shape)
  - [Create a custom gradient](website_theme/04_customisation_part2.html#create-a-custom-gradient)
  - [Animations](website_theme/04_customisation_part2.html#animations)
  - [Forms](website_theme/04_customisation_part2.html#forms)
  - [Create a page template](website_theme/04_customisation_part2.html#create-a-page-template)
- [Chapter 5 - Dynamic templates](#)
  - [Adapt the shop template](website_theme/05_dynamic_templates.html#adapt-the-shop-template)
  - [Adapt the product page template](website_theme/05_dynamic_templates.html#adapt-the-product-page-template)
- [Chapter 6 - Going live](#)
  - [Translations](website_theme/06_going_live.html#translations)
  - [Module import](website_theme/06_going_live.html#module-import)
  - [Conclusion](website_theme/06_going_live.html#conclusion)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/tutorials/website_theme.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](website_theme/01_theming.html)|
- [previous](pdf_reports.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [Tutorials](../tutorials.html)»
- [Build a website theme]()