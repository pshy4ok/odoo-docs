> Source: https://www.odoo.com/documentation/19.0/developer/howtos/website_themes/layout.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/website_themes/layout.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/website_themes/layout.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/website_themes/layout.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/website_themes/layout.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/website_themes/layout.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/website_themes/layout.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/website_themes/layout.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/website_themes/layout.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/website_themes/layout.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/website_themes/layout.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/website_themes/layout.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/website_themes/layout.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/website_themes/layout.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/website_themes/layout.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/website_themes/layout.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/website_themes/layout.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/website_themes/layout.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/website_themes/layout.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/website_themes/layout.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/website_themes/layout.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](navigation.html)|
- [previous](theming.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Layout]()

# Layout[](#layout)

In this chapter, you will learn how to:

- 

Create a custom header.

- 

Create a custom footer.

- 

Modify a standard template.

- 

Add a copyright section.

- 

Improve your website’s responsiveness.

## Default[](#default)

An Odoo page combines cross-page and unique elements. Cross-page elements are the same on every page, while unique elements are only related to a specific page. By default, a page has two cross-page elements, the header and the footer, and a unique main element that contains the specific content of that page.

```
<div id="wrapwrap">
   <header/>
      <main>
         <div id="wrap" class="oe_structure">
            <!-- Page Content -->
         </div>
      </main>
   <footer/>
</div>

```

Any Odoo XML file starts with encoding specifications. After that, you must write your code inside an`<odoo>`tag.

```
<?xml version="1.0" encoding="utf-8" ?>
<odoo>
   ...
</odoo>

```

Note

 Using precise template names is important to find information through all modules quickly. Template names should only contain lowercase alphanumerics and underscores.

Always add an empty line at the end of your file. This can be done automatically by configuring your IDE.

## XPath[](#xpath)

XPath (XML Path Language) is an expression language that enables you to navigate through elements and attributes in an XML document easily. XPath is used to extend standard Odoo templates.

A view is coded the following way.

```
<template id="..." inherit_id="..." name="...">
   <!-- Content -->
</template>

```

 | 

Attribute
 | 

 Description
 | 

 id
 | 

 ID of the modified view
 | 

 inherited_id
 | 

 ID of the standard view (using the following pattern:`module.template`)
 | 

name
 | 

 Human-readable name of the modified view

 For each XPath, you modify two attributes:**expression** and** position**.

Example
`/website_airproof/views/website_templates.xml`[](#id3)

```
<template id="layout" inherit_id="website.layout" name="Welcome Message">
   <xpath expr="//header" position="before">
      <!-- Content -->
   </xpath>
</template>

```

This XPath adds a welcome message right before the page content.

Warning

 Be careful when replacing default elements’ attributes. As your theme extends the default one, your changes will take priority over any future Odoo update.

Note

- 

 You should update your module every time you create a new template or record.

- 

*XML IDs* of inheriting views should use the same* ID* as the original record. It helps to find all inheritance at a glance. As final* XML IDs* are prefixed by the module that creates them, there is no overlap.

### Expressions[](#expressions)

XPath uses path expressions to select nodes in an XML document. Selectors are used inside the expression to target the right element. The most useful ones are listed below.
 | 

Descendent selectors
 | 

 Description
 | 

/
 | 

Selects from the root node.
 | 

//
 | 

Selects nodes in the document from the current node that matches the selection no matter where they are.
 | 

Attribute selectors
 | 

 Description
 | 

*
 | 

Selects any XML tag.`*`can be replaced by a specific tag if the selection needs to be more precise.
 | 

*[@id=”id”]
 | 

Selects a specific ID.
 | 

*[hasclass(“class”)]
 | 

Selects a specific class.
 | 

*[@name=”name”]
 | 

Selects a tag with a specific name.
 | 

*[@t-call=”t-call”]
 | 

Selects a specific t-call.

### Position[](#position)

The position defines where the code is placed inside the template. The possible values are listed below:
 | 

Position
 | 

 Description
 | 

 replace
 | 

 Replaces the targeted node with the XPath content.
 | 

inside
 | 

 Adds the XPath content inside the targeted node.
 | 

before
 | 

 Adds the XPath content before the targeted node.
 | 

after
 | 

 Adds the XPath content after the targeted node.
 | 

attributes
 | 

 Adds the XPath content inside an attribute.

Example

 This XPath removes the first element with a`.breadcrumb` class.

```
<xpath expr="//*[hasclass('breadcrumb')]" position="replace"/>

```

This XPath adds an extra`<li>`element after the last child of the`<ul>`element.

```
<xpath expr="//ul" position="inside">
   <li>Last element of the list</li>
</xpath>

```

This XPath adds a`<div>`before the`<nav>`that is a direct child of the`<header>`.

```
<xpath expr="//header/nav" position="before">
   <div>Some content before the header</div>
</xpath>

```

This XPath removes` x_airproof_header` in the class attribute of the header. In this case, you don’t need to use the` separator` attribute.

```
<xpath expr="//header" position="attributes">
   <attribute name="class" remove="x_airproof_header" />
</xpath>

```

This XPath adds` x_airproof_header` in the class attribute of the header. You also need to define a` separator` attribute to add a space before the class you are adding.

```
<xpath expr="//header" position="attributes">
   <attribute name="class" add="x_airproof_header" separator=" "/>
</xpath>

```

This XPath moves the element with`.o_footer_scrolltop_wrapper` class before the element with the

` footer` ID attribute.

```
<xpath expr="//div[@id='footer']" position="before">
   <xpath expr="//div[@id='o_footer_scrolltop_wrapper']" position="move" />
</xpath>

```

Tip

 Using` move` directives inside an other XPath forces you to use only this kind of directives.

Example
** Good example:**

```
<xpath expr="//*[hasclass('o_wsale_products_main_row')]" position="before">
   <xpath expr="//t[@t-if='opt_wsale_categories_top']" position="move" />
</xpath>
<xpath expr="//*[hasclass('o_wsale_products_main_row')]" position="before">
   <div><!-- Content --></div>
</xpath>

```

**Bad example:**

```
<xpath expr="//*[hasclass('o_wsale_products_main_row')]" position="before">
   <xpath expr="//t[@t-if='opt_wsale_categories_top']" position="move" />
   <div><!-- Content --></div>
</xpath>

```

See also

 You can find more information about XPath in this[ cheat sheet](https://devhints.io/xpath).

## QWeb[](#qweb)

QWeb is the primary templating engine used by Odoo. It is an XML templating engine mainly used to generate HTML fragments and pages.

See also

[ QWeb templates documentation](../../reference/frontend/qweb.html).

## Custom fields[](#custom-fields)

Depending on your needs, you can create custom fields to save data in the database.

### Declaration[](#declaration)

First, create a record to declare the field. This field has to be linked to an existing model.
`/website_airproof/data/fields.xml`[](#id4)

```
<record id="x_post_category" model="ir.model.fields">
   <field name="name">x_post_category</field>
   <field name="field_description">...</field>
   <field name="ttype">html</field>
   <field name="state">manual</field>
   <field name="index">0</field>
   <field name="model_id" ref="website_blog.model_blog_post"/>
</record>

```

Note

 Fields creation is also possible (and recommended) through[ a model using Python](/developer/tutorials/backend).

### Back-end[](#back-end)

Add the field to the relevant view through an XPath. Therefore, the user can see the field in the interface and fill it afterwards.
`/website_airproof/views/backend/website_blog_views.xml`[](#id5)

```
<record id="view_blog_post_form_category" model="ir.ui.view">
   <field name="name">view_blog_post_form_category</field>
   <field name="model">blog.post</field>
   <field name="inherit_id" ref="website_blog.view_blog_post_form"/>
   <field name="arch" type="xml">
      <xpath expr="//field[@name='blog_id']" position="before">
         <field name="x_post_category" string="..." placeholder="..."/>
      </xpath>
   </field>
</record>

```

### Front-end[](#front-end)

The field value can be shown somewhere in a page by calling` model_name.field_name` like this:
`/website_airproof/views/website_blog_templates.xml`[](#id6)

```
<h1 t-field="blog_post.x_post_category"/>

```

## Background[](#background)

You can define a color or an image as the background of your website.

### Colors[](#colors)
`/website_airproof/static/src/scss/primary_variables.scss`[](#id7)

```
$o-color-palettes: map-merge($o-color-palettes,
   (
      'airproof': (
         'o-cc1-bg':                     'o-color-5',
         'o-cc5-bg':                     'o-color-1',
      ),
    )
);

```

### Image/pattern[](#image-pattern)
`/website_airproof/static/src/scss/primary_variables.scss`[](#id8)

```
$o-website-values-palettes: (
   (
      'body-image': '/website_airproof/static/src/img/background-lines.svg',
      'body-image-type': 'image' or 'pattern'
   )
);

```

## Header[](#header)

By default, the header contains two distinct templates (desktop and mobile) which display the main navigation, the company’s logo and other optional elements (call-to-action, language selector, etc). Depending on the situation, choose between enabling/disabling existing elements with a standard template or building a brand new custom template.

### Standard[](#standard)

The Odoo Website Builder distinguishes between desktop templates and the mobile template in order to facilitate the adaptation of the user experience according to the device.

#### Desktop template[](#desktop-template)

Enable one of the header default templates.

Important

 Don’t forget that you may need to disable the active header template first.

Example
`/website_aiproof/data/presets.xml`[](#id9)

```
<record id="website.template_header_default" model="ir.ui.view">
   <field name="active" eval="False"/>
</record>

```

Explicitly set the desired template in the` primary_variables.scss` file.
`/website_airproof/static/src/scss/primary_variables.scss`[](#id10)

```
$o-website-values-palettes: (
   (
      'header-template': 'Contact',
   ),
);

```

`/website_airproof/data/presets.xml`[](#id11)

```
<record id="website.template_header_contact" model="ir.ui.view">
   <field name="active" eval="True"/>
</record>

```

#### Mobile template[](#mobile-template)

Each header template comes with the` template_header_mobile` template ensuring a seamless user experience accross every devices.

See also

[ Mobile header template on Odoo’s Git repository](https://github.com/odoo/odoo/blob/43b20e6e52526c415e28c21810cd7023f6feef1e/addons/website/views/website_templates.xml#L354)

### Custom[](#custom)

Create your own template and add it to the list.

Important

 Don’t forget that you may need to disable the active header template first before enabling the custom one.

**Option**

 Use the following code to add an option for your new custom header on the Website Builder.
`/website_airproof/views/website_templates.xml`[](#id12)

```
<template id="template_header_opt" inherit_id="website.snippet_options" name="Header Template - Option">
   <xpath expr="//we-select[@data-variable='header-template']" position="inside">
      <we-button title="airproof"
         data-customize-website-views="website_airproof.header"
         data-customize-website-variable="'airproof'"  data-img="/website_airproof/static/src/img/wbuilder/template_header_opt.svg"/>
   </xpath>
</template>

```

 | 

Attribute
 | 

 Description
 | 

 data-customize-website-views
 | 

 The template to enable
 | 

 data-customize-website-variable
 | 

 The name given to the variable
 | 

 data-img
 | 

 The thumbnail of the custom template shown in the templates selection on the Website Builder

 Now you have to explicitly define that you want to use your custom template in the Odoo SASS variables.
`/website_airproof/static/src/scss/primary_variables.scss`[](#id13)

```
$o-website-values-palettes: (
   (
      'header-template': 'airproof',
   ),
);

```

**Template**
`/website_airproof/views/website_templates.xml`[](#id14)

```
<template id="header" inherit_id="website.layout" name="Airproof - Header" active="True">
   <xpath expr="//header//nav" position="replace">
      <!-- Static Content -->
      <!-- Components -->
      <!-- Editable areas -->
   </xpath>
</template>

```

Don’t forget to adapt the` template_header_mobile` accordingly to keep consistency between desktop and mobile:
`website_airproof/views/website_templates.xml`[](#id15)

```
<template id="template_header_mobile" inherit_id="website.template_header_mobile" name="Airproof - Template Header Mobile">
   <!-- Xpaths -->
</template>

```

### Components[](#components)

In your custom header, you can call several sub-templates using the` t-call` directive from QWeb:

#### Logo[](#logo)

```
<t t-call="website.placeholder_header_brand">
   <t t-set="_link_class" t-valuef="..."/>
</t>

```

Important

 Don’t forget to[ create a record of the website logo](media.html#website-themes-media-images-use-logo)logo in the database.

#### Menu[](#menu)

```
<t t-foreach="website.menu_id.child_id" t-as="submenu">
   <t t-call="website.submenu">
      <t t-set="item_class" t-valuef="nav-item"/>
      <t t-set="link_class" t-valuef="nav-link"/>
   </t>
</t>

```

#### Sign in[](#sign-in)

```
<t t-call="portal.placeholder_user_sign_in">
   <t t-set="_item_class" t-valuef="nav-item"/>
   <t t-set="_link_class" t-valuef="nav-link"/>
</t>

```

#### User dropdown[](#user-dropdown)

```
<t t-call="portal.user_dropdown">
   <t t-set="_user_name" t-value="true"/>
   <t t-set="_icon" t-value="false"/>
   <t t-set="_avatar" t-value="false"/>
   <t t-set="_item_class" t-valuef="nav-item dropdown"/>
   <t t-set="_link_class" t-valuef="nav-link"/>
   <t t-set="_dropdown_menu_class" t-valuef="..."/>
</t>

```

#### Language selector[](#language-selector)

```
<t t-call="website.placeholder_header_language_selector">
   <t t-set="_div_classes" t-valuef="..."/>
</t>

```

#### Call to action[](#call-to-action)

```
<t t-call="website.placeholder_header_call_to_action">
   <t t-set="_div_classes" t-valuef="..."/>
</t>

```

#### Navbar toggler[](#navbar-toggler)

```
<t t-call="website.navbar_toggler">
   <t t-set="_toggler_class" t-valuef="..."/>
</t>

```

See also

 You can add a[ header overlay](pages.html#website-themes-pages-theme-pages-header-overlay)to position your header over the content of your page. It has to be done on each page individually.

## Footer[](#footer)

By default, the footer contains a section with some static content. You can easily add new elements or create your own template.

### Standard[](#website-themes-layout-footer-standard)

Enable one of the default footer templates. Don’t forget that you may need to disable the active footer template first.

Important

 Don’t forget that you may need to disable the active footer template first.

Example
`/website_aiproof/data/presets.xml`[](#id16)

```
<record id="website.footer_custom" model="ir.ui.view">
   <field name="active" eval="False"/>
</record>

```

`/website_airproof/static/src/scss/primary_variables.scss`[](#id17)

```
$o-website-values-palettes: (
   (
      'footer-template': 'Links',
   ),
);

```

`/website_airproof/data/presets.xml`[](#id18)

```
<record id="website.template_footer_links" model="ir.ui.view">
   <field name="active" eval="True"/>
</record>

```

### Custom[](#website-themes-layout-footer-custom)

Create your own template and add it to the list. Don’t forget that you may need to disable the active footer template first.

**Option**
`/website_airproof/views/website_templates.xml`[](#id19)

```
<template id="template_footer_opt" inherit_id="website.snippet_options" name="Footer Template - Option">
   <xpath expr="//we-select[@data-variable='footer-template']" position="inside">
      <we-button title="airproof"
         data-customize-website-views="website_airproof.footer"
         data-customize-website-variable="'airproof'"
         data-img="/website_airproof/static/src/img/wbuilder/template_footer_opt.svg"/>
   </xpath>
</template>

```

**Declaration**
`/website_airproof/static/src/scss/primary_variables.scss`[](#id20)

```
$o-website-values-palettes: (
   (
      'footer-template': 'airproof',
   ),
);

```

**Template**
`/website_airproof/views/website_templates.xml`[](#id21)

```
<template id="footer" inherit_id="website.layout" name="Airproof - Footer" active="True">
  <xpath expr="//div[@id='footer']" position="replace">
     <div id="footer" class="oe_structure oe_structure_solo" t-ignore="true" t-if="not no_footer">
        <!-- Content -->
     </div>
  </xpath>
</record>

```

## Copyright[](#copyright)

There is only one template available at the moment for the copyright bar.

To replace the content or modify its structure, you can add your own code to the following XPath.
`/website_airproof/views/website_templates.xml`[](#id22)

```
<template id="copyright" inherit_id="website.layout">
   <xpath expr="//div[hasclass('o_footer_copyright')]" position="replace">
      <div class="o_footer_copyright" data-name="Copyright">
         <!-- Content -->
      </div>
   </xpath>
</template>

```

## Drop zone[](#drop-zone)

Instead of defining the complete layout of a page, you can create building blocks (snippets) and let the user choose where to drag and drop them, creating the page layout on their own. We call this* modular design*.

You can define an empty area that the user can fill with snippets.

```
<div id="oe_structure_layout_01" class="oe_structure"/>

```

 | 

Class
 | 

 Description
 | 

 oe_structure
 | 

 Define a drag-and-drop area for the user.
 | 

oe_structure_solo
 | 

 Only one snippet can be dropped in this area.
 | 

oe_structure_not_nearest
 | 

 If a building block is dropped outside of a Drop zone having this class, the block will be moved in the nearest Drop Zone.

You can also populate an existing drop zone with your content.

```
<template id="oe_structure_layout_01" inherit_id="..." name="...">
   <xpath expr="//*[@id='oe_structure_layout_01']" position="replace">
      <div id="oe_structure_layout_01" class="oe_structure oe_structure_solo">
         <!-- Content -->
      </div>
   </xpath>
</template>

```

## Responsive[](#responsive)

Odoo in general relies on the Bootstrap framework which eases the responsiveness of your website on desktop and mobile. You can mainly take action on 3 aspects:

- 

Automatic computed font sizes depending on the device

- 

 Column sizes on desktop (the columns are automatically stacked on mobile)

- 

Visibility conditions (Show/Hide something on desktop/mobile)

See also

- 

[ Bootstrap documentation on display property](https://getbootstrap.com/docs/5.3/utilities/display/)

### Font sizes[](#font-sizes)

In Bootstrap 5, responsive font sizes are enabled by default, allowing text to scale more naturally across device and viewport sizes (relying on the`$enable-rfs` variable).

See also

- 

[ Bootstrap documentation about responsive font sizes](https://getbootstrap.com/docs/5.3/getting-started/rfs/)

### Column sizes[](#column-sizes)

Bootstrap uses a grid made of rows and columns to layout a page. Thanks to this structure, columns can be sized differently on mobile and desktop. In this version, the Website Builder allows to set mobile sizes (`col-12` for example) and desktop ones (`col-lg-4` for example) but not the medium breakpoints (`col-md-4` for example).

Warning

 The medium sizes can be set but the end-user is not able to edit them within the Website Builder.

See also

- 

[ Bootstrap documentation on responsive breakpoints](https://getbootstrap.com/docs/5.3/layout/breakpoints/)

- 

[Bootstrap documentation about the grid](https://getbootstrap.com/docs/5.3/layout/grid/)

### Visibility conditions[](#visibility-conditions)
In the Odoo Website Builder, entire sections or specific columns can be hidden on mobile or desktop.

This functionality leverages Bootstrap along with Odoo-specific classes:

- 

`o_snippet_mobile_invisible`

- 

` o_snippet_desktop_invisible`

 Hide a section on desktop:

```
<section class="s_text_block o_cc o_cc1 o_colored_level pt16 pb16 d-lg-none o_snippet_desktop_invisible" data-snippet="s_text_block" name="Text">
    <!-- Content -->
</section>

```

Hide a column on mobile:

```
<section class="s_text_block o_cc o_cc1 o_colored_level pt16 pb16" data-snippet="s_text_block" name="Text">
   <div class="container s_allow_columns">
      <div class="row">
         <div class="col-12 col-lg-6 d-none d-lg-block o_snippet_mobile_invisible">
            Column 1
         </div>
         <div class="col-12 col-lg-6">
            Column 2
         </div>
      </div>
   </div>
</section>

```

 | 

Class
 | 

 Description
 | 

 o_snippet_mobile_invisible
 | 

 It tells the Website Builder that the element is hidden and is using visibility conditions option.
 | 

o_snippet_desktop_invisible
 | 

 It tells the Website Builder that the element is hidden** on desktop and** is using visibility conditions option.
 | 

d-none
 | 

 Hide the element in every situations.
 | 

d-lg-block
 | 

 Show the element from the “large” breakpoint (on desktop).

Important
` o_snippet_mobile_invisible`/`o_snippet_desktop_invisible` classes have to be specified to keep

 the visibility conditions option functional. Even if an element is hidden on desktop, the Website Builder displays a list of these elements allowing the end-user to force show the element and edit it without switching between mobile and desktop mode.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/website_themes/layout.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](navigation.html)|
- [previous](theming.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Layout]()