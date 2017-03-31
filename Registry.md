# +Registry+


+**clear**+

**Type:** Function
**Return:** bool
**Description:** Deletes all registry values for this script

{code:javascript}
if (Registry.clear())
    print("registery cleared");
{code:javascript}

+**exists**+

**Type:** Function
**Return:** bool
**Description:** Check if a registry key exists

{code:javascript}
if (Registry.exists("test"))
    print("test key exists");
{code:javascript}

+**deleteValue**+

**Type:** Function
**Return:** bool
**Description:** Delete a value from the registry

{code:javascript}
Registry.delete("test");
{code:javascript}

+**getKeys**+

**Type:** Function
**Return:** RegistryKeyCollection
**Description:** Get a collection of all the registry keys for this script

{code:javascript}
var keys = Registry.getKeys();

for (var i = 0; i < keys.length; i++)
    print(keys[i](i));
{code:javascript}

+**getValue**+

**Type:** Function
**Return:** string
**Description:** Get the value from the registry given a specific key

{code:javascript}
var value = Registry.getValue("test");
print(value);
{code:javascript}

+**setValue**+

**Type:** Function
**Return:** bool
**Description:** Set the value of a specific registry key

{code:javascript}
var value = "hello world";
var key = "test";

if (Registry.setValue(key, value))
    print("value has been set");
{code:javascript}