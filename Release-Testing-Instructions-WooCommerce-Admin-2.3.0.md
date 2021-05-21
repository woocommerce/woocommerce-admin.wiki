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

### New Google Listings & Ads extension in onboarding

- On a new WooCommerce site/install
- Go through all the onboarding steps till we reach `Included business features`
- Ensure the plugin shows up correctly with the right naming and select it as the only extension to add
![image](https://user-images.githubusercontent.com/11388669/117138107-7be75f00-ada2-11eb-9077-c839cee2155e.png)
- Continue and confirm the `plugins were successfully activated` notice shows up
- Finish onboarding and confirm that the extension was actually activated

### New Google Listings & Ads extension support in Installed Marketing Extensions section

- View the installed marketing extensions section on the page Marketing > Overview 
- The extension should appear in the following states:

1. Extension not installed (should not be included in the list, if the list is empty this section won't show at all)
![image](https://user-images.githubusercontent.com/11388669/117135419-d2529e80-ad9e-11eb-9752-081f00beb11c.png)

2. Extension installed but not activated (click activate to confirm it works)
![image](https://user-images.githubusercontent.com/11388669/117135541-fb732f00-ad9e-11eb-95f9-d3739fc715da.png)

3. Extension installed and activated but not setup yet (click "Finish setup" to confirm we get redirected to the get started page)
![image](https://user-images.githubusercontent.com/11388669/117135812-602e8980-ad9f-11eb-83f8-29889cdb7202.png)

4. Extension installed, activated and setup (click settings to confirm we get redirected to the settings page)
![image](https://user-images.githubusercontent.com/11388669/117135999-ab489c80-ad9f-11eb-874b-5f6f5ec4ce5d.png)
Note: The documentation link is not active yet (still in draft)
