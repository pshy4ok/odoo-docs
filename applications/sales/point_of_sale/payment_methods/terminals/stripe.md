> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/stripe.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/stripe.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](tyro.html)|
- [previous](six.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Stripe]()

# Stripe[](#stripe)

Connecting a payment terminal allows you to offer a fluid payment flow to your customers and ease the work of your cashiers.

Important

- 

 Stripe payment terminals do not require an[ IoT Box](../../../../general/iot.html)

- 

Stripe terminals can be used in many countries, but not worldwide. Check the[ global availability for Stripe Terminal](https://support.stripe.com/questions/global-availability-for-stripe-terminal).

- 

Stripe’s integration works with[ Stripe Terminal smart readers](https://docs.stripe.com/terminal/smart-readers)

See also

- 

[ Stripe as payment provider](../../../../finance/payment_providers/stripe.html)

- 

[List of payment methods supported by Stripe](https://stripe.com/payments/payment-methods)

## Configuration[](#configuration)

### Configure the payment method[](#configure-the-payment-method)

Activate** Stripe** in the settings by going to Point of Sale ‣ Configuration ‣ Settings ‣ Payment Terminals and enabling Stripe.

Then, create the payment method:

- 

Go to Point of Sale ‣ Configuration ‣ Payment Methods, click Create, and complete the Method field with your payment method’s name;

- 

Set the Journal field as Bank and the Use a Payment Terminal field as Stripe;

- 

Enter your payment terminal serial number in the Stripe Serial Number field;

- 

Click Don’t forget to complete Stripe connect before using this payment method.

Note

- 

 Click Identify Customer to allow this payment method** exclusively** for identified customers. For any unidentified customers to be able to pay with Stripe, leave the Identify Customer field unchecked.

- 

The Outstanding Account and the Intermediary Account can stay empty to use the default accounts.

- 

Find your payment terminal serial number under the device or on[ Stripe’s dashboard](https://dashboard.stripe.com).

### Connect Stripe to Odoo[](#connect-stripe-to-odoo)

Click Connect Stripe. Doing so redirects you automatically to a configuration page. Fill in all the information to create your Stripe account and link it with Odoo. Once the forms are completed, the API keys (Publishable Key and Secret Key) can be retrieved on** Stripe’s** website. To do so, click Get your Secret and Publishable keys, click the keys to copy them, and paste them into the corresponding fields in Odoo. Your terminal is ready to be configured in a POS.

Note

- 

 When you use** Stripe** exclusively in Point of Sale, you only need the** Secret Key** to use your terminal.

- 

When you use Stripe as** payment provider**, the State can stay set as Disabled.

- 

For databases hosted** On-Premise**, the Connect Stripe button does not work. To retrieve the API keys manually, log in to your[ Stripe dashboard](https://dashboard.stripe.com), type` API` in the search bar, and click Developers > API.

### Configure the payment terminal[](#configure-the-payment-terminal)

Swipe right on your payment terminal, click Settings, enter the admin PIN code, validate and select your network.

Note

- 

 The user’s device and the terminal must share the same network.

- 

In case of a Wi-Fi connection, the network must be secured.

- 

You must enter the admin PIN code to access your payment terminal settings. By default, this code is` 07139`.

### Link the payment method to a POS[](#link-the-payment-method-to-a-pos)

To add a** payment method** to your point of sale, go to Point of Sale ‣ Configuration ‣ Settings. Select the POS, scroll down to the Payments section, and add your payment method for** Stripe** in the Payment Methods field.

## Troubleshooting[](#troubleshooting)

### Payment terminal unavailable in your Stripe account[](#payment-terminal-unavailable-in-your-stripe-account)

If the payment terminal is unavailable in your Stripe account, you must add it manually:

- 

Log into your[ Stripe’s dashboard](https://dashboard.stripe.com)and go to Stripe dashboard ‣ Payments ‣ Readers ‣ Locations;

- 

Add a location by clicking the+ New button or selecting an already created location;

- 

Click the+ New button in the Readers box and fill in the required information.

Note

 You must provide a** registration code**. To retrieve that code, swipe right on your device, enter the admin PIN code (by default:`07139`), validate, and click Generate a registration code.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/stripe.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](tyro.html)|
- [previous](six.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Stripe]()