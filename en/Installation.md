# Installation

FlightAssistant is available on Fabric, Forge (1.20.1) and NeoForge (1.21.1). If your launcher has a built-in mod downloader, please use it, as it will take care of dependencies automatically. Otherwise, you can download FlightAssistant on these platforms:
* Modrinth: https://modrinth.com/mod/flightassistant
* GitHub (stable releases): https://github.com/Octol1ttle/FlightAssistant/releases
* CurseForge: https://www.curseforge.com/minecraft/mc-mods/flightassistant

For information on how to install mods, please consult the documentation for the mod loader you are using:
* Fabric: https://docs.fabricmc.net/players/
* NeoForge: https://docs.neoforged.net/user/docs/client

## Dependencies
Before you can launch the game, you must install additional mods:
* [Architectury API](https://modrinth.com/mod/architectury-api) - this mod provides us with APIs compatible on both mod loaders
  * If you're using Fabric, you also need to install [Fabric API](https://modrinth.com/mod/fabric-api)
* [YetAnotherConfigLib](https://modrinth.com/mod/yacl) - this mod is what powers FlightAssistant's configurability
* [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin) *(only on Fabric)* or [Kotlin for Forge](https://modrinth.com/mod/kotlin-for-forge) *(only for Forge & NeoForge)* - these mods add support for Kotlin, a programming language used by FlightAssistant

### Optional dependencies
* [Mod Menu](https://modrinth.com/mod/modmenu) *(only on Fabric)* - this mod adds a mod menu which you can use to access FlightAssistant's configuration