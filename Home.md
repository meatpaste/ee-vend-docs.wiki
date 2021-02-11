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
 - [{exp:vend:cart}](vend-cart-tag) - display information about the contents of the shopping cart, update/delete content from the cart.
 - [{exp:vend:addtocart}](vend-addtocart-tag) - add items to the cart.
 - [{exp:vend:countries}](vend-countries-tag) - list available countries.
