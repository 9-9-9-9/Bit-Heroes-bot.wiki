Arguments for scripting mode:
> accept first argument as `loop count` is how many times to do Raid before exit

Supported flags:
- `--exit=X` means bot will exit after X secs if not completed, no matter how many loop remaining
- `--profile=X` specific configuration profile about which Raid to farm
- `--shutdown` shutdown your computer after bot exit
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Test result
| OS | Raid on Mini-client 800x520 | Raid on Steam 800x480 | Raid on Steam 800x520 (v2.0.0+) |
| --- | --- | --- | --- |
| Ubuntu 18.04 (development environment) | Works perfectly | N/A | N/A |
| Windows 10 x64 | Works perfectly | Works perfectly | Works perfectly |
| Windows 7 x64 (on Virtual Box) | Works perfectly | Works perfectly | Works perfectly |
| ~MacOS 10.14 High Sierra~ | Not work | N/A | N/A |