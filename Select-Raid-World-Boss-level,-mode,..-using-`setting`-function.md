*This is an utility for setting purpose only*

- Windows: run `setting.bat`
- Other OS: run `setting.sh`

you will go through an instruction to select which boss to fight on World Boss, which Raid and Raid mode to farm.

After completed configuration, settings will be saved into a file named `readonly.<profile_number>.user-config.properties`. That file will be managed by this `setting` utility, please do not change it manually.

| Option name | Key | Value kind | Meaning |
| --- | --- | --- | --- |
| Raid level | `ig.user.raid.level` | in range 1-13 | 1 = R1 (T4), 13 = R13 (T16) |
| Raid mode | `ig.user.raid.mode` | in range 1-3 | 1 = Normal, 2 = Hard, 3 = Heroic |
| World Boss level | `ig.user.world-boss.level` | in range 1-8 | 1 = Orlag Clan (T3-T12), 3 = Melvin Factory (T10-T11),... |

#### Sample output of this app
> 
> ** WARNING ** This is an utility for setting purpose only
> 
> Select profile number
> 
> (min 1, max 10)
> 
> ** Notice ** Please complete the above question first, otherwise bot will be hanged here!!!
> 
> 2
> 
> Going to load configuration from readonly.2.user-config.properties
> 
> Selected Raid level R13 (T16)
> 
> Selected Raid mode HARD
> 
> Selected World Boss Melvin Factory (T10-T11)
> 
> All Raid levels:
> 
> 1. R1 (T4)
> 
> 2. R2 (T5)
> 
> 3. R3 (T6)
> 
> 4. R4 (T7)
> 
> 5. R5 (T8)
> 
> 6. R6 (T9)
> 
> 7. R7 (T10)
> 
> 8. R8 (T11)
> 
> 9. R9 (T12)
> 
> 10. R10 (T13)
> 
> 11. R11 (T14)
> 
> 12. R12 (T15)
> 
> 13. R13 (T16)
> 
> Specific Raid level?
> 
> (See the list above. To skip and keep the current value, just leave this empty and press Enter)
> 
> ** Notice ** Please complete the above question first, otherwise bot will be hanged here!!!