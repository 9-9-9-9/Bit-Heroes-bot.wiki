> Since [2.8.1](https://github.com/9-9-9-9/Bit-Heroes-bot/releases/tag/release-2.8.1)

> Since ~2.8.0~ (suspend in 2.8.0 due to bad configuration flow)

*This function is **Team** only and does not support select level or type of World Boss. Must enter the ready interface before start this bot*

Arguments for scripting mode:
> accept first argument as `loop count` is how many times to hunt boss before exit

> accept second argument as `minimum number of team members` is "Minimum number of team members required to Start hunting boss (otherwise bot will wait)". Eg: If you want to wait until your team has at least 3 members before start hunting world boss, fill it 3 here, etc...

> accept third argument as `Number of team members the World Boss supports` is "How many team members does the World Boss supports" (must fill it correctly and exactly). Eg: 3 (Netherworld, 3XT3RM1N4T10N, Brimstone Syndicate, Titans Attack, The Ignited Abyss), 4 (Melvin Factory, Nordic Dream), 5 (Orlag Clan)

Example for scripting mode:
> steam.bot.bat world-boss-team 1000 3 5 --alter-interval=500ms

Which means: start World Boss Team to hunt boss 1000 times, minimum number of team members required to start is 3 and the World Boss itself supports 5 team members. Set the scan&detect rate to 500ms (half a seconds) for faster processing (recommended flag for PC with not bad hardware)

Suggest for strong hardware PC:
- Use flag `--alter-interval=200ms` to increase scan & detect speed (default is 1800ms equals to 1.8 seconds)

Supported flags:
- `--exit=X` means bot will exit after X secs if not completed, no matter how many loop remaining
- `--shutdown` shutdown your computer after bot exit
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Beware: the timeout is 15 minutes, it means if it take more than 15m per any loop, bot will stop (loop decreasement upon bot clicking the ReGroup button)

Test result
| OS | WorldBoss on Mini-client 800x520 | WorldBoss on Steam 800x520 (v2.0.0+) |
| --- | --- | --- |
| Ubuntu 18.04 (development environment) | Works perfectly | N/A |
| Windows 10 x64 | Works perfectly | Works perfectly |
| Windows 7 x64 (on Virtual Box) | Works perfectly | Works perfectly |
| ~MacOS 10.14 High Sierra~ | Not work | N/A |