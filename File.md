# +File+


+**append**+

**Type:** Function
**Return:** bool
**Description:** Add text to the end of an existing data file

{code:javascript}
File.append("file.txt", "hello");
{code:javascript}

+**exists**+

**Type:** Function
**Return:** bool
**Description:** Determines whether or not a data file currently exists

{code:javascript}
if (!File.exists("file.txt"))
    print("file not found");
{code:javascript}

+**kill**+

**Type:** Function
**Return:** bool
**Description:** Delete a data file

{code:javascript}
File.kill("file.txt");
{code:javascript}

+**load**+

**Type:** Function
**Return:** string
**Description:** Load a data file and return the contents as a string

{code:javascript}
var str = File.load("file.txt");
print(str);
{code:javascript}

+**save**+

**Type:** Function
**Return:** bool
**Description:** Save the contents of a string to a data file

{code:javascript}
var str = "hello";
File.save("file.txt", str);
{code:javascript}