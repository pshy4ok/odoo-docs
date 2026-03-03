> Source: https://www.odoo.com/documentation/19.0/developer/howtos/website_themes/going_live.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/website_themes/going_live.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/website_themes/going_live.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/website_themes/going_live.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/website_themes/going_live.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/website_themes/going_live.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/website_themes/going_live.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/website_themes/going_live.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/website_themes/going_live.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/website_themes/going_live.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/website_themes/going_live.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/website_themes/going_live.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/website_themes/going_live.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/website_themes/going_live.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/website_themes/going_live.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/website_themes/going_live.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/website_themes/going_live.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/website_themes/going_live.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/website_themes/going_live.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/website_themes/going_live.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/website_themes/going_live.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../company.html)|
- [previous](translations.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Going live]()

# Going live[](#going-live)

Once all the web design and development work finished, it’s time to deploy it on a development or production database.

## Module import[](#module-import)

### Odoo SaaS[](#odoo-saas)

Follow these steps the first time you import a module:

- 

Create a ZIP file of your module.

- 

Connect to the project database.

- 

Enable the[ developer mode](../../../applications/general/developer_mode.html#developer-mode).

- 

Go to Apps, search for` base_import_module`, and install it if necessary.

- 

Click on Import Module in the menu.

- 

Upload your ZIP file, tick Force init, and click the Import App button.

If you need to re-import a module after making some changes, follow the same steps, but before importing the module, open the developer menu and select Become Superuser. To leave the Superuser mode, log out and log back in.

Important

- 

 Don’t forget to untick Force init if you import a module for the second time. Otherwise, existing data might be lost. ([Related to noupdate=1](pages.html#website-themes-pages-theme-pages-noupdate)).

- 

The ZIP file size must be less than 50 MB.

See also

- 

[ Odoo eLearning: Register a Free Domain Name](https://www.odoo.com/slides/slide/register-a-free-domain-name-1663)

### Odoo.sh[](#odoo-sh)

Go to Apps and click on Update Apps List in the menu. Search for your module in the list and install it.

See also

[ Introduction to Odoo.sh](../../../administration/odoo_sh.html)

## What’s next?[](#what-s-next)

After importing and installing the module and before going live, make sure to check the SEO and redirects as well as your domain name.

See also

** SEO & Redirects**

- 

[ Search Engine Optimization (SEO)](../../../applications/websites/website/structure/seo.html)

- 

[URL redirect mapping](../../../applications/websites/website/structure/pages.html#website-pages-url-redirection)

**Domain name**

- 

[ Configure an existing domain name](../../../applications/websites/website/configuration/domain_names.html#domain-name-existing)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/website_themes/going_live.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../company.html)|
- [previous](translations.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Going live]()