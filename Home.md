# BlackMUDlet

BlackMUDlet is a [BlackMUD](www.blackmud.com) client package for the [Mudlet](https://www.mudlet.org/) MUD client.

BlackMUDlet consists of two primary components:

1. BlackMUDlet UI: A User Interface for displaying game-related information on a series of informational panels.
1. BlackMUDlet Mapper: A mapping script to enable mapping using Mudlet's built-in mapping tools.

Along with several methods for interacting with the UI, game, and map data.

BlackMUDlet is powered by the Generic MUD Communication Protocol (GMCP), a JSON-based message format containing information sent directly from BlackMUD to the client outside of the usual game connection. This enables a reliable stream of game-related information without any complicated parsing of MUD output. The goal of BlackMUDlet is to integrate this stream of information into the Mudlet client via a basic UI such that any Mudlet user can benefit from it. BlackMUDlet explicitly avoids using this information to automate player actions.


## BlackMUDlet UI

The BlackMUDlet UI is made up of a series of UI panels, all but one of which are anchored to the main Mudlet window by default:

1. Status Bar
1. Character Info
1. Game/World Info
1. Communication

### Status Bar

### Character Info

### Game/World Info

### Communication



## BlackMUDlet Mapper

The Mapper uses GMCP room data to track your position in game and to display it on a map when possible. When map creation is enabled, the Mapper will attempt to link any new room you visit into your existing map based on the provided exit data. For example, if you enter a new room that has a south exit to a known room, the Mapper will attempt to place the new room to the north of the known room, if possible. Not all exits in the world fit nicely on a map, and you may need to manually adjust things as you expand your view of the world.

### Using the Mapper

### Map Utils





## Other Features

### Package management

### Numpad Navigation



## GMCP

No formal documentation on the GMCP data format used by BlackMUD currently exists. The GMCP tab within the UI allows the current GMCP data to be inspected. Most of the data is self-explanatory and can be accessed via scripts, triggers, aliases, etc. within Mudlet directly. For example:

~~~
lua echo("My name is " .. gmcp.Char.Base.name .. "!")
~~~

will echo "My name is _yourname_!" to the main console.

Questions or suggestions on the GMCP data can be made on the BlackMUD Discord.



## Contributing

BlackMUDlet was developed inside the Mudlet client as a native Mudlet module/package. The repository can be cloned inside a clean Mudlet profile directory (e.g. "BlackMUDlet Dev") with the "allow server to install script packages" option disabled. Once cloned, BlackMUDlet.mpackage should be installed _as a module_ within the profile. When installed as a module, Mudlet will automatically write script changes for BlackMUDlet back into the BlackMUDlet.mpackage archive when the profile closes. This repository contains both the standalone mpackage and the extracted contents of this archive so that diffs can be reviewed. Both the archive and the extracted contents should always be in sync.

Alternatively, changes can be requested and negotiated on the BlackMUD Discord server. 