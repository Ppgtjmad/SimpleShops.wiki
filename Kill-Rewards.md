<i>Has to be enabled in HG_Config.h first (see enableKillReward).</i>

# Important
If you use AIs in your mission, make sure to add the required line in the file where you spawn AIs and/or in editor placed unit init

## Ways to call it

### In script
```
// _unit is the AI unit, variable name can be anything...
[_unit] call HG_fnc_aiUnitSetup;
```

### In editor unit init box
```
[this] call HG_fnc_aiUnitSetup;
```