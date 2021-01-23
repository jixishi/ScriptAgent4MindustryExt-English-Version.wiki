## About this plugin
This plugin is a kotlin script (kts) loader for Mindustry server, with a series of common libraries and common scripts.  
There are also sister projects.
* A project for Bukkit https://github.com/way-zer/ScriptAgent4BukkitExt
* A version that can be run as a standalone program https://github.com/way-zer/ScriptAgentStandalone
## About the features
The loader (jar) itself does not have any real functionality, it is only responsible for loading and managing scripts.
All functions are implemented by scripts
## Installation
1. Download the pre-compiled jar and script package zip from the release
2. Place the jar in the config/mods folder and extract the script package to the config/scripts folder (create it yourself) (the init.kts script should be in the root of the scripts folder)
3. start the server (the first start will download the dependencies from the network, which will take a long time)
4. wait for the plugin to finish loading (the script will be compiled the first time it is run, this phase will take longer, the cache will be saved after compilation)
## Simple scripting
Please refer to the existing script example
## Self-compiling
See developer tutorial
## Default script package with commands
See repository for existing scripts
## Copyright
- Plugin Body: Reproduction and other use without permission is prohibited.
- Scripts: The scripts belong to the creator, and the repository scripts must be reproduced with a link to this page.