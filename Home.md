# BlackMUDlet

BlackMUDlet is a [BlackMUD](https://www.blackmud.com) client package for the [Mudlet](https://www.mudlet.org/) MUD client.

BlackMUDlet consists of two primary components:

1. [BlackMUDlet UI](#blackmudlet-ui): A User Interface for displaying game-related information on a series of informational panels.
1. [BlackMUDlet Mapper](#blackmudlet-mapper): A mapping script to enable mapping using Mudlet's built-in mapping tools.

Several methods for interacting with the UI, game, and map data are also included within the package.

BlackMUDlet is powered by the Generic MUD Communication Protocol (GMCP), a JSON-based message format containing information sent directly from BlackMUD to the client outside of the usual game connection. This enables a reliable stream of game-related information without any complicated parsing of MUD output. The goal of BlackMUDlet is to integrate this stream of information into the Mudlet client via a basic UI such that any Mudlet user can benefit from it. BlackMUDlet explicitly avoids using this information to automate player actions.


# New to Mudlet?

If you're new to Mudlet, the following short list of settings might be helpful:

  - Fonts: You can adjust the default console font size or face:
    - _Options -> Preferences -> Main display -> Font_
	
  - Default Colors: You can override ANSI colors (such as dark blue):
    - _Options -> Preferences -> Color view_
	
  - Command Separator: The default command separator is `;;`
    - _Options -> Preferences -> Input Line -> Command separator_
    - Note: Spaces after the command separator matter for user-defined aliases
    - `take meat;; eat meat` will include the leading space in the second command ` eat meat`
    - `take meat;;eat meat` will not
      
  - You can disable the auto-install of the server package if you prefer:
     - _Options -> Preferences -> General -> Miscellaneous_

  - Mudlet uses Lua for native scripting and *regular expressions* (regex) to pattern match triggers and aliases. Regex are incredibly powerful, but have a steeper learning curve than the patterns used by many other MUD clients.
    - [www.regex101.com](www.regex101.com) is a useful tool for developing and testing regex patterns.

Mudlet itself is feature-rich and extremely customizable. The [Mudlet Wiki](https://wiki.mudlet.org/) is comprehensive, and players can ask questions on Discord for additional support.


# BlackMUDlet UI

The BlackMUDlet UI organizes and displays game-related information in a more persistent manner than the main console. All of the displayed information is generally available through the use of in-game commands such as `score`, `level`, `attribute`, `time`, `group`, etc., but is updated automatically without actually typing these commands.

The UI is made up of a series of UI panels, all but one of which are anchored to the main Mudlet window by default.

<p align="center">
  <img width=1000 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/blackmudlet.png">
</p>

The vertical and horizontal dividers may be adjusted with the mouse. Currently, all panels are organized around the "Communication" panel, and so **the Communication panel is the only panel that can be resized directly**. 


## Status Bar

The status bar summarizes a character's vitals, the in-game time, a small set of values about the character's worth and alignment, and the current combat target. The status bar is anchored to the bottom of the main console window, with a default appearance in a "compact" format:

<p align="center">
  <img width=1000 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/statusbar-compact.png">
</p>

- The clock displays the current in game time, as well as the calendar date. By default, the clock will begin to flash at when the minutes are :54 to notify of the incoming tick. This behavior can be disabled with the command `ui ticknotice off`. Clicking this panel will send the `time` command to the game.
- The character's position is displayed (e.g., standing, sleeping), and if mounted, will show your mount's HP and MV as well.
- Current character gold and and alignment. Clicking this panel will send the `score` command to the game.
- Current combat target and their current HP.
- A health gauge, mana gauge, movement gauge, and experience gauge.
  - The command `ui mana off` will toggle the mana bar for characters that do not use mana.
  - The command `ui wimpy on` will display the character's "wimpy" threshold (auto flee) on the health gauge.

The status bar can be displayed in a minimalist format by typing `ui statusbar minimal`:

<p align="center">
  <img width=1000 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/statusbar-minimal.png">
</p>

Similarly, a more spacious layout is also available via `ui statusbar full`:

<p align="center">
  <img width=1000 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/statusbar-full.png">
</p>

These options may change over time as based on feedback and new game features.


## Character Info

The character info window summarizes information about the currently connected character. It defaults to a floating window and contains four panels depicting a different category of information. Each of these panels can be collapsed to better accommodate different screen sizes and preferences, and the window itself may be arbitrarily resized, minimized, or dismissed entirely.

### Attributes

The attributes panel summarizes various stats about the current character's attributes that are available via the `score` and `attribute` commands.

<img align=left src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/charinfo-attributes.png">

Some of the information contained here is duplicated from the status bar, but in a more complete format: 

  - Name,
  - Class, Race and Size,
  - Stats (with modifiers when applicable),
  - Alignment and entrophatic nature,
  - Carried gold and bank balance,
  - Experience.

Some long strings are automatically shortened to fit within the available space.

This panel, and the others in this window, may be collapsed to make more room below by clicking its title bar.

### Spells & Conditions

<img align=right src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/charinfo-spells.png">

The spells & conditions panel displays spells and conditions that affect the current character. Each spell is annotated with the number of in-game hours the spell well persist for. Additionally, the panel is capable of tracking a series of "watched" spells. Any spell on the watchlist will appear green when affecting the character, and be displayed under a heading "Missing:' in yellow when not affecting the character. Spells that are close to fading will be displayed in yellow, and some debuffs may appear in red. 

  - The sanctuary spell is included on the watchlist by default, and colored red when missing.
  - Clicking on an affecting spell will toggle its watchlist status.
  - Clicking on a missing spell will attempt to cast it on oneself.
  - Spells may be manually added and removed via the command `ui spellwatch spellname`.

### Group

<img align=left src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/charinfo-group.png">

The group panel displays the current group the character belongs to, including any charms currently under the character's control. Each group member has their current HP and MV percentages displayed, and these percentages are colored based on their values, going from green to yellow to red. Charms will appear below regular group members, and names will be truncated to 11 characters in order to preserve space.

The group panel also enables an action to be associated with a mouse click. Each player's name is a clickable link that will execute a custom command when clicked. The default action is `glance groupmember`, but may be set to a custom command via `ui groupaction command`. 

For example:

  - `ui groupaction rescue` will cause the command `rescue groupmember` to be sent on click.
  - `ui groupaction cast 'heal'` will cause the command `cast 'heal' groupmember` to be sent on click.


### Combat

<img align=right src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/charinfo-combat.png">

The combat panel summarizes the current combat actions that the player is taking part in. Health bars for up to 8 targets will be displayed. Note that some visible combat actions may not be reflected, as not all data is reliably communicated to the UI. In general, the following information is depicted:

- Up to 8 targets currently attacking or being attacked by the character.
- Current health of each target.
- Current combat target is denoted with a crossed swords icon.
- Your target's current target (if another group member).
- You may click on a given health guage to send the command `kill x.target` where `x.target` _should_ represent the chosen target.


## Game/World Info

The game info / world info panel occupies the top right corner of the UI and contains a series of tabs for various bits of information about the game/world. At install, this panel should default to the UI Help panel, which provides a brief overview of the commands one can use to interact with the UI.

  - **Mapper** - Displays the current map. See the [BlackMUDlet Mapper](https://github.com/blackmud-dev/bm-mudlet/wiki#blackmudlet-mapper) section below for more details.
  - **World Map** - Displays a graphical world map. Mudlet does not provide utilities for scaling or interacting with the image, so this tab is of limited utility at the moment.
  - **Event Log**: Keeps a timestamped history of potentially useful information.
  - **UI Help**: Persistent display for the output of the `ui help` command.
  - **GMCP**: Displays the current GMCP data provided by the game. BlackMUDlet is effectively just a method for visualizing this data.

### Event Log

The event log tracks a small number of events that happen in game so that the player may refer to them in the future.

<p align="center">
  <img src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/eventlog.png">
</p>

By default, the information tracked in the event log consists of:

  - All observed kills (regardless of your participation).
  - Gold gained and gold lost.
  - Experience gained and experience lost.
  - Level gained or level lost.
  - Alignment shifts.

Users may add their own custom entries by using the command `BlackMUDlet.GUI.EventLog.echo("log message")` to track other events. It is currently not possible to query the log or perform statistics on the log entries.



## Communication

The communication window duplicates the various channels for communication within the game and presents them in a tabbed container for easy filtering.

<p align="center">
  <img src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/communication.png">
</p>

The various forms of communication are filtered into categories based on the communication medium and whether or not the message was private to the character or not. The "All" tab will contain messages from all communication channels, with each channel having a distinct color and the character's own messages being visually distinct.

Because the communication window will capture _all_ communication, including NPCs, you may wish to "gag" certain repetitive messages from appearing:

  - `ui gag <text>` will gag (or un-gag) messages containing the specified text.
  - `ui gaglist` will display the current gag list.
  - `ui gaglist clear` will clear the gag list

These setting should persist across profile restarts.

The communication panel also serves an additional important role. Both the status bar and the world info panels are anchored to the communication panel and automatically resize themselves based on the size and position of the communication panel. To resize the horizontal or vertical dividers within the UI, you must do so by resizing the communication panel.



# BlackMUDlet Mapper

Mudlet comes with built-in mapping utilities, but relies on a user script to connect game data to the map. The default "generic_mapper" script that comes with Mudlet is not sufficient to map BlackMUD out of the box. BlackMUDlet Mapper replaces the "generic_mapper" with a purpose-built mapping script that should all players to map the world without any additional scripting. 

If no map is present when a profile is loaded, the Mapper will attempt to load a default starting map, and the player's movement within the mapped area will be tracked automatically. Note that in-game factors, such as a lack of light, closed doors, physical ailments, or other forces may influence the behavior of the Mapper.

<p align="center">
  <img width=600 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/mapper.png">
</p>

The Mapper uses GMCP room data to track your position in game and to display it on a map when possible. When map creation is enabled, the Mapper will attempt to link any new room you visit into your existing map based on the provided exit data. For example, if you enter a new room that has a south exit to a known room, the Mapper will attempt to place the new room to the north of the known room, if possible.

Not all exits and rooms in the world fit nicely on a map, and you may need to manually adjust things as you expand your view of the world. You may also wish to manually move rooms to and from different "areas" within your map. You can interact with the map in a variety of ways using the mouse and right click menus. Just be careful not to double click on rooms unintentionally.

At the time of writing, special exits (e.g., `enter building`) are not supported by the Mapper.


## Using the Mapper

The BlackMUDlet Mapper is controlled via a set of four options, one of which controls overall mapping behavior, and three of which dictate how new rooms are placed into an existing map. These options may be controlled by clicking on the buttons underneath the map, or via the command line.

  - **Map Mode**: This is the primary setting that turns mapping on and off. Because there are no facilities to undo changes to a map, it is expected that enabling map creation will be an intentional act by the player to explore and document an area. In most circumstances, and especially when in well-travelled locations, a player is likely to prefer that the Mapper simply track their movement within the world.
    - `map mapmode off` - Turn mapping off entirely. Incoming room data will be ignored and movement will not be tracked on the map.
    - `map mapmode follow` - Your position on the will be tracked across known areas, but no changes to the map will be made. This is intended to be a safe setting when not actively mapping a new area. You may still manually edit your maps via the Mudlet UI.
    - `map mapmode update` - The mapper will update the information for any room you enter, but will not place new rooms into the map. This is useful to remap known rooms if something changes, such as the discovery of a hidden door or if the game data itself changes.
    - `map mapmode create` - The mapper will attempt to place any new rooms into the existing map where such a connection is possible. The placement of new rooms is configurable by the other Mapper options.

  - **Room Creation Mode**: Not all areas of the world are built to the same scale, which means that gaps and overlapping rooms are inevitable. This option controls how the Mapper will respond when the logical place for a room is already occupied by a different room.
    - `map createmode skip` - If a room cannot cannot be placed in the expected spot, then skip placing the room. This may interrupt the mapping process until you re-enter a room that exists on the map.
    - `map createmode warn` - The same behavior as `skip`, but will echo a warning to the screen for visibility.
    - `map createmode stretch` - Will forcibly move ***all*** rooms (on all levels) in the map as needed to make space for the new room. This mimics the behavior of the "generic_mapper" script. On small maps, such as a standalone city map, this may be a helpful feature. On large maps, this may quickly shift hundreds of rooms out of their correct positions. It is recommended to enable this with caution and to move slowly while active.
    - `map createmode overlap` - Places the room on top of the existing room. This setting is not recommended primarily due to the fact that Mudlet's built-in UI makes dealing with multiple stacked rooms difficult.

  - **Exit Mode**: Regular directional exits are depicted on the map via lines or arrows. In large maps, it can be difficult to see unmapped exit stubs, so the Mapper supports the creation of highlighted placeholder rooms, which represent known rooms that the player has not yet mapped. These provide a visual hint of where further exploration may be done. 
    - `map exitmode stubs` - The mapper will create exit "stubs" for each unexplored exit.
    - `map exitmode rooms` - The mapper will create and place a highlighted placeholder room at each exit.

  - **Area Placement**: While Mudlet only supports a single "map", a map may contain many "areas". Much like there is one game "world" with many "zones". The mapper can use area information provided by the game to automatically place newly created or updated rooms into the game-defined area.
    - `map areamode auto` - Automatically create and place rooms in the game-defined area. Note that this may not match a player's colloquial view of the game world. Furthermore, such game-defined classification may change as time goes.
    - `map areamode keep` - Always place new rooms in the current area. Rooms can be manually moved between areas via the right click menu in the Mudlet UI.


## Starting the Mapper from an Unmapped Room

The Mapper is only capable of expanding the map from a known mapped location. If you wish to begin mapping from a room that is not currently in your map, then you will need to manually add this room to your map to get started. We can use the Mudlet UI to create and place a new room in our desired location, and then tell the Mapper to get started from this newly mapped room.

  1. Right click on a blank area of the map and switch to editing mode, if needed.
    - In editing mode the right click context menu has several options for editing your map.
    - You can hold down the `alt` key to grab and drag the map with the mouse.
  1. Ensure no rooms are currently selected.
  1. Right click on a blank spot where you would like to start mapping and select "Create new room here".
  1. Right click new room and choose "BlackMUDlet: Populate with current room"
    - This will populate the selected room with the current room data.
  1. Your newly placed room should now be populated and synced with your current location.
  1. Start exploring (make sure Map Mode is set to create new rooms).

When mapping a new area, it may be desirable to create this map in a new dedicated area of your map. See the Map Utils section for advice on creating a new area in your map.


### A Walkthrough

The following guide quickly shows the process of creating a new map for the Cavalier's Guild, an area behind a special exit. Upon typing `enter castle` the mapper may not be able to deduce where the new room should be placed. The guild hall is a different scale than its surrounding area and is best placed in a separate dedicated map. The process described here can be used to start mapping from any currently unmapped room.

#### Step 1: Create the new area
<p align="center">
  <img width=600 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/mapper-addarea1.png">
</p>

Use the provided alias `map addarea` to create the desired area if it does not exist.

#### Step 2: Switch mapper to the new area
<p align="center">
  <img width=600 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/mapper-addarea2.png">
</p>

Switch the map view to your newly created area using the pulldown menu.

#### Step 3: Create a new empty room

<p align="center">
  <img width=600 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/mapper-addarea3.png">
</p>

Ensure that no rooms are currently selected. Right click on a blank area of the map and right click, enter edit mode if necessary. From the context menu, select "Create new room here".

#### Step 4: Populate the new room

<p align="center">
  <img width=600 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/mapper-addarea4.png">
</p>

Make sure you are standing in the desired room, ensure that mapping is turned on, then right click on your newly placed room and select "Populate with current room". You will probably want area mode set to keep your newly placed room in the current area.

#### Step 5: Start exploring

<p align="center">
  <img width=600 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/mapper-addarea5.png">
</p>

Your new room should be updated to match your surroundings and you're ready to keep exploring. Once you have your bearings, you can always use the map UI itself to reposition and move rooms to a new area, or to edit things like room color, symbols, doors, etc.



## Map Utils

The BlackMUDlet Mapper provides some additional utilities for interacting with your maps.

  - **Map Management**: While the Mapper will automate the creation and placement of rooms, it is likely that players will need to create their own areas  to help organize their maps. Different area maps can be accessed via the pulldown menu under the map display.
    - `map addarea areaname` - Adds a new area with the specified name.
    - `map removearea areaname` Removes the specified area, if empty.
    - `map force removearea areaname` Remove the specified area, even if non-empty. This cannot be undone.

  - **Map Information**: Several commands be used to view information about your map.
    - `map areas` -  List the current areas in the map. Click on an area name to see the rooms in that area.
    - `map rooms areaname` - List all rooms in the specified area.
    - `map find name` - List all mapped room names containing the target name.
    - `map path room#` - Compute a speedwalk path from current room to the specified room. Note that this path may not be intuitive, but should be a shortest path (ignoring movement cost).
    - `map path start# end#` - Compute a speedwalk path between the two specified rooms.

  - **Navigation**
    <img align=right src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/mapper-speedwalk.png">
    - Mapper Speedwalk - If you double click on a room in your map, the Mapper will attempt to walk you to the selected room, halting if anything unexpected occurs, such as a loss of vision. You may need to manually open doors. The speedwalk can be aborted by entering an off-path room, or by sitting/resting and double clicking on the current room. Progress on a Mapper speedwalk is depicted via a highlighted path. This path will be the same one returned by `map path room#`.

    - `map goto room#` - Will initiate a Mapper speedwalk to the specified room. This is identical to double clicking the room on the map.

    - Manual Speedwalk - Two aliases are defined to allow 'traditional" speedwalks that do not rely on the Mapper in any way. 
      - `.path`: Force speedwalk the given path (e.g. `.3n8w`).
      - `~path`: Force speedwalk the given path in reverse (e.g. `~3n8w` will do `.8e3s`).

# Other Features

In addition to the core UI and Mapper modules, BlackMUDlet is preconfigured with a small number of additional utilities.


## Numpad Navigation

BlackMUDlet defines keybindings for the numpad on a full size keyboard. When NumLock is active, the NumPad may be used to automatically send direction commands to the MUD. BlackMUD does not support diagonal movement, but the corner keys will, e.g., send `north` `east` as two commands. The `-` and `+` can be used for vertical movement.


## Package management

BlackMUDlet will check for updates each time you enter the game. You may be prompted to install an update when one is available. An Update tab should appear, or you will be prompted to type `ui update` to install such an update. 

BlackMUDlet makes every attempt to be self-contained. All variables should be defined within the BlackMUDlet table, and every effort has been made to ensure the package can be uninstalled gracefully. If you wish to extend or alter the functionality of BlackMUDlet, you may wish to do so outside of the BlackMUDlet folders within Mudlet, as these may be replaced during updates.


# GMCP

No formal documentation on the GMCP data format used by BlackMUD currently exists. The GMCP tab within the UI allows the current GMCP data to be inspected. Most of the data is self-explanatory and can be accessed via scripts, triggers, aliases, etc. within Mudlet directly. For example:

~~~
lua echo("My name is " .. gmcp.Char.Base.name .. "!")
~~~

will echo "My name is _yourname_!" to the main console.

Questions or suggestions on the GMCP data can be made on the BlackMUD Discord.


# Contributing

BlackMUDlet was developed inside the Mudlet client as a native Mudlet module/package. The repository can be cloned inside a clean Mudlet profile directory (e.g. "BlackMUDlet Dev") with the "allow server to install script packages" option disabled. Once cloned, _BlackMUDlet.mpackage_ should be installed _as a module_ within the profile. When installed as a module, Mudlet will automatically write script changes for BlackMUDlet back into the BlackMUDlet.mpackage archive when the profile closes. This repository contains both the standalone mpackage and the extracted contents of this archive so that diffs can be reviewed. It is intended that both the .mpackage archive and the extracted contents should always be in sync within the repository.

Alternatively, changes can be requested and negotiated on the BlackMUD Discord server. 



# Acknowledgements

BlackMUDlet makes use of the [Embedded Multi Console Object (EMCO)](https://github.com/demonnic/EMCO), a part of [MDK](https://github.com/demonnic/MDK), by [Damian Monogue / demonnic](https://github.com/demonnic).

BlackMUDlet was developed with the support and input of the admins, immortals, and players of BlackMUD.
