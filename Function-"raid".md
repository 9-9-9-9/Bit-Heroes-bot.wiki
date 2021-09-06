Arguments for scripting mode:
> accept first argument as `loop count` is how many times to do Raid before exit

Supported flags:
- `--exit=X` means will exit after X secs if not completed, no matter how many loop remaining. Usage: `./world-boss.sh 10 --exit=1200` means will stop farming boss after farmed 10 times or after 1200 seconds (20m), depends which condition completed first
- `--profile=X` specific configuration profile about which Raid to farm
- `--shutdown` shutdown your computer after bot exit
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Test result
| OS | Raid on Mini-client 800x520 | Raid on Steam 800x480 |
| --- | --- | --- |
| Ubuntu 18.04 (development environment) | Work perfectly | N/A |
| Windows 10 x64 | Not tested | Not tested |
| Windows 7 x64 (on Virtual Box) | Not tested | Not tested |
| ~MacOS 10.14 High Sierra~ | Not work | N/A |