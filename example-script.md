### Script properties
#### Common properties
Features of both scripts
```kotlin
@file:ImportByClass("mindustry.Vars") //Import a loaded library
//Import Maven dependencies (automatic download when can't find the cache , the dependencies will not be resolved)
@file:MavenDepends("de.tr7zw:item-nbt-api:2.2.0","https://repo.codemc.org/repository/maven-public/")
@file:ImportScript("") //Import other source code (often refer to the library outside the module library, the same life cycle as the script)
//Some attributes
name.set("Base Module")//Set current script name (for display purposes only)
val enabled:Boolean
sourceFile.get()//Get the current script source file (not recommended for abuse)
//Life cycle
onEnable{}
onDisable{}
```
#### init.kts(Module definition script)
Mainly responsible for extending the definition of subscripts and providing custom DSL  
Can be extended using extension functions (attributes) and DSLKey  
Within the lifecycle function, register or clean up for subscripts
```kotlin
import cf.wayzer.script_agent.mindustry.Helper.baseConfig
addLibraryByClass("mindustry.Vars")//Similar to ImportByClass, targeted for subscripts
addLibrary(File("xxxx"))//Import library files for subscripts
addLibraryByName("xxxx")//Provide names to find dependent libraries, for example: kotlin-stdlib
addDefaultImport("mindustry.Vars.*")//Add default import, no need for subscript import(cooperate with extension functions)
baseConfig()//Some basic extensions for Mindustry
generateHelper()//Generate metadata (runtime)

children.get() //Get all subscript instances
//Lifecycle functions related to subscripts
onBeforeContentEnable{script-> }
onAfterContentEnable{script-> }
onBeforeContentDisable{script-> }
onAfterContentDisable{script-> }
```
#### content.kts(Module content script)
The main bearer of business logic
```kotlin
module.get() //Get instance of module definition script (not recommended for abuse)
//interfaces for internals
import cf.wayzer.script_agent.MindustryMainImpl
Manager.scriptManager //Get Script Manager(not recommended for abuse)
MindustryMainImpl.clientCommand //commandHandler for client commands (not recommended for abuse)
MindustryMainImpl.serverCommand //commandHandler for console commands (not recommended for abuse)
//Mindustry basic extensions
this.PlaceHoldApi //Useful for sharing variables or exposing function interfaces across the entire plugin(don't expose classes out of lifecycle)
command(name,description,params="",type=Both){sender,arg->} //Register command (Type setting is client or background instruction, p==null when executed by console)
listen<Event>{e-> } //listen to Event
registerScheduleTask(name){firstRun->} //Register schedule tasks, the plugin manages an independent thread to run, does not start automatically
//Helper function
getScheduleTask(name).start(param) //Corresponds to registerAsyncTask
String.with(vararg vars):PlaceHoldContext //Convert string to PlaceHoldContext
Player?.sendMessage(text: PlaceHoldContext,type= MsgType.Message,time = 10f) //Send a message to the player, automatically handle the player variables, if the player is null, the console
broadcast(text:PlaceHoldContext, type= MsgType.Message, time10f, quite = false, players = Vars.playerGroup) //Broadcast message (quite: whether hidden from the console)
```