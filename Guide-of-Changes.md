# Add already existing debug functions to Chapter 1

The following files are changed for the purpose of giving the DEMO chapter 1 a feature that already previously existed:

1. [gml_GlobalScript_debug_printline.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_debug_printline.gml) - Adds the function for use in Chapter 1, though it seems like it is unused.
2. [gml_GlobalScript_debug_printxy.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_debug_printxy.gml) - Adds the function for use in Chapter 1, though it seems like it is unused.
3. [gml_GlobalScript_scr_debug_print.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_debug_print.gml) - The file is changed to add the function to Chapter 1, but to do that, the debug GUI object had to be created, using the codes [gml_Object_obj_debug_gui_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_debug_gui_ch1_Create_0.gml), [gml_Object_obj_debug_gui_ch1_Draw_64.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_debug_gui_ch1_Draw_64.gml), [gml_Object_obj_debug_gui_ch1_PreCreate_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_debug_gui_ch1_PreCreate_0.gml) and [gml_Object_obj_debug_gui_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_debug_gui_ch1_Step_0.gml), which are all mirrors of the original code from `obj_debug_gui`.
4. [gml_Object_obj_battlecontroller_ch1_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_battlecontroller_ch1_Draw_0.gml) - Adds Mercy meter to normal enemies and sleep meter for Jevil.
5. [gml_Object_obj_darkcontroller_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_ch1_Step_0.gml) - Adds L and R keybinds, as well as R + Backspace keybind, Ins and Del teleports.
6. [gml_Object_obj_mainchara_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_mainchara_ch1_Step_0.gml) - Redundant keybinds?
7. [gml_Object_obj_overworldc_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_overworldc_ch1_Step_0.gml) - Fix "L" keybind in Ch1 (redundant?)

# Party Chooser
[gml_Object_obj_darkcontroller_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_ch1_Step_0.gml) and [gml_Object_obj_darkcontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Step_0.gml) - Add Party Chooser to pressing H.

# Berdly

In order to add Berdly support as a party member option, the following changed:

1. [gml_GlobalScript_scr_caterpillar_stackandinterpolate.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_caterpillar_stackandinterpolate.gml) - Add coordinates for Berdly, though it seems like this function is unused.
2. [gml_Object_obj_caterpillarchara_Step_2.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_caterpillarchara_Step_2.gml) - Add some fixes that I'm not entirely sure what they do.

# Boss Practice

For the boss attack practice, the following are changed:

1. [gml_GlobalScript_scr_charcan.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_charcan.gml) - `scr_charcan` is modified to return false for Queen and Spamton NEO for some attacks, which (I believe) makes it so the attack does not progress naturally in some cases
2. [gml_GlobalScript_scr_charcan_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_charcan_ch1.gml) - `scr_charcan_ch1` is modified the same as in 1., but for King and Jevil.
3. [gml_Object_obj_darkcontroller_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Create_0.gml) - Set up somethings I believe are just for the boss practice. Unknown why in this object exactly.
4. [gml_Object_obj_darkcontroller_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_ch1_Step_0.gml) and [gml_Object_obj_darkcontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Step_0.gml) - Enable Boss Practice with "P", and allow changing turns if enabled. + Some unknown `turntext` segment.
5. [gml_Object_obj_queen_enemy_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_queen_enemy_Step_0.gml) - Queen code, exactly what is unknown
6. [gml_Object_obj_spamton_neo_enemy_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_spamton_neo_enemy_Step_0.gml) - Spamton NEO code, exactly what is unknown

# GIF recording
1. [gml_Object_obj_time_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_time_Create_0.gml) - Change some GIF recording options
2. [gml_Object_obj_time_ch1_Draw_64.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_time_ch1_Draw_64.gml) and [gml_Object_obj_time_ch1_Draw_77.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_time_ch1_Draw_77.gml) - Change some stuff

# Make player visible
1. [gml_Object_obj_darkcontroller_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_ch1_Step_0.gml) and [gml_Object_obj_darkcontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Step_0.gml) - Add keybind

# Get items
1. [gml_Object_obj_darkcontroller_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_ch1_Step_0.gml) and [gml_Object_obj_darkcontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Step_0.gml) - Add keybind

# Show hitboxes
1. [gml_Object_obj_darkcontroller_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_ch1_Step_0.gml) and [gml_Object_obj_darkcontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Step_0.gml)- Add keybind

# No clip
1. [gml_Object_obj_darkcontroller_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_ch1_Step_0.gml) and [gml_Object_obj_darkcontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Step_0.gml)- Add keybind

# Disable S/N/R-Action
1. [gml_Object_obj_darkcontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Step_0.gml) - Add keybind

# Snowgrave plot flag
1. [gml_Object_obj_darkcontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Step_0.gml) - Add keybinds

# Spamton NEO

1. [gml_GlobalScript_scr_gameover.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_gameover.gml) - This was modified so that dying to Spamton NEO will not lead to eventually removing the hard phone attack and mess up the normal cycle for speedruns.

# Rouxls Pattern Practice
1. [gml_Object_obj_rouxls_simtown_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_rouxls_simtown_Create_0.gml) - Initialize
2. [gml_Object_obj_rouxls_simtown_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_rouxls_simtown_Draw_0.gml) - Add keybinds
3. [gml_Object_obj_rouxls_simtown_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_rouxls_simtown_Step_0.gml) - Rig RNG

# IGT

1. [gml_GlobalScript_scr_gamestart.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_gamestart.gml) - Code added to initiate the IGT object in Chapter 2.
2. [gml_GlobalScript_scr_gamestart_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_gamestart_ch1.gml) - Code added to initiate the IGT object in Chapter 1.
3. [gml_GlobalScript_scr_load.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_load.gml) and [gml_GlobalScript_scr_load_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_load_ch1.gml) have code to reset the time in the room upon loading.
4. `exception` variable is created but it seems to be unused.
5. [gml_GlobalScript_scr_roomname.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_roomname.gml) - New room names were added so that this function could be used by the splits. Two custom ids were added as well, for specific situations.
6. [gml_GlobalScript_UNUSED.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_UNUSED.gml) and [gml_GlobalScript_UNUSED_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_UNUSED_ch1.gml) are replaced with a function that sets up the split information for the current run type, for each chapter.
7. [gml_Object_DEVICE_MENU_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_DEVICE_MENU_Draw_0.gml) - Add code that signals the current run is NG+.
8. [gml_Object_DEVICE_NAMER_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_DEVICE_NAMER_Draw_0.gml) - Add code that signals a run is started.
9. [gml_Object_o_bq_whitefade_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_o_bq_whitefade_Step_0.gml) - Add code that signals the Giga Queen fight ended.
10. [gml_Object_obj_castlefront_event_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_castlefront_event_ch1_Step_0.gml) - Signal when getting captured in Ch1.
11. [gml_Object_obj_ch2_city08_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_ch2_city08_Step_0.gml) - Signal when City ends
12. [gml_Object_obj_ch2_scene11a_Alarm_3.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_ch2_scene11a_Alarm_3.gml) and [gml_Object_obj_ch2_scene11a_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_ch2_scene11a_Step_0.gml) - Add an alarm to signal when Cyber Field ends. BUG: `obj_darkcontroller` instead of `obj_IGT` in the alarm.
13. [gml_Object_obj_darkdoorevent_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkdoorevent_ch1_Step_0.gml) - Signals when Ch1 Castle Down door slams.
14. [gml_Object_obj_king_boss_ch1_Other_20.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_king_boss_ch1_Other_20.gml) - Signal when King fight is ended
15. [gml_Object_obj_lancerslideevent_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_lancerslideevent_ch1_Step_0.gml) - Signal when getting of Ch1 Castle Town slide
16. [gml_Object_obj_musical_battle_end_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_musical_battle_end_Draw_0.gml) - Signal when DJs end
17. [gml_Object_obj_prisonevent_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_prisonevent_ch1_Step_0.gml) - Signal when escaped in Ch1
18. [gml_Object_obj_shortcut_door_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_shortcut_door_Step_0.gml) - Unknown exactly what

# Rig spelling bee
1. [gml_Object_obj_ch2_scene19c_spelling_bee_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_ch2_scene19c_spelling_bee_Create_0.gml) - Initialize variable.
2. [gml_Object_obj_ch2_scene19c_spelling_bee_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_ch2_scene19c_spelling_bee_Step_0.gml) - Rig if is the first word.

# Rig Susie death
1. [gml_Object_obj_checkers_enemy_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_checkers_enemy_ch1_Create_0.gml) - Initialize variable
2. [gml_Object_obj_checkers_enemy_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_checkers_enemy_ch1_Step_0.gml) - Rig Susie if first turn

# Grazing timer
1. [gml_Object_o_boxinggraze_Collision_o_boxing_hitbox.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_o_boxinggraze_Collision_o_boxing_hitbox.gml), [gml_Object_obj_finalchain_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_finalchain_ch1_Step_0.gml), [gml_Object_obj_grazebox_Collision_obj_collidebullet.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_grazebox_Collision_obj_collidebullet.gml), [gml_Object_obj_grazebox_ch1_Collision_obj_collidebullet_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_grazebox_ch1_Collision_obj_collidebullet_ch1.gml), [gml_Object_obj_growtangle_bouncer_ch1_Step_2.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_growtangle_bouncer_ch1_Step_2.gml) - Make it add to the graze timer that subtracted time.
2. [gml_Object_obj_grazebox_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_grazebox_ch1_Create_0.gml) and [gml_Object_obj_grazebox_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_grazebox_Create_0.gml) - Initiate variables

# Monster Health
1. [gml_Object_obj_battlecontroller_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_battlecontroller_ch1_Step_0.gml) and [gml_Object_obj_battlecontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_battlecontroller_Step_0.gml) - Adds HP values of enemies

# Savestates
1. [gml_GlobalScript_scr_load.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_load.gml) and [gml_GlobalScript_scr_load_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_load_ch1.gml) have code for loading a savestate when pressing E to load, and for not loading it if not pressing it.
2. [gml_GlobalScript_scr_saveprocess.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_saveprocess.gml) and [gml_GlobalScript_scr_saveprocess_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_saveprocess_ch1.gml) are changed to load the savestates if Q is pressed, and not otherwise, whenever the game is saved.
3. [gml_Object_obj_battleLayerHighlight_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_battleLayerHighlight_Draw_0.gml) and [gml_Object_obj_battleLayerHighlight_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_battleLayerHighlight_Step_0.gml) - I believe this is just to fix savestate crashes

# Crit practice

1. [gml_GlobalScript_scr_mnendturn.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_mnendturn.gml) and [gml_GlobalScript_scr_mnendturn_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_mnendturn_ch1.gml) - Code added to update stats at the end of a turn when inside crit practice mode.
2. [gml_GlobalScript_scr_monstersetup.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_monstersetup.gml) - Update ambyu-lance to have a lot of health in crit practice mode.
3. [gml_GlobalScript_scr_monstersetup_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_monstersetup_ch1.gml) - Update the placeholder enemy in Chapter 1 to have a lot of health in crit practice mode.
4. [gml_Object_obj_attackpress_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_attackpress_ch1_Create_0.gml) and [gml_Object_obj_attackpress_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_attackpress_Create_0.gml) - Setup the value for all the patterns, and add code to manipulate patterns when they are created.
5. [gml_Object_obj_heroparent_Alarm_1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_heroparent_Alarm_1.gml) and [gml_Object_obj_heroparent_ch1_Alarm_1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_heroparent_ch1_Alarm_1.gml) - Update stats when attack is finished
6. [gml_Object_obj_omawaroid_enemy_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_omawaroid_enemy_Step_0.gml) and [gml_Object_obj_placeholderenemy_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_placeholderenemy_ch1_Step_0.gml) - Make turns short in crit practice mode
7. [gml_Object_obj_time_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_time_Create_0.gml) and [gml_Object_obj_time_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_time_ch1_Create_0.gml) - Initialize
8. [gml_Object_obj_time_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_time_Draw_0.gml) and [gml_Object_obj_time_ch1_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_time_ch1_Draw_0.gml) - Draw stats

# TP controller
* [gml_Object_obj_battlecontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_battlecontroller_Step_0.gml) - Adds TP value toggler (max/min out)

# Mod label
1. [gml_GlobalScript_scr_windowcaption.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_windowcaption.gml) is changed to explicitly say in the window caption for Keucher mod.
2. [gml_GlobalScript_scr_windowcaption_ch1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_windowcaption_ch1.gml) is changed to say Keucher mod in the caption. Note: For a specific `global.tempflag[10]` value. Not sure what it does exactly.
3. [gml_Object_DEVICE_MENU_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_DEVICE_MENU_Draw_0.gml) and [gml_Object_DEVICE_MENU_ch1_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_DEVICE_MENU_ch1_Draw_0.gml) - Version name at the bottom changed to include Keucher mod.

# Unknown

* `scr_debugprint` has some extra code added. Not sure what exactly it is.
* In [gml_GlobalScript_scr_gamestart.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_gamestart.gml), the `global.cinstance` values were changed. I'm not sure what this does but I believe this is an automatic change.
* [gml_Object_obj_battlecontroller_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_battlecontroller_ch1_Create_0.gml) - `myfightreturntimer` is set, but I'm not sure what this does, looks like it just shortens a 15 frame timer to happen instantly.
* [gml_Object_obj_battlecontroller_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_battlecontroller_ch1_Step_0.gml) - Unsure what the things added here do.
* [gml_Object_obj_ch2_scene32_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_ch2_scene32_Step_0.gml) - Unknown Plot update
* [gml_Object_obj_chaseenemy_ch1_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_chaseenemy_ch1_Draw_0.gml) - Removes a rectangle from the chase enemy?
* [gml_Object_obj_cutscene_master_Draw_64.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_cutscene_master_Draw_64.gml) - I think this is just the debug profiler crash fix, but done in an unusual way.
* [gml_Object_obj_darkcontroller_ch1_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_ch1_Draw_0.gml) - Unknown
* [gml_Object_obj_darkcontroller_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Step_0.gml) - Many unknowns at the start, and the makecaterpillar code at the bottom
* [gml_Object_obj_darkcontroller_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_darkcontroller_Draw_0.gml) - Unknown
* [gml_Object_obj_forcefield_Other_10.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_forcefield_Other_10.gml) - Forcefield message is changed for unknown reason.
* [gml_Object_obj_joker_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_joker_ch1_Step_0.gml) and [gml_Object_obj_king_boss_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_king_boss_ch1_Step_0.gml) - Boss practice code for exact functionality unknown
* [gml_Object_obj_king_boss_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_king_boss_ch1_Create_0.gml) - Unknown variable initialization
* [gml_Object_obj_legend_neo_Draw_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_legend_neo_Draw_0.gml) - Unknown
* [gml_Object_obj_mainchara_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_mainchara_Create_0.gml) and [gml_Object_obj_mainchara_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_mainchara_ch1_Create_0.gml) - Unknown initialization
* [gml_Object_obj_mouseSpawnSwitch_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_mouseSpawnSwitch_Step_0.gml) - Unknown

# Other
1. [gml_Object_obj_debugcontroller_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_debugcontroller_ch1_Create_0.gml) - Enable debug mode in Ch1
2. [gml_Object_obj_fountainkris_ch2_sideb_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_fountainkris_ch2_sideb_Create_0.gml) - darkcontroller not deactivated. Though, this might be unnecessary
3. [gml_Object_obj_time_ch1_Step_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_time_ch1_Step_0.gml) - Disable slowdown, add debug toggle
4. [gml_Object_obj_time_Step_1.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_time_Step_1.gml) - Lot of unknown things removed?

# Meme
* [gml_GlobalScript_scr_makecaterpillar.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_GlobalScript_scr_makecaterpillar.gml) - The code is changed so that Noelle always blushes when in the same party as Susie





[gml_Object_obj_debugcontroller_ch1_Create_0.gml](https://github.com/nhaar/keucher-mod/blob/main/src/mod/gml_Object_obj_debugcontroller_ch1_Create_0.gml)
(File)