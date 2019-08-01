Hull3 let's you to register scripts to different events in the mission. The script will be called when the event happens with specific arguments related to the event.

To register a script to an event, simply add a config with the event's name and set it's value to the script file's path. Example: 

```c++
class Hull3 {
    ...
    class Events {
        hull3_initialized = "path/to/hull3_initialized.sqf";
        mission_jip_sending = "path/to/mission_jip_sending.sqf";
        mission_jip_received = "path/to/mission_jip_received.sqf";
    };
};
```

Note that event's are executed in a non-sheduled enviroment, so if you want to use for example the `sleep`, `waitUntil` commands, you have to create a sheduled enviroment with the `spawn` command for them to work.

## Events

#### `hull3_initialized `
* **Arguments:** None
* **Locality:** server, client

Called in the mission pre-initialization phase (before `init.sqf`), when all Hull3 function are compiled and all init function were called. Note that this does not mean that everything is initialized properly, just that Hull3 functions are ready to be used.


#### `player_initialized`
* **Arguments:** `_player` - The player object
* **Locality:** client

Called when the player object is initialized and can be used.


#### `player_respawned`
* **Arguments:** Check [respawn](https://community.bistudio.com/wiki/Arma_3_Respawn) for arguments.
* **Locality:** client

Called when the player respawns.


#### `marker_group_created`
* **Arguments:** None
* **Locality:** client

Called when all group and fireteam member markers are created.


#### `acre_initialized`
* **Arguments:** None
* **Locality:** client

Called when Hull3 done ACRE initialization, setting the base frequences of radios. This is not the same as the ACRE addon initialization.


#### `gear_assigned`
* **Arguments:** `_object` - The unit/vehicle object that had its gear assigned
* **Locality:** server, client

Called when gear was assigned (doesn't include radios for players, only AI) to a unit/vehicle. Note that this is called only on the machine that the object is local to. If gear is assigned from an object's init field, the object will be local to the server at the time of assignment. The assigned gear class can be accessed by `_object getVariable "hull3_gear_class"`.


#### `gear_radio_assigned`
* **Arguments:** `_unit` - The _unit object that had its radios assigned
* **Locality:** client

Called when radios are assigned to a player.


#### `acre_channels_set`
* **Arguments:** `_unit` - The _unit object that had its radio channels set
* **Locality:** client

Called when radio channels are set for the player's radios.


#### `mission_safetytimer_ended`
* **Arguments:** None
* **Locality:** server, client

Called when safety timer is disabled.


#### `mission_jip_sending`
* **Arguments:** `_player` - The remote player object that the JIP data will be sent to
* **Locality:** server (dedicated environment only)

Called when JIP data is being sent from the server to a player. The return value of the script will also be sent to the player and can be processed by the `mission_jip_received` event.


#### `mission_jip_received`
* **Arguments:** `_arguments` - The return value of `mission_jip_sending` event script
* **Locality:** client (dedicated environment only)

Called when JIP data is received from the server. Can be used with the `mission_jip_sending` event script to process and syncronize data recevied from the server.
