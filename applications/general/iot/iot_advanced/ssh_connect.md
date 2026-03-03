> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/iot_advanced/ssh_connect.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/iot_advanced/ssh_connect.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/iot_advanced/ssh_connect.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/iot_advanced/ssh_connect.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/iot_advanced/ssh_connect.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/iot_advanced/ssh_connect.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/iot_advanced/ssh_connect.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/iot_advanced/ssh_connect.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/iot_advanced/ssh_connect.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/iot_advanced/ssh_connect.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/iot_advanced/ssh_connect.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/iot_advanced/ssh_connect.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/iot_advanced/ssh_connect.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/iot_advanced/ssh_connect.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/iot_advanced/ssh_connect.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/iot_advanced/ssh_connect.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/iot_advanced/ssh_connect.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/iot_advanced/ssh_connect.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/iot_advanced/ssh_connect.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/iot_advanced/ssh_connect.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/iot_advanced/ssh_connect.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../devices.html)|
- [previous](updating_iot.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Advanced](../iot_advanced.html)»
- [IoT box SSH connection]()

# IoT box SSH connection[](#iot-box-ssh-connection)

Note

 SSH connections are only available for[ IoT boxes](../iot_box.html), not the[ Windows virtual IoT](../windows_iot.html).

Warning

- 

 This feature should** only** be used with trusted parties, as it provides administrative access to the IoT box, which can create security issues.

- 

Managing an SSH connection is** not** covered under the standard Odoo support scope. Visit the[ Odoo Support](https://www.odoo.com/help)page for additional information about what is covered.

To provide an SSH connection to an IoT box, you must generate a password:

- 

Open the IoT app, click the relevant IoT box’s card, and click Homepage.

- 

On the IoT system’s homepage, click the**(cogs) button at the top-right, then Remote Debug.

- 

In the Remote Debugging popup that opens, click Generate and save the password securely. Once you close the popup, the password will no longer be available.

- 

Enter the Authentication Token provided by the user attempting to connect to the IoT box.

- 

Click Enable Remote Debugging.

See also

- 

[ IoT box](../iot_box.html)

- 

[IoT system connection to Odoo](../connect.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/iot_advanced/ssh_connect.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../devices.html)|
- [previous](updating_iot.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Advanced](../iot_advanced.html)»
- [IoT box SSH connection]()