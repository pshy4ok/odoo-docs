> Source: https://www.odoo.com/documentation/19.0/developer/tutorials/website_theme/06_going_live.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/tutorials/website_theme/06_going_live.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/tutorials/website_theme/06_going_live.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/tutorials/website_theme/06_going_live.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/tutorials/website_theme/06_going_live.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/tutorials/website_theme/06_going_live.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/tutorials/website_theme/06_going_live.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/tutorials/website_theme/06_going_live.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/tutorials/website_theme/06_going_live.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/tutorials/website_theme/06_going_live.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/tutorials/website_theme/06_going_live.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/tutorials/website_theme/06_going_live.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/tutorials/website_theme/06_going_live.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/tutorials/website_theme/06_going_live.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/tutorials/website_theme/06_going_live.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/tutorials/website_theme/06_going_live.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/tutorials/website_theme/06_going_live.html)

- [Master](https://www.odoo.com/documentation/master/developer/tutorials/website_theme/06_going_live.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/tutorials/website_theme/06_going_live.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/tutorials/website_theme/06_going_live.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/tutorials/website_theme/06_going_live.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../../howtos.html)|
- [previous](05_dynamic_templates.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Build a website theme](../website_theme.html)»
- [Chapter 6 - Going live]()

# Chapter 6 - Going live[](#chapter-6-going-live)

## Translations[](#translations)

Congratulations! Your client has a beautifully designed homepage and contact page, and the eCommerce is fully adapted to the Airproof design. Amazing!

Now, the client wants the website translated into French. To do so:

- 

Add French to the website in the settings and enable the language switcher in the header via presets.

- 

Then for the translation itself, you have two options. We shall therefore test both:

  - 

Translate the content of the homepage carousel through the backend.

  - 

But for the menu, make the translations through the frontend.

- 

Export the French`.po` file for your Airproof module and place it in the`/i18n` translations folder.

- 

If you would like, you can add more translations directly by editing the`.po` file. (Using Poedit software, your code editor, or another translation tool.)

See also

 See reference documentation on[ Backend](../../howtos/website_themes/translations.html#website-themes-translations-backend)and[ Frontend](../../howtos/website_themes/translations.html#website-themes-translations-frontend)translations, and how to[ Export](../../howtos/website_themes/translations.html#website-themes-translations-export)them.

Note

- 

 Be careful when using Poedit, as it doesn’t handle tags with styles well and generates an`.mo` file.

- 

To see the changes made directly via the`.po` file, you will need to manually import the file.

Take a look at what the file[ i18n/fr_BE.po](https://github.com/odoo/tutorials/blob/19.0/website_airproof/i18n/fr_BE.po)of our Airproof example looks like.

## Module import[](#module-import)

Great job! The website is now completely finished and your module is ready for installation in the client’s SaaS database.

Just before that, test the import process on a new database.

See also

 See reference documentation on how to[ deploy a module](../../howtos/website_themes/going_live.html)on an Odoo SaaS database.

Tip

- 

 Ensure the` base_import_module` is installed on the database before the module installation.

- 

Verify all required applications are installed.

- 

Skip the theme installation steps and start from scratch.

- 

Manually import translations after module installation, as they won’t apply automatically.

## Conclusion[](#conclusion)

Congratulations on completing the** Build a module for a website theme** tutorial! You’ve successfully navigated through every stage, from setting up your development environment to launching a fully customized Odoo website theme.

Throughout this journey, you’ve mastered:
✅**Theme module creation**- setting up the structure, declaring Odoo and Bootstrap variables.
✅**Website building**- creating pages, adding media, and constructing dynamic building blocks.
✅**Advanced customization**- implementing custom SCSS, JavaScript, headers, footers, and unique design elements.
✅**Visual enhancements**- designing background shapes, gradients, and animations for an engaging user experience.
✅**eCommerce optimization**- adapting shop and product templates for a seamless shopping experience.
✅**Final preparations**- managing translations and ensuring a smooth module import.
With these skills, you’re now ready to design and develop professional, fully customized website themes. Well done!
We can’t wait to see the amazing themes you’ll create in the future.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/tutorials/website_theme/06_going_live.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../../howtos.html)|
- [previous](05_dynamic_templates.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Build a website theme](../website_theme.html)»
- [Chapter 6 - Going live]()