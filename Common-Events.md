## Introduction
> Common Events are very similar to map events in most ways. The key difference being that they are not linked to any specific map so they are triggered differently than Map Events.

To access the `Common Event Editor`, click the `Game Editors` tab in the main window.

<img width="332" height="373" alt="image" src="https://github.com/user-attachments/assets/9ff9d05b-28bf-4be7-b046-15b6f2e6d971" />

Once you open it, you will be met with the main `Common Event Editor` window.

<img width="380" height="669" alt="image" src="https://github.com/user-attachments/assets/42ab6265-8a1e-491c-961e-a6a6df9e5f99" />

Along the top, you have the following buttons:
* New: Creates a new common event. When Clicking New, you will generate an event named `New Event`.
* Delete: Deletes the currently selected event.
* Order Alphabetically: Sorts your events alphabetically.
* Copy Event: Copies the currently selected event.
* Paste Event: Pastes an event previously copied.

## Overview
The `Common Event Editor` is mostly similar to the `Map Based Event Editor` except in the following ways.
* There is no Entity Options. Anything involvint an entity is not relevant to common events.
* Triggers are different. Since we’re not on a map, triggers are done by various game states.
* No Global Option. By nature, common events are always able to trigger or be called.

<img width="978" height="787" alt="image" src="https://github.com/user-attachments/assets/064e72d8-d6fd-45ac-84c6-a847f0f827f3" />

### Conditions
Here you can set the conditions it will spawn under. You will use this to create list(s) and if any of the conditions are true, the event can run/spawn.

<img width="335" height="62" alt="image" src="https://github.com/user-attachments/assets/90539b00-0d02-41fe-85e3-6fcb1b9d3d43" />

For a detailed breakdown on these conditions and how to use them, you can refer to the [Conditions List](https://docs.freemmorpgmaker.com/en-US/v0.8.0-beta.121/design/conditions/). These are similar to the [Event Commands](https://github.com/Sh4d0v/dbo3/wiki/Event-Commands) but the way they are selected/applied varies a bit.

### Trigger
This is what tells the event that it should be activated.

<img width="374" height="407" alt="image" src="https://github.com/user-attachments/assets/5fff0508-51f9-4782-8374-f4f9d96329e8" /> 

* `Login`: Will trigger for each player on login.
* `Level Up`: Will trigger on each player level up.
* `On Respawn`: Will trigger when a player respawns.
/command: Allows you to configure the event as a chat slash command and will have text entry to enter desired command.
* `Autorun`: Event is constantly running for every player. Considered resource intensive. `WARNING! THIS IS THE WORST OPTION YOU CAN DO! ONLY DO THIS IF YOU HAVE NO OTHER OPTION`
* `PVP Kill`: Will trigger when a player kills in PvP.
* `PVP Death`: Will trigger when a player dies in PvP.
* `Player Interact`: Will trigger when interacting with a player.
* `Equipment Changed`: Will trigger any time the player’s equipment has changed.
* `Player Variable Changed`: Will trigger when a player variable has changed and will have text entry to enter desired command.
* `Server Variable Changed`: Will trigger when a global variable has changed and will have text entry to enter desired command.
* `Guild Member Joined`: Will trigger when a guild member has joined a guild.
* `Guild Member Left`: Will trigger when a guild member has left the guild.
* `Guild Member Kicked`: Will trigger when a member has been kicked from the guild.
* `Guild Variable Changed`: Will trigger when a guild variable has changed and will have text entry to enter desired command.
* `Inventtory Changed`: Will trigger when a player’s inventory has changed.
* `Map Changed`: Will trigger when a player changes map.
* `User Variable Changed`: Will trigger when a user variable has changed and will have text entry to enter desired command.

### Commands
This is where all the magic for events happens and where you will tell your event what it actually does using [Event Commands](https://github.com/Sh4d0v/dbo3/wiki/Event-Commands).

<img width="469" height="513" alt="image" src="https://github.com/user-attachments/assets/60c78cf2-0a41-461a-9c9d-d189977c0ca8" />

* To add a command, `double click` anywhere you see a `@` symbol.
* If you `double click` a command that you already have placed, it will ask you to add a command and insert it in place, pushing the previous command down.

You will be presented with the Add Command window.

<img width="462" height="511" alt="image" src="https://github.com/user-attachments/assets/4c43d5bb-6c8a-4e62-b833-a72316b13507" />

These commands are detailed in the [Event Commands](https://github.com/Sh4d0v/dbo3/wiki/Event-Commands) section. Some if not most commands will create additional input sections (the `@`) allowing you to enter more commands.

<img width="450" height="150" alt="image" src="https://github.com/user-attachments/assets/ce2ba596-d765-4e46-9f2a-b238c54c626b" />

### Command Flow
It is worth noting how the commands flow through. When a command is triggered via it’s [Trigger](https://docs.freemmorpgmaker.com/en-US/v0.8.0-beta.121/events/common/#trigger) from above and assuming it meets all it’s [Conditions](https://docs.freemmorpgmaker.com/en-US/v0.8.0-beta.121/events/common/#conditions) above, it will start it’s commands from the top and work down. Commands that have multiple choices like the [Show Options](https://docs.freemmorpgmaker.com/en-US/v0.8.0-beta.121/events/eventcommands.md#show-options) or the [Conditional Branch](https://docs.freemmorpgmaker.com/en-US/v0.8.0-beta.121/events/eventcommand.md#conditional-branch) will have an indented @ and will execute when the option or condition is chosen, skipping any of the non-relevant ones before leaving the case and continuing down. An Event only ends when you reach the end of the command window or use an [Exit Event Process](https://docs.freemmorpgmaker.com/en-US/v0.8.0-beta.121/events/eventcommands.md#exit-event-process) command.