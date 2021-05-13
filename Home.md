
### Prerequisites

 - ExpressionEngine version 5 and above
 - A grid field to hold 'SKU' data, which must have the following columns (these are the 'Short name' values, enter your own 'Name' to fit your customer/language:
     - sku_code | text field
     - title | text field
     - price | text field (decimal)
     - tax_exempt | toggle
     - stock_status | select ('In Stock', 'Awaiting Stock', 'Discontinued')
     - stock_message | text field
     - stock_qty | text field (integer)

### Installation

 - Extract the contents of the Vend zip file into your addons folder
``
/system/user/addons/vend/
``
 - Visit the Add-On Manager page (Developer > Add-Ons) and click on 'Install'
 - Visit the Vend Settings screen, and select the grid column you have set up as per the prerequisites above.

### Email Templates

Add HTML in the Content field, you can use any of the tags from [{exp:vend:order}](vend-order-tag) within the content.

### General Notes

 - Most parameters are prefixed with ``vend_`` to avoid conflicts if you need to nest Vend tags in/out of other tags.

### Tags
 - [{exp:vend:addtocart}](vend-addtocart-tag) - add items to the shopping cart.
 - [{exp:vend:cart}](vend-cart-tag) - display the shopping cart, update/delete content from the cart.
 - [{exp:vend:checkout}](vend-checkout-tag) - display the checkout form.
 - [{exp:vend:countries}](vend-countries-tag) - list available countries.
 - [{exp:vend:payment_stripe}](vend-payment_stripe-tag) - submit a payment to the Stripe gateway
 - [{exp:vend:result_stripe}](vend-result_stripe-tag) - confirm payment outcome from the Stripe gateway
 - [{exp:vend:order}](vend-order-tag) - display details of an order.
