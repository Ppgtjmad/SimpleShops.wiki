There are 7 config files:

````
HG\Config\HG_Config.h
HG\Config\HG_DealersCfg.h
HG\Config\HG_GaragesCfg.h
HG\Config\HG_GearShopCfg.h
HG\Config\HG_ItemsShopCfg.h
HG\Config\HG_TradersCfg.h
HG\Config\HG_UnitsShopCfg.h
HG\Config\HG_VehiclesShopCfg.h
````

To be able to use the admin menu in editor/singleplayer & in multiplayer as well the admins array should look like this (see HG_Config.h):

```
admins[] = {"_SP_PLAYER_","YOUR_PUID_HERE","SOMEONE_ELSE_PUID_HERE","ETC"}; // In SP getPlayerUID player command returns "_SP_PLAYER_"
```

There is more to configure if you plan on adding database extension to your mission, see <a href="https://github.com/Ppgtjmad/SimpleShops/wiki/Database">Database Wiki</a>