> Source: https://www.odoo.com/documentation/19.0/developer/howtos/javascript_field.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/javascript_field.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/javascript_field.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/javascript_field.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/javascript_field.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/javascript_field.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/javascript_field.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/javascript_field.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/javascript_field.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/javascript_field.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/javascript_field.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/javascript_field.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/javascript_field.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/javascript_field.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/javascript_field.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/javascript_field.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/javascript_field.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/javascript_field.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/javascript_field.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/javascript_field.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/javascript_field.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](javascript_view.html)|
- [previous](scss_tips.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [How-to guides](../howtos.html)»
- [Customize a field]()

# Customize a field[](#customize-a-field)

## Subclass an existing field component[](#subclass-an-existing-field-component)

Let’s take an example where we want to extends the` BooleanField` to create a boolean field displaying “Late!” in red whenever the checkbox is checked.

- 

Create a new widget component extending the desired field component.
`late_order_boolean_field.js`[](#id1)

```
import { registry } from "@web/core/registry";
import { BooleanField } from "@web/views/fields/boolean/boolean_field";
import { Component, xml } from "@odoo/owl";

class LateOrderBooleanField extends BooleanField {
   static template = "my_module.LateOrderBooleanField";
}

```

- 

Create the field template.

The component uses a new template with the name` my_module.LateOrderBooleanField`. Create it by inheriting the current template of the` BooleanField`.
`late_order_boolean_field.xml`[](#id2)

```
<?xml version="1.0" encoding="UTF-8" ?>
<templates xml:space="preserve">
    <t t-name="my_module.LateOrderBooleanField" t-inherit="web.BooleanField">
        <xpath expr="//CheckBox" position="after">
              <span t-if="props.value" class="text-danger"> Late! </span>
        </xpath>
    </t>
</templates>

```

- 

Register the component to the fields registry.
`late_order_boolean_field.js`[](#id3)

```
registry.category("fields").add("late_boolean", LateOrderBooleanField);

```

- 

Add the widget in the view arch as an attribute of the field.

```
<field name="somefield" widget="late_boolean"/>

```

## Create a new field component[](#create-a-new-field-component)

Assume that we want to create a field that displays a simple text in red.

- 

Create a new Owl component representing our new field
` my_text_field.js`[](#id4)

```
import { standardFieldProps } from "@web/views/fields/standard_field_props";
import { Component, xml } from "@odoo/owl";
import { registry } from "@web/core/registry";

export class MyTextField extends Component {
   static template = xml`
      <input t-att-id="props.id" class="text-danger" t-att-value="props.value" onChange.bind="onChange" />
   `;
   static props = { ...standardFieldProps };
   static supportedTypes = ["char"];

   /**
   * @param {boolean} newValue
   */
   onChange(newValue) {
      this.props.update(newValue);
   }
}

```

The imported` standardFieldProps` contains the standard props passed by the` View` such as the` update` function to update the value, the` type` of the field in the model, the` readonly` boolean, and others.

- 

In the same file, register the component to the fields registry.
`my_text_field.js`[](#id5)

```
registry.category("fields").add("my_text_field", MyTextField);

```

This maps the widget name in the arch to its actual component.

- 

Add the widget in the view arch as an attribute of the field.

```
<field name="somefield" widget="my_text_field"/>

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/javascript_field.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](javascript_view.html)|
- [previous](scss_tips.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [How-to guides](../howtos.html)»
- [Customize a field]()