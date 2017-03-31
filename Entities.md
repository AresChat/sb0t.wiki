# +Entities+

+**decode**+

**Type:** Function
**Return:** string
**Description:** Convert special HTML entities back to characters

{code:javascript}
var decoded = Entities.decode("&#169;");
{code:javascript}

+**encode**+

**Type:** Function
**Return:** string
**Description:** Convert all applicable characters to HTML entities

{code:javascript}
var encoded = Entities.encode("©");
{code:javascript}