*This function does not support select difficulty and token cost, so choose it before turn this on*

Arguments for scripting mode:
> accept first argument as `loop count` is how many times to do Gauntlet before exit

Supported flags:
- `--exit=X` means bot will exit after X secs if not completed, no matter how many loop remaining
- `--shutdown` shutdown your computer after bot exit
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Test result
| OS | Gauntlet on Mini-client 800x520 | Gauntlet on Steam 800x480 |
| --- | --- | --- |
| Ubuntu 18.04 (development environment) | Work perfectly | N/A |
| Windows 10 x64 | Not tested | Not yet supported |
| Windows 7 x64 (on Virtual Box) | Not tested | Work perfectly |
| ~MacOS 10.14 High Sierra~ | Not work | Not work |