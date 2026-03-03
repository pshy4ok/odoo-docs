> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/tyro.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/tyro.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](viva_com.html)|
- [previous](stripe.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Tyro]()

# Tyro[](#tyro)

Connecting a** Tyro**[ payment terminal](../terminals.html)allows you to offer a fluid payment flow to your customers and ease the work of your cashiers.

Important

** Tyro** payment terminals are only supported in** Australia**.

## Configuration[](#configuration)

### Pair the terminal with your POS system[](#pair-the-terminal-with-your-pos-system)

- 

Click the**(hamburger menu) icon and Payment settings on your terminal.

- 

Enter your admin password.

- 

Scroll down and click Pair with POS.

- 

Click the** Pair with POS button.

- 

Save the MID(Merchant ID) and TID(Terminal ID), which are now displayed on the screen.

Note

- 

 The** admin password** is the password that you chose when you configured the terminal.

- 

The steps to reach the pairing screen may differ depending on your terminal model. Information on configuring the various terminals can be found on[ Tyro’s website](https://www.tyro.com/set-up/).

### Configure the payment method[](#configure-the-payment-method)

- 

Install the[ POS Tyro module](../../../../general/apps_modules.html#general-install).

- 

[Create a new payment method](../../payment_methods.html):

  - 

Go to Point of Sale ‣ Configuration ‣ Payment Methods and click New.

  - 

Set the Journal as Bank

  - 

 Select Terminal in the Integration field.

  - 

Select Tyro in the Integrate with field.

  - 

Fill in the Tyro Merchant ID and Tyro Terminal ID with the MID and TID displayed on the terminal.

- 

To pair the payment method with the terminal, click the Pair Terminal button. This action sends a pairing request to the terminal, which takes a few seconds to complete.

Important

 The Tyro Mode field must be set to Production Mode.

### Add the payment method to a POS[](#add-the-payment-method-to-a-pos)

To add a** payment method** to your point of sale:

- 

Go to the[ POS settings](../../use.html#pos-use-settings).

- 

Select the POS in the Point of Sale field.

- 

Add the payment method under the Payment Methods field of the Payment section.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/tyro.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](viva_com.html)|
- [previous](stripe.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Tyro]()