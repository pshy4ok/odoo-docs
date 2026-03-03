> Source: https://www.odoo.com/documentation/19.0/applications/productivity/voip/devices_integrations.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/voip/devices_integrations.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/voip/devices_integrations.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/voip/devices_integrations.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/voip/devices_integrations.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/voip/devices_integrations.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/voip/devices_integrations.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/voip/devices_integrations.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/voip/devices_integrations.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/voip/devices_integrations.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/voip/devices_integrations.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/voip/devices_integrations.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/voip/devices_integrations.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/voip/devices_integrations.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/voip/devices_integrations.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/voip/devices_integrations.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/voip/devices_integrations.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/voip/devices_integrations.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/voip/devices_integrations.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/voip/devices_integrations.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/voip/devices_integrations.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](sales_calls.html)|
- [previous](voip_widget.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Phone](../voip.html)»
- [Devices and integrations]()

# Devices and integrations[](#devices-and-integrations)

The** Phone** app can be used on many different devices, such as a computer, tablet, mobile phone, and many more. This is helpful in that it reduces costs, and employees can work from anywhere in the world, so long as they have a broadband internet connection.

Odoo** Phone** is SIP (Session Initiation Protocol) compatible, which means it can be used with* any* SIP compatible application.

This document covers the process of setting up* Odoo Phone* across different devices and integrations.

The** Phone** app is fully integrated with all Odoo apps, allowing users to click into any app, and schedule a call as an activity in the chatter.

Example

 For example, in the** CRM** app, a user can click into an opportunity, and click on Activities in the chatter.

Next, they can choose Call, and under Due Date, they can select a date.

Once they click Save, an activity shows up in the chatter.

Should the Due Date be for today’s date, the activity shows up in the** Phone** widget.

## Use Odoo Phone on a computer[](#use-odoo-phone-on-a-computer)

The Odoo** Phone** app and widget can be used from any browser on a laptop or desktop device. Simply click on the**(Phone)icon icon in the upper-right corner, while in the Odoo database, and the widget appears.

See also

 To see how to use the* Phone* widget on a desktop/laptop computer, check out this documentation:[Phone widget](voip_widget.html).

## Use Odoo Phone on a mobile device[](#use-odoo-phone-on-a-mobile-device)

Important

 While outgoing calls can be placed using Odoo on a mobile device, the Odoo** Phone** app does** not** ring on incoming calls. If the user needs to be reachable on a mobile device at all times, an app, like Zoiper, should be used. Apps like that stay connected in the background at all times.

For more information, see[ the Zoiper Lite section](#voip-zoiper).

The Odoo** Phone** app can be used on tablets and mobile phones, through the Odoo Android or Apple iOS applications. Additionally, a mobile web browser can be used to access the database.

Warning

 Odoo Android and Apple iOS applications are no longer being maintained by Odoo on the Android and Apple portals. This means Odoo support only handles limited scopes of Odoo Android or Apple iOS support tickets.

While in the mobile application on a mobile device/tablet, access the Odoo** Phone** widget, by tapping on the**(Phone)icon in the top-right corner. The widget appears in the lower-left corner.

When first making a call from the tablet using the mobile application, the user is prompted to Allow the database to use the microphone. Click Allow when prompted to continue with the call using the microphone.

This step is** necessary**, whether using the mobile Odoo application or web browser.

Odoo then asks how to make the call. The two options are:VOIP or Phone(should the tablet be enabled for calling). Click the box next to Remember ?should this decision be the default moving forward.

Here is the layout of what the** Phone** app looks like on a mobile device:

## Zoiper Lite[](#zoiper-lite)

Zoiper Lite is a free VoIP SIP dialer with voice and video.

To start using the Zoiper app, download it to the device, via the[ Zoiper download page](https://www.zoiper.com/en/voip-softphone/download/current).

A mobile device is the most common installation, and this document covers how to set up on the Zoiper iOS application. Screenshots and steps may differ depending on the setup conditions.

After installing the Zoiper application on the mobile phone, open the application, and tap on Settings. Navigate to Accounts, and tap on the+ (plus)icon to add an account.

If the VoIP account is already set up, then click Yes. This means an account username and password has already been produced.

Next, tap on Select a provider. On the screen that populates, tap Country, in the upper-right corner, to narrow the providers down to a specific country. Choose the country for the provider that is being configured, then find the Provider, and select it.

Example

 If the provider being configured is Axivox, select Belgium. Then, choose Axivox as the provider.

Under SIP options, enter the Account name,Domain,Username, and Password. All this information varies, based on the account.

Tip

 To access this information via the Axivox portal, navigate to Users ‣ Choose user ‣ Edit ‣ SIP Identifiers tab. The SIP username,Domain,SIP password, and Address of the proxy server are all present in this tab.
 | 

Zoiper Field
 | 

 Axivox Field
 | 

 Account name
 | 

* Can be anything*
 | 

 Domain
 | 

 Domain
 | 

 Username
 | 

 SIP username
 | 

 Password
 | 

 SIP password

 Once this account information is entered, click the green Register button at the top of the screen. Once the registration information is checked,*Zoiper* populates a message, stating Registration Status: OK.

At this point, Zoiper can now make phone calls using the VoIP service.

## Linphone[](#linphone)

Linphone is an open-source VoIP SIP softphone, used for voice, video, messaging (group and individual), as well as conference calls.

To start using the Linphone app, download it to the device, via the[ Linphone download page](https://new.linphone.org/technical-corner/linphone?qt-technical_corner=2#qt-technical_corner).

A mobile device is the most common installation, and this document covers how to set up the Linphone iOS application. Screenshots and steps may differ depending on the circumstances.

To begin configuring Linphone for use with a SIP provider, first open Linphone, and an assistant screen appears.

From this screen, select Use SIP Account. Then, on the following screen, enter the Username,Password,Domain, and Display Name. Once complete, press Login.

At this point, Linphone is ready to start making calls, once there is a green button at the top of the application screen that reads,Connected.

Tip

 Linphone makes a variety of applications for mobile and desktop devices in operating systems, such as Windows, Linux, Apple, and Android. Because Linphone is an open-source project, many new updates are released on a regular basis.

See[ Linphone’s wiki-documentation page](https://wiki.linphone.org/xwiki/wiki/public/view/Linphone/).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/voip/devices_integrations.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](sales_calls.html)|
- [previous](voip_widget.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Phone](../voip.html)»
- [Devices and integrations]()