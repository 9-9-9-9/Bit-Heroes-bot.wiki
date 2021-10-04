1. [Install Java 8](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html)
- JRE 8 for users
- JDK 8 for developers
2. (Developers only) [Install Maven](https://maven.apache.org/install.html)
3. [Install Google Chrome](https://www.google.com/chrome)
4. That's all, now you can launch bot:
- `steam.bot.bat` for Steam client on Windows
- `web.bot.bat` for [Mini-client](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Function-%22client%22-(mini-client-on-Chrome)) on Windows
- `web.bot.bat` for playing on Web on Windows ([Require specify game window's screen coordinate! Read more here](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Manually-setting-game-screen-coordinate))
- `./bot.sh` for [Mini-client](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Function-%22client%22-(mini-client-on-Chrome)) on Linux/MacOS
- `./bot.sh` for playing on Web on Linux/MacOS ([Require specify game window's screen coordinate! Read more here](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Manually-setting-game-screen-coordinate))
-  or from command line: `java -jar BitHeroes.jar`

This bot use Image detecting so in order to optimize performance of this bot, I use some hard-coded relative coordinate and only scan specific screen rectangle. From Bit Heroes bot version 1.4.0 toward, JNA was added to support automatically detect game screen offset, but if the bot doesn't works correctly (can check by adding `--debug` flag), you have to [set the game screen coordinate manually](https://github.com/9-9-9-9/Bit-Heroes-bot/wiki/Manually-setting-game-screen-coordinate)