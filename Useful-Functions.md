<b>How to set player rank</b>

```
/*
    _unit refers to the unit you want the rank to be set
    "COLONEL" refers to the rank you want to set
*/
[_unit,"COLONEL"] call HG_fnc_setRank
```

<b>How to set vehicle ownership</b>

If you have a system in your mission that allows players to find vehicles on map and claim ownership, you can use this function:

```
/*
    _vehicle refers to the actual vehicle you want to claim
    _unit refers to the new vehicle owner
*/
[_vehicle,_unit] call HG_fnc_setOwner
```

