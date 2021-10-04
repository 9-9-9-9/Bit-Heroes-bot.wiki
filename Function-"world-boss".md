*This function is solo only and does not support select level or type of World Boss, only select by default So which boss do you want to hit? Choose it before turn this on*

Arguments for scripting mode:
> accept first argument as `loop count` is how many times to hunt boss before exit

Supported flags:
- `--exit=X` means bot will exit after X secs if not completed, no matter how many loop remaining
- `--profile=X` specific configuration profile about which World Boss to farm
- `--shutdown` shutdown your computer after bot exit
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Test result
| OS | WorldBoss on Mini-client 800x520 | WorldBoss on Steam 800x480 | WorldBoss on Steam 800x520 (v2.0.0+) |
| --- | --- | --- | --- |
| Ubuntu 18.04 (development environment) | Works perfectly | N/A | N/A |
| Windows 10 x64 | Works perfectly | Works perfectly | Works perfectly |
| Windows 7 x64 (on Virtual Box) | Works perfectly | Works perfectly | Works perfectly |
| ~MacOS 10.14 High Sierra~ | Not work | N/A | N/A |