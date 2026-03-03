> Source: https://www.odoo.com/documentation/19.0/administration/on_premise/packages.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/on_premise/packages.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/on_premise/packages.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/on_premise/packages.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/on_premise/packages.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/on_premise/packages.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/on_premise/packages.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/on_premise/packages.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/on_premise/packages.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/on_premise/packages.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/on_premise/packages.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/on_premise/packages.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/on_premise/packages.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/on_premise/packages.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/on_premise/packages.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/on_premise/packages.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/on_premise/packages.html)

- [Master](https://www.odoo.com/documentation/master/administration/on_premise/packages.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/on_premise/packages.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/on_premise/packages.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/on_premise/packages.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](source.html)|
- [previous](../on_premise.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Database management](../../administration.html)»
- [On-premise](../on_premise.html)»
- [Packaged installers]()

# Packaged installers[](#packaged-installers)

Odoo provides packaged installers for Debian-based Linux distributions (Debian, Ubuntu, etc.), RPM-based Linux distributions (Fedora, CentOS, RHEL, etc.), and Windows for the Community and Enterprise editions.

Official** Community** nightly packages with all relevant dependency requirements are available on the[ nightly server](https://nightly.odoo.com).

Note

 Nightly packages may be difficult to keep up to date.

Official** Community** and** Enterprise** packages can be downloaded from the[ Odoo download page](https://www.odoo.com/page/download).

Note

 It is required to be logged in as a paying on-premise customer or partner to download the Enterprise packages.

## Linux[](#linux)

### Prepare[](#prepare)

Odoo needs a[ PostgreSQL](https://www.postgresql.org/)server to run properly.

The default configuration for the Odoo ‘deb’ package is to use the PostgreSQL server on the same host as the Odoo instance. Execute the following command to install the PostgreSQL server:

```
$ sudo apt install postgresql -y

```

Make sure that the` sudo` command is available and well configured and, only then, execute the following command to install the PostgreSQL server:

```
$ sudo dnf install -y postgresql-server
$ sudo postgresql-setup --initdb --unit postgresql
$ sudo systemctl enable postgresql
$ sudo systemctl start postgresql

```

Warning

` wkhtmltopdf` is not installed through** pip** and must be installed manually in[ version 0.12.6](https://github.com/wkhtmltopdf/packaging/releases/tag/0.12.6.1-3)for it to support headers and footers. Check out the[ wkhtmltopdf wiki](https://github.com/odoo/odoo/wiki/Wkhtmltopdf)for more details on the various versions.

### Repository[](#repository)

Odoo S.A. provides a repository that can be used to install the** Community** edition by executing the following commands:

```
$ wget -q -O - https://nightly.odoo.com/odoo.key | sudo gpg --dearmor -o /usr/share/keyrings/odoo-archive-keyring.gpg
$ echo 'deb [signed-by=/usr/share/keyrings/odoo-archive-keyring.gpg] https://nightly.odoo.com/19.0/nightly/deb/ ./' | sudo tee /etc/apt/sources.list.d/odoo.list
$ sudo apt-get update && sudo apt-get install odoo

```

Use the usual` apt-get upgrade` command to keep the installation up-to-date.

```
$ sudo dnf config-manager --add-repo=https://nightly.odoo.com/19.0/nightly/rpm/odoo.repo
$ sudo dnf install -y odoo
$ sudo systemctl enable odoo
$ sudo systemctl start odoo

```

Note

 Currently, there is no nightly repository for the Enterprise edition.

### Distribution package[](#distribution-package)

Instead of using the repository, packages for both the** Community** and** Enterprise** editions can be downloaded from the[ Odoo download page](https://www.odoo.com/page/download).

Note

 Odoo 19 ‘deb’ package currently supports[ Ubuntu Noble (24.04LTS)](https://releases.ubuntu.com/noble).

Once downloaded, execute the following commands** as root** to install Odoo as a service, create the necessary PostgreSQL user, and automatically start the server:

```
# apt update
# apt install <path_to_installation_package>

```

Note

 Odoo 19 ‘rpm’ package supports Fedora 42.

Once downloaded, the package can be installed using the ‘dnf’ package manager:

```
$ sudo dnf localinstall odoo_19.0.latest.noarch.rpm
$ sudo systemctl enable odoo
$ sudo systemctl start odoo

```

## Windows[](#windows)

Warning

 Windows packaging is offered for the convenience of testing or running single-user local instances but production deployment is discouraged due to a number of limitations and risks associated with deploying Odoo on a Windows platform.

- 

Download the installer from the[ nightly server](https://nightly.odoo.com)(Community only) or the Windows installer from the[ Odoo download page](https://www.odoo.com/page/download)(any edition.

- 

Execute the downloaded file.

Warning

 On Windows 8 and later, a warning titled* Windows protected your PC* may be displayed. Click** More Info** and then** Run anyway** to proceed.

- 

Accept the[ UAC](https://en.wikipedia.org/wiki/User_Account_Control)prompt.

- 

Go through the installation steps.

Odoo launches automatically at the end of the installation.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/on_premise/packages.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](source.html)|
- [previous](../on_premise.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Database management](../../administration.html)»
- [On-premise](../on_premise.html)»
- [Packaged installers]()