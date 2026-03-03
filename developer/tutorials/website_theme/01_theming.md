> Source: https://www.odoo.com/documentation/19.0/developer/tutorials/website_theme/01_theming.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/tutorials/website_theme/01_theming.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/tutorials/website_theme/01_theming.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/tutorials/website_theme/01_theming.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/tutorials/website_theme/01_theming.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/tutorials/website_theme/01_theming.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/tutorials/website_theme/01_theming.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/tutorials/website_theme/01_theming.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/tutorials/website_theme/01_theming.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/tutorials/website_theme/01_theming.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/tutorials/website_theme/01_theming.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/tutorials/website_theme/01_theming.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/tutorials/website_theme/01_theming.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/tutorials/website_theme/01_theming.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/tutorials/website_theme/01_theming.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/tutorials/website_theme/01_theming.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/tutorials/website_theme/01_theming.html)

- [Master](https://www.odoo.com/documentation/master/developer/tutorials/website_theme/01_theming.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/tutorials/website_theme/01_theming.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/tutorials/website_theme/01_theming.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/tutorials/website_theme/01_theming.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](02_build_website.html)|
- [previous](../website_theme.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Build a website theme](../website_theme.html)»
- [Chapter 1 - Theming]()

# Chapter 1 - Theming[](#chapter-1-theming)

Now that you have Odoo installed and your server is running locally, it’s time to create your own theme module for your website.

## Setup[](#setup)
The first step is to ensure that Odoo is running correctly locally. To do this, use a Shell script to run the server.
In this script, define the database name and install only the` website` module.

See also

 See reference documentation on how to[ run Odoo](../../howtos/website_themes/setup.html#website-themes-setup-getting-started).

## Build your module structure[](#build-your-module-structure)

Now that we know everything is working properly, let’s start building our module.

Based on the following structure, start creating your module that will be used as a theme. This is where you are going to add your XML pages, SCSS, JS, …

See also

 See reference documentation on how to structure your[ Theme module](../../howtos/website_themes/theming.html#theming-module).
Start with the basics :`/data`,`/img`,`/scss`,`/js`.
Don’t forget to add the`__init__.py` and`__manifest__.py` files.

In your`__manifest__.py` file, you can declare your module with the following information:

- 

name (required)

- 

description

- 

 category

- 

 version

- 

 author

- 

 license

- 

 depends

##  Declare Odoo variables[](#declare-odoo-variables)

In the` primary_variables.scss` file, you can override the default Odoo SCSS variables to match your design.

Based on the Airproof design, create your` primary_variables.scss` file and define the following elements:

- 

Headings font family : Space Grotesk

- 

 Content font family : Lato. For this, use these[ 2 woff files](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/fonts).

- 

The color palette name and the 5 main colors that compose it:`#000000`,`#BBE1FA`,`#CEF8A1`,`#FFFFFF`,`#0B8EE6`

- 

 Header & Footer : Use one of the default templates for the moment, we will create a custom header later.

See also

 See reference documentation on how to use[ primary variables](../../howtos/website_themes/theming.html#theming-module-variables), as well as a list of all[ primary variables](https://github.com/odoo/odoo/blob/19.0/addons/website/static/src/scss/primary_variables.scss)available.
Restart your script to immediately see the application of your changes.
Don’t forget to add the path to your manifest in the script and set your module as the app to install.

To ensure your changes are applied correctly, log in to your website and check that your color palette includes your specified colors.

Tip

 You will need to override more variables to replicate the Airproof design. Remember to add them throughout the creation of your website.

Note

 For font families you can either use[ Google fonts](https://fonts.google.com/)(via URL) or add your own[ fonts](../../howtos/website_themes/theming.html#theming-module-variables-fonts-custom).

To complete this exercise, you need to:

- 

Create your` primary_variables.scss` file. You can find all the necessary information in the[ primary_variables.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/primary_variables.scss)file from our example module.

- 

Load your custom font in a[ font.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/font.scss)file.

- 

Declare the 2 files you just created in`__manifest__.py` as indicated in the documentation.

- 

Install your module via your script. In our example, it looks like this:

```
./odoo-bin --addons-path=../enterprise,addons,../myprojects --db-filter=theming -d theming
--without-demo=all -i website_airproof --dev=xml

```

## Declare Bootstrap variables[](#declare-bootstrap-variables)

On top of the default Odoo variables, you can also redefine the Bootstrap variables. Bootstrap is a front-end framework which is included by default in Odoo.

Based on the Airproof design, define the following elements:

- 

Headings font sizes :

  - 

h1 : 3.125rem

  - 

 h2 : 2.5rem

  - 

 h3 : 2rem

  - 

 h4 : 1.75rem

  - 

 h5 : 1.5rem

  - 

 h6 : 1.25rem

  - 

 Display 1 : 6.25rem (Who will be useful for the main title of your homepage)

- 

Inputs border radius : 10px

- 

 Inputs border color : black

- 

 Inputs border width : 1px

- 

 Large buttons border radius : 0px 10px 10px 10px

 See also

- 

 See reference documentation on how to use[ Bootstrap variables](../../howtos/website_themes/theming.html#theming-module-bootstrap).

- 

A list of all[ Bootstrap variables](https://github.com/odoo/odoo/blob/19.0/addons/web/static/lib/bootstrap/scss/_variables.scss)used by Odoo.

- 

And[ Bootstrap framework](https://getbootstrap.com/docs/4.6/getting-started/introduction/)official documentation.

Tip

- 

 You will need to override more variables to replicate the Airproof design. Remember to add them throughout the creation of your website.

- 

Make it a habit to regularly check locally that your changes have been successfully applied and have not caused any errors.

To complete this exercise, you need to:

- 

Create your` bootstrap_overridden.scss` file. You can find all the necessary information in the[ bootstrap_overridden.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/bootstrap_overridden.scss)file from our example module.

- 

Declare your file in the`__manifest__.py` as indicated in the documentation.

## Define presets[](#define-presets)

In addition to the variables we have just covered, you can also activate specific views to modify the design.

Add your` presets.xml` file and based on the Airproof design, activate the appropriate views to meet the following client requests:

- 

Deactivate the Call-to-action in the header.

- 

Deactivate the wishlist feature in the shop but activate it on the product page.

- 

On the shop page, activate the filtering by categories only on the left side.

See also
 See how you can define your[ presets](../../howtos/website_themes/theming.html#theming-module-views-presets).
To start writing your file, follow the instructions for any Odoo XML page described in[ Layout](../../howtos/website_themes/layout.html).

Tip

- 

 To complete the exercise, you need to install the** eCommerce**(`website_sale`) and** wishlist**(`website_sale_whishlist`) applications.**Be careful!**Referencing an application in your code that hasn’t been installed will result in an error.

- In order to find the templates to activate or not, go to the source code:`odoo/addons/website/views/**`.
For example, you can find all the templates for the header in[ website_templates.xml](https://github.com/odoo/odoo/blob/19.0/addons/website/views/website_templates.xml).

- 

To see the effect of your presets, add some** products**(*Airproof Mini*,*Airproof Robin*,*Warranty*,*Charger cable*) and create** eCommerce categories**(*Warranties*,*Accessories*, and* Drones* with* Camera drones* and* Waterproof drones*) in the database. You will find the[ product images here](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/content).

- 

You will need to activate more views to replicate the Airproof design. Remember to add them throughout the creation of your website.

To deactivate the Call-to-action:

- 

The view you have to find is in` odoo/addons/website/views/website_templates.xml l:2113`

- 

 Create your` presets.xml` file with the right records
`/website_airproof/data/presets.xml`[](#id1)

```
<?xml version="1.0" encoding="utf-8"?>
<odoo>
   <!-- Disable Call-to-action in header -->
   <record id="website.header_call_to_action" model="ir.ui.view">
      <field name="active" eval="False"/>
   </record>
</odoo>

```

- 

In the manifest, add the 2 apps and declare your file.
`/website_airproof/__manifest__.py`[](#id2)

```
'depends': ['website_sale', 'website_sale_wishlist'],
'data': [
   # Options
   'data/presets.xml',
]

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/tutorials/website_theme/01_theming.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](02_build_website.html)|
- [previous](../website_theme.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Build a website theme](../website_theme.html)»
- [Chapter 1 - Theming]()