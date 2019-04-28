Import `sedridor.B3M.api.ModAPI`.

## Methods

`ModAPI.setTimeMultiplier(int multiplicator)`

Sets the time multiplier. Must be between -20 and 72.
* Values below -1 increase the speed of time, i.e. -5 speeds up days to be 5 times faster
* Values above 1 slow down the speed of time by multiples of the Minecraft default, i.e. 3 means that it takes 3 times longer for a day to pass
* 0 freezes time, -1 and 1 are equal to Minecraft default

Must be invoked from server.
***
**`int ModAPI.getTimeMultiplier()`**

Gets the current time multiplier.
***
**`long ModAPI.getDawnTime(World world, long worldTime)`**

Calculates the time of dawn for a specified world time. Used by WorldServer to determine the time for wakeAllPlayers().
***
**`float ModAPI.getLatitude()`**
*return*  latitude in degrees

Gets the latitude for which to simulate the sun and moon in the sky.
***
**`float ModAPI.getLocalOffset()`**
*return*  latitude in degrees

Gets the longitude offset from the center of local timezone for which to simulate the sun and moon in the sky.
***
**`ModAPI.setLatitude(float degrees)`**

Sets the latitude for which to simulate the sun and moon in the sky.

Must be invoked from server.
***
**`ModAPI.setLocalOffset(float degrees)`**

Sets the longitude offset from the center of local timezone for which to simulate the sun and moon in the sky.

Must be invoked from server.
***
**`boolean ModAPI.getDaylightSaving()`**
*return*  isActive

Determines whether the daylight saving feature is active.
***
**`ModAPI.setDaylightSaving(boolean active)`**

Activates or deactivates the gradual addition of an hour throughout the year.

Must be invoked from server.
##
***
**`World ModAPI.getWorld()`**

Gets the active world object.
***
**`boolean ModAPI.isModEnabled()`**

Determines whether the mod is active.
***
## Examples
```java
    import sedridor.B3M.api.ModAPI;

    ...

    @EventHandler
    public void serverStarting(FMLServerStartingEvent event)
    {
        if (Loader.isModLoaded("B3M"))
        {
            // Make days 3 times longer
            ModAPI.setTimeMultiplier(3);
            // Set location to Paris (48.87N 2.34E)
            ModAPI.setLatitude(48.87F);
            // 2.34E is -12.66 degrees away from the center of its timezone UTC+1, which is defined as 15.0E
            ModAPI.setLocalOffset(-12.66F);
        }
    }
```
Changes the day/night cycle to be 1 hour long and to simulate the sun/moon as if viewed from Paris.
