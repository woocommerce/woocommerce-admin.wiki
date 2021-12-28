## Smoke Test Checklist

Testing instructions for smoke tests can be found in the [Smoke Test Checklist](https://github.com/woocommerce/woocommerce-admin/wiki/Smoke-Test-Checklist) wiki page.

## New Feature Tests 

### Inbox - 320 character limit

On a new site, with English language settings:

1. Go to WooCommerce home screen
2. See that all Inbox notes are short in length (approximately less than 320 characters). 

### Fix PHP Warning on 'Add new product' page

0. On a Jurassic Ninja site.
1. Go to **WooCommerce** > **Home**.
2. Press **Add my products** in the task list.
3. Press **Add manually**.
4. No PHP warning should be visible.