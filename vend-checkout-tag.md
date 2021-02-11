## Tag Reference
**Main tag**
>``{exp:vend:checkout}{/exp:vend:checkout}``

Creates a form tag.

The form requires the following fields which should be self explanatory:

    vend_bill_name
    vend_bill_company
    vend_bill_address1
    vend_bill_address2
    vend_bill_address3
    vend_bill_city
    vend_bill_county_id
    vend_bill_postcode
    vend_bill_country
    vend_ship_name
    vend_ship_company
    vend_ship_address1
    vend_ship_address2
    vend_ship_address3
    vend_ship_city
    vend_ship_county
    vend_ship_postcode
    vend_ship_country_id

## Code Sample

    <h1>Checkout</h1>
    <h2>Billing Address</h2>
    {exp:vend:checkout}
    Name: <input type="text" name="vend_bill_name" /> <br />
    Company: <input type="text" name="vend_bill_company" /> <br />
    Address 1: <input type="text" name="vend_bill_address1" /> <br />
    Address 2: <input type="text" name="vend_bill_address2" /> <br />
    Address 3: <input type="text" name="vend_bill_address3" /> <br />
    City: <input type="text" name="vend_bill_city" /> <br />
    County: <input type="text" name="vend_bill_county" /> <br />
    Postcode: <input type="text" name="vend_bill_postcode" /> <br />
    Country:
    <select name="vend_bill_country_id" required>
        <option value="">Select country</option>
        {exp:vend:countries}
            <option value="{vend_country_id}">{vend_country_name}</option>
        {/exp:vend:countries}
    </select>


    <h2>Shipping Address</h2>
    <a href="#" onclick="copyAddress()">Same as the billing address</a> <br />

    Name: <input type="text" name="vend_ship_name" /> <br />
    Company: <input type="text" name="vend_ship_company" /> <br />
    Address 1: <input type="text" name="vend_ship_address1" /> <br />
    Address 2: <input type="text" name="vend_ship_address2" /> <br />
    Address 3: <input type="text" name="vend_ship_address3" /> <br />
    City: <input type="text" name="vend_ship_city" /> <br />
    County: <input type="text" name="vend_ship_county" /> <br />
    Postcode: <input type="text" name="vend_ship_postcode" /> <br />
    Country:
    <select name="vend_ship_country_id" required>
        <option value="">Select country</option>
        {exp:vend:countries}
            <option value="{vend_country_id}">{vend_country_name}</option>
        {/exp:vend:countries}
    </select>

    <button type="submit">Continue to Payment</button>
    {/exp:vend:checkout}

    <script>
        function copyAddress()
        {
            document.getElementsByName('vend_ship_name')[0].value = document.getElementsByName('vend_bill_name')[0].value;
            document.getElementsByName('vend_ship_company')[0].value = document.getElementsByName('vend_bill_company')[0].value;
            document.getElementsByName('vend_ship_address1')[0].value = document.getElementsByName('vend_bill_address1')[0].value;
            document.getElementsByName('vend_ship_address2')[0].value = document.getElementsByName('vend_bill_address2')[0].value;
            document.getElementsByName('vend_ship_address3')[0].value = document.getElementsByName('vend_bill_address3')[0].value;
            document.getElementsByName('vend_ship_city')[0].value = document.getElementsByName('vend_bill_city')[0].value;
            document.getElementsByName('vend_ship_county')[0].value = document.getElementsByName('vend_bill_county')[0].value;
            document.getElementsByName('vend_ship_postcode')[0].value = document.getElementsByName('vend_bill_postcode')[0].value;
            document.getElementsByName('vend_ship_country')[0].value = document.getElementsByName('vend_bill_country')[0].value;
        }
    </script>
