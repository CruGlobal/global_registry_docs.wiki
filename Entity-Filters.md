## Entity Filters

The `GET /entities` endpoint supports the ability to filter on any value at any depth within a JSON object. In addition, it also supports some 'meta' functions that allow you to craft queries that somewhat mimic SQL queries. When using the meta functions, try to picture what the resulting SQL will be, and adjust your performance expectations accordingly.

Note: Searches will always be performed in a case insensitive manner.

### String filters

| Filter | Explanation |
| ------ | ----------- |
| filters[name]=Freddie | Simple filter (case insensitive) |
| filters[name:like]=Fred | Name Contains "fred" (anywhere in string) |
| filters[name:begins]=Fred | Name begins with "fred" |
| filters[name:ends]=fred | Name ends with “fred” |

### Logical filters

You may use logical NOT in many cases. The following examples return the inverse of the above:

| Filter | Explanation |
| ------ | ----------- |
| filters[name:not]=Freddie | Simple filter (case insensitive) |
| filters[name:not_like]=Fred | Name does not contain "fred" (anywhere in string) |
| filters[name:not_begins]=Fred | Name does not begin with "fred" |
| filters[name:not_ends]=fred | Name does not end with “fred” |

Filters of different kinds imply a logical AND. Filters of the same kind, however, imply a logical OR, but must be provided as an array:

| Filter | Explanation |
| ------ | ----------- |
| filters[first_name]=John&filters[last_name]=Doe | First name is John **and** last name is Doe |
| filters[first_name][]=John&filters[first_name][]=Sue | First name is either John **or** Sue |

### System Filters

| Filter | Explanation |
| ------ | ----------- |
| filters[owned_by]=all | Returns field values from all systems |
| filters[owned_by]={UUID} | Returns field values from a specific system identified by {UUID} in the form xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx |
| filters[owned_by]={permalink} | Returns field values from a specific system identified by the systems {permalink} |
| filters[owned_by][]={UUID1}&filters[owned_by][]={UUID2} | Returns field values from multiple systems |

### Relationship Filters

| Filter | Explanation |
| ------ | ----------- |
| filters[wife:relationship][first_name]=wilma | Return people with a wife relationship, where the related entity has a first name "wilma". |
| filters[wife:relationship][first_name:not]=wilma | Return people with a wife relationship, where the related entity is not named "wilma". |
| filters[ministry:relationship:role]=Director | Return anyone who is a director (of any ministry. "role" is a field that sits on the _relationship entity for ministry_person. |
| filters[ministry:relationship:role:not]=Director | Return anyone whose ministry role is something other than director. |

### Existence filters

| Filter | Explanation |
| ------ | ----------- |
| filters[name:exists] | Field is set |
| filters[address][country:exists] | Specific sub-field is set |
| filters[address:exists] | Any sub-field is set |
| filters[name:not_exists] | Field is not set |
| filters[ministry:relationship:exists] | Relationship exists |
| filters[ministry:relationship:not_exists] | Relationship does not exist |
| filters[ministry:relationship:role:exists] | Relationship exists and field is set |
| filters[ministry:relationship:role:not_exists] | Relationship exists but field is not set | 