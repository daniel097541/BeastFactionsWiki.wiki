
Ive designed this plugin since the first day thinking in developers, so here is the API


## How to hook into the plugin?

**The SRC in this repository is an Interface-Only code, the main logic of the plugin is not implemented here so dont expect this code to work.**

Just download and compile the source, add it to your project and get the API that you want (internal, external) by using this methods:

```java
        IBeastFactionsInternalAPI internalAPI = BeastFactions.getInstance().getInternalApi();
        IExternalAPI externalAPI = BeastFactions.getInstance().getExternalAPI();
```


# External API (for beginners)

A user friendly API to hook into the plugin, smaller in size.

```java
public interface IExternalAPI {


    ///////// FPLAYER
    IFPlayer getPlayer(Player player);

    IFPlayer getPlayer(String name);

    IFPlayer getPlayer(UUID uuid);


    //////// FACTION
    IFaction getFaction(String name);

    IFaction getFaction(long id);

    IFaction getFactionAt(Location location);

    IFaction asyncGetFactionAt(Chunk chunk);

    IFaction getFactionAt(Chunk chunk);

    List<IDefaultFaction> getDefaultFactions();

    IDefaultFaction getFactionlessFaction();


    //////// FACTION SETTERS
    void claimForFaction(IFaction faction, Chunk chunk);

    void claimForFaction(IFaction faction, Location location);

    void asyncClaimForFaction(IFaction faction, Chunk chunk);

    /////// TOP
    IFactionsTop getTop();

}

```

# Internal API (for advanced users)

This api is a way bigger and much more complicated but can handle more options than the other one.


```java

public interface IBeastFactionsInternalAPI {


    IFaction getFactionFromName(String name);

    IFaction getFactionFromId(long id);

    List<IFaction> getAllFactions();

    IFPlayer getFPlayer(Player player);

    IFPlayer getFPlayer(UUID uuid);

    IFPlayer getFPlayer(String name);

    IFactionRole getPlayersRole(IFPlayer player);

    void addSubCommand(IFactionSubCommand subCommand);

    void addAlias(String command, String alias);

    IRelation getRelation(String relationName);

    IRelation getDefaultRelation();

    IRelation getOwnRelation();

    IFaction getFactionAtLocation(Location location);

    IFaction getFactionAtChunkCoords(int x, int z, String worldName);

    List<IClaim> getAllClaims(IFaction faction);

    List<IClaim> getAllClaimsInWorld(IFaction faction, World world);

    IClaim getClaimAt(Chunk chunk, IFaction faction);

    boolean isFlying(IFPlayer ifPlayer);

    List<IFPlayer> getAllFPlayersAtChunk(Chunk chunk);

    void addClaim(IFaction faction, Chunk chunk, IFPlayer claimer);

    void removeClaim(IFaction faction, Chunk chunk);

    boolean isAutoClaiming(IFPlayer fPlayer);

    void setAutoClaiming(IFPlayer fPlayer);

    void removeAutoClaiming(IFPlayer fPlayer);

    Permission getPermission(String permissionName);

    long generateNewIdForFaction();

    IFactionsTop getTop();

    IChatMode getChatModeOfRelation(IRelation relation);

    boolean relationHasChatMode(IRelation relation);

    boolean isUnclaimingAll(IFPlayer player);

    void addUnclaimingAll(IFPlayer player);

    void removeUnclaimingAll(IFPlayer player);

    void addToConfirmDisband(IFPlayer player);

    void removeConfirmingDisband(IFPlayer player);

    boolean isConfirmingDisband(IFPlayer player);

    void disableFallDamage(IFPlayer player);

    void enableFallDamage(IFPlayer player);

    boolean hasFallDamage(IFPlayer player);

    boolean isWatchingMap(IFPlayer player);

    void startWatchingMap(IFPlayer player);

    void stopWatchingMap(IFPlayer player);

    IDefaultFactionsManager getDefaultFactionsManager();

    List<IDefaultFaction> getDefaultFactions();

    IDefaultFaction getFactionlessFaction();

    IClaimColl getClaimColl(IFaction faction);

    IHookManager getHookManager();

    boolean isBypassing(IFPlayer player);

    void addBypassing(IFPlayer player);

    void removeBypassing(IFPlayer player);

    List<IFPlayer> getAllOnlinePlayers();

    boolean isSeeingChunk(IFPlayer player);

    void startSeeingChunk(IFPlayer player);

    void removeSeeingChunk(IFPlayer player);

    void removeClaimAtFChunk(IFChunk chunk, IFaction faction);

    void addClaimAtFChunk(IFChunk chunk, IFaction faction);

    boolean isHookedIntoEpicSpawners();

    int getAmountOfSpawnersStacked(Location location);

    UUID getServerName();

    boolean hasTopProgress(IFaction faction);

    IFactionTopProgress getTopProgress(IFaction faction);

    void migrateData();

    boolean checkMysql();

}

```


