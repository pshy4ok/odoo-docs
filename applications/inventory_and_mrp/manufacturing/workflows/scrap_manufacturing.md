> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](manufacturing_backorders.html)|
- [previous](work_center_time_off.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Workflows](../workflows.html)»
- [Scrap during manufacturing]()

# Scrap during manufacturing[](#scrap-during-manufacturing)

During the manufacturing process, scrapping components or finished products may be necessary when items are damaged, defective, or no longer usable.

Tracking scrapped materials helps manufacturers monitor waste, identify process issues, and account for production costs.

In Odoo, scrapped items are removed from physical inventory and moved to a virtual location called* Virtual Locations/Scrap*. This location is not a physical space—it is a way to log and track losses without affecting real stock levels.

See also

[ Location types](../../inventory/warehouses_storage/inventory_management.html)

Tip

 Scrap orders can be viewed by navigating to Inventory ‣ Operations ‣ Scrap. Each scrap order shows the date and time the order was created, along with the product and quantity that was scrapped.

To view the total quantity of each item scrapped, navigate to Inventory ‣ Configuration ‣ Locations, then remove the Internal filter from the Search…bar to display all virtual locations. From the list, select the Virtual Locations/Scrap location.

## Navigate to the scrap window[](#navigate-to-the-scrap-window)

Scrapping can be done in either the** Manufacturing** app or the** Shop Floor** module, depending on the task.

**Manufacturing** app allows:

- 

Scrapping finished products (only if the MO is in the* Done* stage).

- 

Scrapping components (while the MO is in the* Draft* or* Confirmed* stage).

**Shop Floor** allows:

- 

Scrapping only components.

### Manufacturing app[](#manufacturing-app)

To scrap a product from the** Manufacturing** app, go to Manufacturing ‣ Operations ‣ Manufacturing Orders and select the desired MO.

On the MO, click the**(Actions)icon, then choose Scrap from the drop-down menu.

### Shop Floor[](#shop-floor)

In** Shop Floor**, only components can be scrapped. Navigate to the desired MO card, and then tap the**(Actions)icon and in the What do you want to do?pop-up window, select Scrap.

## Scrap pop-up window[](#scrap-pop-up-window)

After opening the Scrap Products pop-up window using one of the methods[ detailed above](#manufacturing-management-scrap-window), select the component or finished product being scrapped, from the Product drop-down menu.

In the Quantity field, enter the quantity being scrapped.

By default, the Source Location field is set to the warehouse’s pre-production location, while the Scrap Location field is set to the Virtual Locations/Scrap location. If either the source or scrap location should be changed, select a different location from their respective drop-down menus.

Enable the Replenish Scrapped Quantities checkbox if a picking order should be created to replace the scrapped component upon confirmation of the scrap order. This option should only be enabled for warehouses with[ two-step](../basic_setup/two_step_manufacturing.html)or[ three-step](../basic_setup/three_step_manufacturing.html)manufacturing enabled, since components are not picked as part of the[ one-step](../basic_setup/one_step_manufacturing.html)manufacturing process.

After filling out the Scrap Products pop-up window, click the Scrap Products button. After one or more scrap orders have been created, a Scraps smart button appears at the top of the screen. Click it to view a list of all scrap orders for the MO.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/manufacturing/workflows/scrap_manufacturing.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](manufacturing_backorders.html)|
- [previous](work_center_time_off.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Workflows](../workflows.html)»
- [Scrap during manufacturing]()