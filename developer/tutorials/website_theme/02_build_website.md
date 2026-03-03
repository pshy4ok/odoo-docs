> Source: https://www.odoo.com/documentation/19.0/developer/tutorials/website_theme/02_build_website.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/tutorials/website_theme/02_build_website.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/tutorials/website_theme/02_build_website.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/tutorials/website_theme/02_build_website.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/tutorials/website_theme/02_build_website.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/tutorials/website_theme/02_build_website.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/tutorials/website_theme/02_build_website.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/tutorials/website_theme/02_build_website.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/tutorials/website_theme/02_build_website.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/tutorials/website_theme/02_build_website.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/tutorials/website_theme/02_build_website.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/tutorials/website_theme/02_build_website.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/tutorials/website_theme/02_build_website.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/tutorials/website_theme/02_build_website.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/tutorials/website_theme/02_build_website.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/tutorials/website_theme/02_build_website.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/tutorials/website_theme/02_build_website.html)

- [Master](https://www.odoo.com/documentation/master/developer/tutorials/website_theme/02_build_website.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/tutorials/website_theme/02_build_website.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/tutorials/website_theme/02_build_website.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/tutorials/website_theme/02_build_website.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](03_customisation_part1.html)|
- [previous](01_theming.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Build a website theme](../website_theme.html)»
- [Chapter 2 - Build your website]()

# Chapter 2 - Build your website[](#chapter-2-build-your-website)

## Create a page[](#create-a-page)

Now that the theme has been set up, let’s move on to creating the content.

First of all, start by creating your first theme page: the home page. For now, only indicate “Hello” as content in the page.

Tip

 You will need to deactivate the default homepage.

See also

 See reference documentation on how to[ desactivate a default page](../../howtos/website_themes/pages.html#website-themes-pages-default)and how to[ start a new page](../../howtos/website_themes/pages.html#website-themes-pages-theme-pages).
`/website_airproof/__manifest__.py`[](#id1)

```
'data': [
   # Pages
   'data/pages/home.xml',
]

```

`/website_airproof/data/pages/home.xml`[](#id2)

```
<?xml version="1.0" encoding="utf-8"?>
<odoo noupdate="1">
   <!-- Deactivate default homepage -->
   <record id="website.homepage" model="ir.ui.view">
      <field name="active" eval="False"/>
   </record>
   <!-- Home -->
   <record id="page_home" model="website.page">
      <field name="name">Home</field>
      <field name="is_published" eval="True"/>
      <field name="key">website_airproof.page_home</field>
      <field name="url">/</field>
      <field name="type">qweb</field>
      <field name="arch" type="xml">
         <t t-name="website_airproof.page_home">
            <t t-call="website.layout">
               <!-- Title -->
               <t t-set="additional_title">One step beyond the horizon | Airproof</t>
               <!-- Content -->
               <div id="wrap" class="oe_structure">
                  <p>Hello</p>
               </div>
            </t>
         </t>
      </field>
   </record>
</odoo>

```

## Add a media[](#add-a-media)

If you want the client to be able to reuse certain pictures that you are going to add on the website, they must be added to the image library.

To do the test, declare the drone image to add it to the library. You will find the[ drone picture here](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/content/drone-robin.png).

See also

 See reference documentation on how to[ add a media](../../howtos/website_themes/media.html#website-themes-media-images).

Go to the Website Builder, double-click on the logo, and you will see the drone image in the library.

To complete this exercise, you need to:

- 

Put your PNG in the right image folder.

- 

Create your` images.xml` file. You can find all the necessary information in the[ images.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/data/images.xml)file from our example module.

- 

Declare your file in the`__manifest__.py`.

## Add building blocks[](#add-building-blocks)

Now, let’s get into the real work. Start adding content to the pages.

In an Odoo website, we create the content of a page using building blocks. These can be compared to snippets editable by the user in the Website Builder. The standard main container for any snippet is a` section`.

Based on the Airproof design, add the following elements to the homepage :

- 

Create a section with the 3 boxes using the Big boxes building block.

  - 

For this section, you don’t want the future user to be able to edit it via the Website Builder.

  - 

Put an opacity filter on the background image of the 3 boxes.

- 

Create another section containing a title and icons using the grid system.

You can use these[ images](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/content)and[ icons](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/content/icons).

See also

 See reference documentation on how to[ write standard building blocks](../../howtos/website_themes/building_blocks.html#website-themes-building-blocks-layout)and how to use the[ grid layout](../../howtos/website_themes/building_blocks.html#website-themes-building-blocks-layout-grid).

Tip

 To determine the code needed to create your building blocks :

- Create a test page via the website builder.
Drag & drop the building block that interests you and apply the right design.
Use the code generated via Editor HTML/SCSS in the menu.

- 

You can also find the original building block code in Odoo :`odoo/addons/website/views/snippets/**.xml`.

Find the solution in our Airproof example on[ home.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/data/pages/home.xml).

## Navigation[](#navigation)

For now, the client is fine with the default header but has requested some navigation adjustments.

The client has requested the following changes:

- 

Add the[ Airproof logo](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/content/branding/airproof-logo.svg). At the same time, set the name and favicon of the website.

- 

Remove the link to the homepage and the shop.

- 

Add a link to the future “About us” page.

- 

Replace the default blog item with a dropdown to display the different blogs: “Our latest news” and “Tutorials”.

- 

Add a mega-menu “Waterproof drones” to display the different products.

See also

- 

 See how to set up the[ website settings](../../howtos/website_themes/theming.html#theming-module-website)(including the logo).

- 

You can find the original mega-menu templates code in Odoo :[odoo/addons/website/views/snippets/s_mega_menu_**.xml](https://github.com/odoo/odoo/blob/19.0/addons/website/views/snippets)

- 

See reference documentation on how to modifiy the[ Navigation](../../howtos/website_themes/navigation.html).

Tip

- 

 Make sure the Blog app is installed and create the two different blogs in the backend.

- 

Create the different products via the backend. You can use these[ product pictures](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/content).

Note

- 

 If you want to make the logo available in the Media dialog, you have to add the record image.

- 

It could be interesting to put a[ noupdate](../../howtos/website_themes/pages.html#website-themes-pages-theme-pages-noupdate)on the navigation so that the changes made later by your client won’t be overwritten if you have to update the module.

To complete this exercise, you need to:

- 

Add the logo and favicon in the right folder.

- 

Put the website records in a` website.xml` file:
`/website_airproof/data/website.xml`[](#id3)

```
<record id="website.default_website" model="website">
   <field name="name">Airproof</field>
   <field name="logo" type="base64" file="website_airproof/static/src/img/content/branding/airproof-logo.svg"/>
   <field name="favicon" type="base64" file="website_airproof/static/description/airproof-favicon.png" />
</record>

```

- 

Declare your` website.xml` file in`__manifest__.py`.

- 

Create your menu as in the[ menu.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/data/menu.xml)from our Airproof example.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/tutorials/website_theme/02_build_website.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](03_customisation_part1.html)|
- [previous](01_theming.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Build a website theme](../website_theme.html)»
- [Chapter 2 - Build your website]()