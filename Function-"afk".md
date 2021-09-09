> Since version 1.2.4
>
> Since version 1.4.0, supported all for Web and except Invasion for Steam and Expedition's Inferno, Hallowed, Jammie, Battle Bards for both Web and Steam
>
> Since version 1.6.0, supported all for Web and Steam **except Expedition's Inferno, Hallowed, Jammie, Battle Bards for both Web and Steam**

*This function does not support select level/mode, how many badge/ticket/... to consumes and can only everything by default so please chose everything first manually then use this*

Supported flags:
- `--pvp` do PVP
- `--boss` do world boss, but [must select world boss level](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Select-Raid-World-Boss-level,-mode,..-using-%60setting%60-function)
- `--gvg` do GVG
- `--invasion` do Invasion
- `--expedition` do Expedition
- `--trials` do Trials
- `--gauntlet` do Gauntlet
- `--raid` do Raid, but [must select raid level & mode](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Select-Raid-World-Boss-level,-mode,..-using-%60setting%60-function)
- `--all` do everything above
- `--exit=X` means bot will exit after X secs if not completed, no matter how many loop remaining
- `--profile=X` specific configuration profile (contains which Raid/World Boss to farm, which Raid mode Normal/Hard/Heroic to select)
- `--shutdown` shutdown your computer after bot exit
- `--ear` exit AFK if no more task to do (all out of turns and wait for resource generation)
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Notes:
- Automatically exit after detected the Reconnect button 
- Automatically re-active the Auto button if it been red for 60s
- Automatically press Yes when the game asks: "Are you still there?"
- Support click the arrow button when having a conversation
- Push notification to Telegram when detect Reconnect button (critical), not see ReRun within 15m (critical), exit (normal). But only works if you correctly configured Telegram

Test result
| OS | AFK on Mini-client 800x520 | AFK on Steam 800x480 |
| --- | --- | --- |
| Ubuntu 18.04 (development environment) | Work perfectly | N/A |
| Windows 10 x64 | Not tested | Work perfectly |
| Windows 7 x64 (on Virtual Box) | Not tested | Work perfectly |
| ~MacOS 10.14 High Sierra~ | Not work | N/A |