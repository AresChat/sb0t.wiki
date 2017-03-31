# +Room+


+**botName**+

**Type:** Property (read only)
**Return:** string
**Description:** Get the username of the bot

{code:javascript}
print("bot is called " + Room.botName);
{code:javascript}

+**clearUrl**+

**Type:** Function
**Return:** void
**Description:** Clear the url tag

{code:javascript}
Room.clearUrl();
{code:javascript}

+**customNames**+

**Type:** Property (read/write)
**Return:** bool
**Description:** Get or set whether or not users can have custom names

{code:javascript}
if (!Room.customNames)
{
    Room.customNames = true;
    print("custom names are now available");
}
{code:javascript}

+**externalIp**+

**Type:** Property (read only)
**Return:** string
**Description:** Get the room's ip address

{code:javascript}
print("room ip: " + Room.externalIp);
{code:javascript}

+**hashlink**+

**Type:** Property (read only)
**Return:** string
**Description:** Get the room's hashlink

{code:javascript}
print("room hashlink: " + Room.hashlink);
{code:javascript}

+**name**+

**Type:** Property (read only)
**Return:** string
**Description:** Get the room's name

{code:javascript}
print("room name: " + Room.name);
{code:javascript}

+**port**+

**Type:** Property (read only)
**Return:** int
**Description:** Get the room's port

{code:javascript}
print("room port: " + Room.port);
{code:javascript}

+**setUrl**+

**Type:** Function
**Return:** void
**Description:** Set the url tag

{code:javascript}
var address = "http://codeplex.com";
var text = "codeplex";
Room.setUrl(address, text);
{code:javascript}

+**startTime**+

**Type:** Property (read only)
**Return:** double
**Description:** Get the room's start time

{code:javascript}
print("room started at " + new Date(Room.startTime * 1000));
{code:javascript}

+**topic**+

**Type:** Property (read/write)
**Return:** string
**Description:** Get or set the main room topic

{code:javascript}
Room.topic = "hello world";
print("room topic: " + Room.topic);
{code:javascript}

+**version**+

**Type:** Property (read only)
**Return:** int
**Description:** Get the script model version for this server

{code:javascript}
print("Object model: " + Room.version);
{code:javascript}