## Tag Reference
**Main tag**
>    {exp:vend:cart return='url'}{/exp:vend:cart}

Creates a form tag, ``return='url'`` specifies the URL to return to after updating the cart.

**Total lines in the cart**
>    {cart_total_items}

**Total quantity of all lines in the cart**
>    {cart_total_qty}

**Total value of the items in the cart**
>    {cart_total_price}

**Loop cart items**
>    {cart_items}{/cart_items}

**Tags available inside the ``cart_items`` loop:**
 - Item entry ID: ``{cart_item_id}``
 - Item entry title: ``{cart_item_title}``
 - Line quantity: ``cart_item_qty``
 - Item unit price: ``{cart_item_price}``
 - Line total price: ``{cart_line_price}``

## Manipulating the cart

**Update Quantities**

Create an input field named as per below, submitting the cart with a button named 'cart_update' triggers quantities to be stored.

>``<input type="number" name="cart_qty_{cart_item_id}" value="{cart_item_qty}" />``

**Deleting Items**

Submit the cart form with a button named 'cart_remove' with a value set to the id of the item to remove.

>``<button type="submit" name="cart_remove" value="{cart_item_id}">``

## Code Samples
### Cart Summary Example
    {exp:vend:cart}
    <a href="/basket">
        Basket: {cart_total_items} item/s | 
        £{cart_total_price}
    </a>
    {/exp:vend:cart}

### Full Cart Example
    <h1>Shopping Cart</h1>
    {exp:vend:cart return="/products/basket"}
        <table>
            <thead>
                <th>Item</th>
                <th>Qty</th>
                <th>Unit Price</th>
                <th>Line Price</th>
                <th></th>
            </thead>
            <tbody>
                {cart_items}
                <tr>
                    <td>{cart_item_id} - {cart_item_title}</td>
                    <td><input type="number" name="cart_qty_{cart_item_id}" value="{cart_item_qty}" /></td>
                    <td>{cart_item_price}</td>
                    <td>{cart_line_price}</td>
                    <td>
                        <button type="submit" name="cart_remove" value="{cart_item_id}">X</button>
                    </td>
                </tr>
                {/cart_items}
                <tr>
                    <td>Totals:</td>
                    <td>{cart_total_qty}</td>
                    <td></td>
                    <td>{cart_total_price}</td>
                </tr>
                <tr>
                    <td></td>
                    <td>
                        <button type="submit" name="cart_update">Update</button>
                    </td>
                    <td></td>
                </tr>
            </tbody>
        </table>
    {/exp:vend:cart}
