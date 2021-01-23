## Development General Description
This plugin script is based on kts, the syntax is kotlin, and the runtime environment is jvm.  
Development tools use IDEA, import this repository, will have the script syntax highlighting and code hint ability  
IDEA can check most of the syntax errors when developing, other IDEs support kts poorly, basically no code hinting ability  
* Can not rely on IDE, pure hand knocking big brother, you can upload directly to the server, the plug-in will show compiled information when loaded *
# # compile by yourself
* . /gradlew buildPlugin compile plugin (loader)
* . /gradlew scriptsZip Package scripts
Files are generated in build/libs and build/distributions
## Scripts directory structure
- cache holds the script build cache, or other cache contents
- data holds persistent data (configuration files or database files)
- main.init.kts module definition file
- main module root directory
  - lib module library (a series of kt source files can be placed inside, which will be loaded with the module compilation)
  - .metadata module metadata (for IDE and other compilers to analyze and compile, automatically generated at runtime)
  - xxxx.content.kts General content scripts (can also be placed in subdirectories)


## Script structure and relationship
This plugin defines two kinds of kts scripts

### Module definition script init.kts
represents a module
* Can integrate parent module @file:DependsModule
* Also defines some helper library module.lib packages for the child scripts, which are compiled and loaded together with the module definition
* Add default import for subscripts addDefaultImport
* Import third-party libraries for the subscript addLibraryByClass addLibrary addLibraryByName
* Monitor subscript lifecycle onBeforeContentEnable onAfterContentEnable onBeforeContentDisable onAfterContentDisable
* Generate .metadata to aid IDE development generateHelper()
#### Internal implementation information
Implementation on InitScript->IInitScript->IContentScript->IBaseScript, determine IInitScript can  
inherited from IContentScript, so it can be used as a content script, but please do not abuse, the module should only do module definition related
Module definition scripts are loaded using a custom ModuleClassLoader, Class shared with other modules.  
Third-party libraries imported by the module, the script itself, and classes in the helper libs are loaded by the ModuleClassLoader.  
The current module (IInitScript) can be obtained using Class<*>.getContextModule().  

### Common content script content.kts
Used to implement a specific function, placed in the module directory (or a subdirectory other than lib)  
* Get the current module this.module
* Get the unique ID of the current script this.id
* set script name this.name = "xxx" (also represents module name)
* Get the current source file this.sourceFile
* lifecycle functions onEnable{} onDisable{}
* Import third-party libraries separately @file:MavenDepends @file:ImportByClass
* Import other kt source code @file:ImportScript (module imports all libs by default)
#### About the lifecycle
The code under the root level will be executed in the Load phase, when some definitions, settings, declarations should be made (e.g., make module definitions, define configuration items, register directives, listen for events, expose interfaces)   
onEnable will be called in the enable phase, after onEnable, the script is really enabled (e.g. start Worker, open Web port, initialize runtime data)  
onDisale will be called at the disable stage, when the relevant resources should be recycled (the interfaces provided by the concurrent and parent modules generally have automatic recycling, so it does not matter)  
  onDisable can also be declared within onEnable (e.g. after onEnable successfully opens the web server, register onDisable to close the server)
#### internal implementation information
Content scripts also have their own Classloader, the parent is ModuleClassLoader. class is not shared between different content scripts.  
But it is possible to use the Class of all modules through the parent ModuleClassLoader  


## Development tips
Each time the ClassLoader is started is different from the old instance, the loaded Class will be treated as a different Class, so please do not pass the Class to the external interface to hold, if it has been passed, it must be recycled in onDisable (even using reflection)  
scripts can declare object and class, but internal can not directly access the script members, there is no internal this object (IDE prompt is wrong), if you want to do so, you can use innner class instead of class, use val variables instead of object use

## About the versatility of multi-platform scripts
* coreLibrary module is designed to be platform-independent, all modules that directly depend on it should be made platform-independent
* coreXXXX(coreMindustry) for the corresponding platform implementation, for the sub-script through the corresponding platform interface, and the platform-related modules should inherit from this (or main)   
* main module, all platform main modules should inherit directly from coreXXXX and not add any additional interfaces, no module content scripts should be placed under this module by default

*** Translated with www.DeepL.com/Translator (free version) ***

