> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](storage_category.html)|
- [previous](delivery_three_steps.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Inbound and outbound flows](../daily_operations.html)»
- [Putaway rules]()

# Putaway rules[](#putaway-rules)

Putaway is the process of routing products to appropriate storage locations upon shipment arrival.

Odoo can accomplish this seamlessly using* putaway rules*, which dictate how products move through specified warehouse locations.

Upon shipment arrival, operations are generated based on putaway rules to efficiently move products to specified locations, and ensure easy retrieval for future delivery orders.

In warehouses that process specific kinds of products, putaway rules can also prevent volatile substances from being stored in close proximity, by directing them to different locations determined by the warehouse manager.

See also

[ Odoo Tutorials: Putaway Rules](https://www.youtube.com/watch?v=nCQMf6sj_w8)

## Configuration[](#configuration)

To use putaway rules, navigate to Inventory app ‣ Configuration ‣ Settings, and activate the Multi-Step Routes feature under the Warehouse section. By doing so, the Storage Locations feature is also automatically activated.

Finally, click Save.

### Define putaway rule[](#define-putaway-rule)

To manage where specific products are routed for storage, navigate to Inventory app ‣ Configuration ‣ Putaway Rules. Use the New button to configure a new putaway rule on a Product or Product Category that the rule affects.

Important

 Putaway rules can be defined either per product/product category, and/or package type (the* Packages* setting must be enabled in Inventory app ‣ Configuration ‣ Settings for that). Additionally, a[ storage category](storage_category.html)can be defined to limit capacities of a storage location and route products accordingly.

In the same line, the When product arrives in location is where the putaway rule is triggered to create an operation to move the product to the Store to location.

For this to work, the Store to location must be a* sub-location* of the first (e.g.,`WH/Stock/Fruits` is a specific, named location inside` WH/Stock` to make the products stored here easier to find).

Example

 In a warehouse location,**WH/Stock**, there are the following sub-locations:

- 

WH/Stock/Fruits

- 

 WH/Stock/Vegetables

 Ensure all apples are stored in the fruits section by filling the field Store to with the location` WH/Stock/Fruits` when the Product,`Apple` arrives in` WH/Stock`.

Repeat this for all products and hit Save.

Use the Sublocation field to specify whether to use a sublocation or specify a storage category:

- 

No: no sublocation is used. Products are directed to whatever is specified in the Store to field.

- 

Last Used: the last location that had a move associated with it for that product or product category is used. If there is no last location used, the destination is whatever is specified in the Store to field.

- 

Closest Location: the locations specified as part of a storage category are used. A storage category is mandatory in the Having Category field.

To apply a putaway rule to* all* products, create an empty putaway rule with no specified Product or Product Category. All products are stored in the location specified in the Store to field.

Note

 A best practice for an empty putaway rule is to specify the Last used Sublocation. Specifying Last used ensures that Odoo suggests the last location used to store a product.

### Putaway rule priority[](#putaway-rule-priority)

Odoo selects a putaway rule based on the following priority list (from highest to lowest) until a match is found:

- 

Package type and product

- 

 Package type and product category

- 

 Package type

- 

 Product

- 

 Product category

 Example

 The product` Lemonade can` has the following putaway rules configured:

- 

When receiving a` Pallet`(Package Type) of` Lemonade cans`, it is redirected to` WH/Stock/Pallets/PAL1`.

- 

`Lemonade can`’s Product Category is` All/drinks`, and when receiving a` Box` of any item in this product category, items are redirected to` WH/Stock/Shelf 1`.

- 

Any product on a` Pallet` is redirected to` WH/Stock/Pallets`

- 

 The product` Lemonade can` is redirected to` WH/Stock/Shelf 2`

- 

 Items in the` All/drinks` product category are redirected to` WH/Stock/Small Refrigerator`.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/putaway.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](storage_category.html)|
- [previous](delivery_three_steps.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Inbound and outbound flows](../daily_operations.html)»
- [Putaway rules]()