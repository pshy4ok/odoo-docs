> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/pos_hardware.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/pos_hardware.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/pos_hardware.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/pos_hardware.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/pos_hardware.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/pos_hardware.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/pos_hardware.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/pos_hardware.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/pos_hardware.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/pos_hardware.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/pos_hardware.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/pos_hardware.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/pos_hardware.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/pos_hardware.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/pos_hardware.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/pos_hardware.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/pos_hardware.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/pos_hardware.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/pos_hardware.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/pos_hardware.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/pos_hardware.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](employee_login.html)|
- [previous](configuration/pos_iot.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Hardware]()

# Hardware[](#hardware)

Odoo Point of Sale supports integration with a variety of hardware, including[ payment terminals](payment_methods/terminals.html)and cash drawers, as well as[ customer displays](#pos-hardware-display),[scales](#pos-hardware-scale),[barcode scanners](shop/barcode.html),[ePOS printers](configuration/epos_printers.html), and in-store[ electronic shelf labels](pricing/electronic_labels.html).

## Customer display[](#customer-display)

The** customer display** feature provides real-time updates on a secondary screen for customers during the checkout process. This screen shows the[ items in the cart](use.html#pos-use-sell), the subtotal as items are added, and details throughout the payment process. It also displays the total amount, the selected[ payment method](payment_methods.html), and any change to be returned.

Note

 Both the customer and POS displays must have a minimum diagonal size of 6 inches. For optimal readability, larger screens are recommended.

### Configuration[](#configuration)

Depending on the POS setup, the feature can be displayed directly on a secondary screen connected via USB-C or HDMI or on a screen connected through an IoT system.

The feature is activated by default, but its background image can still be configured. To do so, navigate to the[ POS settings](use.html#pos-use-settings)and scroll down to the Connected Devices section. Then, click Upload your file to set a background image.

For displays connected using an[ IoT system](../../general/iot.html):

- 

Navigate to the[ POS settings](use.html#pos-use-settings).

- 

Enable the IoT Box option to activate the IoT system in POS.

- 

Click Save, which activates the IoT app in Odoo.

- 

[Connect and configure an IoT system](../../general/iot/connect.html)for a[ display](../../general/iot/devices/screen.html).

- 

Return to the[ POS settings](use.html#pos-use-settings)and select an IoT-connected screen using the Customer Display field.

### Opening the customer display[](#opening-the-customer-display)

To open the customer display, follow these steps:

- 

[Access the POS register](use.html#pos-use-open-register).

- 

Click the**(hamburger menu) icon.

- 

Click the**(Customer Display) icon, which opens the customer display either in a new window to drag onto the second screen or directly onto the IoT-connected screen.

Note

 For IoT-connected screens, both devices need to be connected to the same local network.

See also

- 

[ IoT system connection](configuration/pos_iot.html)

- 

[Internet of Things (IoT)](../../general/iot.html)

For POS terminals running the[ Odoo](https://play.google.com/store/apps/details?id=com.odoo.mobile)Android app with dual-screen support, follow these steps:

- 

[Activate the Point of Sale Mobile module](../../general/apps_modules.html)to enable the customer display.

- 

[Access the POS register](use.html#pos-use-open-register).

- 

Click the**(hamburger menu) icon.

- 

Click the**(Customer Display) icon, which opens the customer display on the terminal’s secondary screen.

## Scale[](#scale)

Important

 In EU member states,[certification is legally required](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=uriserv%3AOJ.L_.2014.096.01.0107.01.ENG)to use a scale as an integrated device.

### Prerequisite[](#prerequisite)

Connecting a scale requires the use of an** IoT System**.

See also

- 

[ IoT system connection to Odoo](../../general/iot/connect.html)

- 

[Connect a scale](../../general/iot/devices/scale.html)

### Configuration[](#id1)

#### Scale connection[](#scale-connection)

- 

[Access the POS settings](use.html#pos-use-settings).

- 

Scroll down to the Connected Devices section and enable IoT Box.

- 

Select the scale in the Electronic Scale field.

- 

Click Save.

Tip

 Alternatively, click the**(Dropdown menu) icon on a POS card and click Edit to access this setting.

#### Product configuration[](#product-configuration)

In order to weigh products using an integrated scale, go to Point of Sale ‣ Products ‣ Products, create a product or open an existing product form, and configure it as follows:

- 

Ensure the Point of Sale checkbox is activated for the product to be available in POS.

- 

On the General Information tab, define a Sales Price per kg.

Note

 This step requires to enable the[ Units of Measure](../../inventory_and_mrp/inventory/product_management/configure/uom.html)feature. To activate it:

  - 

Go to Inventory ‣ Configuration ‣ Settings.

  - 

Scroll down to the Products section and activate Units of Measure.

- 

Go to the Point of Sale tab and activate To Weigh With Scale. This enables the product to be weighed directly on the connected scale at the POS.

Important

 The selected unit of measure for weighable products must be kg to ensure compliance with** European regulations**.

See also

[ Units of measure](../../inventory_and_mrp/inventory/product_management/configure/uom.html)

### European regulations[](#european-regulations)

When using scales in commercial transactions, the database integrated with a scale must be configured to meet specific European requirements. This includes supporting at least three decimal places for accuracy and using proper rounding for units of measure, such as` kg` instead of generic` units`.

If the database is not compliant, a red**(scale) icon displays as a warning. Click this icon to view the reasons for non-compliance and then select Apply changes to automatically apply the necessary changes to the settings. Once the database meets all regulatory requirements, the**(scale) icon turns green.

Additional guidelines

 Both the[ customer](#pos-hardware-display)and POS displays must have a minimum diagonal size of 6 inches. For optimal readability, larger screens are recommended.

### Using a scale in PoS[](#using-a-scale-in-pos)

- 

[Access the POS register](use.html#pos-use-open-register).

- 

Select the product to weigh in the POS register or scan its barcode.

- 

Place the product on the scale and wait for the weight to be displayed in the popup window.

- 

Once the weight is determined, the price is automatically computed.

- 

Click Order** to add the product to the cart.

- 

Remove the previous product from the scale.

Important

 Make sure the scale returns to` zero` before weighing a new product. If it does not, the Order** button remains unclickable until it is reset.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/pos_hardware.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](employee_login.html)|
- [previous](configuration/pos_iot.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Hardware]()