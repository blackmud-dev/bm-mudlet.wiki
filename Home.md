# BlackMUDlet

BlackMUDlet is a [BlackMUD](www.blackmud.com) client package for the [Mudlet](https://www.mudlet.org/) MUD client.

BlackMUDlet consists of two primary components:

1. BlackMUDlet UI: A User Interface for displaying game-related information on a series of informational panels.
1. BlackMUDlet Mapper: A mapping script to enable mapping using Mudlet's built-in mapping tools.

Several methods for interacting with the UI, game, and map data are also included within the package.

BlackMUDlet is powered by the Generic MUD Communication Protocol (GMCP), a JSON-based message format containing information sent directly from BlackMUD to the client outside of the usual game connection. This enables a reliable stream of game-related information without any complicated parsing of MUD output. The goal of BlackMUDlet is to integrate this stream of information into the Mudlet client via a basic UI such that any Mudlet user can benefit from it. BlackMUDlet explicitly avoids using this information to automate player actions.


## New to Mudlet?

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
     - Options -> Preferences -> General > Miscellaneous

  - Mudlet uses Lua for native scripting and *regular expressions* (regex) to pattern match triggers and aliases. Regex are incredibly powerful, but have a steeper learning curve than the patterns used by many other MUD clients.
    - [www.regex101.com](www.regex101.com) is a useful tool for developing and testing regex patterns.

Mudlet itself is feature-rich and extremely customizable. The [Mudlet Wiki](https://wiki.mudlet.org/) is comprehensive, and players can seek support on Discord for additional support.


## BlackMUDlet UI

The BlackMUDlet UI organizes and displays game-related information in a more persistent manner than the main console. All of the displayed information is generally available through the use of in-game commands such as `score`, `level`, `attribute`, `time`, `group`, etc., but is updated automatically without actually typing these commands.

The UI is made up of a series of UI panels, all but one of which are anchored to the main Mudlet window by default.

<p align="center">
  <img width=1000 src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/blackmudlet.png">
</p>

The vertical and horizontal dividers may be adjusted with the mouse. Currently, all panels are organized around the "Communication" panel, and so **the Communication panel is the only panel that can be resized directly**. 


### Status Bar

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


### Character Info

The character info window summarizes information about the currently connected character. It defaults to a floating window and contains four panels depicting a different category of information. Each of these panels can be collapsed to better accommodate different screen sizes and preferences, and the window itself may be arbitrarily resized, minimized, or dismissed entirely.

#### Attributes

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

#### Spells & Conditions

<img align=right src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/charinfo-spells.png">

The spells & conditions panel displays spells and conditions that affect the current character. Each spell is annotated with the number of in-game hours the spell well persist for. Additionally, the panel is capable of tracking a series of "watched" spells. Any spell on the watchlist will appear green when affecting the character, and be displayed under a heading "Missing:' in yellow when not affecting the character. Spells that are close to fading will be displayed in yellow, and some debuffs may appear in red. 

  - The sanctuary spell is included on the watchlist by default, and colored red when missing.
  - Clicking on an affecting spell will toggle its watchlist status.
  - Clicking on a missing spell will attempt to cast it on oneself.
  - Spells may be manually added and removed via the command `ui spellwatch spellname`.

#### Group

<img align=left src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/charinfo-group.png">

The group panel displays the current group the character belongs to, including any charms currently under the character's control. Each group member has their current HP and MV percentages displayed, and these percentages are colored based on their values. Charms will appear below regular group members, and names will be truncated to 10 characters in order to preserve space.

The group panel also enables an action to be associated with a mouse click. Each player's name is a clickable link that will execute a custom command when clicked. The default action is `glance groupmember`, but may be set to a custom command via `ui groupaction command`. For example:

  - `ui groupaction rescue` will cause the command `rescue groupmember` to be sent on click.
  - `ui groupaction cast 'heal'` will cause the command `cast 'heal' groupmember'` to be sent on click.


#### Combat

<img align=right src="https://raw.githubusercontent.com/blackmud-dev/bm-mudlet/main/screenshot/charinfo-combat.png">

The combat panel summarizes the current combat actions that the player is taking part in. Health bars for up to 8 targets will be displayed. Note that some visible combat actions may not be reflected, as not all data is reliably communicated to the UI. In general, the following information is depicted:

- Up to 8 targets currently attacking or being attacked by the character.
- Current health of each target.
- Current combat target is denoted with a crossed swords icon.
- Your target's current target (if another group member).
- You may click on a given health guage to send the command `kill x.target` where `x.target` _should_ represent the chosen target.


### Game/World Info

The game info / world info panel occupies the top right corner of the UI and contains a series of tabs for various bits of information about the game/world. At install, this panel should default to the UI Help panel, which provides a brief overview of the commands one can use to interact with the UI.

  - **Mapper** - Displays the current map. See the Mapper section below for more details.
  - **World Map** - Displays a graphical world map. Mudlet does not provide utilities for scaling or interacting with the image, so this tab is of limited utility at the moment.
  - **Event Log**: Keeps a timestamped history of potentially useful information.
  - **UI Help**: Persistent display for the output of the `ui help` command.
  - **GMCP**: Displays the current GMCP data provided by the game. This is the raw data that powers the UI.

#### Event Log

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

Users may add their own custom entries by using the command `BlackMUDlet.GUI.EventLog.echo(\"log message\")` to track other events. It is currently not possible to query the log or perform statistics on the log entries.



### Communication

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

The communication also serves an additional important role. Both the status bar and the world info panels are anchored to the communication panel and automatically resize themselves based on the size and position of the communication panel. To resize the horizontal or vertical dividers within the UI, you must do so by resizing the communication panel.



## BlackMUDlet Mapper

The Mapper uses GMCP room data to track your position in game and to display it on a map when possible. When map creation is enabled, the Mapper will attempt to link any new room you visit into your existing map based on the provided exit data. For example, if you enter a new room that has a south exit to a known room, the Mapper will attempt to place the new room to the north of the known room, if possible. Not all exits in the world fit nicely on a map, and you may need to manually adjust things as you expand your view of the world.

### Using the Mapper

### Map Utils





## Other Features

### 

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