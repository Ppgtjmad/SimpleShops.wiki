There are 4 variables you can check while in game (using the [getVariable](https://community.bistudio.com/wiki/getVariable) command):

### HG_XP
Holds player's XP<br>
Target: Player object<br>
Type: ARRAY<br>
Value: ["X",Y] where "X" is the rank & Y is the XP amount<br>
`_unit getVariable "HG_XP";`

### HG_Cash
Holds player's cash amount<br>
Target: Player object<br>
Type: INTEGER<br>
Value: X where X is the unit cash amount<br>
`_unitCash = _unit getVariable "HG_Cash";`

### HG_Bank
Holds player's bank amount<br>
Target: Player object<br>
Type: INTEGER<br>
Value: X where X is the unit bank amount<br>
Example:<br>
`_unitBank = _unit getVariable "HG_Bank";`

### HG_Kills
Holds player's kills count<br>
Target: Player object<br>
Type: INTEGER<br>
Value: X where X is the unit kills count<br>
`_unitKills = _unit getVariable "HG_Kills";`
