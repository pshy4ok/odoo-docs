> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/cash_machines.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/cash_machines.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/cash_machines.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/cash_machines.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](cash_machines/glory.html)|
- [previous](../payment_methods.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Payment methods](../payment_methods.html)»
- [Cash machines]()

# Cash machines[](#cash-machines)

Connecting and integrating a cash machine with a POS system automates cash transactions, cash counting, and change return.

## Configuration[](#configuration)

Configure the cash machine itself before setting it up in Odoo. Currently, Odoo supports[ Glory](cash_machines/glory.html)cash machines. Once the cash machine is fully set up:

- 

Create the associated[ payment method](../payment_methods.html).

- 

Select the POS in the Point of Sale field.

## Use[](#use)

To process a[ payment](../use.html#pos-use-sell)with a[ configured cash machine](#pos-cash-machines-configuration), select the machine’s[ payment method](../payment_methods.html)on the** payment screen**, then follow the instructions on the machine.

Once the transaction is successful, the payment is automatically validated in Point of Sale.

Note

- 

 Connection issues between Odoo and the cash machine result in transaction cancellation.

- 

To cancel the payment request, click Cancel.

- [Glory](cash_machines/glory.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/cash_machines.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](cash_machines/glory.html)|
- [previous](../payment_methods.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Payment methods](../payment_methods.html)»
- [Cash machines]()