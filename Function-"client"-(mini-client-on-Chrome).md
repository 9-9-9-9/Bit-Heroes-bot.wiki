Steps:
1. Make sure you can play game on Google Chrome web browser at https://www.kongregate.com/games/Juppiomenz/bit-heroes
2. Press F12 to open Dev Tools
3. Go to Console tab of Dev Tools
4. Open file `prepare-mini-chrome-client.txt`
5. Paste the content into the Console tab
6. Copy the output into `user-config.properties` file, make sure to override the correct properties
7. Generate mini client using:
- Windows: run file `client.bat`
- Linux/Mac: run file `./client.sh` from terminal

Enjoy it
- Windows: click and run file `mini-game-on-chrome.bat`
- Linux/Mac: run file `./mini` or `./mini-game-on-chrome.sh` from terminal

Test result
| OS | Mini-client 800x520 |
| --- | --- |
| Ubuntu 18.04 (development environment) | Work perfectly |
| Windows 10 x64 | Work perfectly |
| Windows 7 x64 (on Virtual Box) | Work perfectly |
| MacOS 10.14 High Sierra | Work perfectly |