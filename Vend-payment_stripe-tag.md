## Tag Reference
**Main tag**
>``{exp:vend:payment_stripe uuid="" member_id="" success_url="" cancel_url=""}{/exp:vend:payment_stripe}``

Creates and stores a payment attempt, and injects Javascript and a HTML button to initiate Stripe checkout
>``<button type="button" id="vend-checkout-button">Checkout</button>``

After payment completes the user is redirected to the 'Stripe Success URL' specified in settings.

If the user cancels payment they are returned to the page which they came from.
