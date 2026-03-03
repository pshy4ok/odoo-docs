> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/web_design/visibility.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/web_design/visibility.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/web_design/visibility.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/web_design/visibility.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/web_design/visibility.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/web_design/visibility.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/web_design/visibility.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/web_design/visibility.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/web_design/visibility.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/web_design/visibility.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/web_design/visibility.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/web_design/visibility.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/web_design/visibility.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/web_design/visibility.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/web_design/visibility.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/web_design/visibility.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/web_design/visibility.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/web_design/visibility.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/web_design/visibility.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/web_design/visibility.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/web_design/visibility.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../structure.html)|
- [previous](elements.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Web design](../web_design.html)»
- [Visibility]()

# Visibility[](#visibility)

You can choose to display or hide building blocks based on a visitor’s:

- 

device type (mobile or computer),

- 

country (IP-based geolocation),

- 

website language,

- 

[UTM parameters](../reporting/link_tracker.html), and

- 

 login state.

## Mobile/computer[](#mobile-computer)

To toggle the visibility of a building block based on the visitor’s device type:

- 

Open the website editor and select a block.

- 

In the Customize tab, under the block’s customization options, look for Visibility.

  - 

Click the(Show/Hide on Desktop) button to hide the block for users visiting your website from a computer.

  - 

Click the(Show/Hide on Mobile) button to hide the block for users visiting your website from a mobile device.

- 

Click Save to apply the changes.

It is also sometimes possible to hide elements within blocks. It is mostly used to hide specific elements inside blocks that may be too wide to be correctly displayed on mobile devices. To see if the option is available, select an element within a block and look for the Visibility option under the element’s customization option.

Example

 The selected image is hidden on mobile devices.

## Conditions[](#conditions)

To access the country, website language, UTM parameters, and login state conditions:

- 

Open the website editor and select a building block.

- 

In the Customize tab, look for Visibility.

- 

Click No condition and select Conditionally instead to display the different options:

  - 

Country: the country of the visitor’s IP address.

  - 

Languages: the website language used by the visitor.

Note

 This option is only available if more than one[ language is installed](../configuration/translate.html).

  - 

UTM Campaign: the selected campaign.

  - 

UTM Medium: the selected medium of any campaign.

  - 

UTM Source: the selected source of any campaign.

  - 

Users: select whether the visitor should be Logged In or Logged Out to view the block. By default, the option is set to Visible for Everyone.

- 

For one or more of the first five options, choose if the block should be Visible for or Hidden for, then click Choose a record…and select it.

Tip

- 

 You can select multiple records for each option by clicking Choose a record…again.

- 

Click the**(remove) button to remove an option.

Click Save to apply the changes.

Example

 A block with the following configuration will only be displayed to visitors with a Belgian IP address, for which the website is displayed in French, unless they visit the page using the` Sales` campaign tracked URL.

## Invisible elements[](#invisible-elements)

Blocks and elements with custom visibility settings are listed at the bottom of the website editor sidebar. You can preview how the page would look like by clicking the**(visible) button to hide a block or element, or the**(hidden) to show it in the website editor.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/web_design/visibility.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../structure.html)|
- [previous](elements.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Web design](../web_design.html)»
- [Visibility]()