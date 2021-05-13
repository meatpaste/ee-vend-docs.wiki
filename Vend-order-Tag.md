## Tag Reference
**Main tag**
>``{exp:vend:order uuid='' member_id=''}{/exp:vend:order}``

Displays information about an existing order. uuid and member_id parameters are required.

**Available tags**
>``{vend_bill_name}``

>``{vend_bill_company}``

>``{vend_bill_address1}``

>``{vend_bill_address2}``

>``{vend_bill_address3}``

>``{vend_bill_city}``

>``{vend_bill_county}``

>``{vend_bill_postcode}``

>``{vend_bill_phone}``

>``{vend_bill_country}``


>``{vend_ship_name}``

>``{vend_ship_company}``

>``{vend_ship_address1}``

>``{vend_ship_address2}``

>``{vend_ship_address3}``

>``{vend_ship_city}``

>``{vend_ship_county}``

>``{vend_ship_postcode}``

>``{vend_ship_phone}``

>``{vend_ship_country}``


>``{vend_total_qty}``

>``{vend_total_price}``


**Loop cart items**
>``{vend_items}{/vend_items}``

**Tags available inside the ``vend_items`` loop:**
 - Item entry ID: ``{vend_item_id}``
 - Item SKU: ``{vend_item_sku}``
 - Item entry title: ``{vend_item_title}``
 - Line quantity: ``{vend_item_qty}``
 - Item unit price: ``{vend_item_price}``
 - Line total price: ``{vend_line_price}``

## Code Sample
    {exp:vend:order uuid="{last_segment}" member_id="1"}

    <h2>Order Summary</h2>
    <table>
        <thead>
            <th>Item</th>
            <th>Qty</th>
            <th>Unit Price</th>
            <th>Line Price</th>
        </thead>
        <tbody>
            {vend_items}
            <tr>
                <td>{vend_item_id} - {vend_item_title}</td>
                <td>{vend_item_qty}</td>
                <td>{vend_item_price}</td>
                <td>{vend_line_price}</td>
            </tr>
            {/vend_items}
            <tr>
                <td>Totals:</td>
                <td>{vend_total_qty}</td>
                <td></td>
                <td>{vend_total_price}</td>
            </tr>
        </tbody>
    </table>

    <h2>Billing Address</h2>
    Name: {vend_bill_name} <br />
    Company: {vend_bill_company} <br />
    Address 1: {vend_bill_address1} <br />
    Address 2: {vend_bill_address2} <br />
    Address 3: {vend_bill_address3} <br />
    City: {vend_bill_city} <br />
    County: {vend_bill_county} <br />
    Postcode: {vend_bill_postcode} <br />
    Phone: {vend_bill_phone} <br />
    Country: {vend_bill_country}

    <h2>Shipping Address</h2>

    Name: {vend_ship_name} <br />
    Company: {vend_ship_company} <br />
    Address 1: {vend_ship_address1} <br />
    Address 2: {vend_ship_address2} <br />
    Address 3: {vend_ship_address3} <br />
    City: {vend_ship_city} <br />
    County: {vend_ship_county} <br />
    Postcode: {vend_ship_postcode} <br />
    Phone: {vend_ship_phone} <br />
    Country: {vend_ship_country}

    {/exp:vend:order}
