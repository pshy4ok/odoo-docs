> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](bill_configuration.html)|
- [previous](../basic_setup.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Basic setup](../basic_setup.html)»
- [Manufacturing product configuration]()

# Manufacturing product configuration[](#manufacturing-product-configuration)

In order to manufacture a product in Odoo* Manufacturing*, the product must be properly configured. Doing so consists of enabling the* Manufacturing* route and configuring a bill of materials (BoM) for the product. Once these steps are completed, the product is selectable when creating a new manufacturing order.

## Activate the Manufacture route[](#activate-the-manufacture-route)

The Manufacture route is activated for each product on its own product page. To do so, begin by navigating to Manufacturing ‣ Products ‣ Products. Then, select an existing product, or create a new one by clicking New.

On the product page, select the Inventory tab, then enable the Manufacture checkbox in the Routes section. This tells Odoo the product can be manufactured.

### Lot/serial number tracking[](#lot-serial-number-tracking)

The assignment of lots or serial numbers to newly manufactured products is optional. To optionally[ assign lots or serial numbers](../../inventory/product_management/product_tracking.html)to newly manufactured products, go to the Traceability section in the Inventory tab. In the Tracking field, select By Unique Serial Number or By Lots.

Doing so enables the* Lot/Serial Number* field on a manufacturing order, or the* Register Production* instruction on a work order card in the* Shop Floor* app.

**Lot/Serial Number** field on the MO.[](#id1)

**Register Production** option to generate lot/serial number on a work order card.[](#id2)

## Configure a bill of materials (BoM)[](#configure-a-bill-of-materials-bom)

Next, a BoM must be configured for the product so Odoo knows how it is manufactured. A BoM is a list of the components and operations required to manufacture a product.

To create a BoM for a specific product, navigate to Manufacturing ‣ Products ‣ Products, then select the product. On the product page, click the Bill of Materials smart button at the top of the page, then select New to configure a new BoM.

On the BoM, the Product field auto-populates with the product. In the Quantity field, specify the number of units that the BoM produces.

Add a component to the BoM by selecting the Components tab and clicking Add a line. Select a component from the Component drop-down menu, then enter the quantity in the Quantity field. Continue adding components on new lines until all components have been added.

Next, select the Operations tab. Click Add a line and a Create Operations pop-up window appears. In the Operation field, specify the name of the operation being added (e.g. Assemble, Cut, etc.). Select the work center where the operation will be carried out from the Work Center drop-down menu. Finally, click Save & Close to finish adding operations, or Save & New to add more.

Important

 The Operations tab only appears if the Work Orders setting is enabled. To do so, navigate to Manufacturing ‣ Configuration ‣ Settings, then enable the Work Orders checkbox.

Learn more

 The section above provides instructions for creating a basic BoM that allows a product to be manufactured in Odoo. However, it is by no means an exhaustive summary of all the options available when configuring a BoM. For more information about bills of materials, see the documentation on how to[ create a bill of materials](bill_configuration.html).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/manufacturing/basic_setup/configure_manufacturing_product.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](bill_configuration.html)|
- [previous](../basic_setup.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Basic setup](../basic_setup.html)»
- [Manufacturing product configuration]()