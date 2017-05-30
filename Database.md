# DELAYED

Since v2.2 extDB3 support has been added and is available to advanced users, requirements are:
- SQL knowledge
- extDB3 knowledge, setup & ready (including async function for database calls)

Open **HG_Config.h**, find (l.78)

```
/* SAVING */
savingMethod = "";
savingProtocol = "";
asyncFunction = "";
```

**savingMethod** has to be set to **"extDB"**  
**savingProtocol** has to be either **"SQL"** or **"SQL_CUSTOM"** depends on the protocol extDB3 is set to   
**asyncFunction**  


