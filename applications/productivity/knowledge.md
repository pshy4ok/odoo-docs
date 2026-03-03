> Source: https://www.odoo.com/documentation/19.0/applications/productivity/knowledge.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/knowledge.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/knowledge.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/knowledge.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/knowledge.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/knowledge.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/knowledge.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/knowledge.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/knowledge.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/knowledge.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/knowledge.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/knowledge.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/knowledge.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/knowledge.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/knowledge.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/knowledge.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/knowledge.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/knowledge.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/knowledge.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/knowledge.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/knowledge.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](calendar.html)|
- [previous](dashboards/my_dashboard.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Productivity](../productivity.html)»
- [Knowledge]()

# Knowledge[](#knowledge)

**Odoo Knowledge** is a multipurpose productivity app that allows internal users to enrich their business knowledge base by providing information gathered individually or collaboratively.

The pages on which they gather content are called* articles*. They are mainly composed of a title and a body. The latter is an HTML field containing text, images, links, records from other models, templates, etc.

See also

[ Knowledge product page](https://www.odoo.com/app/knowledge)

## Article creation[](#article-creation)

Knowledge articles can be created from scratch or a pre-configured template. When an article is created under another, the original one is the** parent article**, while the new one is called a** child** or** nested article**, indicating its subordinate position. This structure helps organize content by establishing clear relationships between related articles.

Tip

 To create a nested article, hover over an article in the sidebar tree and click the**(plus)icon.

### From scratch[](#from-scratch)

To create an article from scratch, click** New Article in the top-left corner or hover over the Private or Workspace category in the sidebar tree, then click the**(plus)icon. Start typing text or select one of the suggested options:

- 

Load a Template: Select a preconfigured template and click Load Template.

- 

Build an Item Kanban: Create items to visualize and manage them in a Kanban view.

- 

Build an Item List: Create a structured list of items to centralize them in a single article.

- 

Build an Item Calendar: Create a calendar view to manage and track items by date.

- 

Generate an Article with AI: Generate content based on a prompt.

Tip

 After writing the header, click on Untitled in the top bar to automatically name the article after the header. This action does not apply if the article is already titled.

### From a template[](#from-a-template)

To create an article from a template, follow these steps:

- 

Click** Browse Templates at the bottom of the sidebar tree.

- 

Select a preferred template.

- 

Click Load Template.

## Article editing[](#article-editing)

To edit an article, select it in the sidebar tree, then edit its content and format it using the[ text editor toolbar](#knowledge-articles-editing-text-editor), typing[ powerbox commands](#knowledge-articles-editing-commands), and adding a[ cover picture](#knowledge-articles-editing-cover)with a[ title emoji](#knowledge-articles-editing-emoji).

Tip

 To enlarge or reduce the article’s width, click the**(More actions) icon, then toggle the** Full Width on or off.

### Text editor toolbar[](#text-editor-toolbar)

To edit a word, sentence, or paragraph, select or double-click it to display the text editor toolbar and apply the desired[ formatting options](../essentials/html_editor.html).

Tip

 Click** Comment to add a comment to the selected text.

### Commands[](#commands)

Type`/`to open the[ powerbox](../essentials/html_editor.html#essentials-html-editor-commands)and use a command. The following commands are exclusive to the Knowledge app:
 | 

Command
 | 

 Use
 | 

 Index
 | 

 Show[ nested articles](#knowledge-articles-editing-create-article): Display the child pages of the parent article.
 | 

Item Kanban
 | 

 Insert a Kanban view and create[ article items](#knowledge-articles-editing-items).
 | 

Item Cards
 | 

 Insert a Card view and create[ article items](#knowledge-articles-editing-items).
 | 

Item List
 | 

 Insert a List view and create[ article items](#knowledge-articles-editing-items).
 | 

Item Calendar
 | 

 Insert a Calendar view and create[ article items](#knowledge-articles-editing-items).
 | 

Clipboard
 | 

 Add a clipboard section to store content and reuse it in other apps.
 | 

Foldable Section
 | 

 Hide the text inside a foldable section.
 | 

Article
 | 

 Insert a shortcut to an article.

#### Article items[](#article-items)

Article items are active building blocks within an article, allowing the addition, management, and viewing of various organized content and data.

Article items within a parent article can contain[ properties](#knowledge-articles-editing-properties), which are shared data fields from the parent, ensuring consistent information across related items and articles.

### Cover pictures[](#cover-pictures)

To add a cover picture, click the**(More actions) icon, then Add Cover.

To manage the cover picture, hover the mouse over it and select the preferred option:

- 

Replace Cover: Search from the[ Unsplash](../general/integrations/unsplash.html)database library, click Add URL and paste the** image address**, or click Upload an image to upload a file into the image library.

- 

Reposition: Adjust the picture, then click Save Position or Cancel.

- 

Remove.

Note

- 

 After clicking Add Cover, a cover picture is automatically attributed to the article based on the title.

- 

A removed cover picture can be retrieved in the database library. To delete it, hover the mouse over it and click the**(trash) icon.

### Title emoji[](#title-emoji)

To add a title emoji to the article’s name and header:

- 

Click the**(More actions) icon, then Add Icon to generate a random emoji. Click the emoji to select a different one.

- 

Alternatively, click the**(page)icon next to the article’s name in the sidebar or the top bar and select the preferred emoji.

### Views and links from other apps[](#views-and-links-from-other-apps)

To insert a view or a view link into an article, follow these steps:

- 

Go to the desired app and select the preferred view.

- 

Click the**(cog)icon, then select Knowledge ‣ Insert view in article or Insert link in article.

- 

Choose the article to insert the view or link to.

Note

 Once the view or link is inserted:

- 

Users without access to the view cannot see it in Knowledge, even if they can access the article.

- 

Clicking the inserted link opens a pop-up with the view’s name next to the**(Copy Link),**(Edit Link), and**(Remove Link) icons. Click the name inside the pop-up to open the linked view.

- 

When multiple views are added to an article, the**(drag handle) icon may disappear, preventing the views from being reordered. To restore it, click the**(More actions) icon, then toggle the** Full Width off.

## Article management[](#article-management)

Knowledge allows for managing articles, which consists of[ structuring](#knowledge-articles-editing-structure),[sharing](#knowledge-articles-editing-share),[removing](#knowledge-articles-editing-remove), and[ retrieving](#knowledge-articles-editing-retrieve)them.

### Basic management[](#basic-management)

Click the**(More actions) icon and select one of the following actions for basic article management:

- 

Move To: Select the article to move under a category or another article, then click Move Article.

- 

Lock Content: Lock the article to stop edits. Click Unlock to edit again.

- 

Create a Copy: Copy the article under the Private section.

- 

Open Version History: Restore a previous version of the article.

- 

Download PDF: Open the browser’s print function.

- 

Add to Templates: Add the article to the list of templates.

- 

Send to Trash: Move the article to the trash.

Note

 The following actions only apply to[ nested articles](#knowledge-articles-editing-create-article)and[ article items](#knowledge-articles-editing-items):

- 

Convert into Article Item: Convert the nested article into an[ article item](#knowledge-articles-editing-items).

- 

Convert into Article: Convert the article item into a[ nested article](#knowledge-articles-editing-create-article).

Tip

- 

 Move an article directly from the sidebar tree by dragging and dropping it under another article or category.

- 

Click the**(search) icon in the top-left corner or press` CTRL`/`CMD`+`K` to open the command palette, then type`?`to search for visible articles or`$`for[ hidden articles](#knowledge-articles-editing-visibility). Alternatively, hover over the Workspace category and click the**(eye) icon to find hidden articles.

### Structuring[](#structuring)

#### Sidebar structure[](#sidebar-structure)

The sidebar structure follows a hierarchy with parent and nested articles organized within the following categories:

- 

The Favorites category displays all articles marked as favorites.

- 

The Workspace category displays articles accessible to all internal users.

- 

The Shared category displays articles shared with specific users.

- 

The Private category displays personal articles.

Note

- 

 To mark an article as a favorite and display the Favorites category, click the**(star) icon in the top-right menu.

#### Article structure[](#article-structure)

Nested articles inherit their parent’s[ access rights](#knowledge-articles-editing-rights), and[ properties](#knowledge-articles-editing-properties)are applied to a group of nested articles under the same parent.

### Sharing[](#sharing)

Sharing an article involves configuring[ access rights](#knowledge-articles-editing-rights), inviting[ users](#knowledge-articles-editing-invite), providing[ online access](#knowledge-articles-editing-share-online), and determining its visibility in the[ sidebar tree](#knowledge-articles-editing-structure).

Articles listed under a category in the sidebar tree are** visible**. Articles that certain users must search for through the command palette due to restricted access rights are** hidden**.

Tip

 To copy a specific section of an article, hover over the header (`H1`,`H2`, and` H3`), and click the**(link) icon. Clicking the shared link leads to the selected section of the article.

#### Configure access rights[](#configure-access-rights)

Click Share in the top-right menu to configure access rights.

##### General access[](#general-access)
 | 

Setting
 | 

 Use
 | 

 Can Edit
 | 

 Allow all internal users to edit the article.
 | 

Can Read
 | 

 Allow all internal users to read the article only.
 | 

Members only
 | 

 Allow only members to access the article from the sidebar tree or by searching for it in the command palette.

##### Show in workspace[](#show-in-workspace)
 | 

Setting
 | 

 Use
 | 

 Everyone
 | 

 The article is visible in the sidebar tree to all internal users.
 | 

Members only
 | 

 The article is only visible in the sidebar tree to[ members](#knowledge-articles-editing-invite), while other users can find it using the hidden article search by pressing` CTRL`/`CMD`+`K` and typing`$`.

Note

- 

 The Default Access Rights apply to all internal users except invited users; specific access rights override default access rights.

- 

Selecting` Can edit` or` Can read` in the Default Access Rights moves the article to the Workspace category while selecting` No access` moves it to the Private category if it is not shared with an invited user.

- 

The Visibility setting only applies to Workspace articles.

#### Invite specific users[](#invite-specific-users)

To grant specific internal or portal users access to a private nested article or to share a Workspace article with a portal user, follow these steps:

- 

Click Share in the top-right menu.

- 

Click Invite.

- 

Select the preferred Permission and add users in the Recipients field.

- 

Click Invite.

#### Generate article URL[](#generate-article-url)

To generate a URL and share an article, click Share and activate the Share to web toggle. Click Copy Link to copy the article’s URL.

Note

- 

 If an article contains[ inserted views](#knowledge-articles-editing-views), users with the URL do not see them unless they can access the inserted content.

- 

Having the Website app is necessary to share an article’s URL.

### Removal[](#removal)

Removing an article involves deleting or archiving it.

#### Delete an article[](#delete-an-article)

Select an article in the sidebar tree and click the**(More actions) icon, then Send to Trash. Alternatively, drag and drop the article under Drop here to delete this article at the bottom left corner. The article is moved to the trash for 30 days before being permanently deleted.

To permanently delete an article, click Articles in the top-left menu, select an article, and click Actions ‣ Delete. In the pop-up window, click Delete to confirm the deletion of the article.

Note

 To restore a trashed article, click Open the Trash at the bottom of the sidebar tree, select an article, and click Restore. Alternatively, click Articles in the top-left menu. In the search bar, click Filters ‣ Trashed. Click the article, then Restore.

#### Archive an article[](#archive-an-article)

Click Articles, select an article, and click Actions ‣ Archive. In the pop-up window, click Archive to confirm the article’s archival.

Note

 To restore an archived article, click Articles. In the search bar, click Filters ‣ Archived. Select the article and go to Actions ‣ Unarchive.

### Retrieval[](#retrieval)

Retrieving Knowledge articles consists of accessing them from Odoo apps or restoring previous versions.

#### Access articles from Odoo apps[](#access-articles-from-odoo-apps)

Knowledge articles are accessible from the[ form view](../studio/views.html#studio-views-general-form)of various apps. Click the**(Knowledge)icon in the top right corner to open the command palette, then choose one of the following search methods:

- 

Search for an article: start typing the text to execute a semantic search that identifies relevant article information.

- 

Advanced Search: after typing the text in the search bar, click Advanced Search to perform a parametric search with options to filter, group, or save articles.

#### Version history[](#version-history)

To retrieve a previous version of an article, select it in the sidebar tree and click the**(More actions) icon, then Open Version History. Select a version and click Restore history.

Note

 In the version history, the Content tab shows the selected version, while the Comparison tab displays the differences between the article’s previous and current versions.

## Properties[](#properties)

Properties are custom fields for storing and managing information that members can add to[ nested articles](#knowledge-articles-editing-create-article)or[ article items](#knowledge-articles-editing-items).

To add a property, click the**(More actions) icon, then Add Properties ‣ Add a Property, enter a Label, and select a Field Type.

See also

[ Property fields](../essentials/property_fields.html)

Note

- 

 Click outside the property field window to save a property.

- 

To remove a property, hover over its name, click the**(pencil) icon, then click Delete ‣ Delete. Deleting a property is permanent, and deleting all properties removes the property sidebar panel.

Tip

- 

 Hover over the property name and click the**(pencil) icon to edit it or the**(drag handle) icon to move it above or below another property.

- 

Tick Display in Cards to show the properties in an[ article item’s view](#knowledge-articles-editing-items)that is visible from a parent article.

- 

Click the**(cogs) icon to hide the property sidebar panel. Exiting and returning to the article causes the panel to reappear.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/knowledge.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](calendar.html)|
- [previous](dashboards/my_dashboard.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Productivity](../productivity.html)»
- [Knowledge]()