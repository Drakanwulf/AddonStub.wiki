# AddonStub
AddonStub is a simple, standalone, add-on stub that has been designed and coded to provide a consistent method to load standalone 
add-ons, including itself. You must be running the Wrathstone API (100026), or greater, for this add-on to function correctly.
## What It Is
AddonStub is a descendant of the ESOUI LibStub (r5) add-on which was derived from the World of Warcraft (WoW) LibStub add-on. Its 
structure should be familiar to anyone who knows how LibStub works; however, AddonStub does some things differently than LibStub 
does them and AddonStub does some things that LibStub does not do. Hawkeye1889 and I would like to thank everyone who helped us 
develop, test, and document our add-on stub.

"Standalone" means that AddonStub should not be embedded. Please load only one instance of AddonStub from the "/Addons" directory 
and use the "##DependsOn:" directive to instruct the game to verify that an AddonStub exists before it loads your add-on. 
Do NOT embed an AddonStub folder within your add-on!

"Stub" means that AddonStub provides only an interface to help add-ons start up correctly and to prevent accidental attempts 
to load the same (or older) versions of an add-on multiple times.
## What It Does
It appears that global (i.e. _G) control entry tables for add-ons come into existence only when the game loads an add-on, any 
add-on, for your logged in character. Control entry tables may exist for other accounts and/or players in the game but control 
entry tables do not exist for your account nor for your characters until you log in and the game begins to load the add-ons 
listed in your "/Addons" directory. See the "AddOnManager" set of API functions for more information.

The premise AddonStub bases its decisions upon is the presence or absence of global control entry tables that it creates on 
behalf of your add-on; therefore, any add-on whose addonName (e.g. MAJOR) matches the addonName of a global control table entry 
(e.g. _G[MAJOR]) is, by default, a potential attempt by the game to load a duplicate of an existing add-on. AddonStub uses the 
number from the AddOnVersion: directive in the Manifest file to determine what is a duplicate or not.

Although AddonStub is small, it contains bootstrapping code to load itself plus two API functions that provide consistency checks 
that, when used properly, ensure that both AddonStub and your add-ons start up without problems.
* AddonStub creates new control entries whenever an add-on has not been loaded before.
* AddonStub resets and reloads the data in existing control entries whenever their AddOnVersion numbers increase.
* AddonStub fails older, out-of-date, add-ons whose AddonVersion number is smaller than their current control entry value.
* AddonStub provides API returns that signal you to either initialize, discard, or fail duplicate attempts to start the same add-on again.
	* AddonStub:Get detects and returns the control entries for duplicate start up attempts by any add-on that the game loads. The code in your add-on decides whether to discard, process, or fail the duplicates.
	* AddonStub:New returns existing control entries and their AddOnVersion numbers whenever it successfully creates new control entries or resets and reloads control entries for duplicates of any add-on that are already running.
* AddonStub builds a "manifest" table for your add-ons from their manifest file directives and data returned from "AddOnManager" and other API functions.
## History:
AddonStub is a descendant of the ESOUI LibStub (r5) add-on which was derived from the World of Warcraft (WoW) LibStub 
library add-on. See http://www.wowace.com/wiki/LibStub for more information about the WoW LibStub.
LibStub was developed for World of Warcraft and placed into the Public Domain by members of the WowAce community: Kaelten,
	Cladhaire, ckknight, Mikk, Ammo, Nevcairiel, and joshborke.
LibStub was ported from World of Warcraft and modified for use by Elder Scrolls Online by Seerah.
LibStub is maintained, modified and updated to support ESO loading and other changes by Seerah, and then sirinsidiator.
## API Functions:
### Definitions:
#### Duplicate
Any add-on where the addonName in a control entry (e.g. _G["addonName"]) matches the addonName in the code (e.g. "addonName" or MAJOR). AddOnVersion numbers determine what happens next when duplicates are found,
#### MAJOR
Contains the "addonName" of this add-on enclosed in quotation marks.
#### MINOR
Contains the AddOnVersion number for this add-on. 
Note: This number must exist in your code and it must match the value in the AddOnVersion: directive in the manifest file.
### AddonStub:Get( "addonName" )
#### Description:
If a global control entry for "addonName" exists (e.g. _G[MAJOR]), this function accesses the manifest table data in the control entry to return the values for "addonName" and "addonVersion".
Use this function to detect duplicate start up attempts when your add-on needs to determine whether to discard, fail, or continue executing a duplicate.
#### Input:
addonName := string, name of the add-on (e.g. "AddonStub"). Between 1 and 64 alphanumeric characters long.
#### Returns:
nil, nil := These return values indicate that a global control entry for "addonName" does not exist.

addon, version := These return values indicate that the game is attempting to start up "addonName" again.
	addon := Contains a pointer to the global control entry for "addonName".
	version := Contains the AddOnVersion number for the duplicate copy of "addonName". The code in your add-on must 
		decide whether to: 
			* discard or fail the duplicate (code = control entry).
			* let the duplicate continue executing (code > control entry).
			* fail the duplicate (code < control entry).
### AddonStub:New( "addonName", version )
#### Description:
This function creates new or resets existing global control entries (e.g. _G[MAJOR]) for a given addonName. 
The function creates new control entries whenever an add-on has never been started before; resets and reloads 
existing control entries whenever the AddOnVersion number in MINOR is greater than the AddOnVersion number in the 
control entry; and fails all other startup attempts.
#### Input:
addon := string, name of the add-on (e.g. "AddonStub"). Between 1 and 64 alphanumeric characters long.
version := positive integer between 1 and 2,147,483,647.  There are limited restrictions on	the integer value; 
however, there may be unexpected and/or undesired side-effects if the "version" number  is not greater than its 
predecessor. The "version" number (e.g. MINOR) and the AddOnVersion: directive number from the manifest must be equal.
#### Returns:
nil, nil := These return values indicate that a global control entry for "addonName" already exists. AddonStub refuses
	to start up add-ons with AddOnVersion numbers that are older than (lesser values) or duplicates of (equal values)
	the AddOnVersion number in this copy of the add-on code (e.g. MINOR).
addon, version := These return values indicate that AddonStub has successfully created or updated the control entry 
	for "addonName".
	addon := Contains a pointer to the global control entry for "addonName".
	version := Contains the AddOnVersion number in the control entry for "addonName".
## Control Entry Layout
This is an example of a generic AddonStub control entry for any add-on. The contents in the comment fields are my informational asides and opinions.
```
_G["addonName"] = {
	addOnVersion,                    	-- AddOnVersion from the code (e.g. MINOR)
	index,								-- Ordinal position of this add-on in the AddOnManager's add-on table
	manifest = {
		-- These values are returned from API functions
		fileName,						-- The file/folder/manifest name
		filePath,						-- User Path to the add-on file/folder (new as of 100026)
		isEnabled,						-- ESO boolean value
		loadState,						-- ESO load state (i.e. loaded; not loaded)
		isOutOfDate,					-- ESO boolean value
		-- These values come from the manifest file	directives
		addOnVersion,					-- From the AddonVersion: directive (new as of 100026)
		rawAuthor,						-- From the Author: directive
		rawTitle,						-- From the Title: directive
		description,					-- From the Description: directive
		author,							-- "rawAuthor" sans any special characters
		title,							-- "rawTitle" sans any special characters
	},
	-- Fields I wish were retrievable from the manifest file
	-- OODVersion = AM:GetAPIVersion( i ),					-- The API number from the manifest file...
}
```
## Example
The code illustrates how the LibMaps stand-alone library add-on uses the AddonStub return values to either discard, process or fail start up attempts. The code has chosen to fail all duplicate LibMaps 
start up attempts because trapping these mistakes is one way to determine who was doing what and when which should give us the why. 
Your code has the option to use other solutions (e.g. the commented if/else statements to discard, process, or dispose of duplicate add-on start up inconsistencies and errors.
```
--[[--------------------------------------------------------------------------------------------------------------------------------
Local variables shared by multiple functions within this add-on.
----------------------------------------------------------------------------------------------------------------------------------]]
local strformat = string.format

--[[--------------------------------------------------------------------------------------------------------------------------------
Same variables for AddonStub as for LibStub except MINOR must match the AddOnVersion number in the manifest.
----------------------------------------------------------------------------------------------------------------------------------]]
local MAJOR, MINOR = "LibMaps", 100

--[[--------------------------------------------------------------------------------------------------------------------------------
Bootstrap code to trap duplicate start up attempts and to either create or update the control entry for this add-on.
----------------------------------------------------------------------------------------------------------------------------------]]
local addon, version = AddonStub:Get( MAJOR )
if addon then
	assert( version < MINOR, "LibMaps: Add-on is already loaded. Do NOT load LibMaps multiple times!" )
--	Alternate duplicates processing choices
--	if version = MINOR then
--		return
--	elseif version > MINOR
--		error( strformat( "LibMaps:V%q: Will not load older versions of itself!", tostring( version ) ), 2 )
--	end
end

local addon, version = AddonStub:New( MAJOR, MINOR )
assert( addon, "LibMaps: AddonStub failed to create a control entry!" )

--[[--------------------------------------------------------------------------------------------------------------------------------
Define local variables and tables including a "defaults" Saved Variables table.
----------------------------------------------------------------------------------------------------------------------------------]]
... And LibMaps initialization continues on from here...
```
