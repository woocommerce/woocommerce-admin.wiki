### Use the store timezone to make time data requests #6632

1. Go to Settings -> General.
2. Set your store timezone significantly ahead of or behind the timezone you currently reside in.
3. Create a test order and mark complete.
4. Navigate to various analytics reports and note the time filter is based on the current store time.  E.g., If your store timezone is 12 hours ahead of your current time, you may see `1st - 23rd` instead of `1st - 22nd` for “Month to date” depending on your time of day.
5. Note that the recently added order shows up in analytics reports.
6. Change your timezone and repeat, testing with both locations (e.g., `Amsterdam`) and also UTC offsets (e.g., `UTC-6`).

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