*This function only supports clicking the ReRun button, that means you have to enter Dungeon/Raid manually, turn on the Auto and when the ReRun button appears, it will be automatically clicked*

Supported flags:
- `--exit=X` means bot will exit after X secs if not completed, no matter how many loop remaining
- `--shutdown` shutdown your computer after bot exit
- [Global flags](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Application-flags)

Notes:
- Automatically exit if can not detect the ReRun button within 15 minutes
- Automatically exit after detected the Reconnect button 
- Automatically re-active the Auto button if it been red for 60s
- Support click the arrow button when having a conversation
- Push notification to Telegram when detect Reconnect button (critical), not see ReRun within 15m (critical), exit (normal). But only works if you correctly configured Telegram

Test result
| OS | ReRun on Mini-client 800x520 | ReRun on Steam 800x480 | ReRun on Steam 800x520 (v2.0.0+) |
| --- | --- | --- | --- |
| Ubuntu 18.04 (development environment) | Works perfectly | N/A | N/A |
| Windows 10 x64 | Works perfectly | Works perfectly | Works perfectly |
| Windows 7 x64 (on Virtual Box) | Works perfectly | Works perfectly | Works perfectly |
| ~MacOS 10.14 High Sierra~ | Not work | N/A | N/A |