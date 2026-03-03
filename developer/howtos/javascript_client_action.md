> Source: https://www.odoo.com/documentation/19.0/developer/howtos/javascript_client_action.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/javascript_client_action.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/javascript_client_action.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/javascript_client_action.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/javascript_client_action.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/javascript_client_action.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/javascript_client_action.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/javascript_client_action.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/javascript_client_action.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/javascript_client_action.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/javascript_client_action.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/javascript_client_action.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/javascript_client_action.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/javascript_client_action.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/javascript_client_action.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/javascript_client_action.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/javascript_client_action.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/javascript_client_action.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/javascript_client_action.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/javascript_client_action.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/javascript_client_action.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](standalone_owl_application.html)|
- [previous](javascript_view.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [How-to guides](../howtos.html)»
- [Create a client action]()

# Create a client action[](#create-a-client-action)

A client action triggers an action that is entirely implemented in the client side. One of the benefits of using a client action is the ability to create highly customized interfaces with ease. A client action is typically defined by an OWL component; we can also use the web framework and use services, core components, hooks,…

- 

Create the[ client action](../reference/backend/actions.html#reference-actions-client), don’t forget to make it accessible.

```
<record model="ir.actions.client" id="my_client_action">
    <field name="name">My Client Action</field>
    <field name="tag">my_module.MyClientAction</field>
</record>

```

- 

Create a component that represents the client action.
`my_client_action.js`[](#id1)

```
import { registry } from "@web/core/registry";

import { Component } from  "@odoo/owl";

class MyClientAction extends Component {
    static template = "my_module.clientaction";
}

// remember the tag name we put in the first step
registry.category("actions").add("my_module.MyClientAction", MyClientAction);

```

`my_client_action.xml`[](#id2)

```
<?xml version="1.0" encoding="UTF-8" ?>
<templates xml:space="preserve">
    <t t-name="awesome_tshirt.clientaction">
        Hello world
    </t>
</templates>

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/javascript_client_action.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](standalone_owl_application.html)|
- [previous](javascript_view.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [How-to guides](../howtos.html)»
- [Create a client action]()