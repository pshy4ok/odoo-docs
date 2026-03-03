> Source: https://www.odoo.com/documentation/19.0/developer/howtos/website_themes/gradients.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/website_themes/gradients.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/website_themes/gradients.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/website_themes/gradients.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/website_themes/gradients.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/website_themes/gradients.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/website_themes/gradients.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/website_themes/gradients.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/website_themes/gradients.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/website_themes/gradients.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/website_themes/gradients.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/website_themes/gradients.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/website_themes/gradients.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/website_themes/gradients.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/website_themes/gradients.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/website_themes/gradients.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/website_themes/gradients.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/website_themes/gradients.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/website_themes/gradients.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/website_themes/gradients.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/website_themes/gradients.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](animations.html)|
- [previous](shapes.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Gradients]()

# Gradients[](#gradients)

In this chapter, you will discover how to:

- 

Add a gradient to a section or a title.

- 

Add a custom gradient to the Website Builder palette.

## Standard[](#standard)

In standard, several gradients can be selected directly from the Website Builder. However, for custom themes, gradients have to be added directly in the` section` tag with a` style` attribute.

**Use**

```
<section class="s_text_image" data-snippet="s_text_image" data-name="Text - Image" style="background-image: linear-gradient(135deg, rgb(255, 204, 51) 0%, rgb(226, 51, 255) 100%) !important;">
    <!-- Content -->
</section>

```

To apply a gradient to text, use a` font` tag with the` text-gradient` class.

```
<h2>
    <font class="text-gradient" style="background-image: linear-gradient(135deg, rgb(203, 94, 238) 0%, rgb(75, 225, 236) 100%);">A Section Subtitle</font>
</h2>

```

## Custom[](#custom)

Add a custom gradient to the Website Builder. This way, the user can easily use them without manually recreating them.
`/website_airproof/data/gradients.xml`[](#id1)

```
<record id="colorpicker" model="ir.ui.view">
   <field name="key">website_airproof.colorpicker</field>
   <field name="name">Custom Gradients</field>
   <field name="type">qweb</field>
   <field name="inherit_id" ref="web_editor.colorpicker"/>
   <field name="arch" type="xml">
      <xpath expr="//div[@data-name='predefined_gradients']/t[@t-set='gradients']" position="after">
         <t t-set="gradients" t-value="gradients + ['linear-gradient(135deg, rgb(203, 94, 238) 0%, rgb(75, 225, 236) 100%)']" />
      </xpath>
   </field>
</record>

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/website_themes/gradients.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](animations.html)|
- [previous](shapes.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [How-to guides](../../howtos.html)»
- [Website themes](../website_themes.html)»
- [Gradients]()