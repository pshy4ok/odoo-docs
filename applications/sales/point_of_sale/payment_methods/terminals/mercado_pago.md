> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](pine_labs.html)|
- [previous](ingenico.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Mercado Pago]()

# Mercado Pago[](#mercado-pago)

Mercado Pago offers payment solutions through[ payment terminals](../terminals.html)to handle customer transactions.

Important

- 

 Odoo is compatible with Point Smart 1 or Point Smart 2 payment terminals, which can be purchased on the Mercado Pago website in[ Argentina](https://www.mercadopago.com.ar/herramientas-para-vender/lectores-point),[Brazil](https://www.mercadopago.com.br/ferramentas-para-vender/maquininhas-point), and[ Mexico](https://www.mercadopago.com.mx/herramientas-para-vender/lectores-point).

- 

Mercado Pago payment terminals do not require an[ IoT Box](../../../../general/iot.html)to operate.

See also

- 

[ Mercado Pago online payments](../../../../finance/payment_providers/mercado_pago.html)

- 

[Mercado Pago tutorial video (Spanish only)](https://www.youtube.com/watch?v=dpbexfTc4VQ)

## Mercado Pago configuration[](#mercado-pago-configuration)

The Mercado Pago configuration requires creating an account, if needed, and[ connecting it to your payment terminal and store](#pos-mercado-pago-terminal). Then, create a[ Point Smart application](#pos-mercado-pago-point-smart)for technical setup and acquiring[ credentials](#pos-mercado-pago-credentials)to complete the integration.

### Terminal and store connection[](#terminal-and-store-connection)

- 

Create a Mercado Pago account if needed:

  - 

[Mercado Pago for Mexico](https://www.mercadopago.com.mx/)

  - 

[Mercado Pago for Argentina](https://www.mercadopago.com.ar/)

  - 

[Mercado Pago for Brazil](https://www.mercadopago.com.br/)

- 

Turn on the Point Smart terminal. Follow the on-screen instructions until prompted to link the terminal with your Mercado Pago account.

- 

Click Soy responsable del negocio to get a pairing QR code.

- 

Connect to your Mercado Pago account with a mobile device.

- 

Scan the QR code with the mobile device and complete the connection in your Mercado Pago account.

- 

Ensure the terminal is correctly linked to your store:

  - 

Type your Mercado Pago account email address or phone number, then click Continuar.

  - 

In the popover, click Continuar.

  - 

On the Configura el lector para tu cuenta [account name]screen, click Empezar configuración.

  - 

Click Crear nueva sucursal to add a new point of sale.

  - 

Type the point of sale’s name and address. Add more information if needed, then click Crear sucursal.

  - 

Type your register’s name and click Confirmar sucursal y caja.

  - 

Click Crear clave to create a security key and protect the point of sale.

### Point Smart application[](#point-smart-application)

- 

Log in to the[ Mercado Pago Developer](https://www.mercadopago.com/developers)portal.

- 

Click Tus integraciones, then click[ Crear aplicación](https://www.mercadopago.com.mx/ayuda/20152).

- 

In the Configuraciones básicas section, type the application name, select Pagos presencial and PointdeMercadoPago, then click Crear aplicación to receive the application number.

### Credentials generation[](#credentials-generation)

There are three credentials to generate and collect from the[ Mercado Pago Developer dashboard](https://www.mercadopago.com/developers): a** webhook secret key**, an** access token**, and the** terminal serial number**.

- 

Generate the webhook secret key:

  - 

Click Webhooks under the Notificaciones section, then Modo productivo.

  - 

Paste your Odoo database’s URL followed by`/pos_mercado_pago/notification`. For example:`https://mycompany.odoo.com/pos_mercado_pago/notification`.

  - 

Copy the generated webhook secret key and save it for the[ Odoo POS configuration](#pos-mercado-pago-payment-method)step.

- 

Generate the access token:

  - 

Click Credenciales de producción under the Producción section, then Activar credenciales de producción.

  - 

Copy the generated access token and save it for the[ Odoo POS configuration](#pos-mercado-pago-payment-method)step.

- 

Locate the terminal serial number on the back of the terminal and write it down for the[ Odoo POS configuration](#pos-mercado-pago-payment-method)step.

Once the Mercado Pago configuration is complete, log in to your Odoo database to create a[ payment method](#pos-mercado-pago-payment-method)using the collected credentials.

Warning

 Odoo does not support the Standalone operation mode.

Note

 All terminals purchased with your Mercado Pago account are automatically displayed on the Mercado Pago dashboard.

## Odoo POS configuration[](#odoo-pos-configuration)

- 

Go to Point of Sale ‣ Configuration ‣ Settings, scroll down to the Payment Terminals section, enable Mercado Pago, and click Save.

- 

Go to Point of Sale ‣ Configuration ‣ Payment Methods and[ create the related payment method](../../payment_methods.html).

- 

Fill in the mandatory fields using the[ previously generated credentials](#pos-mercado-pago-configuration):

  - 

Paste the access token in the Production user token field.

  - 

Paste the webhook secret key in the Production secret key field.

  - 

Type the terminal serial number in the Terminal S/N field.

- 

Save the payment method.

Note

 Actions on the terminal should trigger a notification on the Odoo POS interface. If not, ensure the webhook secret key is correct.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/mercado_pago.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](pine_labs.html)|
- [previous](ingenico.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Mercado Pago]()