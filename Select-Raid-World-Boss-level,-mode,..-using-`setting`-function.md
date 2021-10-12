*This is an utility for setting purpose only*

- Windows: run `setting.bat`
- Other OS: run `setting.sh`

you will go through an instruction to select which boss to fight on World Boss, which Raid and Raid mode to farm, which Expedition door to enter, which target to select in PVP.

After completed configuration, settings will be saved into a file named `readonly.<profile_name>.user-config.properties`. That file will be managed by this `setting` utility, please do not change it manually.

| Option name | Key | Value kind | Meaning | Can leave empty and select at run time |
| --- | --- | --- | --- | --- |
| Raid level | `ig.user.raid.level` | in range 1-13 | 1 = R1 (T4), 13 = R13 (T16) | No |
| Raid mode | `ig.user.raid.mode` | in range 1-3 | 1 = Normal, 2 = Hard, 3 = Heroic | No |
| World Boss level | `ig.user.world-boss.level` | in range 1-8 | 1 = Orlag Clan (T3-T12), 3 = Melvin Factory (T10-T11),... | No |
| Expedition door to enter | `ig.user.expedition.place` | in range 1-4 | for example in Idol Dimension, 1 = Blublix (first door) and 4 = Astamus (final door) | Yes |
| (2.3.0+) Target to select in PVP | `ig.user.pvp.target` | in range 1-4 | 1 = first line, 4 = 4th line | Yes (default to select first line as usual) |

From [2.3.0+](https://github.com/9-9-9-9/Bit-Heroes-bot/releases/tag/release-2.3.0), you can select target to fight in PVP (1st/2nd/3rd/4th line). To do this, run `setting.bat` (or setting.sh), if not specified, default select first line as usual. To prevent wrong targeting and un-expected loss on other target-selectable ranking like GVG...(which having the same target-selection method) while doing AFK, **this feature works and only works** when bot itself attends to PVP by selecting the PVP icon (top left of game screen). That means if you select the PVP icon yourself or enter PVP before bot click etc.., it only select the first line as target as default

#### Sample output of this app
** WARNING ** This is an utility for setting purpose only
>
> 
>
> 
>
> ==================================
>
> Existing profiles:
>
>   1
>
>   2
>
> 
>
> Which profile do you want to edit?
>
> (You can select an existing profile to edit or specify a new profile by typing a new name)
>
> ** WARNING ** Please complete the above question first, otherwise bot will be hanged here!!!
>
> for_t4
>
> 
>
> 
>
> ==================================
>
> All Raid levels:
>
>    1. R1 (T4)
>
>    2. R2 (T5)
>
>    3. R3 (T6)
>
>    4. R4 (T7)
>
>    5. R5 (T8)
>
>    6. R6 (T9)
>
>    7. R7 (T10)
>
>    8. R8 (T11)
>
>    9. R9 (T12)
>
>   10. R10 (T13)
>
>   11. R11 (T14)
>
>   12. R12 (T15)
>
>   13. R13 (T16)
>
> Specific Raid level?
>
> (See the list above. To skip and keep the current value, just leave this empty and press Enter)
>
> ** WARNING ** Please complete the above question first, otherwise bot will be hanged here!!!
>
> 1
>
> 
>
> 
>
> ==================================
>
> All Raid's difficulty mode:
>
>    1. NORMAL
>
>    2. HARD
>
>    3. HEROIC
>
> Specific Raid mode?
>
> (See the list above. To skip and keep the current value, just leave this empty and press Enter)
>
> ** WARNING ** Please complete the above question first, otherwise bot will be hanged here!!!
>
> 2
>
> 
>
> 
>
> ==================================
>
> All World Boss levels:
>
>    1. Orlag Clan (T3-T12)
>
>    2. Netherworld (T3-T13)
>
>    3. Melvin Factory (T10-T11)
>
>    4. 3XT3RM1N4T10N (T10-T11)
>
>    5. Brimstone Syndicate (T11-T12)
>
>    6. Titans Attack! (T11-T16)
>
>    7. The Ignited Abyss
>
>    8. The Wolf's Deception (T13-T16)
>
> Specific World Boss level?
>
> (See the list above. To skip and keep the current value, just leave this empty and press Enter)
>
> ** WARNING ** Please complete the above question first, otherwise bot will be hanged here!!!
>
> 1
>
> 
>
> 
>
> ==================================
>
> Your setting:
>
>   HARD mode of raid R1 (T4)
>
>   world boss Orlag Clan (T3-T12)
>
> Do you want to save the above setting into profile name 'for_t4' ?
>
> (Press Y/N then enter)
>
> ** WARNING ** Please complete the above question first, otherwise bot will be hanged here!!!
>
> y
>
> Saved successfully