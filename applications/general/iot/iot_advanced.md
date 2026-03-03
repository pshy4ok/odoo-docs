> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/iot_advanced.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/iot_advanced.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/iot_advanced.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/iot_advanced.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/iot_advanced.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/iot_advanced.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/iot_advanced.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/iot_advanced.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/iot_advanced.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/iot_advanced.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/iot_advanced.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/iot_advanced.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/iot_advanced.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/iot_advanced.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/iot_advanced.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/iot_advanced.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/iot_advanced.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/iot_advanced.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/iot_advanced.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/iot_advanced.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/iot_advanced.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](iot_advanced/troubleshooting.html)|
- [previous](connect.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Internet of Things (IoT)](../iot.html)»
- [Advanced]()

# Advanced[](#advanced)

- [Troubleshooting](#)
  - [The pairing code does not appear or does not work](iot_advanced/troubleshooting.html#the-pairing-code-does-not-appear-or-does-not-work)
  - [The IoT system does not connect to the database](iot_advanced/troubleshooting.html#the-iot-system-does-not-connect-to-the-database)
  - [The IoT system is connected to the Odoo database but cannot be reached](iot_advanced/troubleshooting.html#the-iot-system-is-connected-to-the-odoo-database-but-cannot-be-reached)
  - [The Windows virtual IoT’s homepage cannot be accessed from another device](iot_advanced/troubleshooting.html#the-windows-virtual-iot-s-homepage-cannot-be-accessed-from-another-device)
  - [The IoT system does not work after an Odoo upgrade](iot_advanced/troubleshooting.html#the-iot-system-does-not-work-after-an-odoo-upgrade)
  - [The IoT system’s homepage can be accessed using its IP address but not the` xxx.odoo-iot.com` URL](iot_advanced/troubleshooting.html#the-iot-system-s-homepage-can-be-accessed-using-its-ip-address-but-not-the-xxx-odoo-iot-com-url)
  - [HTTPS certificate generation issues and errors](#)
    - [The HTTPS certificate does not generate](iot_advanced/troubleshooting.html#the-https-certificate-does-not-generate)
    - [Errors](#)
      - [`ERR_IOT_HTTPS_CHECK_NO_SERVER`](iot_advanced/troubleshooting.html#err-iot-https-check-no-server)
      - [`ERR_IOT_HTTPS_CHECK_CERT_READ_EXCEPTION`](iot_advanced/troubleshooting.html#err-iot-https-check-cert-read-exception)
      - [`ERR_IOT_HTTPS_LOAD_NO_CREDENTIAL`](iot_advanced/troubleshooting.html#err-iot-https-load-no-credential)
      - [`ERR_IOT_HTTPS_LOAD_REQUEST_EXCEPTION`](iot_advanced/troubleshooting.html#err-iot-https-load-request-exception)
      - [`ERR_IOT_HTTPS_LOAD_REQUEST_STATUS`](iot_advanced/troubleshooting.html#err-iot-https-load-request-status)
      - [`ERR_IOT_HTTPS_LOAD_REQUEST_NO_RESULT`](iot_advanced/troubleshooting.html#err-iot-https-load-request-no-result)
- [IoT system updates](#)
  - [Image and core code update](iot_advanced/updating_iot.html#image-and-core-code-update)
  - [Handler (driver) update](iot_advanced/updating_iot.html#handler-driver-update)
- [IoT box SSH connection](iot_advanced/ssh_connect.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/iot_advanced.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](iot_advanced/troubleshooting.html)|
- [previous](connect.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Internet of Things (IoT)](../iot.html)»
- [Advanced]()