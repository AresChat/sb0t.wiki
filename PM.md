# +PM+


+**contains**+

**Type:** Function
**Return:** bool
**Description:** Discover if a PM contains a specific word or phrase

{code:javascript}
function onPMBefore(userobj, target, pm)
{
    // block hashlinks in pm

    if (pm.contains("arlink"))
        return false;

    return true;
}
{code:javascript}

+**remove**+

**Type:** Function
**Return:** void
**Description:** Remove a specific word or phrase from a PM

{code:javascript}
function onPMBefore(userobj, target, pm)
{
    pm.remove("foo");
    pm.remove("bar");
    return true;
}
{code:javascript}

+**replace**+

**Type:** Function
**Return:** void
**Description:** Replace a specific word or phease in a PM

{code:javascript}
function onPMBefore(userobj, target, pm)
{
    pm.replace("foo", "bar");
    return true;
}
{code:javascript}