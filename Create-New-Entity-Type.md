   | &nbsp;  
--- | ---
**Type:** | POST
**Request:** | `entity_types?access_token={your_api_key}`

**Post Data**(application/json):
```javascript
{
    "entity_type": {
        "name": "favourite_colour",
        "field_type": "string",
        "parent_id": "d0d86c43-311e-476f-81a5-9877aae4b4d8"
        "description" : "A nice sentence or two explaining what your entity type will store",
        "data_visibility" : "private"
    }
}
```
**Response:**
```javascript
{
    "entity_type": {
        "id": "62a92574-44f1-4161-a230-81f598ad660d",
        "name": "favourite_colour",
        "field_type": "string",
        "parent_id": "d0d86c43-311e-476f-81a5-9877aae4b4d8"
    }
}
```

#### Fields:
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Values</th>
</tr>
</thead>
<tbody>
<tr>
<td>field_type</td>
<td>string</td>
<td>
<table>
<tbody>
<tr>
<td>boolean</td>
<td>Standard boolean type, will be rendered as a JSON boolean value</td>
</tr>
<tr>
<td>integer</td>
<td>When json is output, anything with a field_type of <code>integer</code> will be rendered as such</td>
</tr>
<tr>
<td>decimal</td>
<td>Standard float / double type, will be rendered as a JSON number value</td>
</tr>
<tr>
<td>string</td>
<td>Normal string type data that can be of any length. Technically you can use <code>string</code> for all your values, but doing so makes it harder to validate input</td>
</tr>
<tr>
<td>date</td>
<td>Dates should be in YYYY-MM-DD format (e.g. 2012-12-30)</td>
</tr>
<tr>
<td>datetime</td>
<td>Use this when storing a value that includes date and time. Format should be YYYY-MM-DD HH:MM:SS (e.g. 2013-12-05 19:22:56). Times should be normalized to UTC time</td>
</tr>
<tr>
<td>enum & enum_values</td>
<td>This type of field stores a list of valid values for something. For example, gender should always be 'Male' or 'Female' (unless you're facebook). To enforce this, we create an entity_type called <code>gender</code> with a field_type of <code>enum_values</code>. Then on the <code>person</code> entity_type, there is a field (child entity_type) also called <code>gender</code> with a field_type of <code>enum</code></td>
</tr>
<tr>
<td>email</td>
<td>String that follows valid email address format restrictions
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td>data_visibility</td>
<td>string</td>
<td>
<code>public</code>, <code>private</code>, or <code>shared_ownership</code>. See [[Security Model]] for more information.
</td>
</tr>
<tr>
<td>description</td>
<td>string</td>
<td>
*
</td>
</tr>
<tr>
<td>unique_value</td>
<td>boolean</td>
<td>
If <code>true</code>, GR will enforce unique values for this entity_type for a given system. This also allows this entity_type to be used for [[matching|Entity Matching]].
</td>
</tr>
<tr>
<td>parent_id</td>
<td>uuid</td>
<td>
Value will get validated to ensure it matches the id of an existing <code>entity_type</code> with a <code>field_type</code> of <code>entity</code>.
</td>
</tr>
</tbody>
</table>

When creating a root level entity, omit the parent_id field.