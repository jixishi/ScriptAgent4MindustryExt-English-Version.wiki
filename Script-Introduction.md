This page is only a general introduction, please refer to /sa info and source code for details

## coreLibray cross-platform scripting core library
### lib (some development Api, user can ignore)
* PlaceHoldApi global variable Api, related to the text containing the variable, the variable can be used by all scripts
* ~~AsyncApi AsynchronousApi~~ (deprecated, all concurrent processes are available directly within all scripts)
* ColorApi cross-platform text color abstraction
* CommandApi Cross-platform command abstraction
* ConfigApi script configuration item Api, use ``val xxxx by config.key("default value", "sample configuration item")`` in scripts
* DataBaseApi database abstraction Api (based on exposed library)
* ~~ DataStore MVStore implementation of persistent storage Api~~ (based on ecological considerations, switch to database)
### Script
* h2DB h2 database, the default database storage (other database, please modify this file)
* controlCommand script control command
  - /sa list [module] List all modules or scripts within modules
  - /sa reload <id> reload the specified script or module
  - /sa load <path> Load a new script (path is the path to the relative scripts, with extensions)
* infoCommand Script information command
  - /sa info <id> Query the specified script for information (script-defined configuration items and global variables)
* configCommand Configuration item command
  - /sa config help View help
  - /sa config reload Reload configuration file
  - /sa config <configuration> set <value> Set configuration value (use configuration file for complex structures)
  - /sa config <config> write Write the default values to the configuration file
  - /sa config <configuration> reset Restore default values (remove default values from configuration file)

## coreMindustry Platform core
Take over the coreLibrary module and interface to the platform
* IContentScript.listen<T>{} Listens for game events (auto-cancel)
* IContentScript.command(name,description,param,type){arg,p->} Register command(auto-cancel)
* broadcast(text,type,time,quite) Broadcast message(quite is not output console)
* Player?.sendMessage(text,type,time) Send message to player (null means want to send to console)

## main module
Extensions are available on demand
* variables Register some Mindustry global variables (basic)
* scorebroad extension: in-game scoreboard functionality
  - /broad switch scoreboard
* spawnMod extension: unit summoning
  - /spawn [type ID=listed] [team ID, default is sharded] [number=1]
* pixelPicture extension: pixelPicture
  - /pixel [fileName] Draw pixel pictures (available to admins)
* goServers extension: cross-service transfer
  - /go [server] Transfer to other servers (unfilled will show the list of available servers)
* helpfulCommand extension: some commands
  - /showColor shows all the colors that come with the game

## mirai module
mirai is the qq bot library, this plugin accesses this library through the module, you can link the game with the bot  
Please check /sa info mirai for module information
* simple robot use example (simple reply hello, and attached and welcome newcomers)
* status provides the function to get the "server status" in the group
* broadcastToGroup provides the ability to send active messages to the group (can be used by other scripts)
* codeSender with wayzer module's account binding 

## wayzer module
Ported from https://github.com/way-zer/MyMindustryPlugin插件  
 ### Ported functionality:
 * (maps) better Maps,GameOver,ChangeMap | better map management system (new support for network maps)
 * (admin) independent Admin System | independent admin system
 * (playerInfo) extend variables for PlayerInfo | extend info related variables
 * (ext/vote) Vote System includes: changeMap gameOver skipWave kick rollBack | Vote System (changeMap,surrender,skipWave,kick,rollback)
 * (ext/autoHost) autoHost after startup | autoHost after startup
 * (ext/autoSave) autoSave every 10 minutes | autoSave(10 minutes)
 * (ext/welcomeMsg) join Welcome | Welcome message to the service
 * (ext/alert) alert per interval | timed rotation announcement
 * (ext/betterTeam) | Better PVP team management, admin forced team changes and observer support
 * (ext/pvpProtect) pvp protect time | opening pvp protection feature
 * (ext/serverStatus) /status | Get server status
 * (ext/reGrief/unitLimit) limit units pre team | Limit the total number of units per team
### New features
 * (user/profileBind) user token generate,check and user bind | account token generate,check and user bind
 * (user/level) user exp/level system | user experience level system
 * (user/achievement) user achievement system | user achievement system
 * (user/infoCommand) get profile info /info /mInfo(server) | /info command (view personal information)
 * (ext/mapInfo) | Show map information in-game
 * (ext/mapSnap) /mapSnap | Save a snapshot of the map to data/mapSnap
 * (ext/reGrief/history) get tile action history | Get the action history of a
### Unported functions
Considering the actual usage, do not port for now
 * TODO: (ext/lang)
 * TODO: (ext/reGrief/reactor)
 * TODO: (ext/special/builderRobot)
*** Translated with www.DeepL.com/Translator (free version) ***

