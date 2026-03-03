> Source: https://www.odoo.com/documentation/19.0/applications/productivity/voip/didww.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/voip/didww.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/voip/didww.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/voip/didww.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/voip/didww.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/voip/didww.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/voip/didww.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/voip/didww.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/voip/didww.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/voip/didww.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/voip/didww.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/voip/didww.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/voip/didww.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/voip/didww.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/voip/didww.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/voip/didww.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/voip/didww.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/voip/didww.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/voip/didww.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/voip/didww.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/voip/didww.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](voip_widget.html)|
- [previous](axivox/call_queues.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Phone](../voip.html)»
- [Odoo Phone with DIDWW]()

# Odoo Phone with DIDWW[](#odoo-phone-with-didww)

[DIDWW](https://www.didww.com/)is a global VoIP and SIP trunking provider that can be set up to work with Odoo** Phone**. A DIDWW account is required to use this service.

Important

 Before setting up an account with DIDWW, verify the following requirements:

- 

The business phone numbers are portable to DIDWW. Some providers may be unable to release the phone number due to local or regional guidelines.

- 

The locations of the company and its call recipients are covered by DIDWW services.

## Configure credentials in DIDWW[](#configure-credentials-in-didww)

Navigate to the[ DIDWW Dashboard](https://my.didww.com/#/dashboard).

To transfer existing numbers from an existing telephone network service provider, follow the steps outlined on the[ DIDWW website](https://doc.didww.com/phone-numbers/number-porting/index.html).

### Purchase new numbers[](#purchase-new-numbers)

To puchase new phone numbers, click Buy Numbers in the dashboard, then follow the instructions to complete the purchase.

When buying a new number, it** must** support both inbound calls and Local CLI.

### Enable phone.systems[](#enable-phone-systems)

Next, click Cloud Phone System in the dashboard sidebar. Then, click Launch admin UI.

Important

 The* phone.systems PBX* feature is an extra paid service in DIDWW, and may require additional fees.

To create a new user, click Users, click the plus sign, then enter the necessary information.

Click Contact Methods, then click the plus sign to add a new* SIP Device Route*.

Configure or add the following parameters:

- 

Allowed Codecs:`OPUS`,`PCMU`,`PCMA`,`telephone-event`,`g722`,`g729`.

- 

Allowed media types:`SRTP-DTLS`

- 

 Default media type:`SRTP-DTLS`

- 

 Transport protocol:`UDP`,`TCP`,`WSS`,`TLS`

 Important

 The SRTP media encryption and TLS SIP transport are disabled by default in DIDWW. Contact the DIDWW sales team[ sales@didww.com](mailto:sales%40didww.com)to allow traffic encryption for your account.

Tip

 If no phone number available from drop-down selection in* Inbound and Outbound DID/Caller ID* selection, the Inbound voice trunk needs to be modified. Navigate to the dashboard, then click My Numbers. Scroll to Configuration. In the Inbound voice trunk field, select phone.systems.

Lastly, verify that the DID number is selected in the* Inbound Calls* section of the SIP Device Route settings.

## Configure DIDWW in Odoo[](#configure-didww-in-odoo)

### Add DIDWW credentials[](#add-didww-credentials)

To set up DIDWW as a VoIP provider in Odoo, navigate to Phone app ‣ Configuration ‣ Providers. Locate the* DIDWW* provider entry, and verify the following settings:

- 

OnSIP Domain: should already be set to` sip.phone.systems`.

- 

WebSocket: should already be set to` wss://sip.phone.systems`.

- 

VoIP Environment: select Production.

### Configure user settings[](#configure-user-settings)

Next, each user’s OnSIP credentials must be configured in Odoo. Navigate to Settings app ‣ Users & Companies ‣ Users select the user, and click the** VoIP** tab.

Add the following credentials for the user:

- 

Username: the user’s DIDWW username.

- 

Secret: the user’s password.

Once the DIDWW credentials have been saved, the user can make calls with Odoo** Phone** by clicking the**(Show Softphone)icon in the top-right corner of Odoo.

See also

 For additional setup and troubleshooting steps, see[ DIDWW’s documentation](https://doc.didww.com/).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/voip/didww.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](voip_widget.html)|
- [previous](axivox/call_queues.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Phone](../voip.html)»
- [Odoo Phone with DIDWW]()