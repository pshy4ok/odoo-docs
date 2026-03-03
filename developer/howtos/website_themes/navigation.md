> Source: https://www.odoo.com/documentation/19.0/developer/howtos/website_themes/navigation.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/website_themes/navigation.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/website_themes/navigation.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/website_themes/navigation.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/website_themes/navigation.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/website_themes/navigation.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/website_themes/navigation.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/website_themes/navigation.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/website_themes/navigation.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/website_themes/navigation.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/website_themes/navigation.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/website_themes/navigation.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/website_themes/navigation.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/website_themes/navigation.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/website_themes/navigation.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/website_themes/navigation.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/website_themes/navigation.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/website_themes/navigation.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/website_themes/navigation.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/website_themes/navigation.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/website_themes/navigation.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](pages.html)|
- [previous](layout.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Navigation]()

# Navigation[](#navigation)

You can easily modify the navigation with the Website Builder to fit your needs.

In this chapter, you will learn how to:

- 

Delete and create menu items.

- 

Create a dropdown menu.

- 

Create a mega menu.

## Default[](#default)

Odoo automatically generates some basic menu items depending on the apps you installed. For example, the Website app adds two items to the main menu. These items are linked to pages, which are also automatically created.

Delete default menu items.
`/website_airproof/data/menu.xml`[](#id1)

```
<!-- Contact us -->
<delete model="website.menu" search="[('url','in', ['/', '/contactus']),
('website_id', '=', 1)]"/>

<!-- Shop -->
<delete model="website.menu" search="[('url','in', ['/', '/shop']),
('website_id', '=', 1)]"/>

```

## Menu item[](#menu-item)

**Declaration**
`/website_airproof/data/menu.xml`[](#id2)

```
<record id="menu_about_us" model="website.menu">
    <field name="name">About us</field>
    <field name="url">/about-us</field>
    <field name="parent_id" search="[
        ('url', '=', '/default-main-menu'),
        ('website_id', '=', 1)]"/>
    <field name="website_id">1</field>
    <field name="sequence" type="int">10</field>
</record>

```

 | 

Field
 | 

 Description
 | 

 name
 | 

 Link text
 | 

 url
 | 

 Value of the href attribute
 | 

 parent_id
 | 

 The menu in which the item will be added.
 | 

website_id
 | 

 The website on which the item will be added.
 | 

sequence
 | 

 Defines the link’s position in the top menu.

### New window[](#new-window)

Open the link’s URL in a new tab.

```
<record id="..." model="website.menu">
    <field name="new_window" eval="True"/>
</record>

```

### External Links[](#external-links)

Add a link to an external website.

```
<record id="..." model="website.menu">
    <field name="url">https://www.odoo.com</field>
</record>

```

### Anchor[](#anchor)

Link to a specific section of a page.

```
<record id="..." model="website.menu">
    <field name="url">/about-us#our-team</field>
</record>

```

## Dropdown menu[](#dropdown-menu)

**Declaration**
`/website_airproof/data/menu.xml`[](#id3)

```
<record id="menu_services" model="website.menu">
    <field name="name">Services</field>
    <field name="website_id">1</field>
    <field name="parent_id" search="[
        ('url', '=', '/default-main-menu'),
        ('website_id', '=', 1)]"/>
    <field name="sequence" type="int">...</field>
</record>

```

Add an item to a dropdown menu.

```
<record id="menu_services_item_1" model="website.menu">
    <field name="name">Item 1</field>
    <field name="url">/dropdown/item-1</field>
    <field name="website_id">1</field>
    <field name="parent_id" ref="website_airproof.menu_services"/>
    <field name="sequence" type="int">...</field>
</record>

```

 | 

Field
 | 

 Description
 | 

 parent_id
 | 

 The dropdown in which the item will be added.

## Mega menu[](#mega-menu)

A mega menu is a dropdown menu with additional possibilities and not just a list of links. In a mega menu, you can use any kind of content (text, images, icons, …).

In Odoo, you can select a mega-menu template in the list. If you don’t need a custom layout, you can re-use the template structure in the` mega_menu_content` field like any static content.

**Declaration**
`/website_airproof/data/menu.xml`[](#id4)

```
 <record id="menu_mega_menu" model="website.menu">
     <field name="name">Mega Menu</field>
     <field name="parent_id" search="[
         ('url', '=', '/default-main-menu'),
         ('website_id', '=', 1)]"/>
     <field name="website_id">1</field>
     <field name="sequence" type="int">..</field>
     <field name="is_mega_menu" eval="True"/>
     <field name="mega_menu_classes">...</field>
     <field name="mega_menu_content" type="html">
         <section class="s_mega_menu_multi_menus py-4 o_colored_level o_cc o_cc1">
             <div class="container">
                 <div class="row">
                     <div class="col-12 col-sm py-2 text-center">
                         <h4 class="o_default_snippet_text">First Menu</h4>
                         <nav class="nav flex-column">
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 1</a>
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 2</a>
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 3</a>
                         </nav>
                     </div>
                     <div class="col-12 col-sm py-2 text-center">
                         <h4 class="o_default_snippet_text">Second Menu</h4>
                         <nav class="nav flex-column">
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 1</a>
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 2</a>
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 3</a>
                         </nav>
                     </div>
                     <div class="col-12 col-sm py-2 text-center">
                         <h4 class="o_default_snippet_text">Third Menu</h4>
                         <nav class="nav flex-column">
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 1</a>
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 2</a>
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 3</a>
                         </nav>
                     </div>
                     <div class="col-12 col-sm py-2 text-center">
                         <h4 class="o_default_snippet_text">Last Menu</h4>
                         <nav class="nav flex-column">
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 1</a>
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 2</a>
                             <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 3</a>
                         </nav>
                     </div>
                 </div>
             </div>
         </section>
     </field>
 </record>

```

 | 

Field
 | 

 Description
 | 

 is_mega_menu
 | 

 Enable the mega menu feature.
 | 

mega_menu_classes
 | 

 Custom classes to be added to the main element
 | 

 mega_menu_content
 | 

 The default content of the mega menu

 Beside that, you might need to create something more visually advanced with a custom template. Feel free to check how the[ standard templates](https://github.com/odoo/odoo/blob/19.0/addons/website/views/snippets/s_mega_menu_odoo_menu.xml)are built in the Odoo source code.

### Custom template[](#custom-template)

Create your own template and add it to the list.

**Layout**
`/website_airproof/views/website_templates.xml`[](#id5)

```
<template id="s_mega_menu_airproof" name="Airproof" groups="base.group_user">
    <section class="s_mega_menu_airproof o_cc o_cc1 pt40">
        <!-- Content -->
    </section>
</template>

```

**Option**

 Use the following code to add an option for your new custom mega menu on the Website Builder.
`/website_airproof/views/snippets/options.xml`[](#id6)

```
<template id="snippet_options" inherit_id="website.snippet_options" name="Airproof - Mega Menu Options">
    <xpath expr="//*[@data-name='mega_menu_template_opt']/*" position="before">
        <t t-set="_label">Airproof</t>
        <we-button t-att-data-select-label="_label"
            data-select-template="website_airproof.s_mega_menu_airproof"
            data-img="/website_airproof/static/src/img/builder/header_opt.svg"
            t-out="_label"/>
    </xpath>
</template>

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/website_themes/navigation.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](pages.html)|
- [previous](layout.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Navigation]()