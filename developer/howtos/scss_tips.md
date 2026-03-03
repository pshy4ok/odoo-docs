> Source: https://www.odoo.com/documentation/19.0/developer/howtos/scss_tips.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/scss_tips.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/scss_tips.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/scss_tips.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/scss_tips.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/scss_tips.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/scss_tips.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/scss_tips.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/scss_tips.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/scss_tips.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/scss_tips.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/scss_tips.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/scss_tips.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/scss_tips.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/scss_tips.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/scss_tips.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/scss_tips.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/scss_tips.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/scss_tips.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/scss_tips.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/scss_tips.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](javascript_field.html)|
- [previous](../howtos.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [How-to guides](../howtos.html)»
- [Write lean easy-to-maintain CSS]()

# Write lean easy-to-maintain CSS[](#write-lean-easy-to-maintain-css)

There are many ways to lean and simplify SCSS. The first step is to establish if custom code is needed at all.

Odoo’s webclient has been designed to be modular, meaning that (potentially all) classes can be shared across views. Check the code before creating a new class. Chances are that there is already a class or an HTML tag doing exactly what you’re looking for.

On top of that, Odoo relies on[ Bootstrap](https://getbootstrap.com/docs/5.1/getting-started/introduction/)(BS), one of the most complete CSS frameworks available. The framework has been customized in order to match Odoo’s design (both community and enterprise versions), meaning that you can use any BS class directly in Odoo and achieve a visual result that is consistent with our UI.

Warning

- 

 The fact that a class achieves the desired visual result doesn’t necessarily mean that it’s the right one for the job. Be aware of classes triggering JS behaviors, for example.

- 

Be careful about class semantics. Applying a** button class** to a** title** is not only semantically wrong, it may also lead to migration issues and visual inconsistencies.

The following sections describe tips to strip-down SCSS lines** when custom-code is the only way to go**.

## Browser defaults[](#browser-defaults)

By default, each browser renders content using a* user agent stylesheet*. To overcome inconsistencies between browsers, some of these rules are overridden by[ Bootstrap Reboot](https://getbootstrap.com/docs/5.1/content/reboot/).

At this stage all “browser-specific-decoration” rules have been stripped away, but a big chunk of rules defining basic layout information is maintained (or reinforced by* Reboot* for consistency reasons).

You can rely on these rules.

Example

 Applying` display:block;`to a`<div/>`is normally not necessary.

```
div.element {
   display: block;
   /* not needed 99% of the time */
}

```

Example

 In this instance, you may opt to switching the HTML tag rather than adding a new CSS rule.

```
span.element {
   display: block;
   /* replace <span> with <div> instead
      to get 'display: block' by default */
}

```

Here’s a non-comprehensive list of default rules:
 | 

Tag / Attribute
 | 

 Defaults
 | 

`<div/>`,`<section/>`,`<header/>`,`<footer/>`…
 | 

`display:block`
 | 

`<span/>`,`<a/>`,`<em/>`,`<b/>`…
 | 

`display:inline`
 | 

`<button/>`,`<label/>`,`<output/>`…
 | 

`display:inline-block`
 | 

`<img/>`,`<svg/>`
 | 

`vertical-align:middle`
 | 

`<summary/>`,`[role="button"]`
 | 

`cursor:pointer;`
 | 

`<q/>`
 | `:before{content:open-quote}`
`:after{content:close-quote}`
 | 

…
 | 

…

See also

[ Bootstrap Reboot on GitHub](https://github.com/twbs/bootstrap/blob/1a6fdfae6b/scss/_reboot.scss)

## HTML tags[](#html-tags)

It may seem obvious, but the simplest and most** consistent** way of making text look like a title is to use a header tag (`<h1>`,`<h2>`, …). Besides reboot rules, mostly all tags carry decorative styles defined by Odoo.

Example

 Don’t

```
<span class="o_module_custom_title">
   Hello There!
</span>

<span class="o_module_custom_subtitle">
   I'm a subtitle.
</span>

```

```
.o_module_custom_title {
   display: block;
   font-size: 120%;
   font-weight: bold;
   animation: 1s linear 1s mycustomAnimation;
}

.o_module_custom_subtitle {
   display: block;
   font-size: 12px;
   font-weight: bold;
   animation: 2s linear 1s mycustomAnimation;
}

```

Do

```
<h5 class="o_module_custom_title">
   Hello There!
</h5>

<div class="o_module_custom_subtitle">
   <b><small>I'm a subtitle.</small></b>
</div>

```

```
.o_module_custom_title {
   animation: 1s linear 1s mycustomAnimation;
}

.o_module_custom_subtitle {
   animation: 2s linear 1s mycustomAnimation;
}

```

Note

 Besides reducing the amount of code, a modular-design approach (use classes, tags, mixins…) keeps the visual result consistent and easily** maintainable**.

Following the last example, if Odoo titles’ design changes, these changes will be applied in the` o_module_custom_title` element too since it’s using an`<h5>`tag.

## Utility classes[](#utility-classes)

Our framework defines a multitude of utility classes designed to cover almost all layout/design/interaction needs. The simple fact that a class already exists justifies its use over custom CSS whenever possible.

Take the example of` position-relative`.

```
position-relative {
   position: relative !important;
}

```

Since a utility-class is defined, any CSS line with the declaration` position:relative` is** potentially** redundant.

Odoo relies on the default[ Bootstrap utility-classes](https://getbootstrap.com/docs/5.1/utilities/background/)stack and defines its own using[ Bootstrap API](https://getbootstrap.com/docs/5.1/utilities/api/).

See also

- 

[ Bootstrap utility classes](https://getbootstrap.com/docs/5.1/utilities/api/)

- 

[Odoo custom utilities on github](https://github.com/odoo/odoo/blob/19.0/addons/web/static/src/scss/utilities_custom.scss)

### Handling utility-classes verbosity[](#handling-utility-classes-verbosity)

The downside of utility-classes is the potential lack of readability.

Example

```
<myComponent t-attf-class="d-flex border px-lg-2 card
{{props.readonly ? 'o_myComponent_disabled' : ''}}
card d-lg-block position-absolute {{props.active ?
'o_myComponent_active' : ''}}  myComponent px-3"/>

```

To overcome the issue you may combine different approaches:

- 

in Qweb attributes, only use classes to be toggled* on-the-fly*;

- 

use new lines for each attribute;

- 

order classes using the convention`[odoo component][bootstrap component][css declaration order]`.

Example

```
<myComponent
   t-att-class="{
      o_myComponent_disabled: props.readonly,
      o_myComponent_active: props.active
   }"
   class="myComponent card position-absolute d-flex d-lg-block border px-3 px-lg-2"
/>

```

See also

[ Odoo CSS properties order](../../contributing/development/coding_guidelines.html#contributing-coding-guidelines-scss-properties-order)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/scss_tips.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](javascript_field.html)|
- [previous](../howtos.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [How-to guides](../howtos.html)»
- [Write lean easy-to-maintain CSS]()