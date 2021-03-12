To set up the test environment:

* Install WordPress
* Install and activate the [WP Crontrol](https://href.li/?https://wordpress.org/plugins/wp-crontrol/) plugin.
* Install and activate the [WP phpMyAdmin](https://wordpress.org/plugins/wp-phpmyadmin-extension/) plugin.
* Install and activate the [WooCommerce](https://href.li/?https://wordpress.org/plugins/woocommerce/) plugin.
* SKIP the onboarding wizard after WooCommerce is activated.
* Install and activate the WooCommerce Admin plugin, using the `woocommerce-admin.zip` file in the [Github Releases](https://github.com/woocommerce/woocommerce-admin/releases). Use the release titled with the `-plugin` suffix ([2.1 beta 1 release](https://github.com/woocommerce/woocommerce-admin/releases/tag/v2.1.0-beta.1-plugin)).

## Smoke Test Checklist

Testing instructions for smoke tests can be found in the [Smoke Test Checklist](https://github.com/woocommerce/woocommerce-admin/wiki/Smoke-Test-Checklist) wiki page.

## New Features

Testing instructions for new features can be found under **2.1.3** and **2.1.0** sections of the [ TESTING_INSTRUCTIONS.md file](https://github.com/woocommerce/woocommerce-admin/blob/main/TESTING-INSTRUCTIONS.md).

## Running SQL Queries with WP phpMyAdmin

* Have the WP phpMyAdmin plugin installed and enabled
* Select **WP-phpMyAdmin** in the left navigation, and click **Enter phpMyAdmin**
* Select the database name and then click **SQL** in the top navigation - [screenshot](https://cdn-std.droplr.net/files/acc_1112159/QMSMsz)
* It should say **Run SQL query/queries on database DB_NAME:** - [screenshot](https://d.pr/i/Ry9WKi)
* Paste any SQL queries in the input field and click **Go**, this will run the SQL queries