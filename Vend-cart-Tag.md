## Tag Reference
**Main tag**
>``{exp:vend:cart return='url'}{/exp:vend:cart}``

Creates a form tag, ``return='url'`` specifies the URL to return to after updating the cart.

**Total lines in the cart**
>``{vend_total_items}``

**Total quantity of all lines in the cart**
>``{vend_total_qty}``

**Total value of the items in the cart**
>``{vend_total_price}``

**Loop cart items**
>``{vend_items}{/vend_items}``

**Tags available inside the ``vend_items`` loop:**
 - Item Entry ID: ``{vend_item_id}``
 - SKU Code: ``{vend_item_sku}``
 - Quantity: ``{vend_item_qty}``
 - Item Price (Net): ``{vend_item_price}``
 - Line Price (Net): ``{vend_line_price_net}``
 - Line Tax: ``{vend_line_tax}``
 - Line Price (Gross): ``{vend_line_price_gross}``
 - Item Entry Title: ``{vend_item_entry_title}``
 - SKU Title: ``{vend_item_sku_title}``


## Manipulating the cart

**Update Quantities**

Create an input field named as per below, submitting the cart with a button named 'vend_update' triggers quantities to be stored.

>``<input type="number" name="vend_qty_{vend_item_id}" value="{vend_item_qty}" />``

**Deleting Items**

Submit the cart form with a button named 'vend_remove' with a value set to the id of the item to remove.

>``<button type="submit" name="vend_remove" value="{vend_item_id}">``

**Empty Cart**

Submit the cart form with a button named 'vend_empty' to clear the contents of the cart.

>``<button type="submit" name="vend_empty">``

## Code Samples
### Cart Summary Example
    {exp:vend:cart}
    <a href="/basket">
        Basket: {vend_total_items} item/s |
        £{vend_total_price}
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
                {vend_items}
                <tr>
                    <td>{vend_item_id} - {vend_item_title}</td>
                    <td><input type="number" name="vend_qty_{vend_item_id}" value="{vend_item_qty}" /></td>
                    <td>{vend_item_price}</td>
                    <td>{vend_line_price}</td>
                    <td>
                        <button type="submit" name="vend_remove" value="{vend_item_id}">X</button>
                    </td>
                </tr>
                {/vend_items}
                <tr>
                    <td>Totals:</td>
                    <td>{vend_total_qty}</td>
                    <td></td>
                    <td>{vend_total_price}</td>
                </tr>
                <tr>
                    <td></td>
                    <td>
                        <button type="submit" name="vend_update">Update</button>
                    </td>
                    <td></td>
                </tr>
            </tbody>
        </table>
    {/exp:vend:cart}
