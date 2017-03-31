# +Users+


+**banned**+

**Type:** Function
**Return:** void
**Description:** Action each object in the banned user pool

{code:javascript}
var text = "anon";

Users.banned(function (u)
{
    if (u.name.indexOf(text) == 0)
        u.unban();
});

print("all anons have been unbanned");
{code:javascript}

+**linked**+

**Type:** Function
**Return:** void
**Description:** Action each object in the linked user pool

{code:javascript}
Users.linked(function (u)
{
    print(u.name + " is in room: " + u.leaf.name);
});
{code:javascript}

+**local**+

**Type:** Function
**Return:** void
**Description:** Action each object in the local user pool

{code:javascript}
Users.local(function (u)
{
    u.sendText("hello world");
});
{code:javascript}

+**records**+

**Type:** Function
**Return:** void
**Description:** Action each object in the records pool

{code:javascript}
var text = "anon";

Users.records(function (u)
{
    if (u.name.indexOf(text) == 0)
        print(u.name + " was an anon in this room");
});
{code:javascript}