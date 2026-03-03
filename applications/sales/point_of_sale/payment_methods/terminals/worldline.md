> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/worldline.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/worldline.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../../online_food_delivery.html)|
- [previous](viva_com.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Worldline]()

# Worldline[](#worldline)

[Worldline](https://worldline.com/)offers payment solutions through[ payment terminals](../terminals.html)to handle customer transactions.

Important

- 

 Connecting a Worldline payment terminal to Odoo requires an[ IoT system](../../../../general/iot/connect.html).

- 

Worldline is only available in** Belgium**,**the Netherlands**, and** Luxembourg** with Odoo.

- 

Odoo is compatible with Worldline terminals that use the CTEP protocol (e.g., the** Yomani XR** and** Yoximo** terminals). Contact the payment provider to confirm the terminal’s compatibility if necessary.

## Worldline configuration[](#worldline-configuration)

First, enable the Worldline payment terminal in the[ POS settings](../../use.html#pos-use-settings)under Payment Terminals. Then[ connect the IoT system to Odoo](../../../../general/iot/connect.html)and follow these steps on the terminal:

- 

**Configure the ECR protocol**:

  - 

Press“.” ‣ 3 ‣ Stop ‣ 3 ‣ 0 ‣ 9.

  - 

Enter the technician password** 1235789** and press** OK**.

  - 

Press 4 ‣ 2 ‣ CTEP (ECR protocol). Press** OK** to confirm each of the following checks:**CTEP ticket ECR**,**ECR ticket width**, and** Character set**.

  - 

Press** Stop** three times; the terminal restarts automatically.

- 

**Set the hostname**:

  - 

Press“.” ‣ 3 ‣ Stop ‣ 3 ‣ 0 ‣ 9.

  - 

Enter the technician password** 1235789** and press** OK**.

  - 

Press 4 ‣ 9 ‣ TCP/IP (ECR physical conf.)and** OK** twice.

  - 

Enter the[ IoT’s IP address](../../../../general/iot/connect.html#iot-connect-iot-form)on the** Hostname** screen by confirming each number with** OK** until the colon symbol, then confirm the step with** OK**. For example, if the IP address is` 10.30.19.4:8069`, press 10 ‣ OK ‣ 30 ‣ OK ‣ 19 ‣ OK ‣ 4 ‣ OK ‣ OK.

- 

**Set the port number**:

  - 

Enter** 9001**(if using an[ IoT box](../../../../general/iot/iot_box.html)) or** 9050**(if using a[ Windows virtual IoT](../../../../general/iot/windows_iot.html)) on the** Network domain name** screen and press** OK** twice.

  - 

Press** Stop** three times; the terminal restarts automatically.

The terminal is now active and displays the** Read card** screen.

Important

 The` 9050` port must be added as a[ Windows Firewall exception](../../../../general/iot/windows_iot.html#iot-windows-iot-firewall)for the[ Windows virtual IoT](../../../../general/iot.html).

Tip

 To check the terminal’s connection status, open the IoT app and click the[ IoT system’s card](../../../../general/iot/connect.html#iot-connect-iot-form).

## Odoo configuration[](#odoo-configuration)

To connect the Worldline terminal with Odoo Point of Sale, follow these steps:

- 

Go to Point of Sale ‣ Configuration ‣ Payment Methods and[ create a payment method](../../payment_methods.html).

- 

Set the Journal field to Bank.

- 

Set the Integration field to Terminal.

- 

Set the Integrate with field to Worldline.

- 

Select the configured device in the Payment Terminal Device field and save.

- 

Go to Point of Sale ‣ Configuration ‣ Settings and add the created payment method to the Payment Methods list to make it available in the POS interface.

- 

Click Save.

Tip

- 

 If a setup uses separate cashier and customer payment terminals,[configure](#pos-worldline-configuration)the cashier terminal first.

- 

To prevent connection loss, set a fixed IP address on the IoT Box’s router or[ restart the virtual IoT server](../../../../general/iot/windows_iot.html#iot-windows-iot-restart).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/worldline.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../../online_food_delivery.html)|
- [previous](viva_com.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Worldline]()