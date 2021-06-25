## Welcome to the minecraft-redis wiki!
This project contains plugins for several "minecraft:java edition" platforms.
The goal purpose is to have your server network connected by a redis server, enabling easy auto discovery of newly started servers and other cool things.

### Current state
The part that is coupled with the redis database, is implemented for the most part.
The plugin for velocity has an implementation, but was never compiled or tested, because there is no backend server plugin.

## Features
### Server groups
Servers organize in groups. 
Every server has one main group and may have any number of "secondary" groups.
Groups have rules that define groups and servers players get connected to, when joining a group or being kicked from a server.

#### Example:
There is a group named "lobby" and another called "random".
You got two servers, "lobby1" and "lobby2".
Those servers set their main group to "lobby" and add "random" as secondary group.

The "lobby" group sets its rule for joining players as "LEAST". 
That means, when joining this group, a player gets connected to the server with the least players on it. 
The rule for kicking set to "NONE" means a kicked player shall be kicked from the network.

The "random" group sets its join rule to "RANDOM".
Therefore, a player gets connected to a random server.
As "random" is never used as main group, it does not need a kick rule.

A player joining the network gets automatically connected to the "lobby" group.
"lobby" sends it to the least busy server available in this group.
When a player opens a server menu and clicks to join the "random" group, 
it gets randomly connected to one of the servers even if that server has more players connected than the others.

When a player gets kicked from "lobby1" or "lobby2" the kick rule of the main group decides, what happens.
In our case the player gets disconnected from hte network.