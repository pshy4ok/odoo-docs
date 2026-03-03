> Source: https://www.odoo.com/documentation/19.0/administration/odoo_sh/advanced/submodules.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/odoo_sh/advanced/submodules.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/odoo_sh/advanced/submodules.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/odoo_sh/advanced/submodules.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/odoo_sh/advanced/submodules.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/odoo_sh/advanced/submodules.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/odoo_sh/advanced/submodules.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/odoo_sh/advanced/submodules.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/odoo_sh/advanced/submodules.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/odoo_sh/advanced/submodules.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/odoo_sh/advanced/submodules.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/odoo_sh/advanced/submodules.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/odoo_sh/advanced/submodules.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/odoo_sh/advanced/submodules.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/odoo_sh/advanced/submodules.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/odoo_sh/advanced/submodules.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/odoo_sh/advanced/submodules.html)

- [Master](https://www.odoo.com/documentation/master/administration/odoo_sh/advanced/submodules.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/odoo_sh/advanced/submodules.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/odoo_sh/advanced/submodules.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/odoo_sh/advanced/submodules.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](frequent_technical_questions.html)|
- [previous](containers.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Database management](../../../administration.html)»
- [Odoo.sh](../../odoo_sh.html)»
- [Advanced](../advanced.html)»
- [Submodules]()

# Submodules[](#submodules)

## Overview[](#overview)

A[ Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules)allows you to integrate other Git projects into your code, without the need to copy-paste all their code.

Indeed, your custom modules can depend on modules from other repositories. Regarding Odoo, this feature allows you to add modules from other Git repositories into the branches of your repository. Adding these dependencies in your branch through submodules makes the deployment of your code and servers easier, as you can clone the repositories added as submodules at the same time you clone your own repository.

Besides, you can choose the branch of the repository added as submodule and you have the control of the revision you want. It’s up to you to decide whether you want to pin the submodule to a specific revision and when you want to update to a newer revision.

In Odoo.sh, the submodules give you the possibility to use and depend on modules available in other repositories. The platform will detect that you added modules through submodules in your branches and add them to your addons path automatically so you can install them in your databases.

If you add private repositories as submodules in your branches, you need to configure a deploy key in your Odoo.sh project settings and in your repository settings. Otherwise Odoo.sh won’t be allowed to download them. The procedure is detailed in the chapter[ Settings > Submodules](../getting_started/settings.html#odoo-sh-settings-submodules).

## Adding a submodule[](#adding-a-submodule)

### With Odoo.sh (simple)[](#with-odoo-sh-simple)

Warning

 For now it is not possible to add** private** repositories with this method. You can nevertheless do so[ with Git](../getting_started/settings.html#odoo-sh-settings-submodules).

On Odoo.sh, in the branches view of your project, choose the branch in which you want to add a submodule.

In the upper right corner, click on the* Submodule* button, and then on* Run*.

A dialog with a form is shown. Fill the inputs as follows:

- 

Repository URL: The SSH URL of the repository.

- 

Branch: The branch you want to use.

- 

Path: The folder in which you want to add this submodule in your branch.

On Github, you can get the repository URL with the* Clone or download* button of the repository. Make sure to* use SSH*.

### With Git (advanced)[](#with-git-advanced)

In a terminal, in the folder where your Git repository is cloned, checkout the branch in which you want to add a submodule:

```
$ git checkout <branch>

```

Then, add the submodule using the command below:

```
$ git submodule add -b <branch> <git@yourprovider.com>:<username/repository.git> <path>

```

Replace

- 

*<git@yourprovider.com>:<username/repository.git>*by the SSH URL of the repository you want to add as submodule,

- 

*<branch>*by the branch you want to use in the above repository,

- 

*<path>*by the folder in which you want to add this submodule.

Commit and push your changes:

```
$ git commit -a && git push -u <remote> <branch>

```

Replace

- 

<remote> by the repository on which you want to push your changes. For a standard Git setup, this is* origin*.

- 

<branch> by the branch on which you want to push your changes. Most likely the branch you used` git checkout` on in the first step.

You can read the[ git-scm.com documentation](https://git-scm.com/book/en/v2/Git-Tools-Submodules)for more details about the Git submodules. For instance, if you would like to update your submodules to have their latest revision, you can follow the chapter[ Pulling in Upstream changes](https://git-scm.com/book/en/v2/Git-Tools-Submodules#_pulling_in_upstream_changes_from_the_submodule_remote).

## Ignore modules[](#ignore-modules)

If you’re adding a repository that contains a lot of modules, you may want to ignore some of them in case there are any that are installed automatically. To do so, you can prefix your submodule folder with a`.`. The platform will ignore this folder and you can hand pick your modules by creating symlinks to them from another folder.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/odoo_sh/advanced/submodules.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](frequent_technical_questions.html)|
- [previous](containers.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Database management](../../../administration.html)»
- [Odoo.sh](../../odoo_sh.html)»
- [Advanced](../advanced.html)»
- [Submodules]()