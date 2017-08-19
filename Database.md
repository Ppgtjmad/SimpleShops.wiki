Since v2.2 extDB3 support has been added and is available to advanced users, requirements are:
- SQL knowledge
- extDB3 knowledge, setup & ready (including async function for database calls)

_**If you don't have these, don't mind reading the following.**_

Required steps:

* First, open Database\HG_SimpleShops.sql and replace **insert_existing_database_name_here** with your database name (the one used in your **extdb3-conf.ini**)
* Run the said file against your database
* If you use prepared statements, make sure to merge extDB3\\@extDB3\sql_custom\custom.ini with yours or use mine if you don't have one already
* To enable it open **HG_Config.h** find (l.81)

```
/* SAVING */
savingMethod = "";
savingProtocol = "";
```

**savingMethod** has to be set to **"extDB"**  
**savingProtocol** has to be either **"SQL"** or **"SQL_CUSTOM"** depends on the protocol extDB3 is set to (if you put the wrong protocol you will get errors)

* List of files where you have to add the async function calls (query types in bold):

HG\Setup\fn_playerServerInitialization.sqf (l.81/92/102) **SELECT / SELECT / INSERT**  
HG\Functions\Server\fn_activeReset.sqf (l.38) **UPDATE**  
HG\Functions\Server\fn_clientToServer.sqf (l.39) **UPDATE**  
HG\Functions\Server\fn_deleteVehicle.sqf (l.32) **DELETE**  
HG\Functions\Server\fn_disconnect.sqf (l.43) **UPDATE**  
HG\Functions\Server\fn_getGear.sqf (l.162) **UPDATE**  
HG\Functions\Server\fn_getInventory.sqf (l.25) **UPDATE**  
HG\Functions\Server\fn_requestGarage.sqf (l.19) **SELECT**  
HG\Functions\Server\fn_resetGarages.sqf (l.34) **DELETE**  
HG\Functions\Server\fn_setInventory.sqf (l.22) **SELECT**  
HG\Functions\Server\fn_spawnVehicle.sqf (l.38) **INSERT / UPDATE**  
HG\Functions\Server\fn_storeVehicleServer.sqf (l.49) **INSERT / UPDATE**  

