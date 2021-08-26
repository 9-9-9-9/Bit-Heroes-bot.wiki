| Name | Desc | Default | Applies to |
| --- | --- | --- | --- |
| `--help` | Print help message | No | All |
| `--exit=X` | Exit after X seconds, no matter how many turns remaining | No exit | ReRun + Fishing + WorldBoss |
| `--steam` | (Windows only) if you want to control Bit Heroes on Steam, with game resolution 800x480 | No (800x520) | ReRun + Fishing |
| `--web` | If you want to control Bit Heroes on Web/Mini-client, with game resolution 800x520 | Yes (800x520) | ReRun + Fishing + WorldBoss |
| `--debug` | Print debug messages | No print | All |
| `--mute` | Do not push notification to Telegram channel | Muted | All |
| `--img` | (for debugging purpose) Save images to `./out/<app_name>` directory | Not save | All |

How to use:
> java -jar BitHeroes.jar "function_name" "param1" ["param2"] [--flags]