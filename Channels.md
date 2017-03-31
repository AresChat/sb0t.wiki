# +Channels+


+**available**+

**Type:** Property (read only)
**Return:** bool
**Description:** Determines whether or not the server contains a database of current channels

{code:javascript}
if (Channels.available)
    print("channel database is available");
{code:javascript}

+**enabled**+

**Type:** Property (read only)
**Return:** bool
**Description:** Determines whether or not the Room Search feature is enabled

{code:javascript}
if (!Channels.enabled)
    print("room searching has been switched off");
{code:javascript}

+**search**+

**Type:** Function
**Return:** ChannelCollection
**Description:** Find a list of channels whose channel names contain a search criteria

{code:javascript}
var query = "ares":
var rooms = Channels.search(query);
print("found " + rooms.length + " rooms containing " + query);
{code:javascript}