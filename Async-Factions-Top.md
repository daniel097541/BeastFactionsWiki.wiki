## What tha hell is ASYNC Factions Top?

* **Common people explaination:** 

Basically its like a normal factions top but on steroids.

* **Technical explaination:** 

Its a multithreaded version of the top, after a long time thinking for a solution for that crappy and slow in calculations synced tops out there, i found that using all the power of the cpu would be nice, the main idea is making calculations in top position, and sorting with parallel streams running in other threads and not in the main one. 
**Divide and conquer!** The top saves each faction progress on every small change, and stores the useful info for the top in the file system of the plugin (yaml or mysql), for instance: when a player places a spawner in his faction, the top saves that spawner info (location) and updates the top, resulting on a continuous and automatic sorting of the top on every change, same thing happens on claim/unclaim etc.

But.. Bukkit api cant be accessed in a different thread! 
Yeah thats right but thats why the plugin saves the relevant information of the top entities, only the small and light tasks are made in the main server thread.


