There are 3 variables you can check while in game:

```
/*
    _unit is a human player
*/
_unitXP = _unit getVariable "HG_XP"; // Returns ARRAY - ["X",Y] where "X" is the rank & Y is the XP amount
_unitCash = _unit getVariable "HG_Cash"; // Returns INTEGER - X where X is the unit cash amount
_unitBank = _unit getVariable "HG_Bank"; // Returns INTEGER - X where X is the unit bank amount
_unitKills = _unit getVariable "HG_Kills"; // Returns INTEGER - X where X is the unit kills count
```
