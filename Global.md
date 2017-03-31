# +Global+


+**include**+

**Type:** Function
**Return:** void
**Description:** Load a subscript into the current script

{code:javascript}
print("loading script.js...");
include("script.js");
{code:javascript}

+**includeAll**+

**Type:** Function
**Return:** void
**Description:** Include all files with a .js extension in the script's folder

{code:javascript}
print("loading all subscripts...");
includeAll();
{code:javascript}

+**print**+

**Type:** Function
**Return:** void
**Description:** send red text announcement to a target user or broadcast

{code:javascript}
// to all users
print("hello");

// to a vroom (eg. vroom 0)
print(0, "hello");

// to a target user
print(user(0), "hello");
{code:javascript}

+**scriptName**+

**Type:** Function
**Return:** string
**Description:** The name of the script that called this function

{code:javascript}
print("this script is called " + scriptName());
{code:javascript}

+**sendEmote**+

**Type:** Function
**Return:** void
**Description:** Send an emote message to a target user

{code:javascript}
var target = user(0);
var sender = Room.botName;
var text = "hello";
sendEmote(target, sender, text);
{code:javascript}

+**sendPM**+

**Type:** Function
**Return:** void
**Description:** Send a private message to a target user

{code:javascript}
var target = user(0);
var sender = Room.botName;
var text = "hello";
sendPM(target, sender, text);
{code:javascript}

+**sendText**+

**Type:** Function
**Return:** void
**Description:** Send a public message to a target user

{code:javascript}
var target = user(0);
var sender = Room.botName;
var text = "hello";
sendText(target, sender, text);
{code:javascript}

+**tickCount**+

**Type:** Function
**Return:** double
**Description:** An accurate representation of the number of milliseconds which have passed since the server session began

{code:javascript}
var ticks = tickCount();
{code:javascript}

+**user**+

**Type:** Function
**Return:** User
**Description:** Find a user by name or id

{code:javascript}
// find user by id
var u = user(0);

// find user by name or name substring
var u = user("anon");
{code:javascript}