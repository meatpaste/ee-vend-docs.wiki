## Tag Reference
**Main tag**
>``{exp:vend:addtocart return='url'}{/exp:vend:addtocart}``

Inside the tag pair, there should be one or more inputs named with the row_id of the associated SKU grid field item eg. ``name="cart_qty[1]"``. Submitting the form adds the item/s to the cart with the quantity set to the value of those input/s.

### Parameters
``return="URL"`` (optional) address to send the user to after adding the item to the cart. If this parameter is ommitted the user is sent back to the page this tag was placed on.

### Code Sample
In this example a channel 'products' exists, as does a channel 'skus'. A relationship field connects the SKU entries to the Products.

    {exp:channel:entries channel="products"}
    <h1>{title}</h1>
    <table>
        {skus}
        <tr>
            {exp:vend:addtocart}
            <td>{skus:title}</td>
            <td><input type="number" name="vend_qty[{skus:row_id}]" step="1" value="1"></td>
            <td><button type="submit">Add to cart</button></td>
            {/exp:vend:addtocart}
        </tr>
        {/skus}
    </table>
    {/exp:channel:entries}
