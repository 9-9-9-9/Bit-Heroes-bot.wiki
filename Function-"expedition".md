*This function does not support select badge cost, so choose it before turn this on*

Arguments for scripting mode:
> accept first argument as `loop count` is how many times to do Expedition before exit

Supported types:
- Idol Dimension
- Hallowed Dimension (since [1.6.1](https://github.com/9-9-9-9/Bit-Heroes-bot/releases/tag/release-1.6.1))
- Inferno Dimension (since [2.4.0](https://github.com/9-9-9-9/Bit-Heroes-bot/releases/tag/release-2.4.0))

Not yet supported types:
- Jammie Dimension
- Battle Bards

Supported flags:
- `--exit=X` means bot will exit after X secs if not completed, no matter how many loop remaining
- `--profile=X` specific configuration profile (contains which Expedition door to farm)
- `--shutdown` shutdown your computer after bot exit
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Test result
| OS | Expedition on Mini-client 800x520 | Expedition on Steam 800x480 | Expedition on Steam 800x520 (v2.0.0+) |
| --- | --- | --- | --- |
| Ubuntu 18.04 (development environment) | Works perfectly | N/A | N/A |
| Windows 10 x64 | Works perfectly | Works perfectly | Works perfectly |
| Windows 7 x64 (on Virtual Box) | Works perfectly | Works perfectly | Works perfectly |
| ~MacOS 10.14 High Sierra~ | Not work | N/A | N/A |