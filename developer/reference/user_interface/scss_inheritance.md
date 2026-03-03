> Source: https://www.odoo.com/documentation/19.0/developer/reference/user_interface/scss_inheritance.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/user_interface/scss_inheritance.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/user_interface/scss_inheritance.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/user_interface/scss_inheritance.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/user_interface/scss_inheritance.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/user_interface/scss_inheritance.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/user_interface/scss_inheritance.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/user_interface/scss_inheritance.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/user_interface/scss_inheritance.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/user_interface/scss_inheritance.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/user_interface/scss_inheritance.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/user_interface/scss_inheritance.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/user_interface/scss_inheritance.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/user_interface/scss_inheritance.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/user_interface/scss_inheritance.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/user_interface/scss_inheritance.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/user_interface/scss_inheritance.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/user_interface/scss_inheritance.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/user_interface/scss_inheritance.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/user_interface/scss_inheritance.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/user_interface/scss_inheritance.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](icons.html)|
- [previous](view_architectures.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [User interface](../user_interface.html)»
- [SCSS inheritance]()

# SCSS inheritance[](#scss-inheritance)

## Overview[](#overview)

Managing SCSS assets in Odoo is not as straightforward as it is in some other environments, but it’s highly efficient.

Modularity is key. The inheritance scheme described further allows Odoo to:

- 

customize the Bootstrap CSS framework;

- 

handle two different webclient designs (Community and Enterprise);

- 

handle backend and frontend bundles separately (including the user’s website design);

- 

contextually load only necessary assets;

- 

handle multiple color-schemes (e.g.: dark-mode);

## SCSS’s`!default` directive[](#scss-s-default-directive)

“Direct variables’ overrides” are technically possible in SCSS but may lead to inconsistent results in complex environments like Odoo.

Example
` library.scss`[](#id1)

```
$foo: red;

```

`customization_layer.scss`[](#id2)

```
$foo: blue; // -> Don't!

```

Indeed, since the compilation process acts across different interdependent bundles, re-assigning a variable in the “wrong spot” may lead to unexpected cascading results.

SCSS provides several techniques to overcome these issues (e.g.:[shadowing](https://sass-lang.com/documentation/variables#shadowing)), but the most critical procedure in Odoo is the use of the`!default` flag.

When using the`!default` flag, the compiler assigns a value** only** if that variable is not yet defined.

As a result of this technique, the priority in which variables are assigned matches the assets’ loading order.

Example
` customization_layer.scss`[](#id3)

```
$foo: red !default;

```

`library.scss`[](#id4)

```
$foo: blue !default; // -> Already defined, line ignored.
$bar: black !default; // -> Not defined yet, value assigned.

```

`component.scss`[](#id5)

```
.component {
   color: $foo; // -> 'color: red;'
   background: $bar; // -> 'background: black;'
}

```

See also

`!default` flag on the[ SASS Documentation](https://sass-lang.com/documentation/variables#default-values)

## Odoo’s SCSS inheritance system[](#odoo-s-scss-inheritance-system)

The following diagram conceptually illustrates the compilation order in which the CSS and SCSS variables are defined.

```
↓ [Compilation starts]
⏐
↓ web.dark_mode_variables
⏐   ├─ Primary Variables
⏐   └─ Components Variables
⏐
↓ web._assets_primary_variables
⏐   ├─ Primary Variables (enterprise)
⏐   ├─ Components Variables (enterprise)
⏐   ├─ Primary Variables (community)
⏐   └─ Components Variables (community)
⏐
↓ web._assets_bootstrap
⏐
↓ web.assets_backend
⏐   ├─ ...
⏐   ├─ CSS variables definition
⏐   └─ CSS variables contextual adaptations
⏐
● [Visual result on screen]

```

Important

 This diagram is incomplete and does not match the current bundles’ organization. Read more on[ asset bundles](../frontend/assets.html#reference-assets-bundle).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/user_interface/scss_inheritance.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](icons.html)|
- [previous](view_architectures.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [User interface](../user_interface.html)»
- [SCSS inheritance]()