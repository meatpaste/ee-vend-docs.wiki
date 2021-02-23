## Tag Reference
**Main tag**
>``{exp:vend:result_stripe session_id="" member_id=""}{/exp:vend:result_stripe}``

``session_id`` is the Stripe provided session ID. This is automatically appended to your 'success' url as the last segment.

This tag is required to verify the payment against the Stripe session, if this tag is not present the order status will not be updated.

Variables shown in the code sample to allow you to catch errors and redirect the user to attempt another payment.

## Code Sample
{exp:vend:result_stripe session_id="{last_segment}"}

{if vend_payment_not_found}
    <p>Payment record not found.</p>
{if:else}
    {if vend_order_not_found}
        <p>Order not found.</p>
    {if:else}
        {if vend_stripe_outcome == 'paid'}
            <p>Thank you for your payment.</p>
        {if:else}
            <p>Payment was not successful. <a href="/products/payment/{vend_order_uuid}">Click Here</a> to try again</p>
        {/if}
    {/if}
{/if}

{/exp:vend:result_stripe}
