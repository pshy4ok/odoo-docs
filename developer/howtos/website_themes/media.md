> Source: https://www.odoo.com/documentation/19.0/developer/howtos/website_themes/media.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/website_themes/media.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/website_themes/media.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/website_themes/media.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/website_themes/media.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/website_themes/media.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/website_themes/media.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/website_themes/media.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/website_themes/media.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/website_themes/media.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/website_themes/media.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/website_themes/media.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/website_themes/media.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/website_themes/media.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/website_themes/media.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/website_themes/media.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/website_themes/media.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/website_themes/media.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/website_themes/media.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/website_themes/media.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/website_themes/media.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](building_blocks.html)|
- [previous](pages.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Media]()

# Media[](#media)

In this chapter we will see how to include media elements such as images, videos or icons within Odoo.

## Images[](#images)

Record images in the database and use them later in your design/code. They will also be available for the end user through the* media dialog*.

The Website Builder supports the following image file formats: JPG, GIF, PNG, and SVG.

Warning

 Some options offered by the Website Builder are only applicable to media registered into a record. You might not see some options if you add an image directly with a relative path to your module folder.

### Declaration[](#declaration)

To use your images in your code and have them included in the builder’s gallery (so the client can reuse them), declare them like this:
`/website_airproof/data/images.xml`[](#id1)

```
<record id="img_about_01" model="ir.attachment">
    <field name="name">About Image 01</field>
    <field name="datas" type="base64" file="website_airproof/static/src/img/content/img_about_01.jpg"/>
    <field name="res_model">ir.ui.view</field>
    <field name="public" eval="True"/>
</record>

```

 | 

Field
 | 

 Description
 | 

 id
 | 

 The name of your image to be used in your code
 | 

 name
 | 

 A descriptive name for your image
 | 

 datas
 | 

 The location of your image

###  Use[](#use)

#### Regular images[](#regular-images)

In your xml templates, call your images as follows:

```
<img src="/web/image/website_airproof.img_about_01" alt=""/>

```

Being` img_about_01` the id you gave to your image.

#### Background images[](#background-images)

```
<section style="background-image: url('/web/image/website_airproof.img_about_01');">

```

#### Company logo[](#company-logo)

For the company logo, the use is a little bit different. First declare it within the` website.xml` file and then call it using the right template. For instance, to call inside the header, we will use`<t t-call="website.placeholder_header_brand">`.
`/website_airproof/data/images.xml`[](#id2)

```
<record id="website.default_website" model="website">
    <field name="logo" type="base64" file="website_airproof/static/src/img/content/logo.png"/>
</record>

```

Note

[ Here](theming.html#theming-module-website)you can find more information about the company logo setup and global website settings presets.

Tip

 To make sure that your images don’t slow down your web page and don’t weigh too much, try to respect these few points:

- 

**Weight**: < 200Kb.

- 

**Size**: not more than 1500px if not needed.

- 

**Extension**: use svg or jpg, png or gif.

- 

**Name**: no spaces, accents or special characters and separate words with dashes. Use relevant words whenever possible.

- 

Images larger than 1920px will be heavily compressed by the website builder. If < 1920px, they will remain intact.

## Videos[](#videos)

Add videos as background.

```
<section class="o_background_video" data-bg-video-src="...">
    <!-- Content -->
</section>

```

 | 

Attribute
 | 

 Description
 | 

 data-bg-video-src
 | 

 Video URL.

Add videos as content.

```
<div class="media_iframe_video" data-oe-expression="...">
    <div class="css_editable_mode_display" />
    <div class="media_iframe_video_size" contenteditable="false" />
    <iframe src="..."
        frameborder="0"
        contenteditable="false"
        allowfullscreen="allowfullscreen"/>
</div>

```

 | 

Attribute
 | 

 Description
 | 

 data-oe-expression
 | 

 Video URL.
 | 

src
 | 

 Video URL.

## Icons[](#icons)

By default, the Font Awesome icons library is included in the Website Builder. You can place icons anywhere using the CSS Prefix` fa` and the icon’s name. Font Awesome is designed to be used with inline elements. You can use`<i>`tag for brevity, but using a`<span>`is more semantically correct.

```
<span class="fa fa-picture-o"/>

```

See also

[ Font Awesome v4 icons](https://fontawesome.com/v4/icons/)

Enable the Website Builder style options.

```
<span class="fa fa-2x fa-picture-o rounded-circle"/>

```

Increase the icon size (fa-2x, fa-3x, fa-4x, or fa-5x classes).

```
<span class="fa fa-2x fa-picture-o"/>

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/website_themes/media.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](building_blocks.html)|
- [previous](pages.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Media]()