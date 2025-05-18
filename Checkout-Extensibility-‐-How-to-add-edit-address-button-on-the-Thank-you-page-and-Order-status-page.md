When you upgrade to the Shopify's Checkout Extensibility new thank you page / order status page, you will need to manually add the Edit Address button widget using the checkout editor.

## Prerequisite
Before proceeding to add the widget, please ensure the app is enabled on your store.

Go to the [Settings page of the app](https://admin.shopify.com/apps/380b79ccb051c92cb8db0059b56ced3d/settings), and check the "Enable the Address Edit Helper app" checkbox, and click "Save".

![Enable app checkbox](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/enable_check.png)

There's two widget available for this app, Thank you page widget and Order status page widget (both allow customer to edit shipping address). "Thank you page" is shown right after the customer places an order, "Order status page" is shown whenever the customer comes back to the order status page. (from order confirmation email etc)

## Thank you page widget

To add the thank you page widget, go to your store settings > Checkout, and click "Customize" for the active Checkout profile.

![customize checkout profile](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/checkout_profile.png)

Next, select "Thank you" page on the top navigation dropdown of the Checkout Editor, and click the "Sections" icon to add app block.
![Select thank you page](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/select_thank_you.png)

![Select section](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/checkout_section.png)


Click the "Add app block" at the bottom, and select "**Edit Address button**" (from Yagi Address Edit Helper)

![Thank you block](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/thankyoublock1.png)



![Thank you block](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/thankyoublock2.png)


You can customize the success / fail update text, and also the refresh order button text (after order shipping address is updated, customer can refresh the order to see the updated shipping address) on the widget.

![Thank you block](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/thankyoublock3.png)

![Customize block](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/customize_block.gif)

## Order status page widget

To add the order status widget, go to your store settings > Checkout, and click "Customize" for the active Checkout profile.

![customize checkout profile](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/checkout_profile.png)

Next, select "Order status" page on the top navigation dropdown of the Checkout Editor, and click the "Sections" icon to add app block.  

![Select thank you page](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/select_order_status.png)

![Select section](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/checkout_section.png)


Click the "Add app block" at the bottom, and select "**Edit Address button**" (from Yagi Address Edit Helper)

![Order status page block](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/checkoutblock1.png)



![Order status page block](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/checkoutblock2.png)


You can customize the success / fail update text, and also the refresh order button text (after order shipping address is updated, customer can refresh the order to see the updated shipping address) on the widget.

![Order status page block](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/checkoutblock3.png)

![Customize block](https://pub-4d5a2197b58d4282a167ca8c4da92989.r2.dev/customize_block.gif)



