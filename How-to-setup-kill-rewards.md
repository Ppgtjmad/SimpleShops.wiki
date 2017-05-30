<i>Has to be enabled in HG_Config.h first (see enableKillReward).</i>

Note: If you use AIs in your mission, make sure to add the required line in the file where you spawn AIs (<b>only usable server side</b>)<br/>

```
// For units, _unit is the AI unit
[_unit] call HG_fnc_aiUnitSetup;
```