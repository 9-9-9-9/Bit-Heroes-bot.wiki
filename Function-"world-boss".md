*This function is solo only and does not support select level or type of World Boss, only select by default So which boss do you want to hit? Choose it before turn this on*

- Mini-client or Web:
  - Windows: click and run `world-boss.bat`
  - Linux/Mac: run `./world-boss.sh` from terminal
- Steam (from release 1.3.1):
  - Click and run: `steam.world-boss.bat`
  - Run from commandline: `java -jar BitHeroes.jar world-boss <loop_count> --steam`
  
Arguments:
> accept first argument as `loop count` is how many times to hunt boss before exit

Supported flags:
- `--exit=X` means will exit after X secs if not completed, no matter how many loop remaining. Usage: `./world-boss.sh 10 --exit=1200` means will stop farming boss after farmed 10 times or after 1200 seconds (20m), depends which condition completed first
- `--profile=X` specific configuration profile about which World Boss to farm
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Test result
| OS | WorldBoss on Mini-client 800x520 | WorldBoss on Steam 800x480 |
| --- | --- | --- |
| Ubuntu 18.04 (development environment) | Work perfectly | N/A |
| Windows 10 x64 | Not tested | Not tested |
| Windows 7 x64 (on Virtual Box) | Not tested | Work perfectly |
| ~MacOS 10.14 High Sierra~ | Not work | N/A |