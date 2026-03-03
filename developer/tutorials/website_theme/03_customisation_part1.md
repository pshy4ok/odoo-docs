> Source: https://www.odoo.com/documentation/19.0/developer/tutorials/website_theme/03_customisation_part1.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/tutorials/website_theme/03_customisation_part1.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/tutorials/website_theme/03_customisation_part1.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/tutorials/website_theme/03_customisation_part1.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/tutorials/website_theme/03_customisation_part1.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/tutorials/website_theme/03_customisation_part1.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/tutorials/website_theme/03_customisation_part1.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/tutorials/website_theme/03_customisation_part1.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/tutorials/website_theme/03_customisation_part1.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/tutorials/website_theme/03_customisation_part1.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/tutorials/website_theme/03_customisation_part1.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/tutorials/website_theme/03_customisation_part1.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/tutorials/website_theme/03_customisation_part1.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/tutorials/website_theme/03_customisation_part1.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/tutorials/website_theme/03_customisation_part1.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/tutorials/website_theme/03_customisation_part1.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/tutorials/website_theme/03_customisation_part1.html)

- [Master](https://www.odoo.com/documentation/master/developer/tutorials/website_theme/03_customisation_part1.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/tutorials/website_theme/03_customisation_part1.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/tutorials/website_theme/03_customisation_part1.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/tutorials/website_theme/03_customisation_part1.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](04_customisation_part2.html)|
- [previous](02_build_website.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Build a website theme](../website_theme.html)»
- [Chapter 3 - Customisation, Part I]()

# Chapter 3 - Customisation, Part I[](#chapter-3-customisation-part-i)

## Add custom SCSS[](#add-custom-scss)

You’ve adjusted Odoo and Bootstrap variables and set presets, yet you still notice disparities between your website and the client’s design. The only solution is to incorporate custom SCSS.

In` theme.scss`, reproduce the following design elements:

- 

Add a** green underline** on active nav items.

- 

Modify the** arrow** for collapsible nav items.

- 

Modify the** slider’s arrows** by adding a green background and changing their design.

You will find the various[ media here](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/content/icons).

See also

 See reference documentation on how to[ add your SCSS rules](../../howtos/website_themes/theming.html#theming-assets-styles).

Note
 It’s always preferable to include all your SCSS rules in`#wrapwrap`. This ID is applied to the div that groups the header,footer, and main content of all your pages.
So you will be sure that your rules will only have an impact on the website parts.

Find the solution in our Airproof example on[ header.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/layout/header.scss)and[ caroussel.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/snippets/caroussel.scss).

## Add custom JS[](#add-custom-js)

Now, let’s add a mouse follower to the website. This interactive element will enhance the browsing experience, making it more engaging and visually appealing.

Use your JavaScript skills to implement this.

See also

 See reference documentation on how to[ add Javascript code](../../howtos/website_themes/theming.html#theming-assets-interactivity).

Find the solution in our Airproof example on[ mouse_follower.js](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/js/mouse_follower.js)and[ mouse_follower.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/components/mouse_follower.scss).

## Create a custom header[](#create-a-custom-header)

With variables, presets, and custom SCSS in place, it’s time to refine the layout and add key cross-page elements, starting with the header.

- 

Based on the Airproof design, create a custom header with the following elements:

  - 

A custom shopping cart icon.

  - 

A login/user as a button.

  - 

Navigation text to 14px.

You can find the[ cart icon](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/content/icons/shopping.svg)and[ template illustration](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/wbuilder/template-header-opt.svg).

- 

In order for the client to find the mega menu you previously created for him, turn it into a template that can be found through the website builder.

- 

Place your new header over the content of your homepage.

See also

 See reference documentation on how to:

- 

create[ custom headers](../../howtos/website_themes/layout.html#website-themes-layout-header-custom),

- 

do a[ XPath](../../howtos/website_themes/layout.html#website-themes-layout-xpath),

- 

create a[ mega menu template](../../howtos/website_themes/navigation.html#website-themes-navigation-mega-menu-custom),

- 

create a[ header overlay](../../howtos/website_themes/pages.html#website-themes-pages-theme-pages-header-overlay).

Tip

- 

 Base yourself on the code of existing header templates that you can find in[ odoo/addons/website/views/website_templates.xml](https://github.com/odoo/odoo/blob/19.0/addons/website/views/website_templates.xml).

- 

A good practise should be to create different files to manage your custom views and templates. For example, everything concerning the general layout (header, footer…) in` website_templates.xml`, everything related to blog in` website_blog_templates.xml`, to event in` website_event_templates.xml`, etc.

- To modify the cart icon, you can use an` XPath`.
Since this is linked to eCommerce, place it in a new file called` website_sale_templates.xml`.

- 

Don’t forget to continue making as many modifications as you can through the` Bootstrap variables` and` primary variables`(font, colors, size…). You can use them to help you with this exercise.

Note

 Ensure that you properly call every template in your header (like the shopping cart, language selector, call to action, etc.), so everything will remain editable via the website builder and all options will be available.

Find the solution in our Airproof example for:

- 

the xml structure and how to add the header and mega menu template to the options list on[ website_template.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/views/website_templates.xml).

- 

disable the default header:
`/website_airproof/data/presets.xml`[](#id7)

```
<!-- Disable default header -->
<record id="website.template_header_default" model="ir.ui.view">
   <field name="active" eval="False"/>
</record>

```

- 

declare your` website_templates.xml` file along with all the new ones in your` manifest`.

- 

disable the options you don’t want in your header via the[ presets](https://github.com/odoo/tutorials/blob/19.0/website_airproof/data/presets.xml).

- 

make the use of[ primaries](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/primary_variables.scss)like` header-template`,`navbar-font`,`header-font-size`…

- 

use[ bootstrap_overridden](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/bootstrap_overridden.scss)like`$navbar-light-color`,`$navbar-light-hover-color`,`$navbar-padding-y`…

- 

add some[ scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/layout/header.scss)rules.

- 

to place the header over the content, add the right field to the home page:
`/website_airproof/data/pages/home.xml`[](#id8)

```
<!-- Home -->
<record id="page_home" model="website.page">
   <field name="header_overlay" eval="True"/>

```

## Create a custom footer[](#create-a-custom-footer)

The client is delighted with the new header, as it aligns perfectly with the provided design. Now, he wants a matching custom footer.

Based on the Airproof design, create a custom footer with the following elements:

- 

A section for newsletter subscription.

- 

A section for the copyright and social media.

You will find the[ icons here](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/content/icons).

See also

 See reference documentation on how to create a[ custom footer](../../howtos/website_themes/layout.html#website-themes-layout-footer-custom)and adapt the[ Copyright](../../howtos/website_themes/layout.html#website-themes-layout-copyright).

Tip

- 

 You can enable or disable the copyright section via the presets.

- 

For the newsletter section to work, you need to install the` website_mass_mailing` application.

To complete this exercise, you need to:

- 

add` mass mailing` to your depends:
`/website_airproof/__manifest__.py`[](#id9)

```
'depends': ['website_sale', 'website_sale_wishlist', 'website_blog',
'website_mass_mailing'],

```

- 

find the xml structure and add the template to the options list on[ website_template.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/views/website_templates.xml).

- 

disable the default footer and enable the copyright:
`/website_airproof/data/presets.xml`[](#id10)

```
<!-- Disable Default Footer -->
<record id="website.footer_custom" model="ir.ui.view">
   <field name="active" eval="False"/>
</record>
<!-- Enable Copyright -->
<record id="website.footer_no_copyright" model="ir.ui.view">
   <field name="active" eval="False"/>
</record>

```

- 

make the use of[ primaries](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/primary_variables.scss)like` footer-template`,`footer`,`o-cc4-link`…

- 

add a little scss rule for the[ newsletter](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/snippets/newsletter.scss)section.

## Create your custom building blocks[](#create-your-custom-building-blocks)

To allow your client to further customize his website, create tailor-made building blocks that he can freely drag & drop onto different pages.

Based on the Airproof design, create a custom carousel snippet to showcase drones. Then, add it as cover section on your homepage.

- 

Create the snippet template. Then, add it to the list of building blocks available in the website builder. Place it in its own category. Here you will find the[ images](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/snippets/s_airproof_caroussel)and[ snippet illustration](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/wbuilder/s-airproof-snippet.svg).

See also

 See reference documentation on how to create a[ custom building blocks](../../howtos/website_themes/building_blocks.html#website-themes-building-blocks-custom).

- 

Add two options in the Website Builder for the bubbles:

  - 

Allow users to choose only between a blue or green shadow.

  - 

Offer a range of possible margins between the bubbles.

See also

 See reference documentation on how to add[ snippet options](../../howtos/website_themes/building_blocks.html#website-themes-building-blocks-custom-options).

- 

Add the snippet on your homepage.

Tip

 Don’t forget to always properly declare your new files in your`__manifest__.py` and follow the good[ folder structure](../../howtos/website_themes/theming.html#theming-module-structure)seen previously.

To complete this exercise, you need to:

- 

Create your template.

  - 

You can find all the necessary information in[ s_airproof_carousel.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/views/snippets/s_airproof_carousel.xml)file and[ s_airproof_carousel/000.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/snippets/s_airproof_carousel/000.scss)file from our example module.

  - 

Record your images in[ images.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/data/images.xml).

  - 

Declare your files in the[__manifest__.py](https://github.com/odoo/tutorials/blob/19.0/website_airproof/__manifest__.py).

  - 

Add it to the list of building blocks. In our example, it looks like this:
`/website_airproof/views/snippets/options.xml`[](#id11)

```
<!-- Add custom snippets to the builder -->
<template id="snippets" inherit_id="website.snippets" name="Airproof - Custom Snippets">
   <xpath expr="//snippets[@id='snippet_groups']/*[1]" position="before">
      <t snippet-group="airproof" t-snippet="website.s_snippet_group" string="Airproof"
      t-thumbnail="/website_airproof/static/src/img/wbuilder/s-airproof-snippet.svg"/>
   </xpath>
   <xpath expr="//snippets[@id='snippet_structure']/*[1]" position="before">
      <t t-snippet="website_airproof.s_airproof_carousel" string="Custom snippet"
      group="airproof">
        <keywords>Carousel block</keywords>
      </t>
   </xpath>
</template>

```

- 

Add the option to the Website Builder. In our example, it looks like this:
`/website_airproof/views/snippets/s_airproof_carousel.xml`[](#id12)

```
<!-- Add options to snippets -->
<template id="snippet_options" inherit_id="website.snippet_options" name="Airproof -
Snippets Options">
   <xpath expr="." position="inside">
      <div data-selector=".x_bubble_item">
         <!-- Bubble shadow color -->
         <we-button-group string="Bubble shadow">
            <we-button data-select-class="x_bubble1">Blue</we-button>
            <we-button data-select-class="x_bubble2">Green</we-button>
         </we-button-group>
         <!-- Bubble spacing -->
         <we-range string="Bubble Spacing" data-select-class="mb-1|mb-2|mb-3|mb-4|mb-5"/>
      </div>
   </xpath>
   <xpath expr="//div[@data-js='Box'][@data-selector='section .row > div']" position="attributes">
      <!-- Disable standard shadow & borders for bubbles -->
      <attribute name="t-attf-data-exclude" add=".x_bubble_item" separator=", "/>
   </xpath>
</template>

```

Additionally, the SCSS related to the bubbles in the[ s_airproof_carousel/000.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/snippets/s_airproof_carousel/000.scss)file.

- 

Add your snippet to the homepage. You can find all the necessary information in the[ home.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/data/pages/home.xml)file from our example module.

## Create a new dynamic snippets template[](#create-a-new-dynamic-snippets-template)
Dynamic snippets are useful building blocks. These allow you to fetch information from the backend and display it on the website according to certain filters.
There are already several layout templates for displaying dynamic snippets. However, none of the existing templates fully match your client’s needs.

Based on the Airproof design, create a custom template that you will apply to a product dynamic snippet on the homepage.

- 

First, create a custom template that will be added to the list of dynamic products templates. It has to include the following elements:

  - 

Add a Discover more link.

  - 

Add a hover effect on cards.

  - 

Move the navigation arrows.

You will find the[ icons here](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/img/content/icons).

See also

 See reference documentation on how to[ create a template for dynamic snippets](../../howtos/website_themes/building_blocks.html#website-themes-building-blocks-custom-dynamic).

Tip

 You can verify in the Website Builder that your template appears in the list of available templates for the product dynamic snippet.

- 

Then, add a product dynamic snippet with the template you just created to the homepage.

See also

 See reference documentation on how to[ call a template](../../howtos/website_themes/building_blocks.html#website-themes-building-blocks-custom-dynamic-call).

To complete this exercise, you need to:

- 

Create your snippet template. You can find all the necessary information in the[ options.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/views/snippets/options.xml)file and[ caroussel.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/snippets/caroussel.scss)file from our example module.

- 

Apply the template to a product dynamic snippet on the homepage. You can find all the necessary information in the[ home.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/data/pages/home.xml)file from our example module.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/tutorials/website_theme/03_customisation_part1.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](04_customisation_part2.html)|
- [previous](02_build_website.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Build a website theme](../website_theme.html)»
- [Chapter 3 - Customisation, Part I]()