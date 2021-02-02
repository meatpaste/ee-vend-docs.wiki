### Code Sample
    {exp:channel:entries channel="products"}
    <h1>{title}</h1>
    <table>
        {skus}
        <tr>
            {exp:vend:addtocart}
            <td>{skus:title}</td>
            <td><input type="number" name="cart_qty[{skus:entry_id}]" step="1" value="1"></td>
            <td><button type="submit">Add to cart</button></td>
            {/exp:vend:addtocart}
        </tr>
        {/skus}
    </table>
    {/exp:channel:entries}
