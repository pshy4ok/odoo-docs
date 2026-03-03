> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/shipping.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/shipping.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/shipping.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/shipping.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/shipping.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/shipping.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/shipping.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/shipping.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/shipping.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/shipping.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/shipping.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/shipping.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/shipping.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/shipping.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/shipping.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/shipping.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/shipping.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/shipping.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/shipping.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/shipping.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/shipping.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](order_handling.html)|
- [previous](checkout.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [eCommerce](../ecommerce.html)»
- [Delivery]()

# Delivery[](#delivery)

Odoo eCommerce allows you to configure various delivery methods, enabling customers to choose their preferred option at[ checkout](checkout.html). These methods include[ external providers](#ecommerce-shipping-external-provider),[custom options](#ecommerce-shipping-custom-method)such as flat-rate or free shipping, local carriers via[ Sendcloud](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/sendcloud_shipping.html)or[ Based on Rules](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html#inventory-shipping-rules), and[ in-store pickup](#ecommerce-shipping-instore-pickup).

## External provider integration[](#external-provider-integration)

To handle product delivery, you can connect your database to[ third-party shipping carriers](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/third_party_shipper.html)like[ FedEx](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/fedex.html),[UPS](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html), or[ DHL](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dhl_credentials.html). A shipping connector links to these providers, automating[ tracking labels](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html)and shipping processes.

To enable a third-party delivery provider, go to Website ‣ Configuration ‣ Settings, scroll to the Delivery section, select the desired delivery provider(s), and Save.

Go to Website ‣ Configuration ‣ Delivery Methods and select the delivery method in the list to[ configure it](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/third_party_shipper.html#inventory-shipping-receiving-configure-delivery-method).

See also

- 

[ Third-party shipping carriers](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/third_party_shipper.html)

- 

[Gelato](../../sales/sales/gelato.html)

Important

 The field used to define additional fees** must** be filled** in your third-party delivery provider account**, even if you do not plan to charge customers any additional fee. If you do not want to apply a fee, enter` 0`. If the field is left empty, the delivery price cannot be calculated, and an error message prompts the customer to select an alternative delivery method.

### Margin on delivery rate[](#margin-on-delivery-rate)

To add an additional fee to the base shipping rate (e.g., to cover extra costs), log into your carrier account and set the desired fee in the related field. The shipping connector retrieves this fee and includes it in the final price at checkout. Contact your carrier for further assistance with this configuration.

Alternatively, enter` 0` in your third-party shipping provider account, then set the fee in Odoo. To do so, access the desired[ shipping method’s form](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/third_party_shipper.html#inventory-shipping-receiving-configure-delivery-method)and enter the fee in the Margin on Rate field to add a percentage to the shipping costs and/or the Additional margin field to add a fixed amount.

Important

 The field used to define additional fees cannot be left empty in your third-party shipping provider account.

## Custom delivery method[](#custom-delivery-method)

Custom delivery methods must be created, for example:

- 

to integrate delivery carriers through[ Sendcloud](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/sendcloud_shipping.html);

- 

to configure specific rules (e.g., to offer free shipping for orders above a specific amount) for a specific provider;

- 

to configure[ Fixed Price](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html#inventory-shipping-fixed)shipping, or shipping[ Based on Rules](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html#inventory-shipping-rules).

To create a custom delivery method, go to Website ‣ Configuration ‣ Delivery Methods, click New, and fill in the[ fields](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/third_party_shipper.html#inventory-shipping-receiving-shipping-methods-details).

In the Provider field, select[ Based on Rules](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html#inventory-shipping-rules)or[ Fixed Price](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html#inventory-shipping-fixed).

Tip

 Upon[ configuring](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/third_party_shipper.html#inventory-shipping-receiving-configure-delivery-method)a delivery method, you can:

- 

Restrict it[ to a specific website](../website/configuration/multi_website.html)by selecting it in the Website field.

- 

Click the Test Environment smart button to switch to the Production Environment. Then, click Unpublished to Publish the delivery method and make it available to website visitors.

- 

Use the Availability tab to define[ conditions](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html#inventory-shipping-receiving-availability)for the delivery method based on the order’s content or destination.

## Click & Collect[](#click-collect)

To allow customers to reserve products online and collect them in-store, follow these steps:

- 

Go to Website ‣ Configuration ‣ Settings.

- 

Scroll to the eCommerce section, enable Click & Collect, and Save.

- 

Click** Configure Pickup Locations to[ configure](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/third_party_shipper.html#inventory-shipping-receiving-configure-delivery-method)the delivery method if needed and ensure the Provider field is set to Pick up in store.

- 

In the Stores tab, click Add a line and select the warehouse(s) where customers can collect their orders.

- 

Once your setup is complete, click the Unpublish button to change the status to Publish and make the delivery method available to customers.

Note

- 

 When the product is in stock, a location selector is displayed on the[ product](configuration/products.html)and[ checkout](checkout.html)pages. Customers cannot select a pickup location if the product is out of stock at that location, unless the[ Continue selling](configuration/products.html#ecommerce-products-stock-management)option for out-of-stock products is enabled.

- 

If the[ Show Available Qty](configuration/products.html#ecommerce-products-stock-management)option is enabled for a product, customers can view the stock quantity available for each warehouse in the location selector on the product page.

- 

Each warehouse must have a** complete address** to ensure its location is accurately displayed to customers. Incomplete addresses prevent the warehouse from being shown.

- 

The Click & Collect option is not available for services.

- 

By default, the[ Pay on Site](../../finance/payment_providers/inperson_payments.html#payment-providers-inperson-payments-pay-on-site)payment method is[ enabled and published](../../finance/payment_providers.html#payment-providers-add-new)when the Click & Collect feature is activated.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/shipping.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](order_handling.html)|
- [previous](checkout.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [eCommerce](../ecommerce.html)»
- [Delivery]()