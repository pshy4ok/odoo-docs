> Source: https://www.odoo.com/documentation/19.0/applications/general/developer_mode.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/developer_mode.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/developer_mode.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/developer_mode.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/developer_mode.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/developer_mode.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/developer_mode.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/developer_mode.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/developer_mode.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/developer_mode.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/developer_mode.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/developer_mode.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/developer_mode.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/developer_mode.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/developer_mode.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/developer_mode.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/developer_mode.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/developer_mode.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/developer_mode.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/developer_mode.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/developer_mode.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](../../administration.html)|
- [previous](integrations/cloud_storage.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Developer mode (debug mode)]()

# Developer mode (debug mode)[](#developer-mode-debug-mode)

The developer mode, also known as debug mode, unlocks access to advanced[ tools and settings](#developer-mode-tools)in Odoo.

Warning

 Proceed with caution, as some developer tools and technical settings are considered advanced and may have associated risks. Only use them if you understand the implications and are confident in your actions.

Note

 The developer mode is also available with[ assets](../../developer/reference/frontend/framework_overview.html#frontend-framework-assets-debug-mode), which are used to debug JavaScript code, and with[ tests assets](../../developer/reference/frontend/framework_overview.html#frontend-framework-tests-debug-mode), which are used to run test tours.

## Activation[](#activation)

To activate it, open the Settings app, scroll down to the Developer Tools section, and click Activate the developer mode.

Once activated, the Deactivate the developer mode option becomes available.

To activate the developer mode** from anywhere in the database**, add`?debug=1` at the end of the URL (e.g.,`https://example.odoo.com/odoo?debug=1`). To deactivate it, use`?debug=0` instead.

Use`?debug=assets` to activate the developer mode with assets and`?debug=tests` to activate it with tests assets.

Tip

 Open the** command palette** by pressing` Ctrl+K` or` Cmd⌘+K`, then type` debug` to activate the developer mode with assets or deactivate it.

Browser extension

 The[ Odoo Debug](https://github.com/Droggol/OdooDebug)browser extension adds an icon to toggle developer mode on or off from the browser’s toolbar. It is available on the[ Chrome Web Store](https://chromewebstore.google.com/detail/odoo-debug/hmdmhilocobgohohpdpolmibjklfgkbi)and[ Firefox Add-ons](https://addons.mozilla.org/firefox/addon/odoo-debug/).

## Developer tools and technical menu[](#developer-tools-and-technical-menu)

Once the developer mode is activated, the developer tools can be accessed by clicking the**(bug)icon. The menu contains tools useful for understanding or editing technical data, such as a view’s field, filters, or actions. The options available depend on where the menu is accessed from.

Database administrators can access the technical menu from the Settings app. It contains advanced database settings, such as ones related to the database structure, security, actions, etc.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/developer_mode.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](../../administration.html)|
- [previous](integrations/cloud_storage.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Developer mode (debug mode)]()