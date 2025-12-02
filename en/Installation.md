FlightAssistant is available on Fabric, Forge (1.20.1) and NeoForge (1.21.1). If your launcher has a built-in mod downloader, it is recommended to use it - dependencies will be handled automatically.

Otherwise, you can download FlightAssistant manually from one of the following platforms:

<a href="https://modrinth.com/mod/flightassistant">
  <img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3.2.0/assets/cozy/available/modrinth_vector.svg"></a>
<a href="https://github.com/Octol1ttle/FlightAssistant/releases">
  <img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3.2.0/assets/cozy/available/github_vector.svg"></a>
<a href="https://www.curseforge.com/minecraft/mc-mods/flightassistant">
  <img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3.2.0/assets/cozy/available/curseforge_vector.svg"></a>
<br><br>

For general instructions on installing mods, refer to the documentation for your mod loader:
* Fabric: https://docs.fabricmc.net/players/
* Forge & NeoForge: https://docs.neoforged.net/user/docs/client

## Dependencies
Before launching the game, you must install the following required mods:
* [Architectury API](https://modrinth.com/mod/architectury-api) - provides cross-loader APIs
  * If you're using Fabric, you also need to install [Fabric API](https://modrinth.com/mod/fabric-api)
* [YetAnotherConfigLib](https://modrinth.com/mod/yacl) - powers FlightAssistant's config screen
* Kotlin Runtime - these mods provide Kotlin support, which FlightAssistant is written in:
  * [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin) *(Fabric only)*
  * [Kotlin for Forge](https://modrinth.com/mod/kotlin-for-forge) *(only for Forge & NeoForge)*

### Optional dependencies
* [Mod Menu](https://modrinth.com/mod/modmenu) *(only on Fabric)* - adds an in-game mod list which you can use to open FlightAssistant’s settings