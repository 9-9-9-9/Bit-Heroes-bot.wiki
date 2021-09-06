For a full list of supported flags for each bot function, please run `help.bat` (Windows) or `help.sh` (Linux/MacOS)

| Name | Desc | Default | Applies to |
| --- | --- | --- | --- |
| `--help` | Print help message | No | All |
| `--exit=X` | Exit after X seconds, no matter how many turns remaining | No exit | ReRun + Fishing + WorldBoss + Raid |
| `--shutdown` | Shutdown your computer within 2 minutes after program exited. Should combines with flag `--exit` | No shutdown | ReRun + Fishing + PVP + WorldBoss + Raid + GVG + Invasion + Expedition + Trials + Gauntlet |
| `--steam` | (Windows only) if you want to control Bit Heroes on Steam, with game resolution 800x480 | No (800x520) | ReRun + Fishing + AFK + PVP + World Boss + Raid + GVG + Expedition + Trials + Gauntlet |
| `--web` | If you want to control Bit Heroes on Web/Mini-client, with game resolution 800x520 | Yes (800x520) | ReRun + Fishing + AFK + PVP + World Boss + Raid + GVG + Invasion + Expedition + Trials + Gauntlet |
| `--profile=X` | Specific configuration profile (contains which Raid/World Boss to farm, which Raid mode Normal/Hard/Heroic to select). Configure it by using [function `setting`](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Select-Raid-World-Boss-level,-mode,..-using-%60setting%60-function) | None | AFK + World Boss + Raid |
| `--debug` | Print debug messages | No print | All |
| `--mute` | Do not push notification to Telegram channel | Muted | All |
| `--img` | (for debugging purpose) Save images to `./out/<app_name>` directory | Not save | All |

How to use:
> java -jar BitHeroes.jar "function_name" "param1" ["param2"] [--flags]