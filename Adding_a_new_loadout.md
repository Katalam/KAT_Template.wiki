# Adding a new loadout

**Step 1**
* Create a new file inside the `functions\loadouts` folder
* It has to be name like `fn_X_Y.sqf`
* I highly recommend to replace X with the side of the loadout
    - NATO
    - EAST
    - CIV
    - would be good ones
    - of course it can be named like you want
    - prevent umlauts
- Y have to be replaced with the loadout name
    - nearly every loadout has a three letter short version
    - it was practically to use it
    - of course it can be named like you want
    - prevent umlauts
* we have to put some specific things in this file
* i recommend to duplicate the `fn_NATO_RFM.sqf` file to not forget something

**Step 2**
* First line have to be `#include "script_component.hpp"`
* Then you should add a header like
```
/*
 * Author: YourName
 * Loadout - LoadoutSide: Loadoutname
 */
```
Example
```
 /*
  * Author: Katalam
  * Loadout - NATO: Rifleman
  */
```
* after that you need to name initialise your player object variable with
`params [["_player", objNull, [objNull]]];`
* You need to set up some variables for the player
    - the medic class `0`, `1` or `2`
    - the g-force coefficient (common is `0.7` for normal people and `0.3` for pilots)
    - the engineer class `0`, `1` or `2`
    - the eod ability `true` or `false`
```
/** VARIABLES */
_player setVariable ["ACE_medical_medicClass", 0, true];
_player setVariable ["ACE_GForceCoef", 0.7, true];
_player setVariable ["ACE_isEngineer", 0, true];
_player setVariable ["ACE_isEOD", false, true];
```
* Now you can start to give items to the player but be careful `player` is not allowed, you need to use `_player`

**Step 3**
* After you gave all items to your player you (actually your not in the need) need to add a true at the last line in order to see later if your loadout worked

**Step 4**
* Open the `CfgFunctions.hpp` and find the lines
```
class LOADOUT_PLAYER {
    tag = "LOADOUT_PLAYER";
    class loadouts {
        file = "functions\loadouts";
        class NATO_AAT;
```
* You need to add your line here directly after the other laodouts like here NATO_AAT (to be better then casual you give attention to the alphabetic order)
* Your `CfgFunctions.hpp` should be like this now
```
class LOADOUT_PLAYER {
    tag = "LOADOUT_PLAYER";
    class loadouts {
        file = "functions\loadouts";
        class NATO_AAT;
        class X_Y;
```
* Of course these are the X and Y from the beginning

**Step 5**
* To get the player loadout into the loadout gui
* You need to open the `initPlayerLocal.sqf` and find the gui array
```
GVAR(gui_player_loadouts) = [
    "Stabs-Loadouts",
    ["Platoon Leader",                      "NATO_PTL"],
```
* To add your loadout here you have to do the following
```
GVAR(gui_player_loadouts) = [
    "Stabs-Loadouts",
    ["Platoon Leader",                      "NATO_PTL"],
    ["YourLoadoutDisplayname",              "X_Y"],
```
* You will run in a major problem if you don't focus on the following
    - A array is seperated by a `,` but you have to remove the last `,` in a array the last element has no follwing `,`
    - like this `[element1, element2, element3]`
    - *don't* to this `[element1, element2, element3,]`
    - be aware of that


**Your are done now**
