> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](owned_stock.html)|
- [previous](storage_category.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Inbound and outbound flows](../daily_operations.html)»
- [Sell stock from multiple warehouses using virtual locations]()

# Sell stock from multiple warehouses using virtual locations[](#sell-stock-from-multiple-warehouses-using-virtual-locations)

While keeping stock and selling inventory from one warehouse might work for smaller companies, bigger companies might need to keep stock in, or sell from, multiple warehouses in multiple locations.

Sometimes products included in a single sales order might take stock from two (or more) warehouses; in Odoo, pulling products from multiple warehouses to satisfy sales demands can be done using* virtual locations*.

Important

 The solution in this document, describing the use of a virtual warehouse to fulfill orders for multiple warehouses, has some limitations. Consider the following before proceeding:

- 

When the Warehouse field is set to a virtual warehouse on a sales order, the virtual warehouse’s address is indicated on the picking, packing, and delivery forms,**not** the actual warehouse’s address.

- 

Each location has a` warehouse_id`(hidden field). This means that the stock in the virtual warehouse will** not** be the sum of the stock of the real warehouses, but rather the sum of the stock in the locations whose warehouse ID is the virtual warehouse.

Danger

 Potential limitation for those using[ two](receipts_delivery_two_steps.html)or[ three-step delivery](delivery_three_steps.html):

- 

The output or packing zone on the various forms is incorrectly listed as the virtual warehouse’s address.

- 

There is no workaround for two or three-step deliveries.

- 

Proceed** only** if setting a virtual warehouse’s address as the output or packing zone makes sense for the company’s workflow.

Note

 In order to create virtual locations in warehouses, and proceed to the following steps, the Storage Locations and Multi-Step Routes features** must** be enabled.

To do so, go to Inventory app ‣ Configuration ‣ Settings, scroll down to the Warehouse section, and enable the Storage Locations and Multi-Step Routes options. Then,Save the changes to finish.

## Create virtual parent location[](#create-virtual-parent-location)

Before creating any virtual stock locations, create a new warehouse that acts as a* virtual* warehouse — the* parent* location of other physical warehouses.

Virtual warehouses are great for companies with multiple physical warehouses. This is because a situation might arise when one warehouse runs out of stock of a particular product, but another warehouse still has stock on-hand. In this case, stock from these two (or more) warehouses could be used to fulfill a single sales order.

The “virtual” warehouse acts as a single aggregator of all the inventory stored in a company’s physical warehouses, and is used (for traceability purposes) to create a hierarchy of locations in Odoo.

To create a new warehouse, go to Inventory app ‣ Configuration ‣ Warehouses, and click Create. From here, the warehouse Name and Short Name can be changed, and other warehouse details can be changed under the Warehouse Configuration tab.

Lastly, click Save to finish creating a* regular* warehouse. Continue following the steps below to finish configuring the virtual parent warehouse.

See also

- 

[ Warehouse configurations](../../warehouses_storage/inventory_management/warehouses.html)

- 

[Incoming and outgoing shipments](receipts_delivery_one_step.html#inventory-receipts-delivery-one-step-wh)

- 

[Inter-warehouse replenishment](../../warehouses_storage/replenishment/resupply_warehouses.html)

## Create child warehouses[](#create-child-warehouses)

Create at least two* child* warehouses to link to the virtual warehouse.

Important

 In order to take stock from multiple warehouses to fulfill a sales order, there needs to be at least** two** warehouses acting as child locations of the virtual parent location warehouse.

To do that, navigate to Inventory app ‣ Configuration ‣ Warehouses, click Create, and follow the[ preceding instructions](#inventory-routes-virtual-wh)to configure the physical stock locations.

Example
** Parent Warehouse**
 Warehouse:`Virtual Warehouse`
 Location:`VWH/Stock`
** Child Warehouses**
 Warehouses:`Warehouse A` and` Warehouse B`
 Locations:`WHA` and` WHB`

 Important

 While the virtual stock location will be changed to ‘View’ later, the Location Type** must** be Internal Location at this point to[ link the child warehouses](#inventory-routes-link-to-vwh)in the next section.

## Link child warehouses to virtual stock[](#link-child-warehouses-to-virtual-stock)

To set physical warehouses as child locations of the virtual location configured in the[ previous step](#inventory-routes-virtual-wh), navigate to Inventory app ‣ Configuration ‣ Locations.

Remove any filters from the search bar. Then, click the physical warehouse Location that was previously created to be a child location (e.g.`WHA`), and click Edit.

Change the Parent Location field from Physical Locations to the virtual warehouse’s** stock location**(e.g.`VWH/Stock`) from the drop-down menu, and click Save.

Important

 To select the virtual warehouse’s stock location in the Parent Location drop-down menu, the parent warehouse stock location (e.g.`VWH/Stock`)**must** have its Location Type set to Internal Location.

Repeat the preceding steps to configure two or more child warehouses.

Once complete, the virtual, parent warehouse (e.g.`VWH/Stock`) fulfills orders using stock from child warehouses (e.g.`WHA` and` WHB`), if there is insufficient stock in any one location.

## Set virtual stock location as ‘view’[](#set-virtual-stock-location-as-view)

Set the virtual stock location’s Location Type to View, as it is a non-existent location used to group various physical warehouses together.

To do that, navigate to Inventory app ‣ Configuration ‣ Locations.

Click the virtual warehouse’s stock location (e.g.`VWH/Stock`) that was[ previously created](#inventory-routes-virtual-wh), from the Locations list.

On the location form, under the Additional Information heading, set the Location Type to View.Save the changes.

Tip

 To view the total quantity across** all** linked child warehouses, go to the product form and click the On Hand smart button.

## Example: sell products from a virtual warehouse[](#example-sell-products-from-a-virtual-warehouse)

To sell products from multiple warehouses using a virtual parent location, the database must have at least** two** warehouses configured — with at least** one** product, with quantity on-hand in each warehouse, respectively.

Example

 The following product,`Toy soldier`, is available at each location with the quantities:

- 

`WHA/Stock`: 1

- 

` WHB/Stock`: 2

- 

 Warehouses` WHA` and` WHB` are child warehouses of the virtual warehouse` VWH`.

Create a quotation for the product by navigating to the Sales app and clicking Create. On the quote, add a Customer, and click Add a product to add the two products stored in the two warehouses.

Then, click the Other Info tab on the sales order form. Under the Delivery section, change the Warehouse field value to the virtual warehouse that was[ previously created](#inventory-routes-virtual-wh). Next,Confirm the sales order.

Then, click the Delivery smart button. From the warehouse delivery form, confirm that the Source Location value matches the Warehouse field value from the sales order. Both should list the virtual warehouse location.

Finally, on the warehouse delivery form, under the Detailed Operations tab, confirm that the Locations in the From column for each product match the child locations that are tied to the virtual parent location.

Important

 The Source Location on the warehouse delivery form, and the Warehouse under the Other Info tab on the sales order,**must** match for products in the sales order to be pulled from different warehouses.

- 

If the virtual warehouse is not in the Source Location field on the warehouse delivery form, retry product reservation by:

  - 

Running the scheduler: turn on[ developer mode](../../../../general/developer_mode.html#developer-mode), and then go to Inventory app ‣ Operations ‣ Run Scheduler.

  - 

Clicking Check Availability on the delivery order.

- 

If the virtual warehouse is** not** assigned to the Warehouse field on the sales order, then cancel it, and create a new sales order with the virtual warehouse set in the Warehouse field.

- 

If the Warehouse field is missing on the sales order form, then the multiple child warehouses may not have been set up correctly. Review the[ previous section](#inventory-routes-child-wh)to ensure the correct settings.

Tip

 To use a virtual* parent* location as the default warehouse for sales orders, each salesperson should have the virtual warehouse assigned to them from the drop-down menu next to Default Warehouse on their employee form.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/stock_warehouses.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](owned_stock.html)|
- [previous](storage_category.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Inbound and outbound flows](../daily_operations.html)»
- [Sell stock from multiple warehouses using virtual locations]()