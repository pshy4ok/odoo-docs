> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/iot_advanced/troubleshooting.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/iot_advanced/troubleshooting.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/iot_advanced/troubleshooting.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/iot_advanced/troubleshooting.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/iot_advanced/troubleshooting.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/iot_advanced/troubleshooting.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/iot_advanced/troubleshooting.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/iot_advanced/troubleshooting.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/iot_advanced/troubleshooting.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/iot_advanced/troubleshooting.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/iot_advanced/troubleshooting.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/iot_advanced/troubleshooting.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/iot_advanced/troubleshooting.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/iot_advanced/troubleshooting.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/iot_advanced/troubleshooting.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/iot_advanced/troubleshooting.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/iot_advanced/troubleshooting.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/iot_advanced/troubleshooting.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/iot_advanced/troubleshooting.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/iot_advanced/troubleshooting.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/iot_advanced/troubleshooting.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](updating_iot.html)|
- [previous](../iot_advanced.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Advanced](../iot_advanced.html)»
- [Troubleshooting]()

# Troubleshooting[](#troubleshooting)

## The pairing code does not appear or does not work[](#the-pairing-code-does-not-appear-or-does-not-work)

The[ pairing code](../connect.html#iot-connect-pairing-code)might not be displayed or printed under the following circumstances:

- 

The IoT system is not connected to the network.

- 

The IoT system is already connected to an Odoo database.[Disconnect it from the database](../connect.html#iot-connect-disconnect).

- 

The[ pairing code](../connect.html#iot-connect-pairing-code)display time has expired. Restart the[ IoT box](../iot_box.html#iot-iot-box-restart)or the[ Windows virtual IoT service](../windows_iot.html#iot-windows-iot-restart)to generate and display the pairing code.

## The IoT system does not connect to the database[](#the-iot-system-does-not-connect-to-the-database)

The IoT system might take a few minutes to restart when it connects to a database. If it still does not appear after a few minutes:

- 

Verify that the IoT system can reach the database and the server does not use a multi-database environment.

- 

Restart the[ IoT box](../iot_box.html#iot-iot-box-restart)or the[ Windows virtual IoT service](../windows_iot.html#iot-windows-iot-restart).

## The IoT system is connected to the Odoo database but cannot be reached[](#the-iot-system-is-connected-to-the-odoo-database-but-cannot-be-reached)

Verify that the IoT system and the computer running the Odoo database are connected to the same network and[ update the DNS settings](#iot-troubleshooting-dns)if necessary.

## The Windows virtual IoT’s homepage cannot be accessed from another device[](#the-windows-virtual-iot-s-homepage-cannot-be-accessed-from-another-device)

- 

Ensure the device is connected to the same network as the Windows virtual IoT.

- 

Check the[ Windows Firewall configuration](../windows_iot.html#iot-windows-iot-firewall).

## The IoT system does not work after an Odoo upgrade[](#the-iot-system-does-not-work-after-an-odoo-upgrade)

Restart the[ IoT box](../iot_box.html#iot-iot-box-restart)or the[ Windows virtual IoT service](../windows_iot.html#iot-windows-iot-restart).

If the issue persists,[update its image](updating_iot.html#iot-updating-iot-image-code)by flashing the IoT box’s card or[ uninstalling the Windows virtual IoT program](../windows_iot.html#iot-windows-iot-uninstall)and[ reinstalling the virtual IoT package](../windows_iot.html#iot-windows-iot-installation).

## The IoT system’s homepage can be accessed using its IP address but not the` xxx.odoo-iot.com` URL[](#the-iot-system-s-homepage-can-be-accessed-using-its-ip-address-but-not-the-xxx-odoo-iot-com-url)

Contact your system or network administrator to address the issue. Network-related problems are beyond the scope of Odoo support services.

- 

If the router allows manual DNS configuration, update the settings to use[ Google DNS](https://developers.google.com/speed/public-dns).

- 

If the router does not support this, you need to update the DNS settings directly on each device that interacts with the IoT system to use[ Google DNS](https://developers.google.com/speed/public-dns). Instructions for configuring DNS on individual devices can be found on the respective manufacturer’s website.

Note

- 

 Some IoT devices, such as payment terminals, likely do not require DNS changes, as they are typically pre-configured with custom DNS settings.

- 

On some browsers, an error code mentioning the DNS (such as` DNS_PROBE_FINISHED_NXDOMAIN`) is displayed.

## HTTPS certificate generation issues and errors[](#https-certificate-generation-issues-and-errors)

### The HTTPS certificate does not generate[](#the-https-certificate-does-not-generate)

Potential causes include the following:

- 

The database doesn’t meet the[ eligibility requirements](../connect.html#iot-https-certificate-iot-iot-eligibility)for generating an[ HTTPS certificate](../connect.html#iot-connect-https-certificate).

- 

The firewall is preventing the HTTPS certificate from generating correctly. In this case, deactivate the firewall until the certificate is successfully generated.

Note

 Some devices, such as routers with a built-in firewall, can prevent the HTTPS certificate from generating.

### Errors[](#errors)

A specific error code is displayed on the IoT system’s homepage if any issues occur during the generation or reception of the ref:`HTTPS certificate<iot/connect/https_certificate>`.

Tip

 When you access the IoT system’s homepage, it automatically checks for an HTTPS certificate and attempts to generate one if it is missing. If an error appears, refresh the page to see if the issue is resolved.

#### `ERR_IOT_HTTPS_CHECK_NO_SERVER`[](#err-iot-https-check-no-server)

The server configuration is missing, i.e., the database is not[ connected](../connect.html)to the IoT system.

#### `ERR_IOT_HTTPS_CHECK_CERT_READ_EXCEPTION`[](#err-iot-https-check-cert-read-exception)

An error occurred while attempting to read the existing ref:`HTTPS certificate<iot/connect/https_certificate>`. Verify that the HTTPS certificate file is readable.

#### `ERR_IOT_HTTPS_LOAD_NO_CREDENTIAL`[](#err-iot-https-load-no-credential)

The contract and/or database UUID is missing from the IoT.

Verify that both values are correctly configured. To update them,[access the IoT box’s](../iot_box.html#iot-iot-box-homepage)or[ Windows virtual IoT’s homepage](../windows_iot.html#iot-windows-iot-homepage), click the**(cogs) button, then click Credentials.

#### `ERR_IOT_HTTPS_LOAD_REQUEST_EXCEPTION`[](#err-iot-https-load-request-exception)

An unexpected error occurred while the IoT system tried to reach[ https://www.odoo.com](https://www.odoo.com). This is likely due to network-related issues, such as:

- 

The IoT system does not have Internet access.

- 

Network restrictions (e.g., firewalls or VPNs) are preventing communication with[ https://www.odoo.com](https://www.odoo.com).

Note

- 

 To access the full request exception details with information regarding the error,[enable the developer mode](../../developer_mode.html#developer-mode), click the IoT system’s card in the IoT app, and click Download logs on the[ IoT system’s form](../connect.html#iot-connect-iot-form). To define the log levels recorded in the IoT system’s log file,[access the IoT box’s](../windows_iot.html#iot-windows-iot-homepage)or[ Windows virtual IoT’s](../iot_box.html#iot-iot-box-homepage)homepage, click the**(cogs) button, then Log level at the bottom of the page.

- 

To address network-related issues, contact your system or network administrator; these issues are beyond the scope of Odoo support services.

#### `ERR_IOT_HTTPS_LOAD_REQUEST_STATUS`[](#err-iot-https-load-request-status)

The IoT system successfully reached[ https://www.odoo.com](https://www.odoo.com)but received an unexpected[ HTTP response (status codes)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status).

This error code includes the HTTP status. For example,`ERR_IOT_HTTPS_LOAD_REQUEST_STATUS 404` means the server returned a “Page Not Found” response.

To solve this issue:

- 

Open[ https://www.odoo.com](https://www.odoo.com)in a web browser to check if the website is temporarily down for maintenance.

- If[ https://www.odoo.com](https://www.odoo.com)is down for maintenance, wait for it to resume.
If the website is operational, open a[ support ticket](https://www.odoo.com/help)and make sure to include the 3-digit HTTPS status code in the ticket.

#### `ERR_IOT_HTTPS_LOAD_REQUEST_NO_RESULT`[](#err-iot-https-load-request-no-result)

The IoT system successfully connected to[ https://www.odoo.com](https://www.odoo.com), but the server refused to provide the ref:`HTTPS certificate<iot/connect/https_certificate>`.

Check that the IoT system and database meet the[ eligibility requirements](../connect.html#iot-https-certificate-iot-iot-eligibility)for an HTTPS certificate.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/iot_advanced/troubleshooting.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](updating_iot.html)|
- [previous](../iot_advanced.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Advanced](../iot_advanced.html)»
- [Troubleshooting]()