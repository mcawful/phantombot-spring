
# PhantomBot on Spring Boot

![Java CI](https://github.com/mcawful/phantombot-spring/actions/workflows/ci.yml/badge.svg)
[![GitHub license](https://img.shields.io/github/license/mcawful/phantombot-spring)](LICENSE)

A proof of concept: [**PhantomBot**](https://github.com/PhantomBot/PhantomBot), the Twitch chat bot, restructured on Spring Boot
and Gradle. It is the same bot: the same commands, panel, pages, settings, database and scripts. What changed is how it is built,
organized and tested. It shows what PhantomBot looks like as a Spring Boot project, and what that costs and gains.

> [!IMPORTANT]
> This is an unofficial experiment, not a replacement for PhantomBot. To run a bot for your channel, use the
> [official PhantomBot](https://github.com/PhantomBot/PhantomBot). This version is not supported by the PhantomBot team: please
> do not ask about it on the PhantomBot Discord or issue tracker.

It is based on PhantomBot v3.24.7.0. There are no releases or published images; build it from source as described below.

## What is different

- **Java:** runs on Java 25 instead of 17, with Java 25 runtimes included. There is no runtime for 32-bit ARM, since Eclipse
  Temurin has no Java 25 build for it.
- **Build:** Gradle (with the wrapper) instead of Ant and Ivy, in the standard `src/main/java` layout, so any Java IDE imports it
  directly. Unused classes, language keys and web files were removed.
- **Application:** the bot runs as a Spring Boot application. Its parts are Spring beans with constructor injection, created when
  the bot starts, instead of static singletons, split into services by feature (Twitch sign-in, chat connection, command dispatch,
  panel users, passkeys, console commands, database, backups, update checks), and they start and stop in a fixed order.
- **Web server:** Spring WebFlux on Reactor Netty, with Spring Security for sign-in, instead of a hand-written Netty server. The
  pages, the API, Bot Setup and OAuth are controllers; the panel's websocket actions are separate classes.
- **Database:** connections are pooled with HikariCP, related writes (such as a panel user and its passkeys) run in one Spring
  transaction, and jOOQ 3.21 is set up through Spring Boot. MySQL needs version 8.4 or newer, and MariaDB 11.8 or newer (upstream
  takes MariaDB 10.11).
- **Settings:** each area has a typed settings class, and a test keeps them in step with the generated Bot Setup page. Saving the
  Twitch Client ID or Secret there now gets a new app token right away.
- **Errors:** a failing background task is logged instead of disappearing, and a database that can not be opened ends the bot
  with a message instead of leaving it hanging.
- **Secrets in logs:** passwords and tokens are kept out of the logs, debug output and request logs.
- **Tests:** about 440 unit and contract tests, 50 database tests on H2 and SQLite, and 300 integration tests, which start real
  bots in temporary folders and check every web route with every kind of sign-in, the websockets, the database stores, the console
  commands, and the startup and shutdown order. Upstream has no tests.
- **Fixes:** a number of upstream bugs are fixed here, among them `!blacklist add` and `remove`, `!notice addgame`, the VIP flag
  being set backwards, refreshed tokens not being saved after a save on the OAuth page, console setup commands losing their
  answers, script timers running on after the database closed at shutdown, the bot and broadcaster not being looked up again after
  a settings save, a `restartcmd` of several words running only its first word outside Windows, points and other counters
  losing changes made at the same moment, a new database on a MySQL or MariaDB server where the same user already has another
  bot's database getting none of its tables, MySQL backups being named `mariadb`, and `dumpthreads` writing a heap dump.

## What stays the same

- The commands, the panel, the overlay and player pages, and every web address.
- `botlogin.txt` and the database: an existing bot's `config` folder can be used as it is (see below); a MySQL or MariaDB server
  must meet the versions under Requirements.
- Every `$` global and event hook that scripts use. Custom scripts keep working unless they name the bot's Java classes through
  `Packages` or call `instance()`; see [Updating custom scripts](docs/guides/content/developerdocs/scriptmigration.md).

## Performance

Measured against upstream v3.24.7.0 with throwaway bots in Docker on the same four CPU cores:

| | This version | Upstream |
|---|---|---|
| Startup, Docker image | 3.3 s | 3.6 s |
| Startup, class data sharing archive (see below) | 4.0 s | |
| Memory, idle | about 300-320 MB | about 180-190 MB |
| Memory, after a load test | 454-477 MB | 513-516 MB |

Requests per second, as a share of upstream's:

| | 1 client | 16 clients |
|---|---|---|
| Pages and scripts with gzip (browsers, OBS) | 0.98-1.07 | 1.04-1.12 |
| Pages and scripts without gzip | 0.86-0.91 | 0.97-1.02 |
| `/presence`, `/authcheck` | 0.88-0.89 | 1.06-1.15 |
| Panel websocket messages | 0.72 | 0.83 |

The single-client difference is a fraction of a millisecond per request: the cost of Spring's web layer, and of running panel
actions off the web server's I/O thread so that a slow one does not hold up other connections. Running that work on virtual
threads let the bot handle 9-12% more panel websocket messages and 2-4% more requests for the signed-in panel page at 16 clients,
but it is not used: SQLite waits for a locked database inside its native code, which holds a virtual thread's carrier, so a few
such waits stopped every other request.

Starting takes about half again as much processor time as upstream (8.7 s against 5.9 s, spread over the cores), for
Spring itself and because every part of the bot is created at startup. Two kinds of cache shorten the wait. The Docker image
comes with an ahead-of-time cache (`PhantomBot.aot`). A bot run from the `dist` folder or its zip makes a class data sharing
archive (`PhantomBot.jsa`) in the background on its first start; later starts use it and are about two seconds faster.

## Requirements

Java 25, where upstream PhantomBot uses Java 17. The built bot includes Java 25 runtimes for Windows 10 and later (x64), macOS
(Apple silicon) and Linux (x64 and ARM 64-bit); other systems, such as Intel Macs and 32-bit ones, need a
[Java 25 runtime](https://adoptium.net/temurin/releases?version=25).
Building it needs a Java 25 JDK; the Gradle wrapper downloads Gradle itself.

A bot that keeps its data in MySQL needs MySQL 8.4 or newer, and one on MariaDB needs MariaDB 11.8 or newer; upgrade the database
server first. The built-in H2 database and SQLite need nothing extra.

## Building and running

```sh
./gradlew dist          # Windows: gradlew.bat dist
```

The bot is built into `dist/PhantomBot-custom`. Start it there with `launch.bat` or `launch.ps1` on Windows, or `./launch.sh` on
Linux and macOS (after `chmod +x launch.sh`). Then open http://localhost:25000, click **Bot Setup and OAuth** and follow the
[setup guide](https://phantombot.dev/guides/#guide=content/setupbot/windows) as for upstream PhantomBot. To shut the bot down,
type `exit` in its terminal or press Ctrl+C, and wait for the `Bot is Exiting` message.

`./gradlew distZip` also zips the folder. Build options are given as `-P<name>=<value>`; for example `-Pversion=1.0.0` builds
into `dist/PhantomBot-1.0.0`.

### Docker

```sh
docker build -t phantombot-spring .
docker run -d --name phantombot -p 25000:25000 -v phantombot_data:/opt/PhantomBot_data phantombot-spring
```

The image keeps the bot's data in `/opt/PhantomBot_data`, as the official image does. The build starts the bot once, without a
Twitch login, to make its ahead-of-time cache; nothing else from that start is in the image. The `docker-compose.yml` in this
repository is upstream's and pulls the official image: to use it, set its `image` line to `phantombot-spring` and leave out its
`ouroboros` profile, which updates from the official image.

### Trying it with an existing bot's data

Use a copy, never the folder or volume of a bot you rely on:

1. Stop the bot and copy its whole folder (or its Docker volume).
2. Copy the copied `config` folder into `dist/PhantomBot-custom`, plus `scripts/lang/custom` and any custom scripts you added.
3. If the bot keeps its data in MySQL or MariaDB, the data is on the database server, not in the folder: copy the database to a
   new one and set `mysqlname` in the copied `config/botlogin.txt` to it. The server must be MySQL 8.4 or newer, or MariaDB 11.8
   or newer; this version can not read an older one, not even to convert it with `convertdb`.
4. Start this version from `dist/PhantomBot-custom`.

Your original bot stays as it was; start it as usual to go back.

## Code layout

The Java code is in `src/main/java/tv/phantombot/`, in packages by feature. Each bean sits next to the code it serves; there are no
`controller` or `service` folders. Beans take what they need in their constructors and are marked by role: `@Service`,
`@Repository`, `@Controller`, `@Configuration`, or `@Component` for the rest (see [code style](development-resources/CODESTYLE.md)).

Spring creates every bean when the bot starts, after the banner. Constructors only keep their parts: a bean that starts timers or
connections does so in a `start()` method, called by the startup step that needs it, and registers its own stop step. Only
`DiscordAPI` is created later (`@Lazy`), so a bot that never reaches the Discord step does not load Discord4J. Where two beans need
each other, one takes an `ObjectProvider`; a test keeps that list short.

**Controllers** (`@Controller`). The web entry points implement `WebController` and register their routes in `WebHandlerRegistry`
rather than using Spring's request mapping annotations, which keeps the answers to `HEAD`, `OPTIONS` and unknown methods the same
as upstream's.

| Class | Serves |
|---|---|
| `web/api/ApiController` | `/dbquery`, `/inistore`, `/lang`, `/logs`, `/authcheck` and the other API paths |
| `web/pages/OpenPagesController` | files that need no sign-in, `/presence`, `/sslcheck`, `/passkeycheck` |
| `web/pages/PanelPagesController` | the panel and the Song Requests player |
| `web/setup/SetupController` | Bot Setup |
| `web/oauth/OAuthController` | the OAuth pages |

**Services** (`@Service`).

| Package | Services |
|---|---|
| `app/` | `ClassDataArchiveService`, `PidFileService`, `UpdateCheckService` |
| `datastore/` | `DatabaseBackupService` |
| `twitch/` | `ChannelJoinService`, `auth/TwitchAuthService`, `tmi/ChatConnectionService` |
| `web/data/` | `DatabaseQueryService`: database reads for the API, the panel and the player |
| `web/oauth/` | `TwitchOAuthService` |
| `web/panel/` | `LangFileService` |
| `web/panel/user/` | `PanelUserService`, `PanelAuthenticationService`, `PanelPermissionService` |
| `web/passkeys/` | `PasskeyService` |
| `web/security/` | `CredentialsService`, `PanelSignInService` |
| `web/server/` | `TlsContextService` |
| `web/setup/` | `BotPropertiesService` |
| `web/ytplayer/` | `YouTubePlayerService` |

**Repositories** (`@Repository`): `web/panel/user/PanelUserRepository` (the panel users), `web/passkeys/PasskeyStore` (passkeys
and setup links) and `web/passkeys/PanelSessionStore` (passkey sign-in sessions).

**Other beans.**

- **Configuration**: `scheduling/SchedulingConfiguration` (the shared thread pool, and the task scheduler that runs the
  `@Scheduled` jobs on it), `web/security/WebSecurityConfiguration` (the sign-in chains) and the datastore factory in
  `datastore2/Datastore2`, which loads the database with its HikariCP pool and Spring transaction manager, hands it to Spring
  Boot's jOOQ setup, switches an old SQLite bot and creates the missing tables.
- **Panel websocket actions**, `web/panel/actions/`: one bean per group of actions (such as `VersionAction`, `ScriptEventAction`,
  `PanelUserAdminAction`), called by `PanelActionDispatcher`. `ScriptEventAction` also hands a request to the
  `web/panel/PanelScriptEndpoint` bean of its script name (restarts, social account links, Streamlabs). The websocket connections
  themselves are in `web/server/` (`WebSocketFront`, `WsSessionRegistry`).
- **Console commands**, `console/commands/`: six beans by topic, such as `ConnectionConsoleCommands` and
  `PanelUserConsoleCommands`, found through `ConsoleCommandRegistry`.
- **Settings**: one class per area, in its package: `app/DebugSettings`, `datastore/DatastoreSettings`,
  `discord/DiscordSettings`, `integrations/IntegrationSettings`, `net/NetworkSettings`, `script/ScriptSettings`,
  `twitch/TwitchSettings`, `web/WebSettings`. After a save on Bot Setup, `config/PropertiesReloadListeners` runs ordered Spring
  event listeners: the sign-in values, the panel login, the setup link, the Twitch API token, the log's time zone, the viewer
  cache, and last the `propertiesReloaded` event for the scripts.
- **Events**: an event only Java code handles is a Spring event; the bot's event bus (`event/`) carries the events sent to the
  scripts.
- **Startup and shutdown**: `app/PhantomBotApplication` starts Spring; its initializer turns on debug output, sets up the logging
  and prints the banner before any bean is created. `PhantomBot` then runs the startup steps in order and calls the `start()`
  methods of the parts each one needs, through `web/WebStartup`, `script/ScriptBootstrap` and `twitch/ChannelJoinService`.
  `app/StopCoordinator` stops everything in a fixed order.

## Tests

```sh
./gradlew test               # unit and contract tests
./gradlew databaseTest       # the database stores and transactions, on H2 and SQLite
./gradlew integrationTest    # starts throwaway bots on free ports, about 15 minutes
./gradlew check              # all three
```

The integration tests need no Twitch or Discord account; they use made-up credentials and never connect to chat.

## Documentation

The [PhantomBot guides](https://phantombot.dev/guides/) apply to this version too. Pages specific to it:

- [Script API](docs/guides/content/developerdocs/scriptapi.md): the `$` globals and Java classes scripts can use
- [Updating custom scripts](docs/guides/content/developerdocs/scriptmigration.md): what changed for scripts and addons
- [Development setup](development-resources/DEVSETUP.md) and [code style](development-resources/CODESTYLE.md)

## Credits and license

PhantomBot is the work of its [contributors](https://github.com/PhantomBot/PhantomBot/graphs/contributors); this repository builds
on it. Like PhantomBot, it is licensed under the [**GNU General Public License v3 (GPL-3)**](https://www.gnu.org/copyleft/gpl.html).
