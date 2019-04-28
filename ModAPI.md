## Setup
Add the B3M-dev.jar to your libraries (and libs folder) to start using the API.

Import `sedridor.B3M.api.ModAPI`.

## API Methods

`ModAPI.setTimeMultiplier(int multiplicator)`

Sets the time multiplier. Must be between -20 and 72.
- Values below 0 increase the speed of time, i.e. -5 speeds up days to be 5 times faster
- Values above 0 slow down the speed of time by multiples of the Minecraft default, i.e. 3 means that it takes 3 times longer for a day to pass
- 0 freezes time

Must be invoked from server.
***
`int ModAPI.getTimeMultiplier()`

Gets the current time multiplier.
***
`long ModAPI.getDawnTime(World world, long worldTime)`

Calculates the time of dawn for a specified world time. Used by WorldServer to determine the time for wakeAllPlayers().
***
`float ModAPI.getLatitude()`

Gets the latitude for which to simulate the sun and moon in the sky.
@return  latitude in degrees
***
`float ModAPI.getLocalOffset()`

Gets the longitude offset from the center of local timezone for which to simulate the sun and moon in the sky.
***
`ModAPI.setLatitude(float degrees)`

Sets the latitude for which to simulate the sun and moon in the sky.
@return  latitude in degrees
***
`ModAPI.setLocalOffset(float degrees)`

Sets the longitude offset from the center of local timezone for which to simulate the sun and moon in the sky.
***
`boolean ModAPI.getDaylightSaving()`

Determines whether the daylight saving feature is active.
***
`ModAPI.setDaylightSaving(boolean active)`

Activates or deactivates the gradual addition of an hour throughout the year.
***
`World ModAPI.getWorld()`

Gets the active world object.
***
`boolean ModAPI.isModEnabled()`

Determines whether the mod is active.
***
## Examples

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
Changes the day/night cycle to be 1 hour long and to simulate the sun/moon as if viewed from Paris.
