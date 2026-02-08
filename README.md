# WindowsGSM.GroundBranch

🧩 WindowsGSM plugin that provides Ground Branch Dedicated server support

**PLEASE ⭐STAR⭐ THE REPO IF YOU LIKE IT! THANKS!**

![Ground Branch](images.png)

## WindowsGSM Installation:
1. Download WindowsGSM https://windowsgsm.com/
2. Create a Folder at a Location you want all Servers to be Installed and Run
3. Drag WindowsGSM.Exe into previously created folder and execute it

## Plugin Installation:
1. Download the latest release
2. Extract then Move **GroundBranch.cs** folder to **plugins** folder
3. **OR** Press on the Puzzle Icon in the left bottom side and install this plugin by navigating to it and select the Zip File
4. Click **[RELOAD PLUGINS]** button or restart WindowsGSM
5. Navigate to "Servers" and Click "Install Game Server" and find "Ground Branch Dedicated Server [GroundBranch.cs]"

## (Un)Official Documentation
🗃️ https://unofficialgroundbranchwiki.com/en/dedicated-servers/getting-started

## The Game
🕹️ https://store.steampowered.com/app/16900/GROUND_BRANCH/

## Dedicated Server Info
🖥️ https://steamdb.info/app/476400/info/

## Port Forwarding
- **7777** UDP - Default Game Port
- **27015** UDP - Default Query Port

You need to forward these ports on your router to allow external connections to your server.

## Available Params
All these params can be configured via WindowsGSM:

- `-Port={{port}}` - Server port (Change via WGSM settings)
- `-QueryPort={{queryport}}` - Query port for server browser (Change via WGSM settings)
- `-log` - Enable logging
- Additional parameters can be added via Server Start Param box (WGSM Edit button)

## Server Configuration
The server configuration files are located in:
```
GroundBranch\Saved\Config\WindowsServer\
```

### Game.ini Configuration
After first run, you can edit `Game.ini` to configure:
- **MaxPlayers** - Maximum number of players allowed on the server
- Additional game mode settings

### Basic Setup:
1. Install the server via WindowsGSM
2. Start the server to generate configuration files
3. Stop the server
4. Navigate to `GroundBranch\Saved\Config\WindowsServer\` folder
5. Edit `Game.ini` to customize your server settings
6. Restart the server

## Connecting to Your Server
Players can connect to your server by:
1. Opening Ground Branch
2. Going to Server Browser
3. Searching for your server name
4. **OR** using Direct Connect with your IP:Port (e.g., `192.168.1.100:7777`)

## How to Play with Friends Without Port Forwarding
Use a VPN service like ZeroTier:
1. Download ZeroTier and create a network
2. Install the client app and join your network
3. Create a static IP address for your host machine
4. Configure WGSM to use your ZeroTier IP address
5. Share your network ID with friends
6. After they join your network, they can connect using your ZeroTier IP (e.g., `10.123.17.1:7777`)
7. Enjoy!

## Troubleshooting

### Server Not Showing in Browser
- Verify ports are forwarded correctly
- Check firewall settings
- Make sure the server is running
- Try direct connect instead: `IP:Port`

### Connection Issues
- Verify your public IP address
- Ensure both game port and query port are forwarded
- Check that Windows Firewall isn't blocking the server

### Server Won't Start
- Verify all required redistributables are installed (VC++, DirectX)
- Check server console for error messages
- Ensure sufficient disk space
- Verify SteamCMD installation completed successfully

## Support
**Ground Branch Official**
- Steam Community: https://store.steampowered.com/app/16900/GROUND_BRANCH/

**WindowsGSM**
- Website: https://windowsgsm.com/
- Discord: TBA

## Give Love!
If this plugin helped you, consider:
- ⭐ Starring this repository
- 💖 Sharing with the community

## Author
Created with ❤️ by **Amnart**

![Profile](158065291.png)

## License
This project is licensed under the MIT License - see the LICENSE file for details.

---

**Note:** Ground Branch is a tactical shooter game developed by BlackFoot Studios. This is an unofficial plugin for WindowsGSM and is not affiliated with or endorsed by BlackFoot Studios.
