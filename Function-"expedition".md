*This function does not support select badge cost, so choose it before turn this on*

Arguments for scripting mode:
> accept first argument as `loop count` is how many times to do Expedition before exit

Supported types:
- Idol Dimension
- Hallowed Dimension (since [1.6.1](https://github.com/9-9-9-9/Bit-Heroes-bot/releases/tag/release-1.6.1))

Not yet supported types:
- Inferno Dimension
- Jammie Dimension
- Battle Bards

Supported flags:
- `--exit=X` means bot will exit after X secs if not completed, no matter how many loop remaining
- `--profile=X` specific configuration profile (contains which Expedition door to farm)
- `--shutdown` shutdown your computer after bot exit
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Test result
| OS | Expedition on Mini-client 800x520 | Expedition on Steam 800x480 |
| --- | --- | --- |
| Ubuntu 18.04 (development environment) | Not tested| N/A |
| Windows 10 x64 | Not tested | Work perfectly |
| Windows 7 x64 (on Virtual Box) | Work perfectly | Work perfectly |
| ~MacOS 10.14 High Sierra~ | Not work | Not work |