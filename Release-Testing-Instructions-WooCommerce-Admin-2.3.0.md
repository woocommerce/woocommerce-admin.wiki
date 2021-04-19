### Add event recording to start of gateway connections #6801

-   Enable debug messages inside browser devtools, you can do it by running `localStorage.setItem( 'debug', 'wc-admin:*' );` in your browser console. And don’t forget to enable all log levels.
-   Create a new store with event tracking enabled.
-   Select `United States` or `UK` as the store country.
-   Visit the Payments task and click to setup `Stripe` and `PayPal`.
-   Verify the event `wcadmin_payments_task_stepper_view` with the right `payment_method was recorded correctly.
-   Press `Proceed` and verify the event `wcadmin_tasklist_payment_connect_start` with the right `payment_method` was recorded.
-   Verify that the event `wcadmin_tasklist_payment_connect_start` also is recorded for the payment gateways: Square, eWAY (for AU and NZ) and generic gateways like PayFast (for ZA) and PayStack (for ZA, GH, and NG).

### Use the store timezone to make time data requests #6632

1. Go to Settings -> General.
2. Set your store timezone significantly ahead of or behind the timezone you currently reside in.
3. Create a test order and mark complete.
4. Navigate to various analytics reports and note the time filter is based on the current store time.  E.g., If your store timezone is 12 hours ahead of your current time, you may see `1st - 23rd` instead of `1st - 22nd` for “Month to date” depending on your time of day.
5. Note that the recently added order shows up in analytics reports.
6. Change your timezone and repeat, testing with both locations (e.g., `Amsterdam`) and also UTC offsets (e.g., `UTC-6`).

### Add plugin installer to allow installation of plugins via URL #6805

1. Visit any admin page with the params `plugin_action` (`install`, `activate`, or `install-activate`) and `plugins` (list of comma separated plugins). `wp-admin/admin.php?page=wc-admin&plugin_action=install&plugins=jetpack`
2. If visiting this URL from a link, make sure you are sent back to the referer.
3. Check that the plugins provided are installed, activated, or both depending on your query.

### Retain persisted queries when navigating to Homescreen #6614

1. Go to Analytics Report.
2. Change Time period.
3. Navigate to another report.
4. Notice that the time period stays the same.
5. Navigate to Homescreen.
6. Navigate back to previous Analytics Report.
7. Ensure that the time period is _still_ what you set on step 2.
### Refactor payments to allow management of methods #6786

1. Do not select “CBD industry” as a store industry during onboarding.
2. Make various payment methods visible by switching to different countries.
3. Attempt to set up various payment methods.
4. Make sure that after setup, a `Manage` link is shown that links to the payment method settings page.
5. Check that simple methods like, cash delivery or bank transfer initially have an `Enable` option.

### Fix varation bug with Products reports #6647

1. Add two variable products. You want to have at least one variable for each product.

Product A - color:black
Product A - color:white

Product B - size:small
Product B - size:medium

2. Make an order for each product.
3. Navigate to Analytics -> Products
4. Choose ‘Single product’ from the ‘Show’ dropdown and search for the product.
5. Confirm that the “Variations” table shows the correct variations. If you searched for the ‘Product A’, then you should see color:black and color:white.

In case the report shows “no data”, please reimport historical data by following the guide on [here](https://docs.woocommerce.com/document/woocommerce-analytics/#analytics-settings__import-historical-data)

### Update WC Payments plugin copy #6734

1. Install WooCommerce with WooCommerce Payments
2. Clone this branch and run npm start (only needed if you are using dev version)
3. Navigate to WooCommerce -> Home and observe the copy change.

### Check active plugins before getting the PayPal onboarding status #6625

-   Go to the WooCommerce home page
-   Open your browser console
-   Choose payment methods
-   See no error message

### Set up shipping costs task, redirect to shipping settings after completion. #6791

-   Create a new store, and finish the Onboarding flow
-   Go to **WooCommerce > Home** and select the **Set up shipping costs** task, it should show the standard stepper
-   Type some number in the ‘Shipping cost’ input
-   Click the ‘Rest of the world’ toggle to toggle it on.
-   Type some number in the ‘Shipping cost’ input box under the ‘Rest of the world’ label
-   Finish the set up, but don’t need to install the shipping label plugin
-   Once on home screen the **Set up shipping costs** task should show as finished
-   Click on the task again
-   It should now redirect to the shipping settings page.