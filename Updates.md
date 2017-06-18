_v 1.0_<br/>
Initial Release

_v 1.1_<br/> 
Global - Localization support<br/>
Global - Custom shops support<br/>
Global - Redo parts of dialogs (some were complaining about dialogs being too small)<br/>
Global - Ability to whitelist shops by ranks (waiting for feedback, is it a good idea?), see respective shop config<br/>
Global - Support for different currency<br/>
Global - Better comments<br/>
Clothing Shop - Added slider to dialog to turn player left or right for better preview<br/>
Vehicles Shop - Support for multiple markers for vehicle spawning (the system will select first free spawn point)<br/>
Vehicles Shop - Vehicle preview is now spawned in the air, it is no longer needed to have it on a flat surface<br/>
Vehicles Shop - Ability to clear vehicle inventory when spawned or not, up to mission makers<br/>
Weapons Shop - Magazines / Items / Scopes support<br/>
Weapons Shop -  More weapon infos (instead of just the price...)
	
_v 1.2_<br/>
Global - Ability to choose what shop you want to display (better shop customization)<br/>
Global - Persistent cash (toggleable)<br/>
Global - Persistent vehicles (toggleable)<br/>
Global - Cash display in HUD  (toggleable)<br/>
Global - Ability to set start cash<br/>
Global - Ability to give money to other players<br/>
Vehicles Shop - Virtual garage<br/>
Vehicles Shop - Ability to lock/unlock owned vehicles
	
_v 1.3_<br/>
Global - Support for different currency<br/>
Weapons Shop - Altered fn_handleItems.sqf file, it does now handle items better

_v 1.4_<br/>
Garage - Dialog can be moved with mouse while holding top left icon<br/>
Weapons Shop - Dialog can be moved with mouse while holding top left icon<br/>
Global - Better currency support

_v 1.5_<br/>
Clothing Shop - Added total price text in top bar & added option to remove glasses/headgear/uniform/vest/backpack in dialog list<br/>
Global - Toggleable clothing crate<br/>
Global - Toggleable give money action<br/>

_v 1.6_<br/>
Global - Fixed rewards<br/>
Global - Added rating handling (players can't have negative rating anymore so they are not considered enemies)<br/>
Global - Fixed cash hints<br/>
Global - Removed hiding of units when in shop view (muzzle flashs were still visible)

_v 1.7_<br/>
Global - Player inventory saving (toggleable)<br/>
Global - Vehicles inventory saving (toggleable)<br/>
Global - Locked inventory when vehicle is locked (vehicle owner can still access it)<br/>
Global - Added sound for locking/unlocking vehicles<br/>
Global - Fixed AI script<br/>
Global - Fixed missing ; in fn_clientInitialization.sqf<br/>
Global - Changed addUniform to forceAddUniform

_v 1.8_<br/>
Global - XP (ranks) system (toggleable)<br/>
Global - Kill count in HUD (toggleable)<br/>
Global - Player tags (toggleable)<br/>
Global - Map markers showing teammates in real time (toggleable)

_v 1.9_<br/>
Global - Fixed XP not updating<br/>
Global - Fixed killed count addition & HUD killed count update<br/>
Global - Fixed player tags were laggin<br/>
Global - Fixed missing money icon error<br/>
Global - Fixed double addActions on vehicles<br/>
Global - Fixed locked up in vehicles<br/>
Global - Added Submarine type for vehicle spawn detection<br/>
Global - Added function to add or sub XP (HG_fnc_addOrSubXP)<br/>
Global - Added function to add or sub kills (HG_fnc_addOrSubKills)<br/>
Global - Added set rank function, set unit rank on the go (HG_fnc_setRank)<br/>
Global - Added set owner function, set vehicle ownership on the go (HG_fnc_setOwner)<br/>
Global - Added multiple ranks whitelist to shops (instead of only one rank for one shop)<br/>
Global - Added arrows to set number of items to buy in weapons shop, you can now buy 1,2,3,4... magazines in one click<br/>
Global - Altered fn_handleItems to reflect the above change<br/>
Global - Changed the HG_XP variable type<br/>
<b>Note #1 You will have to run this in editor before trying to join any server (you will lose your old XP & rank)</b>
```
profileNamespace setVariable ["HG_XP",["PRIVATE",0]]; 
saveProfileNamespace
```

_**v 2.0 (milestone)**_<br/>
Global - Added admin menu dialog for easier management (give money, xp etc... remotely), default key is Left Windows (219) see adminKey in config<br/>
Global - Added admins array in main config (HG_Config.h) that goes along with the above addition<br/>
Global - Fixed AI teamkill penalty<br/>
Global - Fixed money not working in editor & dedicated environments<br/>
Global - Fixed money & gear "hacking"

_v 2.1_<br/>
Global - Fixed saved rank not setting up properly<br/> 
Global - Changed config layout<br/> 
Global - Fixed name tags appearing on NPC<br/> 
Global - Added Truck/Ship/Submarine vehicle types<br/> 
Global - Added head mounted displays & binoculars saving<br/> 
Global - Added vehicle inventory saving when closing inventory<br/> 
Global - Added option to disable vehicles storing automatically when player disconnects (see HG_Config.h > storeVehiclesOnDisconnect)<br/> 
Global - Fixed vehicles disappearing from garage when server crashes or restarts<br/> 
Global - Added option to reset players garages when server starts (see HG_Config.h > resetGaragesOnServerStart)<br/> 
Global - Fixed HUD not updating when connecting for the first time<br/> 
Global - Added config for garages where you can set individual garages and what vehicle types you can store & also setup spawn points & store point (see HG_GaragesCfg.h) see <a href="https://github.com/Ppgtjmad/SimpleShops/wiki/Usage">Usage</a> <i>Virtual Garage</i> part<br/> 
<b>Note #1 Your old garages and store points won't work after the update due to system changes</b><br/>
<b>Note #2 Make sure to reset both client & server profile vars -> username.vars.Arma3Profile (you will lose all your saved stuff)</b>

_v 2.2_<br/>
Global - Separation of client & server functions in their respective folders HG\Functions\Client - HG\Functions\Server<br/>
Global - Added addAction localization (only those added via scripts atm)<br/>
Global - Added warning message when trying to empty vehicle inventory<br/>
Global - Fixed vehicle locking itself when changing locality (get in)<br/>
Global - Dialogs sizes are now better scaled (<a href="https://github.com/Ppgtjmad/SimpleShops/issues/2">Issue #2</a>)<br/>
Global - Redo give money dialog<br/>
Global - Redo HUD<br/>
Global - Added shop discount per rank option (see HG_Config.h > HG_MasterCfg > RANK > <b>wShopDiscount</b> / <b>cShopDiscount</b> / <b>vShopDiscount</b> respectively)<br/>
Global - Weapons in inventory are now saved *WITHOUT ATTACHMENTS*<br/>
Garage - If the store point isn't defined player position is used to detect vehicles in a certain radius<br/>
Vehicle shop - Added toggleable "buy to garage" option via button (see HG_Config.h > <b>enableBuyToGarage</b>)<br/>
Vehicle shop - Fixed selected vehicle seat count display was wrong<br/>
Global - <b>extDB3 support</b> see dedicated wiki <a href="https://github.com/Ppgtjmad/SimpleShops/wiki/Database">page</a> for instructions

_v 2.3_<br/>
Global - Added addAction localization (external ones eg: in mission)<br/>
Global - Clothing shop is now gear shop (weapons have to be added there) & Weapons shop is now items shop (for magazines, scopes, mines etc...). This change unlocks <b>weapon preview</b><br/>
Global - Renamed wShopDiscount / cShopDiscount to <b>iShopDiscount</b> / <b>gShopDiscount</b> respectively<br/>
Global - Renamed HG_ClothingShopCfg.h / HG_WeaponsShopCfg.h to <b>HG_GearShopCfg.h</b> / <b>HG_ItemsShopCfg.h</b> respectively<br/>
Global - Changed addActions to reflect the shop changes (also removed the clothing.paa icon and replaced with gear.paa)
Global - Fixed _discount variable error<br/>
Global - Fixed HG_fnc_disconnect function<br/>