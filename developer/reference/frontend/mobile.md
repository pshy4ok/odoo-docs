> Source: https://www.odoo.com/documentation/19.0/developer/reference/frontend/mobile.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/frontend/mobile.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/frontend/mobile.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/frontend/mobile.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/frontend/mobile.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/frontend/mobile.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/frontend/mobile.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/frontend/mobile.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/frontend/mobile.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/frontend/mobile.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/frontend/mobile.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/frontend/mobile.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/frontend/mobile.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/frontend/mobile.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/frontend/mobile.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/frontend/mobile.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/frontend/mobile.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/frontend/mobile.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/frontend/mobile.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/frontend/mobile.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/frontend/mobile.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](qweb.html)|
- [previous](javascript_reference.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [Web framework](../frontend.html)»
- [Mobile JavaScript]()

# Mobile JavaScript[](#mobile-javascript)

## Introduction[](#introduction)

In Odoo 10.0 we released a mobile app which allows you to access all** Odoo apps**(even your customized modules).

The application is a combination of** Odoo Web** and** Native Mobile components**. In other words it is a Odoo Web instance loaded inside a native, mobile, WebView container.

This page documents how you can access mobile native components like Camera, Vibration, Notification and Toast through Odoo Web (via JavaScript). For this, you do not need to be a mobile developer, if you know Odoo JavaScript API you can access all available mobile features.

Warning

 These features work with** Odoo Enterprise 10.0+**only

##  How does it work?[](#how-does-it-work)

Internal workings of the mobile application:

Of course, it is a web page that loads on a Mobile Native Web container. But it is integrated in such a way that you can access native resources from your web JavaScript.

WebPages (Odoo Web) is on the top of each layer, where the second layer is a Bridge between Odoo Web (JS) and the native mobile components.

When any call from JavaScript is triggered it passes through Bridge and Bridge passes it to the native invoker to perform that action.

When the native component has done its work, it is passed to the Bridge again and you get the output in JavaScript.

Process time taken by the Native component depends on what you are requesting from the Native resources. For example the Camera or GPS Location.

## How to use it?[](#how-to-use-it)

Just like the Odoo Web Framework, the Mobile API can be used anywhere by getting the object from** web_mobile.rpc**

 The mobile RPC object provides a list of methods that are available (this only works with the mobile app).

Check if the method is available and then execute it.

### Methods[](#methods)

Note

 Each of the methods returns a JQuery Deferred object which returns a data JSON dictionary

####  Show Toast in device[](#show-toast-in-device)
showToast()[](#showToast)Arguments
- 

** args**(`object()`) –**message** text to display

 A toast provides simple feedback about an operation in a small popup. It only fills the amount of space required for the message and the current activity remains visible and interactive.

```
mobile.methods.showToast({'message': 'Message sent'});

```

#### Vibrating device[](#vibrating-device)
vibrate()[](#vibrate)Arguments
- 

** args**(`object()`) – Vibrates constantly for the specified period of time (in milliseconds).

Vibrate mobile device with given duration.

```
mobile.methods.vibrate({'duration': 100});

```

#### Show snackbar with action[](#show-snackbar-with-action)
showSnackBar()[](#showSnackBar)Arguments
- 

** args**(`object()`) – (*required*)**Message** to show in snackbar and action** button label** in Snackbar (optional)
Returns

` True` if the user clicks on the Action button,`False` if SnackBar auto dismissed after some time.

Snackbars provide lightweight feedback about an operation. They show a brief message at the bottom of the screen on mobile or in the lower left corner on larger devices. Snackbars appear above all the other elements on the screen and only one can be displayed at a time.

```
mobile.methods.showSnackBar({'message': 'Message is deleted', 'btn_text': 'Undo'}).then(function(result){
    if(result){
        // Do undo operation
    }else{
        // Snack Bar dismissed
    }
});

```

#### Showing notification[](#showing-notification)
showNotification()[](#showNotification)Arguments
- 

** args**(`object()`) –**title**(first row) of the notification,**message**(second row) of the notification, in a standard notification.

A notification is a message you can display to the user outside of your application’s normal UI. When you tell the system to issue a notification, it first appears as an icon in the notification area. To see the details of the notification, the user opens the notification drawer. Both the notification area and the notification drawer are system-controlled areas that the user can view at any time.

```
mobile.showNotification({'title': 'Simple Notification', 'message': 'This is a test for a simple notification'})

```

#### Create contact in device[](#create-contact-in-device)
addContact()[](#addContact)Arguments
- 

** args**(`object()`) – Dictionary with contact details. Possible keys (name, mobile, phone, fax, email, website, street, street2, country_id, state_id, city, zip, parent_id, function and image)

Create a new device contact with the given contact details.

```
var contact = {
    'name': 'Michel Fletcher',
    'mobile': '9999999999',
    'phone': '7954856587',
    'fax': '765898745',
    'email': 'michel.fletcher@agrolait.example.com',
    'website': 'http://www.agrolait.com',
    'street': '69 rue de Namur',
    'street2': false,
    'country_id': [21, 'Belgium'],
    'state_id': false,
    'city': 'Wavre',
    'zip': '1300',
    'parent_id': [8, 'Agrolait'],
    'function': 'Analyst',
    'image': '<<BASE 64 Image Data>>'
}

mobile.methods.addContact(contact);

```

#### Scanning barcodes[](#scanning-barcodes)
scanBarcode()[](#scanBarcode)Returns

 Scanned` code` from any barcode

 The barcode API detects barcodes in real-time, on the device, in any orientation.

The barcode API can read the following barcode formats:

- 

1D barcodes: EAN-13, EAN-8, UPC-A, UPC-E, Code-39, Code-93, Code-128, ITF, Codabar

- 

 2D barcodes: QR Code, Data Matrix, PDF-417, AZTEC

```
mobile.methods.scanBarcode().then(function(code){
    if(code){
        // Perform operation with the scanned code
    }
});

```

#### Switching account in device[](#switching-account-in-device)
switchAccount()[](#switchAccount)

Use switchAccount to switch from one account to another on the device.

```
mobile.methods.switchAccount();

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/frontend/mobile.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](qweb.html)|
- [previous](javascript_reference.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [Web framework](../frontend.html)»
- [Mobile JavaScript]()