### Prerequisites

 - ExpressionEngine version 5 and above
 - A channel to hold 'SKU' data, which must have a numeric column holding item price

### Installation

 - Extract the contents of the Vend zip file into your addons folder
``
/system/user/addons/vend/
``
 - Visit the Add-On Manager page (Developer > Add-Ons) and click on 'Install'
 - Visit the Vend Settings screen, and select the column which holds your item price data.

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
