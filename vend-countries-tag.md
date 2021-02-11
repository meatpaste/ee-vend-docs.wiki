## Tag Reference
**Main tag**
>``{exp:vend:countries}{/exp:vend:countries}``


**Country ID**
>    {vend_country_name}

**Country Name**
>    {vend_country_name}


### Code Sample

    <select name="vend_bill_country" required>
        <option value="">Select country</option>
        {exp:vend:countries}
            <option value="{vend_country_id}">{vend_country_name}</option>
        {/exp:vend:countries}
    </select>
