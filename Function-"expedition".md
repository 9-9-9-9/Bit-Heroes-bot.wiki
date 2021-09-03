*This function does not support select badge cost, so choose it before turn this on*

- Mini-client or Web:
  - Windows: click and run `expedition.bat`
  - Linux/Mac: run `./expedition.sh` from terminal
- Steam (from 1.4.0):
  - Click and run: `steam.expedition.bat`
  - Run from commandline: `java -jar BitHeroes.jar expedition <loop_count> --steam`
  
Arguments:
> accept first argument as `loop count` is how many times to do Expedition before exit

Supported flags:
- `--exit=X` means will exit after X secs if not completed, no matter how many loop remaining. Usage: `./invasion.sh 10 --exit=1200` means will stop doing Invasion after farmed 10 times or after 1200 seconds (20m), depends which condition completed first
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Test result
| OS | Expedition on Mini-client 800x520 | Expedition on Steam 800x480 |
| --- | --- | --- |
| Ubuntu 18.04 (development environment) | Not tested| N/A |
| Windows 10 x64 | Not tested | Not tested |
| Windows 7 x64 (on Virtual Box) | Work perfectly | Work perfectly |
| ~MacOS 10.14 High Sierra~ | Not work | Not work |