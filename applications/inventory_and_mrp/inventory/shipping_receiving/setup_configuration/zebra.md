> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](cancel.html)|
- [previous](ups_credentials.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [Zebra label configuration]()

# Zebra label configuration[](#zebra-label-configuration)

In Odoo, labels printed in the Zebra Programming Language (ZPL) file format are designed to fit a four-by-six inch label. To resize (or reformat) text to fit a variety of ZPL label sizes,[navigate to the ZPL label view](#inventory-shipping-receiving-zpl-view), and alter the ZPL code.

Warning

 When customizing code in Odoo, please note that upgrading the database to newer versions may break custom ZPL code.**Customers are responsible for maintaining their custom code**.

Refer to the following sections for explanations, and example code, for frequently requested Zebra label customizations.

- 

[Adjust margins](#inventory-shipping-receiving-margin)

- 

[Enlarge/minimize barcodes](#inventory-shipping-receiving-resize)

- 

[Rotate elements](#inventory-shipping-receiving-rotate)

## Navigate to ZPL label view[](#navigate-to-zpl-label-view)

To begin customizing a Zebra label in Odoo, turn on[ developer mode](../../../../general/developer_mode.html#developer-mode), and on the main Odoo dashboard, type` Reports`. From the search results that appear in the resulting pop-up window, choose Settings / Technical / Reporting / Reports to open the Reports page.

Note

 To manually navigate to the Reports page, go to Settings app ‣ Technical ‣ Reporting: Reports.

On the Reports page, in the Search…bar, type` ZPL`, and hit Enter. Upon doing so, Odoo presents a list of available Zebra labels in Odoo. Select the desired Zebra label from the list to modify it on a separate page.

Note

 Printable ZPL labels in Odoo:

- 

[lot/serial number](print_on_validation.html#inventory-shipping-receiving-lot-sn-labels)

- 

operation type

- 

 package barcode

- 

[ product label](print_on_validation.html#inventory-shipping-receiving-product-labels)

- 

product packaging

- 

 finished product (Odoo* Manufacturing* app required)

Next, click the** Qweb Views smart button, and choose the desired label[ view](../../../../../developer/reference/user_interface/view_records.html).

**Lot and Serial Number (ZPL)**report, highlighting the Qweb smart button.[](#id1)

On the resulting view form, go to the Architecture tab to view the ZPL code.

Important

 To ensure the customization is** not** overwritten during an update, click the**(bug)icon on the view page. Then, select the View Metadata option from the resulting drop-down menu, in order to open the View Metadata pop-up window. Then, ensure the No Update field is set to true (change). Click Ok to exit the View Metadata pop-up window.

## Adjust margin[](#adjust-margin)

Text gets cut off from standard ZPL labels printed in Odoo when the line exceeds fifty-five characters. To fit long product names, or lot numbers, on a single line, adjust the margin.

To begin, navigate to the[ ZPL code of the label](#inventory-shipping-receiving-zpl-view)in the Architecture tab. In the ZPL code for product labels, look for the`^FT` command, which specifies where to start placing the text, or graphic element, on the label. The two numbers immediately following`^FT` define the x-coordinate and y-coordinate in dots (similar to pixels for printers) from the left and top margins.

Important

 When customizing lot/serial number labels, look for the`^FO` command, instead of`^FT`.

Example

 The following is an example where the product’s name gets cut off with Odoo’s default ZPL formatting. In the** Fixed** tab, the x-coordinate of the starting position of the label is changed from`^FT100,80` to`^FT0,80`, to fit the entire name.

**Code**:

```
^XA^CI28
^FT100,80^A0N,40,30^FD[E-COM11] Cabinet with Doors (wood: Cherry, handles: brass)^FS
...
^XZ

```

**Code**:

```
^XA^CI28
^FT0,80^A0N,40,30^FD[E-COM11] Cabinet with Doors (wood: Cherry, handles: brass)^FS
...
^XZ

```

## Resize barcode[](#resize-barcode)

To adjust the size of the barcode to scale, begin by navigating to the[ ZPL code of the label](#inventory-shipping-receiving-zpl-view)in the Architecture tab. Look for the`^FO` command (typically in the third line), which is the starting point of the margin for the barcode.

The`^BY` command configures barcode size, and takes three numbers: bar width, width of wide bars relative to narrow bars, and bar height. By default,ZPL code in Odoo uses`^BY3`, setting the bar width to three dots, a typical size that is easy for barcode scanners to read.

Example

 To shrink the barcode to scale,`^BY3` is reduced to`^BY2`.

**Code**:

```
^XA^CI28
...
^FO100,160^BY3
...
^XZ

```

**Code**:

```
^XA^CI28
...
^FO100,160^BY2
...
^XZ

```

## Rotate elements[](#rotate-elements)

To rotate elements in ZPL, begin by navigating to the[ ZPL code of the label](#inventory-shipping-receiving-zpl-view)in the Architecture tab.

The`^BC` command’s first parameter (information that affects the behavior of the command) defines the rotation of an item, which can be:

- 

`N`: display normally

- 

` R`: rotate 90 degrees

- 

` I`: rotate 180 degrees

- 

` B`: rotate 270 degrees

 Example

 To rotate the barcode,`^BCN` is changed to`^BCB`.

**Code**:

```
^XA^CI28
...
^BCN,100,Y,N,N
...
^XZ

```

**Code**:

```
^XA^CI28
...
^BCB,100,Y,N,N
...
^XZ

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/zebra.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](cancel.html)|
- [previous](ups_credentials.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [Zebra label configuration]()