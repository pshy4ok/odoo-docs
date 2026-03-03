> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/lazada_connector/features.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/lazada_connector/features.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/lazada_connector/features.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/lazada_connector/features.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/lazada_connector/features.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/lazada_connector/features.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/lazada_connector/features.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/lazada_connector/features.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/lazada_connector/features.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/lazada_connector/features.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/lazada_connector/features.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/lazada_connector/features.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/lazada_connector/features.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/lazada_connector/features.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/lazada_connector/features.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/lazada_connector/features.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/lazada_connector/features.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/lazada_connector/features.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/lazada_connector/features.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/lazada_connector/features.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/lazada_connector/features.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](setup.html)|
- [previous](../lazada_connector.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Lazada Connector](../lazada_connector.html)»
- [Lazada Connector Features]()

# Lazada Connector Features[](#lazada-connector-features)

The** Lazada Connector** synchronizes orders, products, and inventory between Lazada and Odoo, streamlining your operations across Southeast Asia’s marketplaces. It reduces manual data entry between systems and enhances order management, enabling efficient tracking of Lazada sales within Odoo.

## Supported features[](#supported-features)

The** Lazada Connector** is able to:

- 

Synchronize (Lazada to Odoo) all confirmed orders (FBM) with status READY_TO_SHIP or PROCESSED, including:

  - 

Product name

  - 

 SKU reference

  - 

 Quantity

- 

 Synchronize (Odoo to Lazada) all available product quantities (FBM).

- 

Synchronize the Lazada product catalog into Odoo or map existing Odoo products to Lazada SKUs.

- 

Synchronize platform fees (e.g., commissions, transaction fees) to the order receipt in Odoo.

- 

Arrange package pickups with supported logistics providers directly in Odoo.

- 

Support multiple seller accounts.

- 

Support multiple Lazada marketplaces (shops) per seller account.

- 

Enable configuration of specific warehouses for stock fetching (FBM).

The following table lists capabilities provided by Odoo when using the Lazada Connector:
 |  | 

Fulfilled By Lazada (FBL)
 | 

Fulfilled By Merchant (FBM)
 | 

**Orders**
 | 

 Synchronize completed orders.
 | 

Synchronize all confirmed and unshipped orders.
 | 

**Shipping**
 | 

 Shipping cost is computed by Lazada, and included in the synchronized order.
 | 

Shipping cost is computed by Lazada and included in the synchronized orders.
 | 

Shipping done by Lazada.
 | 

A delivery order is automatically created in Odoo for each new order.
 | 

**Stock Management**
 | 

 Managed by Lazada, and synchronized with a virtual location to follow it in Odoo.
 | 

Managed in Odoo Inventory app, and synchronized with Lazada.
 | 

**Delivery Notifications**
 | 

 Handled by Lazada.
 | 

Delivery information are fetched from Lazada,and synchronized in Odoo.

Note

 The** Lazada Connector** is designed to synchronize sales orders, inventory, and fee data. Other actions, such as downloading monthly fee reports, handling disputes, or issuing refunds,**must** be managed from the* Lazada Seller Center*, as usual.

## Lazada supported marketplaces[](#lazada-supported-marketplaces)
 | 

**Southeast Asia region**
 | 

 Indonesia
 | 

 Lazada.co.id
 | 

 Malaysia
 | 

 Lazada.com.my
 | 

 Philippines
 | 

 Lazada.com.ph
 | 

 Singapore
 | 

 Lazada.sg
 | 

 Thailand
 | 

 Lazada.co.th
 | 

 Vietnam
 | 

 Lazada.vn

 See also

- 

[ Lazada Connector Configuration](setup.html)

- 

[Lazada Order Management](manage.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/lazada_connector/features.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](setup.html)|
- [previous](../lazada_connector.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Lazada Connector](../lazada_connector.html)»
- [Lazada Connector Features]()