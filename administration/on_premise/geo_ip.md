> Source: https://www.odoo.com/documentation/19.0/administration/on_premise/geo_ip.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/on_premise/geo_ip.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/on_premise/geo_ip.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/on_premise/geo_ip.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/on_premise/geo_ip.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/on_premise/geo_ip.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/on_premise/geo_ip.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/on_premise/geo_ip.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/on_premise/geo_ip.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/on_premise/geo_ip.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/on_premise/geo_ip.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/on_premise/geo_ip.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/on_premise/geo_ip.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/on_premise/geo_ip.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/on_premise/geo_ip.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/on_premise/geo_ip.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/on_premise/geo_ip.html)

- [Master](https://www.odoo.com/documentation/master/administration/on_premise/geo_ip.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/on_premise/geo_ip.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/on_premise/geo_ip.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/on_premise/geo_ip.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](community_to_enterprise.html)|
- [previous](email_gateway.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Database management](../../administration.html)»
- [On-premise](../on_premise.html)»
- [Geo IP]()

# Geo IP[](#geo-ip)

Note

 This documentation only applies to On-premise databases.

## Installation[](#installation)

- 

Download both the GeoLite2 City and Country[ databases](https://dev.maxmind.com/geoip/geoip2/geolite2/). You should end up with two files called` GeoLite2-City.mmdb` and` GeoLite2-Country.mmdb`.

- 

Move the files to the folder`/usr/share/GeoIP/`.

```
mv ~/Downloads/GeoLite2-City.mmdb /usr/share/GeoIP/
mv ~/Downloads/GeoLite2-Country.mmdb /usr/share/GeoIP/

```

- 

Restart the server

 Note

 If you don’t want to locate the geoip database in`/usr/share/GeoIP/`, use the[`--geoip-city-db`](../../developer/reference/cli.html#cmdoption-odoo-bin-geoip-city-db)and[`--geoip-country-db`](../../developer/reference/cli.html#cmdoption-odoo-bin-geoip-country-db)options of the Odoo command line interface. These options take the absolute path to the GeoIP database file and use it as the GeoIP database. For example:

```
./odoo-bin --geoip-city-db= ~/Downloads/GeoLite2-City.mmdb

```

See also

- 

[ CLI documentation](../../developer/reference/cli.html).

## Test GeoIP geolocation in your Odoo website[](#test-geoip-geolocation-in-your-odoo-website)

Edit a web page to include some geo-ip information such as the country name of the current request IP address. To do so:

- 

Go to your website. Open the web page that you want to test` GeoIP`.

- 

Choose Customize ‣ HTML/CSS/JS Editor.

- 

Add the following piece of XML in the page :

```
<h1 class="text-center" t-esc="request.geoip.country.name or 'geoip failure'"/>

```

- 

Save and refresh the page.

Geo-ip is working if you read your country name displayed in bold in the middle of the page.

In case you read “**geoip failure**” instead then the geolocalization failed. The common causes are:

- 

The browsing IP address is the localhost (`127.0.0.1`) or a local area network one. If you don’t know, you can access your website using mobile data.

- 

You are using a reverse-proxy (apache, nginx) in front of Odoo but didn’t start Odoo with the proxy-mode enabled. See[` proxy mode`](../../developer/reference/cli.html#cmdoption-odoo-bin-proxy-mode).

- 

The GeoIP database is corrupt, missing or unaccessible. In such case a warning was logged in the server logs.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/on_premise/geo_ip.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](community_to_enterprise.html)|
- [previous](email_gateway.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Database management](../../administration.html)»
- [On-premise](../on_premise.html)»
- [Geo IP]()