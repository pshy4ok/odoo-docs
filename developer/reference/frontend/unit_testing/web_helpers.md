> Source: https://www.odoo.com/documentation/19.0/developer/reference/frontend/unit_testing/web_helpers.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/frontend/unit_testing/web_helpers.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/frontend/unit_testing/web_helpers.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/frontend/unit_testing/web_helpers.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/frontend/unit_testing/web_helpers.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/frontend/unit_testing/web_helpers.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/frontend/unit_testing/web_helpers.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/frontend/unit_testing/web_helpers.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/frontend/unit_testing/web_helpers.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/frontend/unit_testing/web_helpers.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/frontend/unit_testing/web_helpers.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/frontend/unit_testing/web_helpers.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/frontend/unit_testing/web_helpers.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/frontend/unit_testing/web_helpers.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/frontend/unit_testing/web_helpers.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/frontend/unit_testing/web_helpers.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/frontend/unit_testing/web_helpers.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/frontend/unit_testing/web_helpers.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/frontend/unit_testing/web_helpers.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/frontend/unit_testing/web_helpers.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/frontend/unit_testing/web_helpers.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](mock_server.html)|
- [previous](hoot.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Web framework](../../frontend.html)»
- [JavaScript Unit Testing](../unit_testing.html)»
- [Web test helpers]()

# Web test helpers[](#web-test-helpers)

## Overview[](#overview)

After the[“@odoo/hoot”](hoot.html)module, the second most-solicited module in test files should be`"@web/../tests/web_test_helpers"`.

This module contains all the helpers that combine the low-level helpers provided by Hoot, with all the most common features that are used in tests in Odoo.

These helpers are many, and this section of the documentation will only highlight the most common ones, and the way they interact with one another.

For a full list of available helpers, you may refer to the[ web_test_helpers file](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/web_test_helpers.js).

## Mock environment[](#mock-environment)

The` makeMockEnv` helper is the lowest helper that can spawn an` env`.

It will take care of

- 

 creating the` env` object itself, pre-configured with all the required properties for the proper functioning of web components, such as` getTemplate` or` translateFn`;

- 

spawning a` MockServer`(if one did not exist already for that test);

- 

starting all registered[ services](../services.html), and awaiting until they are all ready;

- 

initiating other features that are not tied to a service, such as the web` router`;

- 

guaranteeing the teardown of all the features in its setup at the end of the test.

This method is great for testing low-level features, such as[ services](../services.html)that are not tied to a[ Component](https://github.com/odoo/owl/blob/master/doc/reference/component.md):

```
// Can be further configured, but is already packed with all the necessary stuff
const env = await makeMockEnv();

expect(env.isSmall).toBe(false);

```

Note

 Like[ makeMockServer](mock_server.html#mock-server-spawning), only one` env` can be active for a given test. It is not necessary to call` makeMockEnv` manually to retrieve the current environment instance; the` getMockEnv` helper can be called instead.

Example

- 

[ DateTime input tests](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/core/components/datetime/datetime_input.test.js)

- 

[Name service tests](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/core/name_service.test.js)

## Mounting components[](#mounting-components)

Instantiating and appending[ components](https://github.com/odoo/owl/blob/master/doc/reference/component.md)to the DOM is meant to be easy, through the use of the` mountWithCleanup` helper. It will prepare an` env` internally (if one does not exist yet), which in turn also makes sure that a` MockServer` is running.

It takes a` Component` class as its first argument, and an* optional* parameters second argument, used to specify` props` or a custom` target`:

```
await mountWithCleanup(Checkbox, {
    props: {
        value: false
    },
});

```

This helper will return the active` Component` instance.

Important

 It is generally* ill-advised* to retrieve the` Component` instance to directly interact with it or to perform assertions on its internal variables. The only “accepted” use cases are when the` Component` is displaying hard-to-retrieve information in the DOM, such as graphs in a[ canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API). For most cases, it is highly preferred to query derived information in the DOM.

Example

- 

[ Checkbox tests](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/core/checkbox.test.js)

- 

[Popover tests](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/core/popover/popover.test.js)

- 

[DateTimePicker tests](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/core/components/datetime/datetime_picker.test.js)

## Mounting views[](#mounting-views)

Mounting a view is simply a matter of using[ mountWithCleanup](#web-test-helpers-components)with the[ View](https://github.com/odoo/odoo/blob/19.0/addons/web/static/src/views/view.js)component and the correct properties.

For that purpose, web test helpers export a` mountView` helper, taking a parameters object determining the view` type`,`resModel`, and other optional properties such as an XML` arch`:

```
// Resolves when the view is fully ready
await mountView({
    type: "list",
    resModel: "res.partner",
    arch: /* xml */ `
        <list>
            <field name="display_name" />
        </list>
    `,
});

```

Like the previous helpers on top of which` mountView` is built, it will ensure that both an` env` and a` MockServer` are running for the current test.

Note

 Like[ mountWithCleanup](#web-test-helpers-components), it is* NOT* recommended to retrieve the returned[ View](https://github.com/odoo/odoo/blob/19.0/addons/web/static/src/views/view.js)component instance. It can however be done, for cases like the[ Graph view](https://github.com/odoo/odoo/blob/19.0/addons/web/static/src/views/graph/graph_view.js).

Example

- 

[ Calendar view tests](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/views/calendar/calendar_view.test.js)

- 

[Graph view tests](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/views/graph/graph_view.test.js)

- 

[Kanban view tests](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/views/kanban/kanban_view.test.js)

## Interacting with components[](#interacting-with-components)

Hoot provides helpers to interact with the DOM (e.g.`click`,`press`, etc.). However, these helpers present 2 issues when interacting with more complex components:

- 

helpers try to interact instantly, while sometimes the element has yet to be appended to the document (in an unknown amount of time);

- 

helpers only wait a single micro-task tick per dispatched event, while most Owl-based UIs take at least a full animation frame to update.

```
// Edit record name
await click(".o_field_widget[name=name]");
await edit("Gaston Lagaffe");

// Potential error 1: button may not be in the DOM yet
await click(".btn:contains(Save)");

// Potential error 2: view is not yet updated
expect(".o_field_widget[name=name]").toHaveText("Gaston Lagaffe");

```

With these constraints in mind, web test helpers provide the` contains` helper:

```
// Combines 'click' + 'edit' + 'animationFrame' calls
await contains(".o_field_widget[name=name]").edit("Gaston Lagaffe");
// Waits for (at least) a full animation frame after the click
await contains(".btn:contains(Save)").click();
expect(".o_field_widget[name=name]").toHaveText("Gaston Lagaffe");

```

This approach, while seemingly drifting a bit further away from the concept of “unit testing”, is still a nice and convenient way to test more complex units such as[ views](https://github.com/odoo/odoo/blob/19.0/addons/web/static/src/views/view.js), the[ WebClient](https://github.com/odoo/odoo/blob/19.0/addons/web/static/src/webclient/webclient.js), or interactions between couples of[ services](../services.html)and components.

It should however not become the default for all interactions, as some of them still need to happen* precisely* within a given time frame, which is a concept completely ignored by` contains`.

Note

 Most helpers in Hoot are available as methods of a` contains` instance, with (generally) the same shape and API.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/frontend/unit_testing/web_helpers.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](mock_server.html)|
- [previous](hoot.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Web framework](../../frontend.html)»
- [JavaScript Unit Testing](../unit_testing.html)»
- [Web test helpers]()