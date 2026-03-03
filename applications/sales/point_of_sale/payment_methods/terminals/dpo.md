> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/dpo.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/dpo.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](ingenico.html)|
- [previous](adyen.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [DPO Pay]()

# DPO Pay[](#dpo-pay)

[DPO Pay](https://dpogroup.com/)offers in-store payment solutions for customer transactions through several physical[ terminals](https://dpogroup.com/products/network-pos/). These terminals support swiping, scanning, or tapping credit and debit cards (Visa, MasterCard, and American Express), as well as Mobile payments (Airtel Money and M-Pesa).

See also

[ Use DPO Pay as a payment provider](../../../../finance/payment_providers/dpo.html)

Important

- 

 DPO Pay payment terminals do not require an[ IoT system](../../../../general/iot.html)to operate.

- 

The Odoo DPO Pay module is only available for companies operating in the[ African region](https://dpogroup.com/online-payments).

- 

A DPO merchant account is required to process transactions.

## DPO Pay credentials[](#dpo-pay-credentials)

[Create a DPO Pay account and order at least one terminal](https://dpogroup.com/get-started-2/). Once ordered, the sales team contacts you for the onboarding process and then sends an email containing the following credentials:

- 

Client ID

- 

 Client Secret

- 

 Merchant ID

- 

 Terminal ID

- 

 Chain ID

##  Odoo configuration[](#odoo-configuration)

### Configure the payment method[](#configure-the-payment-method)

To connect the DPO Pay terminal with Odoo Point of Sale, follow these steps:

- 

Install the[ PoS DPO Pay module](../../../../general/apps_modules.html#general-install).

- 

[Create a new payment method](../../payment_methods.html):

  - 

Go to Point of Sale ‣ Configuration ‣ Payment Methods and click New.

  - 

Set the Journal field to Bank.

  - 

Set the Integration field to Terminal.

  - 

Set the Integrate with field to DPO Pay.

  - 

Add the[ credentials](#pos-dpo-credentials)to their corresponding fields.

### Add the payment method to a POS[](#add-the-payment-method-to-a-pos)

To add a** payment method** to your point of sale:

- 

Go to the[ POS settings](../../use.html#pos-use-settings).

- 

Select the POS in the Point of Sale field.

- 

Add the payment method under the Payment Methods field in the Payment section.

Tip

 Enable DPO Pay Test Mode to test transaction processes with a device.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/dpo.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](ingenico.html)|
- [previous](adyen.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [DPO Pay]()