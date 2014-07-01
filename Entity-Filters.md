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

### System Filters
| Filter | Explanation |
| ------ | ----------- |
| filters[owned_by]=all | Returns field values from all systems |
| filters[owned_by]=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx | Returns field values from a specific system |
| filters[owned_by][]=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&filters[owned_by][]=yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyy | Returns field values from multiple systems |

### Relationship Filters
| Filter | Explanation |
| ------ | ----------- |
| filters[wife:relationship][first_name]=wilma | return people with a wife relationship, where the related entity has a first name "wilma". |
| filters[ministry:relationship:role]=Director | return anyone who is a director (of any ministry. “role” is a property that sits on the _relationship entity for ministry_person. |
| *filters[ministry:relationship:role][xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx]=Director | *return directors of a specific ministry (using the uuid of the related ministry) |

*Not yet implemented

