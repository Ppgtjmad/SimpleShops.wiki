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

Note#1: If your already have a description.ext just copy the relevant parts<br/>
Note#2: Since v2.2, database support has been added that requires further configuration, see <a href="https://github.com/Ppgtjmad/SimpleShops/wiki/Database">Database Wiki</a>