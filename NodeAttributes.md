# +NodeAttributes+


+**getValue**+

**Type:** Function
**Return:** string
**Description:** Get the value for an attribute

{code:javascript}
var foo = node.attributes.getValue("bar");
print(foo);
{code:javascript}

+**length**+

**Type:** Property (read only)
**Return:** int
**Description:** Get the number of attributes in this collection

+**removeValue**+

**Type:** Function
**Return:** bool
**Description:** Remove an attribute from this collection

{code:javascript}
node.attributes.removeValue("foo");
{code:javascript}

+**setValue**+

**Type:** Function
**Return:** bool
**Description:** Add or replace an attribute in this collection

{code:javascript}
node.attributes.setValue("foo", "bar");
{code:javascript}