Download ZIP folder, make a folder called HG.VR, move all files from downloaded folder to HG.VR<br/>
Put HG.VR in your mission folder (the one tied to your profile)<br/>
Go in game, select <b>Virtual Reality</b> world and load the mission

<b>How to use it in your custom mission</b>

Copy <b>HG</b> folder to your mission root directory<br/>
Copy <b>stringtable.xml</b> (or merge with yours)<br/>
Copy <b>initPlayerLocal.sqf</b> (or merge with yours)<br/>
Copy <b>initPlayerServer.sqf</b> (or merge with yours)<br/>
Copy <b>initServer.sqf</b> (or merge with yours)<br/>

Open your <b>description.ext</b> & add this at the end:

```
#include "HG\UI\HG_DialogsMaster.h"

class RscTitles
{
    #include "HG\UI\Dialogs\HG_HUD.h"
};

class CfgClient
{
    #include "HG\Config\HG_Config.h"
};

class CfgSounds
{
    #include "HG\Sounds\HG_Sounds.h"
};

class CfgFunctions 
{
    #include "HG\Functions\HG_Functions.h"
};
```

Note: If your already have a description.ext just copy the relevant parts