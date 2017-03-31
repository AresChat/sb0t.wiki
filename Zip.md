# +Zip+


+**compress**+

**Type:** Function
**Return:** string
**Description:** Compress a string using ziplib

{code:javascript}
var text = "this is some text which i will now attempt to compress using ziplib";
text = Zip.compress(text);
{code:javascript}

+**uncompress**+

**Type:** Function
**Return:** string
**Description:** Uncompress a string using ziplib

{code:javascript}
var text = "this is some text which i will now attempt to compress using ziplib";
text = Zip.compress(text);
text = Zip.uncompress(text);
{code:javascript}