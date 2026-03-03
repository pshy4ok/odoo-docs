> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/razorpay.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](six.html)|
- [previous](qfpay.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Razorpay]()

# Razorpay[](#razorpay)

Connecting a Razorpay payment terminal allows you to offer a fluid payment flow to your customers and ease the work of your cashiers.

See also

[ Use Razorpay as apayment provider.](../../../../finance/payment_providers/razorpay.html)

## Configuration[](#configuration)

### Locate your Razorpay credentials[](#locate-your-razorpay-credentials)

[Create a Razorpay account](https://razorpay.com/docs/payments/easy-create-account/)and set it up on their website.

You need the following credentials to set up the payment method in Odoo:

- 

[API key](https://razorpay.com/docs/payments/dashboard/account-settings/api-keys/)

- 

Razorpay username

- 

 Razorpay device serial number, which can be found underneath the device or on[ Razorpay’s dashboard](https://dashboard.razorpay.com/).

### Configure the payment method[](#configure-the-payment-method)

- 

[Activate the POS Razorpay module](../../../../general/apps_modules.html)to enable the payment terminal.

- 

[Create the related payment method](../../payment_methods.html)by going to Point of Sale ‣ Configuration ‣ Payment Methods.

  - 

Set the Journal type as Bank.

  - 

Select Razorpay in the Use a Payment Terminal field.

  - 

Enter your username in the Razorpay Username field and your device’s serial number in the Razorpay Device Serial No field.

  - 

Fill in the Razorpay API Key field with the[ Razorpay API key](#razorpay-credentials).

  - 

Set the Razorpay Allowed Payment Modes according to your needs.

Note

 You can enable the Razorpay Test Mode field while testing or keep it unchecked for production.

Once the payment method is created, you can enable it for your POS. To do so, go to the[ POS’ settings](../../use.html#pos-use-settings)and add the payment method under the Payment section.

Note

 The terminal must have at least a 10% battery level to use it.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/razorpay.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](six.html)|
- [previous](qfpay.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Razorpay]()