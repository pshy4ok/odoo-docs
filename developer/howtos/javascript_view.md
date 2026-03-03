> Source: https://www.odoo.com/documentation/19.0/developer/howtos/javascript_view.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/howtos/javascript_view.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/howtos/javascript_view.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/howtos/javascript_view.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/howtos/javascript_view.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/howtos/javascript_view.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/howtos/javascript_view.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/howtos/javascript_view.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/howtos/javascript_view.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/howtos/javascript_view.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/howtos/javascript_view.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/howtos/javascript_view.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/howtos/javascript_view.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/howtos/javascript_view.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/howtos/javascript_view.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/howtos/javascript_view.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/howtos/javascript_view.html)

- [Master](https://www.odoo.com/documentation/master/developer/howtos/javascript_view.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/howtos/javascript_view.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/howtos/javascript_view.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/howtos/javascript_view.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](javascript_client_action.html)|
- [previous](javascript_field.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [How-to guides](../howtos.html)»
- [Customize a view type]()

# Customize a view type[](#customize-a-view-type)

## Subclass an existing view[](#subclass-an-existing-view)

Assume we need to create a custom version of a generic view. For example, a kanban view with some extra ribbon-like widget on top (to display some specific custom information). In that case, this can be done in a few steps:

- 

Extend the kanban controller/renderer/model and register it in the view registry.
`custom_kanban_controller.js`[](#id1)

```
import { KanbanController } from "@web/views/kanban/kanban_controller";
import { kanbanView } from "@web/views/kanban/kanban_view";
import { registry } from "@web/core/registry";

// the controller usually contains the Layout and the renderer.
class CustomKanbanController extends KanbanController {
    static template = "my_module.CustomKanbanView";

    // Your logic here, override or insert new methods...
    // if you override setup(), don't forget to call super.setup()
}

export const customKanbanView = {
    ...kanbanView, // contains the default Renderer/Controller/Model
    Controller: CustomKanbanController,
};

// Register it to the views registry
registry.category("views").add("custom_kanban", customKanbanView);

```

In our custom kanban, we defined a new template. We can either inherit the kanban controller template and add our template pieces or we can define a completely new template.
`custom_kanban_controller.xml`[](#id2)

```
<?xml version="1.0" encoding="UTF-8" ?>
<templates>
    <t t-name="my_module.CustomKanbanView" t-inherit="web.KanbanView">
        <xpath expr="//Layout" position="before">
            <div>
                Hello world !
            </div>
        </xpath>
    </t>
</templates>

```

- 

Use the view with the` js_class` attribute in arch.

```
<kanban js_class="custom_kanban">
    <templates>
        <t t-name="card">
            <!--Your comment-->
        </t>
    </templates>
</kanban>

```

The possibilities for extending views are endless. While we have only extended the controller here, you can also extend the renderer to add new buttons, modify how records are presented, or customize the dropdown, as well as extend other components such as the model and` buttonTemplate`.

## Create a new view from scratch[](#create-a-new-view-from-scratch)

Creating a new view is an advanced topic. This guide highlight only the essential steps.

- 

Create the controller.

The primary role of a controller is to facilitate the coordination between various components of a view, such as the Renderer, Model, and Layout.
`beautiful_controller.js`[](#id3)

```
import { Layout } from "@web/search/layout";
import { useService } from "@web/core/utils/hooks";
import { Component, onWillStart, useState} from "@odoo/owl";

export class BeautifulController extends Component {
    static template = "my_module.View";
    static components = { Layout };

    setup() {
        this.orm = useService("orm");

        // The controller create the model and make it reactive so whenever this.model is
        // accessed and edited then it'll cause a rerendering
        this.model = useState(
            new this.props.Model(
                this.orm,
                this.props.resModel,
                this.props.fields,
                this.props.archInfo,
                this.props.domain
            )
        );

        onWillStart(async () => {
            await this.model.load();
        });
    }
}

```

The template of the Controller displays the control panel with Layout and also the renderer.
`beautiful_controller.xml`[](#id4)

```
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
    <t t-name="my_module.View">
        <Layout display="props.display" className="'h-100 overflow-auto'">
            <t t-component="props.Renderer" records="model.records" propsYouWant="'Hello world'"/>
        </Layout>
    </t>
</templates>

```

- 

Create the renderer.

The primary function of a renderer is to generate a visual representation of data by rendering the view that includes records.
`beautiful_renderer.js`[](#id5)

```
import { Component } from "@odoo/owl";
export class BeautifulRenderer extends Component {
    static template = "my_module.Renderer";
}

```

`beautiful_renderer.xml`[](#id6)

```
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
    <t t-name="my_module.Renderer">
        <t t-esc="props.propsYouWant"/>
        <t t-foreach="props.records" t-as="record" t-key="record.id">
            // Show records
        </t>
    </t>
</templates>

```

- 

Create the model.

The role of the model is to retrieve and manage all the necessary data in the view.
`beautiful_model.js`[](#id7)

```
import { KeepLast } from "@web/core/utils/concurrency";

export class BeautifulModel {
    constructor(orm, resModel, fields, archInfo, domain) {
        this.orm = orm;
        this.resModel = resModel;
        // We can access arch information parsed by the beautiful arch parser
        const { fieldFromTheArch } = archInfo;
        this.fieldFromTheArch = fieldFromTheArch;
        this.fields = fields;
        this.domain = domain;
        this.keepLast = new KeepLast();
    }

    async load() {
        // The keeplast protect against concurrency call
        const { length, records } = await this.keepLast.add(
            this.orm.webSearchRead(this.resModel, this.domain, [this.fieldsFromTheArch], {})
        );
        this.records = records;
        this.recordsLength = length;
    }
}

```

Note

 For advanced cases, instead of creating a model from scratch, it is also possible to use` RelationalModel`, which is used by other views.

- 

Create the arch parser.

The role of the arch parser is to parse the arch view so the view has access to the information.
`beautiful_arch_parser.js`[](#id8)

```
import { XMLParser } from "@web/core/utils/xml";

export class BeautifulArchParser extends XMLParser {
    parse(arch) {
        const xmlDoc = this.parseXML(arch);
        const fieldFromTheArch = xmlDoc.getAttribute("fieldFromTheArch");
        return {
            fieldFromTheArch,
        };
    }
}

```

- 

Create the view and combine all the pieces together, then register the view in the views registry.
`beautiful_view.js`[](#id9)

```
import { registry } from "@web/core/registry";
import { BeautifulController } from "./beautiful_controller";
import { BeautifulArchParser } from "./beautiful_arch_parser";
import { BeautifylModel } from "./beautiful_model";
import { BeautifulRenderer } from "./beautiful_renderer";

export const beautifulView = {
    type: "beautiful",
    display_name: "Beautiful",
    icon: "fa fa-picture-o", // the icon that will be displayed in the Layout panel
    multiRecord: true,
    Controller: BeautifulController,
    ArchParser: BeautifulArchParser,
    Model: BeautifulModel,
    Renderer: BeautifulRenderer,

    props(genericProps, view) {
        const { ArchParser } = view;
        const { arch } = genericProps;
        const archInfo = new ArchParser().parse(arch);

        return {
            ...genericProps,
            Model: view.Model,
            Renderer: view.Renderer,
            archInfo,
        };
    },
};

registry.category("views").add("beautifulView", beautifulView);

```

- 

Declare the[ view](../reference/user_interface/view_records.html#reference-view-records-structure)in the arch.

```
...
<record id="my_beautiful_view" model="ir.ui.view">
  <field name="name">my_view</field>
  <field name="model">my_model</field>
  <field name="arch" type="xml">
      <beautiful fieldFromTheArch="res.partner"/>
  </field>
</record>
...

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/howtos/javascript_view.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](javascript_client_action.html)|
- [previous](javascript_field.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Developer](../../developer.html)»
- [How-to guides](../howtos.html)»
- [Customize a view type]()