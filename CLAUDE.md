# Game-Client

> **Legacy, reference only.** This Kotlin/JavaFX client is being rewritten in C++ with Vulkan in `Game-Client-Cpp`. Don't fix or extend it. Use it as the spec for the screens, its FXML/CSS look, and the wire protocol. It does not build (see the TornadoFX gotcha below).

Desktop client for Project Machina, a hacking-sim game. It shows the player's virtual machines, software, processes, logs, hardware, an in-game "internet" browser and a hacked-machines database. It talks to the sibling `Game-Server` over TCP and loads web assets from `Project-Machine-WebServer`.

## Stack
- Kotlin JVM 1.6.0 targeting **JDK 17**, Gradle 7.3 wrapper, Kotlin DSL
- JavaFX 17 via `org.openjfx.javafxplugin` (base, graphics, fxml, web), **TornadoFX 2 (`no.tornado:tornadofx2:2.0.0-SNAPSHOT`)**, ControlsFX, JFoenix
- Netty 4.1 (TCP), Ktor client 1.6 (HTTP), Koin 3.1, kotlinx.serialization, Exposed + SQLite (cache), Kotlin scripting + Nashorn

## Modules (`settings.gradle.kts`, root project `GameClient`)
- `application`: entry point `com.client.application.Application` (a TornadoFX `App` showing `GameFrameView`). It starts Koin and connects `NetworkClient("127.0.0.1", 43595)`. The many `--add-opens/--add-exports` JVM args in `application/build.gradle.kts` are required by TornadoFX/JFoenix on JDK 17. Keep them.
- `javafx`: all UI and game logic.
  - `game/model/*`: TornadoFX view-models, one per feature (processes, software, logs, hardware, internet, hackeddb, …)
  - `game/ui/*`: Fragments/Views. Each has a matching `.fxml`/`.css` under `src/main/resources/com/client/game/ui/<feature>/`.
  - `packets/incoming|outgoing`: protocol handlers
  - `javafx/*`: reusable controls (`AddressField`, `InformationBox`, dialogs)
  - `scripting/`: in-game script actions
- `network`: Netty client, packet codec, `GameHttpClient`, `AssetManager`.
- `cache`: SQLite-backed asset cache (`SQLiteCache`, Exposed tables). NPC pages are gzip-compressed and PNGs are stored as-is.

## Commands
```
./gradlew build
./gradlew test
./gradlew :application:run      # needs Game-Server running on 127.0.0.1:43595
```
Log in as `javatar`. That is the only account the dev server accepts.

## Wire protocol (shared with Game-Server, so change both sides together)
- Outgoing (client → server): 1 ping, 2 VM command (`VmCommandMessage`: command string + remote flag), 3 logout, 4 widget change. Login uses opcode 0. Encoders must be registered in `packets/module.kt` (`outgoingPackets`).
- Incoming handlers in `packets/incoming` mirror the server's `PacketOpcodes.kt` (`Game-Server/game-engine/.../packets/outgoing/PacketOpcodes.kt`).
- Frames have a 4-byte length prefix.
- UI actions such as hide, install or bruteforce are sent as VM command strings. The server's `CommandManager` defines the valid command names and flags.

## Known gotchas
- `tornadofx2:2.0.0-SNAPSHOT` resolves from `mavenLocal()`/jitpack. A fresh machine may fail dependency resolution until TornadoFX 2 is installed locally or a published version is pinned.
- `InternetModel` loads NPC pages from `http://localhost:8080/npcs/...`. `Project-Machine-WebServer` now serves `/npcs` on **8085** (configurable). This client is left as it is. The C++ client targets `http://<host>:8085/npcs/<path>`.
- The server address is hard-coded in `Application.init()`.
- `cache-test/` is gitignored (local SQLite output from `SQLiteCacheTest`).
- Default branch is `master`.
