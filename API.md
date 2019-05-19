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