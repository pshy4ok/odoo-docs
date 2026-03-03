> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/amazon_connector/features.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/amazon_connector/features.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/amazon_connector/features.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/amazon_connector/features.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/amazon_connector/features.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/amazon_connector/features.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/amazon_connector/features.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/amazon_connector/features.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/amazon_connector/features.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/amazon_connector/features.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/amazon_connector/features.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/amazon_connector/features.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/amazon_connector/features.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/amazon_connector/features.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/amazon_connector/features.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/amazon_connector/features.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/amazon_connector/features.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/amazon_connector/features.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/amazon_connector/features.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/amazon_connector/features.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/amazon_connector/features.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](setup.html)|
- [previous](../amazon_connector.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Amazon Connector](../amazon_connector.html)»
- [Amazon Connector features]()

# Amazon Connector features[](#amazon-connector-features)

The* Amazon Connector* synchronizes orders between Amazon and Odoo, which considerably reduces the amount of time spent manually entering Amazon orders (from the Amazon Seller account) into Odoo. It also allows users to accurately keep track of Amazon sales in Odoo.

## Supported features[](#supported-features)

The Amazon Connector is able to:

- 

Synchronize (Amazon to Odoo) all confirmed orders (both FBA and FBM), and their order items, which include:

  - 

product name, description, and quantity

  - 

 shipping costs for the product

  - 

 gift wrapping charges

- 

 Create any missing partner related to an order in Odoo (contact types supported: contact and delivery address).

- 

Notify Amazon of confirmed shipment in Odoo (FBM) to get paid.

- 

Synchronize (Odoo to Amazon) all available quantities of your products (FBM).

- 

Support multiple seller accounts.

- 

Support multiple marketplaces per seller account.

The following table lists capabilities provided by Odoo when using the Amazon Connector:
 |  | 

Fulfilled By Amazon (FBA)
 | 

Fulfilled By Merchant (FBM)
 | 

**Orders**
 | 

 Synchronize shipped and cancelled orders.
 | 

Synchronize unshipped and cancelled orders.
 | 

**Shipping**
 | 

 Shipping cost is computed by Amazon, and included in the synchronized order.
 | 

Shipping cost is computed by Amazon and included in the synchronized orders.
 | 

Shipping done by Amazon.
 | 

A delivery order is automatically created in Odoo for each new order. Once it has been processed in Odoo, the status is then synchronized in Amazon.
 | 

**Gift Wrapping**
 | 

 Handled by Amazon.
 | 

Cost is computed by Amazon, and included in the synchronized order. Gift message is added on a line of the order and on the delivery order. Then it is up to the user.
 | 

**Stock Management**
 | 

 Managed by Amazon, and synchronized with a virtual location to follow it in Odoo.
 | 

Managed in Odoo Inventory app, and synchronized with Amazon.
 | 

**Delivery Notifications**
 | 

 Handled by Amazon.
 | 

Send by Amazon, based on delivery status synchronized from Odoo.

Note

 The Amazon Connector is designed to synchronize the data of sales orders. Other actions, such as downloading monthly fees reports, handling disputes, or issuing refunds,**must** be managed from the* Amazon Seller Central*, as usual.

Warning

 As of February 19, 2024, in North American marketplaces,FBA orders created with the* Amazon Connector*, do not get the customer’s name passed onto the sales/delivery order in Odoo. This is due to the fact that Amazon now calculates, and remits, sales tax on behalf of sellers. In other words, personally identifiable customer information is not transmitted to the seller any longer, after a FBA order.

## Supported marketplaces[](#supported-marketplaces)

If a marketplace is not listed in your Amazon marketplaces, it’s possible to[ add a new marketplace](setup.html#amazon-add-new-marketplace).
 | 

**North America region**
 | 

 Canada
 | 

 Amazon.ca
 | 

 Mexico
 | 

 Amazon.com.mx
 | 

 US
 | 

 Amazon.com
 | 

** Europe region**
 | 

 Germany
 | 

 Amazon.de
 | 

 Spain
 | 

 Amazon.es
 | 

 France
 | 

 Amazon.fr
 | 

 UK
 | 

 Amazon.co.uk
 | 

 Italy
 | 

 Amazon.it
 | 

 Netherlands
 | 

 Amazon.nl

 See also

- 

[ Amazon Connector configuration](setup.html)

- 

[Amazon order management](manage.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/amazon_connector/features.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](setup.html)|
- [previous](../amazon_connector.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Amazon Connector](../amazon_connector.html)»
- [Amazon Connector features]()