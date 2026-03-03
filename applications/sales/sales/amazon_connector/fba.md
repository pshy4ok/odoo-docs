> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/amazon_connector/fba.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/amazon_connector/fba.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/amazon_connector/fba.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/amazon_connector/fba.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/amazon_connector/fba.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/amazon_connector/fba.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/amazon_connector/fba.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/amazon_connector/fba.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/amazon_connector/fba.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/amazon_connector/fba.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/amazon_connector/fba.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/amazon_connector/fba.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/amazon_connector/fba.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/amazon_connector/fba.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/amazon_connector/fba.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/amazon_connector/fba.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/amazon_connector/fba.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/amazon_connector/fba.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/amazon_connector/fba.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/amazon_connector/fba.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/amazon_connector/fba.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../shopee_connector.html)|
- [previous](manage.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Amazon Connector](../amazon_connector.html)»
- [Tracking lot or serial number products with FBA orders]()

# Tracking lot or serial number products with FBA orders[](#tracking-lot-or-serial-number-products-with-fba-orders)

When selling products tracked by lots or unique serial numbers via the Fulfilled By Amazon FBA feature, Amazon’s API does not send the specific lot or unique serial number used for the sale. The lack of information triggers a synchronization failure in Odoo.

To successfully set up an Amazon FBA order, configure a[ product kit](#amazon-connector-fba-product-kit)in Odoo based on the original Amazon product. When a new FBA order syncs, Odoo sells the product kit, which prevents the error that occurs with the tracked product.

When[ resupplying the Amazon Fulfillment center](manage.html#amazon-connector-fba-follow-deliveries), transfer the tracked product to the` WH/Amazon` location. This records the movement in traceability reports and accounts for inventory consumption at the point of transfer rather than the point of sale.

Note

 The` WH/Amazon` location is automatically created as a default location when the first Amazon account is linked.

Under this system, the quantity of the product kits remains negative indefinitely. Treat this as a standard byproduct of the bypass, as the actual stock levels are managed through the initial fulfillment center transfer.

Important

 This setup does not track the specific lot or unique serial number used for the sale. It only ensures that the FBA order can be processed without synchronization failures.

## Settings[](#settings)

The following apps are essential for the product kit workflow:

- 

**Sales app**: Enables[ connecting an Amazon Seller account to Odoo](setup.html#amazon-setup).

- 

**Inventory app**: Allows for product replenishment by[ warehouse location](../../../inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html#use-locations-configuration).

- 

**Manufacturing app**: Enables[ BoM creation](../../../inventory_and_mrp/manufacturing/basic_setup/bill_configuration.html#manufacturing-basic-setup-bom-setup)for products and product kits.

## Create a product kit[](#create-a-product-kit)

To enable accurate tracking, create a product kit for the existing Amazon product. When a new FBA order syncs, Odoo sells the kit, which prevents the error that occurs with the tracked product.

Navigate to Sales app ‣ Products ‣ Products and click New. Then,[create a kit as a product](../../../inventory_and_mrp/manufacturing/advanced_configuration/kit_shipping.html#manufacturing-advanced-configuration-kits)that represents the Amazon item.

Important

* Never* enable Track Inventory for the product kit.

### Link the Amazon item SKU to the product kit[](#link-the-amazon-item-sku-to-the-product-kit)

Next, go to the Sales app ‣ Configuration ‣ Offers and click New. Enter the desired[ Amazon market](features.html#amazon-supported-marketplaces)in the Marketplace column, and select the product kit in the Product column. In the Amazon SKU column, enter the SKU of the existing Amazon product.

Note

 This method removes the link between the Amazon SKU and the tracked product. Breaking this connection is necessary because Odoo cannot automatically assign specific tracking numbers during the sync process.

Keeping this link active causes a synchronization failure for every FBA order. By disconnecting them, the system bypasses the tracking requirement and allows the sync to complete.

### Create the BoM for the product kit[](#create-the-bom-for-the-product-kit)

Navigate to the product kit by clicking the Sales app ‣ Products ‣ Products and select the product kit. Click the** Bill of Materials smart button and[ create a kit BoM](../../../inventory_and_mrp/manufacturing/advanced_configuration/kit_shipping.html#manufacturing-advanced-configuration-kit-bom).

In the Components tab, click Add a line and type in the name of the Amazon product that is tracked by lots or a unique serial number.

Important

 The Amazon product must be** the sole component** of the kit BoM.

Now the Amazon product can be processed and tracked accurately in the** Sales** app by using the kit product and its associated BoM.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/amazon_connector/fba.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../shopee_connector.html)|
- [previous](manage.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Amazon Connector](../amazon_connector.html)»
- [Tracking lot or serial number products with FBA orders]()