> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/plm/manage_changes/version_control.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/plm/manage_changes/version_control.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/plm/manage_changes/version_control.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/plm/manage_changes/version_control.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../management.html)|
- [previous](eco_type.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Product lifecycle management](../../plm.html)»
- [Change management](../manage_changes.html)»
- [Version control]()

# Version control[](#version-control)

Use Odoo’s* Product Lifecycle Management (PLM)*to manage previous versions of bills of materials (BoMs). Store former assembly instructions, component details, and past product design files while keeping the past details out of the production BoM.

Easily revert to previous BoM versions, when needed. Additionally, use* PLM* to trace which BoM version was active on specific dates for recalls or customer complaints.

Every BoM version is stored in an* engineering change order*(ECO) for organized testing and improvements without disrupting normal manufacturing operations.

See also

[ Engineering change order](engineering_change_orders.html#plm-eco)

## Current BoM version[](#current-bom-version)

To see the current version of the BoM used in production, go to PLM app ‣ Master Data ‣ Bill of Materials, and select the desired BoM from the list. Then, switch to the Miscellaneous tab, where the currently live Version of the BoM is displayed.

Note

 BoMs can also be accessed from Manufacturing app ‣ Products ‣ Bill of Materials.

## Version history[](#version-history)

To manage all former, current, and future versions of a BoM, begin by navigating to Manufacturing app ‣ Products ‣ Bills of Materials and click the desired BoM.

From the BoM page, click the ECO smart button, and switch to list view by selecting the≣ (four horizontal lines)icon on the top right corner.

Note

 The ECO smart button is visible on the BoM** only** if the* PLM* app is installed.

In the list of ECOs for the product, navigate to the search bar at the top, and click the▼ (down arrow)icon on the right to access a drop-down menu of Filters.

Next, filter by Done ECOs to view: the revision history of the BoM, the Responsible user who applied the change, and the Effective Date of the BoM.

Click each ECO to view the past components, operations, and design files associated with the BoM.

Note

 If the Effective Date field is empty, the Effective date of the ECO is automatically set to As soon as possible and no dates are recorded in the revision history of the BoM.

Tip

 A workaround for checking when the BoM went live is by navigating to the chatter, and hovering over the time the ECO was moved to the[ closing stage](eco_type.html#plm-eco-stage-config).

## Design files[](#design-files)

Attach computer-aided design (CAD) files, PDFs, images, or other design material to the BoM itself.

To do so, navigate to PLM app ‣ Master Data ‣ Bill of Materials, and select the desired BoM. On the BoM, navigate to the* chatter*, and click the📎 (paperclip)icon.

The files associated with the BoM are displayed in the Files section. To add more design files, select the Attach files button.

### Manage design files in an ECO[](#manage-design-files-in-an-eco)

Add, modify, and remove files in an ECO. Once the ECO is approved and applied, the new files are automatically linked to the production BoM. Archived files are removed from the BoM, but are still accessible in the ECO.

To manage the design files in the ECO, begin by navigating to PLM app ‣ Changes and choose the desired ECO. Next, open the Attachments page by clicking the Documents smart button.

Hover over each attachment to reveal the︙ (three vertical dots)icon. From there, choose whether to Edit,Remove, or Download the file. Any changes made to these files are contained within the ECO, and will only apply to the production BoM once the[ changes are applied](engineering_change_orders.html#plm-eco-apply-changes).

Example

 In the` Create 60%keyboard` ECO, the design files are from the original` 100%keyboard` BoM. To replace the keyboard PDF, begin by selecting the Documents smart button.

On the Attachments page, hover over the` 100%keyboard manual.pdf` design file, and click the︙ (three vertical dots)icon. Then, click the Remove option to archive the file.

Next, on the same Attachments page, click the Upload button to upload the new design file, named` 60%keyboard manual`.

Note

 Archived files are** not** permanently deleted — they can still be accessed in the previous ECO, or as an archived file in the latest ECO, where the archival occurred.

## Apply rebase[](#apply-rebase)

Odoo simplifies merge conflict resolution for concurrent ECOs on the same product.

Conflicts can occur when the production BoM is updated while other ECOs are modifying the previous version. Differences between the new and previous production BoMs are displayed in the Previous Eco Bom Changes tab, visible only in this scenario.

To resolve conflicts and retain ECO changes, click the Apply Rebase button.

Example

 Two ECOs,`ECO0011` and` ECO0012`, are created when the current BoM version is` 5`. In` ECO0011`, a new component,`Space stabilizer`, is added, and the changes are applied. This means the current BoM version has become` 6`.

This means` ECO0012` is modifying an outdated BoM. As shown in the Previous Eco Bom Changes tab, the BoM is missing the` Space stabilizer`.

To ensure the changes applied by` ECO0011` are kept when the changes occur in` ECO0012`, click the Apply Rebase button to apply the previous ECO changes, without affecting the changes already made to` ECO0012`.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/plm/manage_changes/version_control.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../management.html)|
- [previous](eco_type.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Product lifecycle management](../../plm.html)»
- [Change management](../manage_changes.html)»
- [Version control]()