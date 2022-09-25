### Set player rank

_unit refers to the unit you want the rank to be set  
"COLONEL" refers to the rank you want to set

Case #1 - The function is used locally (e.g using addAction in init box on editor placed vehicle)
```
[_unit,"COLONEL"] call HG_fnc_setRank;
```

Case #2 - Remote execution
```
["COLONEL"] remoteExecCall ["HG_fnc_setRank",_unit,false];
```

### Set vehicle ownership

If you have a system in your mission that allows players to find vehicles on map and claim ownership, you can use this function:

Case #1 - Local execution
```
this addAction["Claim this vehicle",{[(_this select 0)] call HG_fnc_setOwner},"",0,false,false,"",'(alive player) && !dialog && player distance _target < 3'];
```

Case #2 - Remote execution   
_vehicle refers to the vehicle you want to give ownership of to _unit  
_unit refers to the new vehicle owner
```
[_vehicle,_unit] remoteExecCall ["HG_fnc_setOwner",_unit,false];
```

Case #3 - addAction remotely executed, available to everyone (useful for dynamically spawned vehicles during mission)  
_vehicle is the dynamically spawned vehicle in your script
```
[_vehicle,["Claim this vehicle",{[(_this select 0)] call HG_fnc_setOwner},"",0,false,false,"",'(alive player) && !dialog && player distance _target < 3']] remoteExec ["addAction",-2,true];
```

### Add or sub cash

Case #1 - Local execution
```
[500,0] call HG_fnc_addOrSubCash; // Add 500 to cash
[500,1] call HG_fnc_addOrSubCash; // Sub 500 from cash
[500,0,1] call HG_fnc_addOrSubCash; // Add 500 to bank
[500,1,1] call HG_fnc_addOrSubCash; // Sub 500 from bank
```

Case #2 - Remote execution (_unit refers to a player)
```
[500,0] remoteExecCall ["HG_fnc_addOrSubCash",_unit,false]; // Add 500 to cash
[500,1] remoteExecCall ["HG_fnc_addOrSubCash",_unit,false]; // Sub 500 from cash
[500,0,1] remoteExecCall ["HG_fnc_addOrSubCash",_unit,false]; // Add 500 to bank
[500,1,1] remoteExecCall ["HG_fnc_addOrSubCash",_unit,false]; // Sub 500 from bank
```

### Add or sub XP

Has to be enabled in config first see <b>enableXP</b>, same syntax as shown above:

Case #1 - Local execution
```
[500,0] call HG_fnc_addOrSubXP; // Add 500
[500,1] call HG_fnc_addOrSubXP; // Sub 500
```

Case #2 - Remote execution (_unit refers to a player)
```
[500,0] remoteExecCall ["HG_fnc_addOrSubXP",_unit,false]; // Add 500
[500,1] remoteExecCall ["HG_fnc_addOrSubXP",_unit,false]; // Sub 500
```

### Add or sub kills count

Has to be enabled in config first see <b>enableKillCount</b>

Case #1 - Local execution
```
[0,10] call HG_fnc_addOrSubKills; // Add 10 kill count
[1,10] call HG_fnc_addOrSubKills; // Sub 10 kill count
```

Case #2 - Remote execution (_unit refers to a player)
```
[0,10] remoteExecCall ["HG_fnc_addOrSubKills",_unit,false]; // Add 10 kill count
[1,10] remoteExecCall ["HG_fnc_addOrSubKills",_unit,false]; // Sub 10 kill count
```

### Check if player has enough money

Returns:  
true - Player has enough  
false - Player doesn't have enough

```
_has500Cash = [500] call HG_fnc_hasEnoughMoney; // Returns true if HG_Cash variable >= 500 else false
_has500InBank = [500,1] call HG_fnc_hasEnoughMoney; // Returns true if HG_Bank variable >= 500 else false
```

### Return currency as text

<i>See function header for more infos (HG\Functions\Client\Generic\fn_currencyToText.sqf file)</i>

```
_500Dollars = [500,true] call HG_fnc_currencyToText; // Returns $500
```

### Check if passed value is numeric
 
Returns:  
true - Passed value is a number  
false - Passer value is not a number

```
_isNumber = [500] call HG_fnc_isNumeric; // Returns true
_isNumber = ["Banana"] call HG_fnc_isNumeric; // Returns false
```

### Return classname config

Useful for when you want to retrieve an item/vehicle/etc display name

```
_item = "arifle_MXC_F";
_config = [_item] call HG_fnc_getConfig; // Returns "CfgWeapons"
_name = getText(configFile >> _config >> _item >> "displayName"); // Returns "MXC 6.5 mm"
```

### Drop physical money at unit's position

Drops physical money inventory item on the ground

```
// I want 50 000 worth of bank notes
[50000,player] call HG_fnc_moneyItem
```