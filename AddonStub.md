# AddonStub
## What It Is
AddonStub is a simple, stand-alone, stub add-on that has been designed and coded to provide a consistent method to load stand-alone add-ons, including itself. The premise LoadAddon bases its decisions upon is that only time its control entries should exist are when their add-ons are running; therefore, any control entry for a given add-on name whose AddOnVersion number equals the version number in its code is, by default, a duplicate start up attempt. Loadaddon decides what a "duplicate" start up attempt is based on a control entry that it creates.

It appears that ESO created control entries come into existence whenever ESO starts an add-on, any add-on, for your logged in character. Control entries may exist for other players in the game but they do not exist for your account or for your characters until you log in and ESO begins to load your add-ons.

"Stand-alone" means that LoadAddon should not be embedded. Please load only one instance of LoadAddon and use the "##DependsOn:" directive to instruct ESO to verify that LoadAddon is running before ESO loads your dependent add-on. DO NOT embed a LoadAddon folder within your add-on!

"Stub" means that LoadAddon provides only an interface to ensure that your add-on starts up correctly and to ensure that nothing accidentally attempts to load the same (or older) versions of your add-on a second or successive times.
What It Does

Although LoadAddon is small, it contains two API functions plus bootstrapping and start up consistency checks that, when used properly, should ensure that LoadAddon and your add-on both start up correctly.

    LoadAddon creates new control entries whenever an add-on has not been loaded before.
    LoadAddon resets the data in existing control entries whenever their AddOnVersion numbers increase.
    LoadAddon traps older, out-of-date, add-ons whose AddonVersion number is smaller than their current control entry value.
    LoadAddon provides API returns to signal you to either initialize your add-on or to trap and discard or fail duplicate attempts to start any add-on.
        LoadAddon:New returns existing control entries and their current AddOnVersion numbers whenever ESO starts a duplicate of any add-on that is already running. The code in your add-on decides whether to ignore, process, or fail the duplicates.
        LoadAddon:Get provides an API function to detect and trap duplicate start ups for any add-on that gets past ESO loading and start up validation. The code in your add-on decides whether to ignore, process, or fail the duplicates.
    LoadAddon builds a "manifest" table from ESO manifest file directives and other data that ESO returns from its "AddOnManager:GetAddOnInfo()" API function.

History:

LoadAddon is a descendant of the ESO "LibStub" library add-on which was derived from the World of Warcraft (WoW) LibStub library add-on. See http://www.wowace.com/wiki/LibStub for more information about LibStub. We thank everyone who helped us develop the LoadAddon stub.

    LibStub was developed for World of Warcraft and placed into the Public Domain by members of the WowAce community: Kaelten, Cladhaire, ckknight, Mikk, Ammo, Nevcairiel, and joshborke.
    LibStub was ported from World of Warcraft and modified for use by Elder Scrolls Online by Seerah.
    LibStub was maintained, modified and updated to support ESO loading and other changes by Seerah, and then by sirinsidiator.
    LoadAddon was derived from the ESO LibStub add-on by Drakanwulf and Hawkeye1889.

API Functions:
LoadAddon:Get( "addon" )
Description:

If a control entry exists for "addon" (e.g. _G["addon"]), this function retrieves the control entry and its AddOnVersion number. The code in your add-on can use this function to trap and fail or ignore (e.g. "return" from) duplicate load attempts if you choose to do so.
Input:

addon := string, name of the add-on (e.g. "LoadAddon"). Between 1 and 64 alphanumeric characters long.
Returns:

nil := This signal is returned whenever a control entry for "addon" does not exist.

pointer, version := The control entry for "addon" and the current AddOnVersion number for "addon". Because "pointer" contains an existing control entry, it is a signal that this could be an attempt to load "addon" again. The code in your add-on decides whether to continue loading itself or to deliberately fail or ignore duplicate load requests.
LoadAddon:New( "addon", version )
Description:

One of three results can occur whenever LoadAddon:New tries to load an add-on:

    It creates a new entry or resets an existing entry for "addon" (e.g. _G["MAJOR"]). The control entry contains the add-on name (MAJOR) and AddOnVersion number (MINOR). The entry is created whenever this add-on has never been loaded before; the entry is reset for update whenever MAJOR exists and the AddOnVersion number in MINOR is greater than the number in the control entry.
    It traps and refuses to load older, out-of-date, add-ons whenever MAJOR exists and the AddOnVersion number in MINOR is less (smaller) than the number in the table entry.
    It retrieves the add-on and version number whenever MAJOR exists and the AddOnVersion number in MINOR equals the number in the table entry. This result may have been caused by another add-on attempting to load your add-on; you can use the LoadAddon:Get() API function to trap these duplicate loads if you choose to do so.

Input:

addon := string, name of the add-on (e.g. "LoadAddon"). Between 1 and 64 alphanumeric characters long.

version := positive integer between 1 and 2,147,483,647. The AddOnVersion number for "addon" that you want this load to use. There are few restrictions on the positive integer value; however, there may be unexpected and/or unwanted side-effects from using exceedingly large numbers or from using any mixed character or non-integer (i.e. numbers with decimal digits and a period or comma in them) values. "version" should match the number in the "##AddOnVersion:" directive until ESO provides mechanisms for retrieving this value from manifests (i.e. a call to AddOnManager:GetAddOnInfo() ) and from the ESO current AddOnVersion value for this add-on (i.e. a call to GetAddOnVersion() ).
Returns:

nil := This signal occurs whenever the add-on control entry already exists and its version number is older (smaller) than the number in the control entry. LoadAddon detects and refuses to continue loading add-ons with older or out-of-date AddOnVersion numbers.

pointer, version := The control entry for "addon" and the current AddOnVersion number for "addon".

pointer := A pointer to the control entry for the current version of "addon"; the add-on may continue to initialize itself depending on the value in "version". Because "pointer" contains an existing control entry, it could be a signal that this is an attempt to load "addon" again. The code in your add-on must compare AddOnVersion numbers before it decides whether to continue loading or if it should deliberately fail or ignore duplicate load requests.

version := The AddOnVersion number. Its value should be the same as the number provided in the "version" input parameter.
Control Entry Layout

This is an example of a LoadAddon control entry for any add-on. You can add variables and tables to this control entry, if you need to, because it is "local" to your add-on; no one and nothing else can see it. The contents of the comment fields are my informational asides and opinions.

_G["addon"] = {
    manifest = {
        fileName = name,                     -- Should be the complete path to the folder but it's not...
        title = Strip( title ),              -- "rawTitle" sans special characters
        author = Strip( auth ),              -- "rawAuthor" sans special characters
        description = desc,                  -- From the manifest file
        isEnabled = enabled,                 -- ESO boolean value
        loadState = state,                   -- ESO load state
        isOutOfDate = isOOD,                 -- ESO boolean value
        rawAuthor = auth,                    -- From the manifest file
        rawTitle = title,                    -- From the manifest file

        -- Fields I think ESO should add to the GetAddOnInfo() return values...
        apiVersion = GetAPIVersion(),        -- Should be the value from the manifest file but it's not...
        addOnVersion = MINOR,                -- Should be the value from the manifest file but it's not...
    },
    addOnVersion = MINOR,                    -- Should be the current GetAddOnVersion() value but it's not...
    index = i,                               -- luaindex of "addon" in your "AddOnManager:GetAddOnInfo()" table
}

Examples

I have included the beginning .lua code lines from the LibMaps stand-alone library, add-on, to illustrate how the LoadAddon API functions help LibMaps either process or trap and fail add-on start up attempts. My code has chosen to trap duplicate LibMaps start up errors because trapping these mistakes is one way to determine who was doing what and when, which should give us the why. Your code has the option to use other solutions to ignore, process, or dispose of add-on start up inconsistencies and errors.

--[[--------------------------------------------------------------------------------------------------------------------------------
Same variables for LoadAddon as for LibStub except MINOR should match the AddOnVersion number in the manifest.
----------------------------------------------------------------------------------------------------------------------------------]]
local MAJOR, MINOR = "LibMaps", 100

--[[--------------------------------------------------------------------------------------------------------------------------------
Error code to trap and fail all duplicate start up attempts except for updates. The code is placed here to reduce wasted CPU
usage. Sirinsidiator reports that a .lua VM can use significant CPU cycles each time an add-on creates a table.
----------------------------------------------------------------------------------------------------------------------------------]]
local addon, version = LoadAddon:Get( MAJOR )
if addon then
	assert( version < MINOR, "LibMaps: Is already loaded.  Do NOT load LibMaps again!" )
end

--[[--------------------------------------------------------------------------------------------------------------------------------
Start up code to either load or update this add-on depending on whether its name and current version exist or not.
----------------------------------------------------------------------------------------------------------------------------------]]
addon, version = LoadAddon:New( MAJOR, MINOR )
assert( addon, "LibMaps: LoadAddon detected an older version of this add-on!" )
assert( LibMaps, "LibMaps: LoadAddon failed to create a control entry!" )
-- Garbage collect these two variables now!
addon = nil
version = nil

--[[--------------------------------------------------------------------------------------------------------------------------------
Define local variables and tables including a default Saved Variables table.
----------------------------------------------------------------------------------------------------------------------------------]]
... And LibMaps initialization continues on from here...

local addon, version = LoadAddon:Get( MAJOR )...

These lines trap and fail all duplicate start up attempts for the LibMaps add-on except for updates triggered by an increment to AddOnVersion number.
if addon then...

Normally, a stand-alone add-on should not be started more than one time so this test verifies that a LibMaps control entry does not exist; however, if a control entry should exist, the "assert" operator compares the AddOnVersion values to ensure that the start up is to reset and update the LibMaps add-on. I don't know how ESO transitions to newer add-on versions; maybe someone else does?
...assert( version < MINOR, "LibMaps: Is already loaded. Do NOT load LibMaps again!" )

The "assert" operator compares version numbers. The boolean test fails all start up attempts where the current version number ("version") is either less (older) than or equal to (duplicate of) the new version number (MINOR).
addon, version = LoadAddon:New( MAJOR, MINOR )...

This API function builds a new or resets an existing control entry for the add-on name in MAJOR. Normally, this API call should be placed so it is the first code executed in an add-on and ahead of any .lua table creation code lines. The three "assert" operators trap errors and inconsistencies and force the add-on to abort execution.
assert( addon, "LibMaps: LoadAddon will not process or load an older version of this add-on!" )

This should never happen but just in case it does, the error will be trapped and add-on execution aborted.
assert( LibMaps, "LibMaps: LoadAddon failed to create a control entry!" )

This internal consistency check should never fail but just in case it does, the error will be trapped and add-on execution aborted.

