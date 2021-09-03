*This function does not support select difficulty and token cost, so choose it before turn this on*

- Mini-client or Web:
  - Windows: click and run `trials.bat`
  - Linux/Mac: run `./trials.sh` from terminal
- Steam (from 1.4.0):
  - Click and run: `steam.trials.bat`
  - Run from commandline: `java -jar BitHeroes.jar trials <loop_count> --steam`
  
Arguments:
> accept first argument as `loop count` is how many times to do Trials before exit

Supported flags:
- `--exit=X` means will exit after X secs if not completed, no matter how many loop remaining. Usage: `./trials.sh 10 --exit=1200` means will stop doing Trials after farmed 10 times or after 1200 seconds (20m), depends which condition completed first
- `--steam` for Steam client
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Test result
| OS | Trials on Mini-client 800x520 | Trials on Steam 800x480 |
| --- | --- | --- |
| Ubuntu 18.04 (development environment) | Work perfectly | N/A |
| Windows 10 x64 | Not tested | Not yet supported |
| Windows 7 x64 (on Virtual Box) | Not tested | Not yet supported |
| ~MacOS 10.14 High Sierra~ | Not work | Not work |