*This function only supports clicking the ReRun button, that means you have to enter Dungeon/Raid manually, turn on the Auto and when the ReRun button appears, it will be automatically clicked*

- Mini-client or Web:
  - Windows: click and run `rerun.bat`
  - Linux/Mac: run `./rerun.sh` from terminal
- Steam:
  - Click and run: `steam.rerun.bat`
  - Run from commandline: `java -jar BitHeroes.jar rerun <loop_count> --steam`

Supported flags:
- `--exit=X` means will exit after X secs if not completed, no matter how many loop remaining. Usage: `./rerun.sh 100 --exit=3600` means will stop ReRun after clicked ReRun buttons 100 times or after 3600 seconds (1 hours), depends which condition completed first
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Notes:
- Automatically exit if can not detect the ReRun button within 15 minutes
- Automatically exit after detected the Reconnect button 
- Automatically re-active the Auto button if it been red for 60s
- Support click the arrow button when having a conversation
- Push notification to Telegram when detect Reconnect button (critical), not see ReRun within 15m (critical), exit (normal). But only works if you correctly configured Telegram

Test result
| OS | ReRun on Mini-client 800x520 | ReRun on Steam 800x480 |
| --- | --- | --- |
| Ubuntu 18.04 (development environment) | Work perfectly | N/A |
| Windows 10 x64 | Work perfectly | Basically good |
| Windows 7 x64 (on Virtual Box) | Work perfectly | Basically good |
| ~MacOS 10.14 High Sierra~ | Not work | Not work |