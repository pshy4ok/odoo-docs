> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/self_order.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/self_order.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/self_order.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/self_order.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/self_order.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/self_order.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/self_order.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/self_order.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/self_order.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/self_order.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/self_order.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/self_order.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/self_order.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/self_order.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/self_order.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/self_order.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/self_order.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/self_order.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/self_order.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/self_order.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/self_order.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](shop.html)|
- [previous](preparation.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Self-ordering]()

# Self-ordering[](#self-ordering)

The self-ordering feature allows customers to browse your menu or product catalog, place an order, and complete payment using their mobile device or a self-ordering kiosk.

## Configuration[](#configuration)

### Feature activation[](#feature-activation)

To enable this feature and select a self-ordering type, access the[ POS settings](use.html#pos-use-settings), scroll down to the Mobile self-order & Kiosk section, and select a Self Ordering type under the QR menu & Kiosk activation section.

You can choose from:

Select QR menu or QR menu + Ordering to give customers access to your menu or product catalog by scanning a QR code on their personal device. The latter also allows them to place an order and make a payment.

- 

Click** Print QR Codes to download a .pdf document with the generated QR codes.

- 

Click** Download QR Codes to download a compressed file with the generated QR codes.

Note

 In[ restaurants](restaurant.html#pos-restaurant-floors), printing or downloading QR codes generates as many QR codes as the number of available tables. In** shops**, it generates only one generic QR code.

Tip

 To customize QR codes,

- 

Scan the relevant QR code to acquire its URL.

- 

Use a QR code generator (e.g.,[QR code monkey](https://www.qrcode-monkey.com)or[ QR code generator](https://www.qr-code-generator.com)) to create a custom QR code.

When Kiosk is selected, customers can access the menu or product catalog, place orders, and pay from a self-ordering kiosk.

Once a self-ordering type is selected, the[ additional settings](#pos-self-order-add-settings)update to fit the selected type’s needs.

### Additional settings[](#additional-settings)

The Home buttons are displayed on the kiosk or mobile device interfaces when customers are self-ordering. To set them up, click** Home buttons. Then,

- 

Click New to add a new button.

- 

Set the Label.

- 

Enter a URL preceded by` https://`to redirect customers to a specific URL when clicking the button. For instance, you might want to redirect them to a campaign video for a new product or to a contest page.

- 

In the same URL column, enter`/products` to create a button that redirects customers to the product catalog.

- 

Select the Points of Sale to ensure this button only appears on the selected POS’ self-ordering interface.

- 

Select a predefined Style from the dropdown menu.

Note

- 

 Leaving the Points of Sale field empty shares the button with all POS.

- 

The Preview column automatically updates, giving you a glimpse of the button’s appearance based on its configuration.

- 

Set where the service occurs by selecting Table or Pickup zone under the Service field.

- 

Define when and how customers pay in the Pay after field. Customers can pay after Each meal or for Each order.

- 

The service location and payment options available depend on the type of self-ordering service and POS:

  - 

**QR menu + Ordering**:

    - 

**Restaurants**: Customers can be served at their table or the pickup zone.

      - 

When served at their table, they can pay after each meal or each order.

      - 

When served at the pickup zone, they can only pay after each order.

    - 

**Shops**: Customers can only be served at the pickup zone and pay after each order.

    - 

Regardless of the type of POS, customers can pay[ online](../../finance/payment_providers.html)or using any configured[ payment method](payment_methods.html).

  - 

**Kiosk**:

    - 

Regardless of the type of POS, customers can either be served at their table or in the pickup zone, but they must pay after each order.

    - 

The kiosk self-ordering only works with[ Adyen](payment_methods/terminals/adyen.html)and[ Stripe](payment_methods/terminals/stripe.html)terminals.

    - 

The Online Payment feature is not supported.

See also

- 

[ Online payments](../../finance/payment_providers.html)

- 

[Payment methods](payment_methods.html)

This option allows you to enable multiple languages for the self-ordering interface. The suggested languages are those already installed in Odoo. To expand the selection, add more languages:

- 

Click** Add Languages.

- 

Add as many languages as needed to the Languages field.

- 

Click Add.

- 

Add those languages to the Available field.

See also

[ Change languages](../../general/users/language.html)

Splash screens are introductory screens displayed when the self-ordering interface or kiosk is launched. They typically contain branding, welcome messages, or usage instructions.

- 

To add a splash screen image, click** Add images, select and open an image.

- 

To remove a splash screen image, hover over the image and click**(Delete).

Note

 You can add multiple splash screen images at once.

Activate this setting to[ adjust the tax rate](pricing/fiscal_position.html)based on whether customers dine in or take their order to go. Then,

- 

Fill in the field with an existing Alternative Fiscal Position;

- 

Create and set up a new fiscal position by filling in the field and clicking Create & Edit; or

- 

 Create and set up a new fiscal position by clicking** Fiscal Positions.

See also

[ Flexible taxes (fiscal positions)](pricing/fiscal_position.html)

This option allows for using an[ IoT Box](../../general/iot/iot_box.html)connected to a touchscreen as a self-ordering kiosk.

- 

[Connect an IoT Box](../../general/iot/connect.html)to your Odoo database.

- 

Ensure a touchscreen[ display](../../general/iot/devices/screen.html)is connected

- 

 Select the IoT Box from the Launch on field.

Note

 Once connected to the IoT box, the touchscreen display appears as two separate devices in the IoT box’s list of devices: a display and a keyboard input device.

### Preview[](#preview)

Review the interface before making the self-ordering feature available to customers to ensure all settings are applied correctly. Click** Preview Web interface under the Self Ordering field to ensure all[ additional settings](#pos-self-order-add-settings)are correctly applied.

## Usage guidelines[](#usage-guidelines)

On the POS user’s end, access the self-ordering interface by

- 

 Scanning a downloaded or printed QR code; or

- 

 Clicking the**(vertical ellipsis) icon on the POS card, then Mobile Menu.

On the customers’ end,

- 

Access the self-ordering interface by scanning a downloaded or printed QR code.

- 

Click the[ home button](#pos-self-order-add-settings)to reach the menu or catalog.

- 

Select the items and click Order to place an order.

- 

Follow the instructions on-screen to assign a table and pay for the order.

On the POS user’s end, click Start Kiosk.

Note

- 

 If an IoT Box is configured as a kiosk, the self-ordering interface opens directly on the connected touchscreen. Otherwise, it opens in a new browser tab on the device used to access it.

- 

Once the register is open,Start Kiosk switches to Open Kiosk on the POS card.

- 

Click Open Kiosk on the POS card to reopen the self-ordering interface in a new tab or to refresh the kiosk’s IoT Box touchscreen display if it is already running.

On the customers’ end,

- 

Click the[ home button](#pos-self-order-add-settings)from a self-ordering kiosk to reach the menu or product catalog.

- 

Select the items and click Order to place an order.

- 

Follow the instructions on-screen to assign a table and pay for the order.

Important

- 

[ The POS register must be open](use.html#pos-use-open-register)for customers to place an order.

- 

Once an order is placed, it is automatically sent to[ the preparation screen](preparation.html)and added to the list of POS orders.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/self_order.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](shop.html)|
- [previous](preparation.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Self-ordering]()