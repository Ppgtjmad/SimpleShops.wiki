There are 4 variables you can check while in game (using the [getVariable](https://community.bistudio.com/wiki/getVariable) command):

### HG_XP
Holds player's XP

**Target**<br>
Player object<br>
**Type**<br>
ARRAY<br>
**Value**<br>
["X",Y] where "X" is the rank & Y is the XP amount<br>
**Example**<br>
`_unit getVariable "HG_XP";`

---

### HG_Cash
Holds player's cash amount

**Target**<br> 
Player object<br>
**Type**<br>
INTEGER<br>
**Value**<br>
X where X is the unit cash amount<br>
**Example**<br>
`_unitCash = _unit getVariable "HG_Cash";`

---

### HG_Bank
Holds player's bank amount

**Target**<br>
Player object<br>
**Type**<br>
INTEGER<br>
**Value**<br>
X where X is the unit bank amount<br>
**Example**<br>
`_unitBank = _unit getVariable "HG_Bank";`

---

### HG_Kills
Holds player's kills count

**Target**<br>
Player object<br>
**Type**<br>
INTEGER<br>
**Value**<br>
X where X is the unit kills count<br>
**Example**<br>
`_unitKills = _unit getVariable "HG_Kills";`
