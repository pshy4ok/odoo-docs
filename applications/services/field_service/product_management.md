> Source: https://www.odoo.com/documentation/19.0/applications/services/field_service/product_management.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/field_service/product_management.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/field_service/product_management.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/field_service/product_management.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/field_service/product_management.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/field_service/product_management.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/field_service/product_management.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/field_service/product_management.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/field_service/product_management.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/field_service/product_management.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/field_service/product_management.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/field_service/product_management.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/field_service/product_management.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/field_service/product_management.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/field_service/product_management.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/field_service/product_management.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/field_service/product_management.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/field_service/product_management.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/field_service/product_management.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/field_service/product_management.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/field_service/product_management.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](planning_itinerary.html)|
- [previous](creating_tasks.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Field Service](../field_service.html)»
- [Product management]()

# Product management[](#product-management)

When field service workers perform tasks on-site, they commonly use products to complete their work. Odoo Field Service allows them to record these products using the** product catalog** and** default warehouse** features. Doing so keeps your inventory up-to-date in real-time and automatically adds the products to the invoice.

## Product catalog[](#product-catalog)

To activate the product catalog for Field Service, go to Field Service ‣ Configuration ‣ Settings and enable the Time and Material Invoicing feature.

To add products to a task, proceed as follows:

- 

Go to Field Service and open a task.

- 

Click the Products smart button.

- 

Click Add on a product card to add it to your task.

- 

If needed, adjust the number of products using the-and+buttons.

Going back to your task, the smart button now displays the amount of products you added and the price. You can return to the product catalog at any time to edit the product selection.

Tip

- 

 To create and edit products from Field Service, go to Field Service ‣ Configuration ‣ Products.

- 

To find your products more easily, use the search bar and filter your products by Product Category and Attributes.

## User default warehouse[](#user-default-warehouse)

Setting up a** default warehouse** can be useful for field technicians who keep a supply on the go in their van or those who always resupply from the same warehouse. It also allows field workers to switch between warehouses from their profiles.

Products in sales orders created during field interventions are always pulled from the default warehouse, keeping the inventory accurate.

See also

[ Inventory](../../inventory_and_mrp/inventory.html)

## Configuration[](#configuration)

To set up a user default warehouse, the[ storage locations](../../inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)feature needs to be activated in the** Inventory** app. It is also necessary to have more than one warehouse in your database.

You can either set it up[ for your profile](#default-warehouse-my-profile), or[ for all users](#default-warehouse-all-users).

See also

[ Locations](../../inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)

### For your profile[](#for-your-profile)

To set up a default warehouse for yourself, click your** profile icon** in the upper right corner of the screen, then, go to My Profile ‣ Preferences ‣ Default Warehouse. Select the default warehouse from the drop-down menu.

### For all users[](#for-all-users)

To set up a default warehouse for a specific user, go to Settings ‣ Users ‣ Manage users, select a user, then go to the Preferences tab. Scroll down to Inventory, and select the default warehouse from the drop-down menu.

## Use in field service tasks[](#use-in-field-service-tasks)

Once a default warehouse has been configured for a user, the materials used for a sales order related to a Field Service task are pulled from that specific warehouse. Open the related sales order, go to the Other Info tab, then scroll down to Delivery. The default warehouse is applied correctly.

Once the Field Service task is marked as done, the stock of the default warehouse is automatically updated.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/field_service/product_management.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](planning_itinerary.html)|
- [previous](creating_tasks.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Field Service](../field_service.html)»
- [Product management]()