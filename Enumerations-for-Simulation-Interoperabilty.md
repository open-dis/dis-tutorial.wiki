All of the fields in DIS messages contain binary, numeric fields. However the fields are often not quantitative. Instead a field is often used for identity. For example a field in all Protocol Data Units (PDUs) also contain a field that describes what type of PDU this is.

| PDU Type | Field Value |
|----------|-------------|
| Entity State | 1 |  
| Fire         | 2 |
| Detonation   | 3 |
| Collision    | 4 |

But why did a DIS simulation agreed to this? Obviously, they should, because we want to handle decoding the incoming message correctly.

We also want to handle object types correctly as well. Does this message internally refer to a Russian T-72 tank or a US M-114 155mm howitzer? This is done with a set of enumeration values in a record. The US howitzer record looks like this:

| Kind | Domain | Country | Category | Subcategory | Specific |
|------|--------|---------|----------|-------------|----------|
| 1    | 1      | 225     | 1        | 3           |          |

