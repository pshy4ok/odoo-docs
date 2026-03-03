> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../reservation_methods.html)|
- [previous](print_on_validation.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [Dispatch management system]()

# Dispatch management system[](#dispatch-management-system)

The* dispatch management system* feature in Odoo is used to plan and build shipments. Key features include:

- 

**Load building**: Group products for specific carriers, assign those[ batches](../picking_methods/batch.html)to loading docks, and manage vehicle assignments based on fleet capacity. This ensures the right products are packed into the appropriate trucks for delivery.

- 

[Fleet management](../../../../hr/fleet.html): Track and manage the capacity of in-house delivery vehicles.

## Configuration[](#configuration)

To use the dispatch management system, the following setup must be completed:

- 

[Install](../../../../general/apps_modules.html#general-install)the** Fleet** application.

- 

Configure vehicle[ capacity (volume and weight)](#inventory-shipping-receiving-vehicle-capacity).

- 

Enter vehicle[ car model(s)](../../../../hr/fleet/models.html).

- 

Enable[ necessary features](#inventory-shipping-receiving-inventory-features)in the** Inventory** app.

- 

Set up[ vehicles as delivery methods](#inventory-shipping-receiving-delivery-method-for-carrier).

- 

Create[ dock locations](#inventory-shipping-receiving-docks).

### Vehicle capacity[](#vehicle-capacity)

To configure the vehicle capacity, go to Fleet app ‣ Configuration ‣ Categories.

Next, click New to add a new category, or click into an existing category to modify it. In the Name field, enter the type of vehicle (e.g.,`Pick-up truck`,`Van`, or` Cargo truck`). Then, enter the vehicle capacity in the Max Weight(in kilograms) and Max Volume(in cubic meters) fields.

Note

 The units of measurement for vehicle capacity are assigned at the global level in the** Settings** app, in the Units of Measure section.

See also

[ Vehicle category](../../../../hr/fleet/models.html#fleet-categories)

### Car model[](#car-model)

Configuring a vehicle’s car model is required when adding vehicles in Odoo. Ensure the correct* Category* is selected for a car model. Doing so automatically applies weight and volume capacities to all vehicles of that type.

To configure, navigate to Fleet app ‣ Configuration ‣ Models.

From the Models list, select an existing model, or click New in the top-left corner to create a new model. Then, set the relevant Category field to the relevant vehicle category.

See also

[ Create car model](../../../../hr/fleet/models.html)

### Inventory settings[](#inventory-settings)

Next, go to Inventory app ‣ Configuration ‣ Settings, and enable the required features for dispatch management.

In the Operations section, tick the Batch, Wave & Cluster Transfers checkbox to prepare batches of orders for delivery.

In the Shipping section, tick the Delivery Methods and Dispatch Management System checkboxes. Doing so allows specific vehicles to be[ set as carriers](#inventory-shipping-receiving-delivery-method-for-carrier).

In the Warehouse section, tick the Storage Locations checkbox to assign specific locations in the warehouse as loading zones for delivery trucks.

Then, once all the configurations are complete, be sure to click Save.

### Delivery method[](#delivery-method)

Next, assign each delivery vehicle as a* Carrier* by configuring a delivery method.

To configure delivery methods, go to Inventory app ‣ Configuration ‣ Delivery Methods. Select an existing delivery method, or click New.

See also

[ Configure delivery method](../setup_configuration.html)

On the Delivery Method form, enter a name for the delivery method. It is recommended to use identifying information, such as the vehicle description and license plate number (e.g.`Truck 123-ABCD`).

Since the delivery methods are managed internally, set the Provider to either Fixed Price or Based on Rules. For more information about how shipping prices are calculated, refer to the[ Delivery method](../setup_configuration.html)article.

Next, set a Delivery Product, which is the product that shows up as the customer’s[ delivery charge](../setup_configuration.html#inventory-shipping-sales-order)on the sales order or invoice.

Optionally, in the Availability tab, set the Countries,States, or Zip Prefixes to limit the range of local delivery.

Example delivery method, with the Zip Prefixes set to San Francisco’s zip code.[](#id1)

### Dock locations[](#dock-locations)

Each loading dock must have a dedicated location. To create or configure dock locations, go to Inventory app ‣ Configuration ‣ Locations.

Click the desired location, which opens the Location form. In the Additional Information section, tick the Is a Dock Location checkbox.

Location configuration page with Is a Dock Location checkbox ticked.[](#id2)

## Build loads[](#build-loads)

Once setup is complete,[assign orders to a carrier](#inventory-shipping-receiving-assign-carrier)and[ group them into batches](#inventory-shipping-receiving-create-batch). Then,[configure the batch form](#inventory-shipping-receiving-batch-form), as needed.

To group products, go to the Inventory app ‣ Operations ‣ Deliveries, which reveals a list of outgoing deliveries.

See also

 Since this article is about a specific use case, explore details about each picking method in their dedicated articles.

- 

[Batch picking](../picking_methods/batch.html)

- 

[Wave picking](../picking_methods/wave.html)

- 

[Cluster picking](../picking_methods/cluster.html)

### Carrier assignment[](#carrier-assignment)

Reveal the* Carrier* column, if it is not visible by default, by clicking the**(settings)icon in the top-right corner, and ticking the Carrier checkbox.

Tip

 Other useful columns to enable can be Zip code,Shipping Weight, and Shipping Volume.

Select the delivery orders for the batch by ticking the checkboxes on the left. Next, click into the line’s Carrier fields. In the resulting drop-down menu, choose the desired vehicle’s[ delivery method](#inventory-shipping-receiving-delivery-method-for-carrier). A Confirmation pop-up window appears, indicating the number of orders being added to the batch. Click Confirm, and the carrier is updated for all the selected records.

The delivery method` Truck 1-MER-001` is set as the Carrier for two delivery orders.[](#id3)

### Create batch[](#create-batch)

With the carrier set, begin adding orders to a batch or wave transfer by ticking the checkbox.

Note

 If a delivery order is already assigned to a batch transfer, assigning a batch transfer here does** not** update it.

Then, click the** Actions button, and click either Add to batch or Add to wave. In the pop-up window, ensure Add to is set to a new [batch/wave] transfer, then click Confirm.

Delivery orders are selected to be grouped into a wave transfer.[](#id4)

#### Alternative batch creation method[](#alternative-batch-creation-method)

Another place to create batches is by going to the Inventory app, and in the Delivery Orders card, click the**(three dots)icon. In the resulting drop-down menu, click Prepare batch.

Note

 The Transport Management drop-down menu contains other tools for fleet management:

- 

Manage Batches: open list of batches

- 

 Dock Dispatching: open weekly calendar view of scheduled batch operations

- 

 Batches by Route: Kanban view of batches grouped by fulfillment route

- 

 Calendar: open hourly calendar view of scheduled operations

- 

 Statistics: open pivot table of the batch transfers

###  Batch form[](#batch-form)

On the batch transfer form, fill the following fields out accordingly:

- 

Responsible: employee assigned to the picking. Leave blank if* any* worker can fulfill this picking.

- 

Operation Type: from the drop-down menu, select the operation type under which the picking is categorized.

- 

Scheduled Date: specifies the date by which the Responsible person should complete the transfer to the output location.

- 

Dock Location: select the loading location.

- 

Vehicle: select the vehicle, which will auto-fill Vehicle Category.

- 

Vehicle Category: show if the order exceeds the[ vehicle’s capacity limits](#inventory-shipping-receiving-vehicle-capacity)

Example

 The Volume bar is grayed out because the capacity has been reached.

#### Prepare delivery route[](#prepare-delivery-route)

To help the driver prepare, click the Map button at the top of the batch or wave form to view delivery destinations on a map. Selecting an individual delivery order pinpoints its location.

Note

 The Map button is only visible for transfers with the In progress status.

Additionally, use the View in Google Maps button to generate a route from the warehouse to the delivery points.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../reservation_methods.html)|
- [previous](print_on_validation.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [Dispatch management system]()