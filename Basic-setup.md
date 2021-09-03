1. [Install Java 8](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html)
- JRE 8 for users
- JDK 8 for developers
2. (Developers only) [Install Maven](https://maven.apache.org/install.html)
3. [Install Google Chrome](https://www.google.com/chrome)
4. Play game on web version at https://www.kongregate.com/games/Juppiomenz/bit-heroes using Google Chrome
5. Make a screenshot and paste/open it using Paint (on Windows) or something like that on other OSes
6. Point to the top left corner of the in-game screen to find out it's coordinate
![get x,y](https://drive.google.com/uc?export=view&id=1pzNrnLDnoDU7K55M5BbWXCDL1EQIDetz)
7. Open `user-config.properties` file
8. Update value of `offset.screen.x` and `offset.screen.y`. For example, based on the above picture, we have:
- `offset.screen.x=206`
- `offset.screen.y=284`
9. Save file after modified

- On Ubuntu 18.04, usually `x=0` and `y=57` when using mini client of Google Chrome
- On Windows 10, usually `x=8` and `y=31` when using mini client of Google Chrome
- On Windows 7, usually `x=4` and `y=24` when using mini client of Google Chrome or `x=7` and `y=30` when using Steam client
- On MacOS 10.14, usually `x=0` and `y=45` when using mini client of Google Chrome

Why have to do that? To optimize performance of this bot, I use some hard-coded relative coordinate and only scan specific screen rectangle.

#### From version [1.4.0](https://github.com/9-9-9-9/Bit-Heroes-bot/releases/tag/release-1.4.0), JNA was added and it helps detect game screen offset automatically so you may not need to update those values