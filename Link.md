# +Link+


+**connect**+

**Type:** Function
**Return:** void
**Description:** Connect to a link hub

{code:javascript}
Link.connect("arlnk://F5fPxdTq8eJeuqSVejGmq4b70iWKGh24K0yiPJVOpciNTNcRlHn6+Hj0bfk=");
{code:javascript}

+**disconnect**+

**Type:** Function
**Return:** void
**Description:** Disconnect from a link hub

{code:javascript}
Link.disconnect();
{code:javascript}

+**externalIp**+

**Type:** Property (read only)
**Return:** string
**Description:** Get the ip address of the link hub you are connected to

{code:javascript}
print("hub ip: " + Link.externalIp);
{code:javascript}

+**hashlink**+

**Type:** Property (read only)
**Return:** string
**Description:** Get the hashlink of the link hub you are connected to

{code:javascript}
print("hub hashlink: " + Link.hashlink);
{code:javascript}

+**leaf**+

**Type:** Function
**Return:** Leaf
**Description:** Find a link leaf by name or name substring

{code:javascript}
var leaf = Link.leaf("test room");
{code:javascript}

+**leaves**+

**Type:** Function
**Return:** void
**Description:** Action all leaves currently connected to the hub

{code:javascript}
Link.leaves(function (l)
{
    print("connected to leaf: " + l.name);
});
{code:javascript}

+**linked**+

**Type:** Property (read only)
**Return:** bool
**Description:** Determine whether you are currently connected to a hub

{code:javascript}
if (Link.linked)
    print("you are linking");
{code:javascript}

+**name**+

**Type:** Property (read only)
**Return:** string
**Description:** Get the name of the link hub you are connected to

{code:javascript}
print("hub name: " + Link.name);
{code:javascript}

+**port**+

**Type:** Property (read only)
**Return:** int
**Description:** Get the port of the link hub you are connected to

{code:javascript}
print("hub port: " + Link.port);
{code:javascript}