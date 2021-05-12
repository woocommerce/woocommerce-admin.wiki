## Critical Flow Tests
Please perform the tests outlined in the following areas:

- [Onboarding Profile Wizard Flows](https://github.com/woocommerce/woocommerce-admin/wiki/Smoke-Test-Checklist#onboarding-profile-wizard-flows)
- [Home Screen Flows](https://github.com/woocommerce/woocommerce-admin/wiki/Smoke-Test-Checklist#home-screen)
- [Gutenberg Flows](https://github.com/woocommerce/woocommerce-admin/wiki/Smoke-Test-Checklist#gutenberg)

## New Feature Tests
The following two new features/bug fixes should also be tested. You can use a test site from the above test flows to perform these tests.

### Retain persisted queries when navigating to Homescreen #6614

1. Go to Analytics Report.
2. Change Time period.
3. Navigate to another report.
4. Notice that the time period stays the same.
5. Navigate to Homescreen.
6. Navigate back to previous Analytics Report.
7. Ensure that the time period is _still_ what you set on step 2.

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

### New Google Ads & Listings Extension

- On a new WooCommerce site/install
- Go through all the onboarding steps till we reach `Included business features`
- Ensure the plugin shows up correctly with the right naming and select it as the only extension to add
![image](https://user-images.githubusercontent.com/11388669/117138107-7be75f00-ada2-11eb-9077-c839cee2155e.png)
- Continue and confirm the `plugins were successfully activated` notice shows up
- Finish onboarding and confirm that the extension was actually activated
