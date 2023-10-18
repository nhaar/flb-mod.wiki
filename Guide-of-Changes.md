# Add already existing debug functions to Chapter 1

The following files are changed for the purpose of giving the DEMO chapter 1 a feature that already previously existed:

1. [gml_GlobalScript_debug_printline.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_debug_printline.gml) - Adds the function for use in Chapter 1, though it seems like it is unused.
2. [gml_GlobalScript_debug_printxy.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_debug_printxy.gml) - Adds the function for use in Chapter 1, though it seems like it is unused.
3. [gml_GlobalScript_scr_debug_print.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_debug_print.gml) - The file is changed to add the function to Chapter 1, but to do that, the debug GUI object had to be created, using the codes [gml_Object_obj_debug_gui_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_debug_gui_ch1_Create_0.gml), [gml_Object_obj_debug_gui_ch1_Draw_64.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_debug_gui_ch1_Draw_64.gml), [gml_Object_obj_debug_gui_ch1_PreCreate_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_debug_gui_ch1_PreCreate_0.gml) and [gml_Object_obj_debug_gui_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_debug_gui_ch1_Step_0.gml), which are all mirrors of the original code from `obj_debug_gui`.

# Berdly

In order to add Berdly support as a party member option, the following changed:

1. [gml_GlobalScript_scr_caterpillar_stackandinterpolate.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_caterpillar_stackandinterpolate.gml) - Add coordinates for Berdly, though it seems like this function is unused.

# Boss Practice

For the boss attack practice, the following are changed:

1. [gml_GlobalScript_scr_charcan.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_charcan.gml) - `scr_charcan` is modified to return false for Queen and Spamton NEO for some attacks, which (I believe) makes it so the attack does not progress naturally in some cases
2. [gml_GlobalScript_scr_charcan_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_charcan_ch1.gml) - `scr_charcan_ch1` is modified the same as in 1., but for King and Jevil.

# Spamton NEO

1. [gml_GlobalScript_scr_gameover.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_gameover.gml) - This was modified so that dying to Spamton NEO will not lead to eventually removing the hard phone attack and mess up the normal cycle for speedruns.

# IGT

1. [gml_GlobalScript_scr_gamestart.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_gamestart.gml) - Code added to initiate the IGT object in Chapter 2.
2. [gml_GlobalScript_scr_gamestart_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_gamestart_ch1.gml) - Code added to initiate the IGT object in Chapter 1.
3. [gml_GlobalScript_scr_load.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_load.gml) and [gml_GlobalScript_scr_load_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_load_ch1.gml) have code to reset the time in the room upon loading.
4. `exception` variable is created but it seems to be unused.
5. [gml_GlobalScript_scr_roomname.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_roomname.gml) - New room names were added so that this function could be used by the splits. Two custom ids were added as well, for specific situations.


# Savestates
1. [gml_GlobalScript_scr_load.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_load.gml) and [gml_GlobalScript_scr_load_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_load_ch1.gml) have code for loading a savestate when pressing E to load, and for not loading it if not pressing it.

# Crit practice

1. [gml_GlobalScript_scr_mnendturn.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_mnendturn.gml) and [gml_GlobalScript_scr_mnendturn_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_mnendturn_ch1.gml) - Code added to update stats at the end of a turn when inside crit practice mode.
2. [gml_GlobalScript_scr_monstersetup.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_monstersetup.gml) - Update ambyu-lance to have a lot of health in crit practice mode.
3. [gml_GlobalScript_scr_monstersetup_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_monstersetup_ch1.gml) - Update the placeholder enemy in Chapter 1 to have a lot of health in crit practice mode.



# Unknown

* `scr_debugprint` has some extra code added. Not sure what exactly it is.
* In [gml_GlobalScript_scr_gamestart.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_gamestart.gml), the `global.cinstance` values were changed. I'm not sure what this does but I believe this is an automatic change.

# Meme
* [gml_GlobalScript_scr_makecaterpillar.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_makecaterpillar.gml) - The code is changed so that Noelle always blushes when in the same party as Susie
