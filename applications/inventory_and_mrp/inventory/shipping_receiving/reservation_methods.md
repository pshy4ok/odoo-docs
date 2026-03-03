> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](reservation_methods/at_confirmation.html)|
- [previous](setup_configuration/dispatch.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Shipping and receiving](../shipping_receiving.html)»
- [Reservation methods]()

# Reservation methods[](#reservation-methods)

Companies that sell and deliver goods to customers need to make sure they always have stock on-hand, so when new sales orders are confirmed, they can deliver products on time.

In Odoo, this can be handled using* reservation methods*. Reservation methods control how products included in a delivery order (DO) should be reserved for delivery, ensuring they are reserved at the correct times, for the correct orders.

There are three different reservation methods in Odoo:*At Confirmation*,*Manually*, and* Before scheduled date*.

Reserves products** only** when a sales order is confirmed,**and** if stock is already available.

Once a quote is confirmed, product availability** must** be checked manually, and the required quantity** must** be reserved manually.

A specific number of days can be selected; this is the maximum number of days** before** a scheduled delivery date that products should be reserved.

## Configuration[](#configuration)

Reservation methods are set on individual operations types. To configure reservation methods, go to Inventory app ‣ Configuration ‣ Operations Types. Then, select the desired operation type. Or, create a new one by clicking New.

In the General tab of the operation type form, locate the Reservation Method option, and choose which method should be used for this type of operation.

Tip

 If the Before scheduled date reservation method is selected, a new Reserve before scheduled date field appears below. From this field, the number of days before and days before when starred can be changed from the default` 0`.

Changing the days before value changes the maximum number of days before a scheduled date that products should be reserved.

Changing the days before when starred value changes the maximum number of days before a scheduled date that starred (favorited) transfers for products should be reserved.

## Required applications[](#required-applications)

The two required applications that** must** be[ installed](../../../general/apps_modules.html#general-install)to use reservation methods are the* Sales* and* Inventory* apps.

Note

 In addition to delivery orders, reservation methods can also be used for* manufacturing orders*,*resupply subcontractor* orders, orders for* repairs*, and* internal transfers*, if desired. To enable this, configure the additional settings:

- 

**For manufacturing orders:**Install the* Manufacturing* application by going to the Apps application, locating the* Manufacturing* app, and clicking Install.

- 

**For resupply subcontractor:**Navigate to Manufacturing app ‣ Configuration ‣ Settings, and under the Operations section, enable Subcontracting. Then, click Save.

- 

**For repairs:**Install the* Repairs* application by going to the Apps application, locating the* Repairs* app, and clicking Install.

- 

**For internal transfers:**Navigate to Inventory app ‣ Configuration ‣ Settings, and under the Warehouse section, enable Storage Locations. Then, click Save.

Once these apps are installed, no additional features need to be enabled from the settings for reservation methods to work. They will be available by default on certain operations types, and can be viewed and changed by navigating to Inventory app ‣ Configuration ‣ Operations Types, and then clicking on a specific operations type.

Note

 When the Type of Operation is changed to Receipt on an Operations Type form, reservation methods are** not** available.

See also

- 

[ At confirmation reservation](reservation_methods/at_confirmation.html)

- 

[Manual reservation](reservation_methods/manually.html)

- 

[Before scheduled date reservation](reservation_methods/before_scheduled_date.html)

- [At confirmation reservation](reservation_methods/at_confirmation.html)
- [Manual reservation](reservation_methods/manually.html)
- [Before scheduled date reservation](reservation_methods/before_scheduled_date.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](reservation_methods/at_confirmation.html)|
- [previous](setup_configuration/dispatch.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Shipping and receiving](../shipping_receiving.html)»
- [Reservation methods]()