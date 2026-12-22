---
title: "Online Backend"
summary: "Steam login through EOS, a Python coordinator that starts a Docker server for every lobby, lobbies found by a client-made GUID, and a lifetime leaderboard in SQLite, all running on AWS."
order: 4
tags: ["EOS", "Steam", "Flask", "SQLite", "Docker", "AWS EC2"]
glance:
  - "Players log in with Steam through EOS: no password, no Epic account, done behind the intro"
  - "One GUID, invented by the client, ties a button press to the exact server the coordinator launched"
  - "Only the match server reports results, with a secret; the coordinator checks every row and adds it up in SQLite"
keyFiles:
  - { path: "Framework/ChrisGameInstance.cpp", note: "Login, sessions, server lifecycle" }
  - { path: "Network/ChrisNetStatics.cpp", note: "Session settings, command line" }
  - { path: "Network/ChrisGameSession.cpp", note: "Counts players in and out" }
  - { path: "Framework/ChrisGameState.cpp", note: "Sends match results" }
  - { path: "ServerDeploy/coordinator/coordinator/coordinator.py", note: "Flask coordinator" }
  - { path: "ServerDeploy/coordinator/coordinator/leaderboard_db.py", note: "SQLite leaderboard" }
  - { path: "ServerDeploy/docker-compose.yaml", note: "Deployment setup" }
status: draft
---

## Features

### Login: Steam → EOS

<figure class="diagram">
  <a href="../../diagrams/ob-login.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ob-login.svg" alt="How logging in works, in seven numbered steps plus the server's differences. Client, logging in behind the intro video: 1, the main menu widget's NativeConstruct calls ClientSteamLogin on a cold launch while the intro video plays; 2, IsSteamAvailable checks the loaded online subsystem is called EOSPlus, and if not, reports failure straight away; 3, ClientLogin subscribes to the login-complete delegate with AddUObject and keeps the handle, then calls Login with player 0 and empty credentials, where true only means the request is in flight; 4, EOSPlus does the work: Steam proves who you are with a session ticket, and EOS Connect turns that ticket into your Product User ID, with no password. The answer arrives later: 5, UChrisGameInstance LoginCompleted removes the handle at once, then gets the Steam name with GetPlayerNickname; 6, it re-broadcasts OnLoginCompleted with three simple values, so the UI never talks to EOS itself; 7, the main menu widget's LoginCompleted goes to the main page and only then starts the global session search on success, or shows an error and a retry button on failure. The dedicated server logs in differently: its own config, Config Custom Server, sets the default platform service to plain EOS because a server has no Steam user; MappedUniqueNetIdTypes maps players' EOSPlus IDs to EOS so the server can read them; and the CustomConfig Server line means only the server build reads that file, which is kept out of Git as a template without keys." /></a>
  <figcaption>Players never type a password. Steam already knows who they are, EOS turns that into an account for sessions, and the menu only ever hears "it worked, here's the name" or "it failed, here's why".</figcaption>
</figure>

#### What it does

When the game starts, the player is logged in automatically, **behind the intro video**, using the Steam account already signed in on their PC. There's no Epic account to make and no password to type. By the time the intro ends, the player usually lands straight on the main menu, already logged in and with the server list already searching. If Steam isn't running, or the login fails, the login page shows a clear error and a retry button.

#### The short version

- **The online subsystem** – Unreal's layer for online services. My code calls one set of functions (log in, find a session, join one), and the subsystem underneath talks to the real service.
- **EOSPlus** – a subsystem that combines two others: **Steam** answers "who is this player?", and **EOS** (Epic Online Services) runs the sessions, the list of games you can join.
- **EOS Connect** – EOS's way of logging in with another service's account. EOSPlus hands EOS Steam's proof of identity, a **session ticket**, and EOS gives back a **Product User ID**: the player's permanent ID in my game.
- **Asynchronous login** – logging in talks to the internet, so it can't finish instantly. The game **asks** (`ClientLogin`) and the answer **arrives later** (`LoginCompleted`).
- **A translator in the middle** – the game instance listens to EOS's complicated callback and re-announces the result on its own simple event, `OnLoginCompleted`, which is all the menu listens to.

#### Step by step

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | The menu starts it | [`NativeConstruct`](code:UMainMenuWidget::NativeConstruct): cold launch, not logged in → `ClientSteamLogin()`, then `PlayIntro()` | Menu widget |
| 2 | Is Steam there? | [`IsSteamAvailable`](code:UChrisGameInstance::IsSteamAvailable): is the loaded subsystem "EOSPlus"? No → broadcast failure | Game instance |
| 3 | Subscribe, then ask | [`ClientLogin`](code:UChrisGameInstance::ClientLogin): `OnLoginCompleteDelegates->AddUObject` → keep the handle → `Login(0, empty credentials)` | Game instance |
| 4 | EOSPlus does the work | Steam session ticket → EOS Connect → Product User ID | Epic and Valve |
| 5 | The answer arrives | [`LoginCompleted`](code:UChrisGameInstance::LoginCompleted): remove the handle → `GetPlayerNickname` | Game instance |
| 6 | Translate it | `OnLoginCompleted.Broadcast(bWasSuccessful, PlayerNickname, ErrorMessage)` | Game instance |
| 7 | The menu reacts | [`UMainMenuWidget::LoginCompleted`](code:UMainMenuWidget::LoginCompleted): success → `StartGlobalSessionSearch()`, main page; failure → error + retry | Menu widget |

#### How it works

**Choosing the services in config** – nothing in C++ says "Steam" or "EOS" directly. `DefaultEngine.ini` picks them:

```ini
[OnlineSubsystem]
DefaultPlatformService=EOSPlus      ; the subsystem my code talks to
NativePlatformService=Steam         ; the platform underneath it

[/Script/OnlineSubsystemEOS.EOSSettings]
bUseEAS=False                       ; no Epic Account Services (no Epic account needed)
bUseEOSConnect=True                 ; log in to EOS with another account (Steam's)
bUseEOSSessions=True                ; sessions and searching go through EOS
```

My code always asks `IOnlineSubsystem::Get()` for "the online subsystem", and the config decides which one that is. That's why I could switch from my first login (Epic's **Account Portal**, a browser window asking for an Epic account) to Steam by changing config and one function, without touching the session code at all.

`SteamDevAppId=480` is Valve's public test app, "Spacewar". It lets the Steam side run during development. The full Steam → EOS chain needs my own Steam AppID, so that EOS can be told "trust tickets from this game"; that's the last step before the Steam release.

**Why the credentials are empty** – `ClientSteamLogin` calls `ClientLogin("", "", "")`. With EOSPlus there's nothing for the game to provide: EOSPlus asks the Steam client, which is already signed in, for a session ticket, and passes it to EOS Connect itself. The empty strings mean "use the platform's own login".

**Is Steam actually there?** – if the game is launched without Steam running, the Steam part fails to start, and with it EOSPlus, so Unreal ends up with a different subsystem (or none). `IsSteamAvailable` checks that the loaded subsystem's name is `"EOSPlus"`. If it isn't, `ClientSteamLogin` **broadcasts a failure straight away** instead of quietly returning, because the menu is waiting for an answer either way. Without that broadcast, the login page would sit on "LOGGING IN" forever.

**Subscribe first, then ask** – this is the heart of `ClientLogin`:

```cpp
// 1. SUBSCRIBE: "when the login finishes, call my LoginCompleted"
LoggingInDelegateHandle = IdentityPtr->OnLoginCompleteDelegates->AddUObject(this, &UChrisGameInstance::LoginCompleted);

// 2. ASK. true only means "the request was accepted and is in flight"
if (!IdentityPtr->Login(0, FOnlineAccountCredentials(Type, Id, Token)))
{
    IdentityPtr->OnLoginCompleteDelegates->Remove(LoggingInDelegateHandle);   // clean up ourselves
    LoggingInDelegateHandle.Reset();
    OnLoginCompleted.Broadcast(false, "", "Login failed right away!");
}
```

- **What a delegate is** – `OnLoginCompleteDelegates` is a list of functions that EOS calls when a login finishes. `AddUObject` adds my `LoginCompleted` to that list. This is the **observer pattern**: EOS doesn't know my game exists, it just calls whoever subscribed.
- **Why subscribe before asking** – a login can fail **instantly**, inside the `Login` call itself, before it returns. If I asked first and subscribed second, that instant answer would be announced to an empty list and lost, and the game would wait forever. Subscribing first means no answer can arrive before I'm listening.
- **The handle** – `AddUObject` returns an `FDelegateHandle`, a receipt for that one subscription. I keep it in a member so I can remove exactly that subscription later, without touching anyone else's.
- **`true` doesn't mean logged in** – `Login` returning `true` only means "your request was accepted and is on its way". The real answer, success or failure, arrives later in `LoginCompleted`. If it returns `false`, the request never left, so nothing will ever call `LoginCompleted`: I remove my subscription myself and announce the failure.
- **The safety check above it** – if a previous attempt somehow left a subscription behind (a double click, or an attempt still pending), it's removed first, so `LoginCompleted` can never be called twice for one login.
- **`if (IOnlineIdentityPtr IdentityPtr = …)`** – `IOnlineIdentityPtr` is a **shared pointer** (`TSharedPtr`, Unreal's `shared_ptr`, Phase 3 of my roadmap). This line makes the pointer **and** checks it isn't empty, in one go, so the code inside only runs if the identity interface exists.

**When the answer arrives** – `LoginCompleted` does three things:

1. **Unsubscribe immediately.** `OnLoginCompleteDelegates` belongs to EOS and lives for the whole game. If I stayed subscribed, then on the next login (say, a retry after a failure), my `LoginCompleted` would be called for that one too, and if I subscribed again it would be called **twice**. Removing the handle the moment the answer arrives keeps it to exactly one call per login. It also makes `IsLoggingIn()` correct (below).
2. **Get the player's name.** On success, `GetPlayerNickname(UserId)` returns the Steam name, which the match stats and leaderboard show. `UserId` is an `FUniqueNetId`, the player's permanent online ID. It matters more than the name: names can change and two players can share one, but the ID never changes, so it's what the leaderboard stores stats against.
3. **Translate.** It broadcasts **my own** delegate, `OnLoginCompleted`, with three plain values: did it work, the name, and the error message.

**Why the menu doesn't listen to EOS directly** – the game instance is the only class that knows about EOS. The menu widget subscribes to `OnLoginCompleted` and gets `(bool, name, error)`. That keeps all the online code in one place: the widget doesn't need EOS includes, `FUniqueNetId`s, local player numbers or subscription handles. When I swapped Account Portal for Steam, the menu didn't change at all. It also matters for lifetimes: the game instance lives for the whole game, while menu widgets are created and destroyed with each level, so the long-lived object holds the EOS subscription, and short-lived widgets listen to it.

**Two small checks the UI relies on:**

- **`IsLoggedIn()`** asks the identity interface for `GetLoginStatus(0)`. The `0` is the **local player number**: which player on this PC, for split-screen games. My game has one player per PC, so it's always 0.
- **`IsLoggingIn()`** returns `LoggingInDelegateHandle.IsValid()`. The handle only exists between asking and getting the answer, so it doubles as an "a login is in progress" flag, without a separate `bool` that could get out of step. The risk: if the handle were ever left behind without the answer arriving, the game would think it was logging in forever. That's why every exit path resets it.
- Both are `const` member functions (Phase 2): they promise only to **read** the game instance, never change it.

**Logging in behind the intro** – on a cold launch, `NativeConstruct` starts the login and then plays the intro, so the internet round trip happens while the player is watching something anyway. Because the answer might arrive mid-intro, `bDeferLoginResult` is set: the widget just **remembers** the result (`bLoginErrorPending`) instead of switching pages under the video. When the intro ends, `ResolveLoginPage` looks at the state: logged in → straight to the main page; still logging in → the "LOGGING IN" screen; failed → the login page with the error. Coming back from a match skips all of this, because the player is still logged in.

**The retry button, and the order of two lines** – `LoginButtonClicked` shows the "LOGGING IN" overlay **first**, then calls `ClientSteamLogin()`. If the login fails instantly, the failure arrives **during** `ClientSteamLogin()`, before it returns, and `LoginCompleted` hides the overlay and shows the error. If the two lines were the other way round, the error would be shown first and then covered by an overlay that nothing would ever remove. The checks `!IsLoggingIn() && !IsLoggedIn()` stop a player starting a second login while one is running, or logging in twice.

**Searching only after login** – the menu starts the global session search only once login has succeeded, because EOS refuses searches from a player who isn't logged in.

**The dedicated server logs in differently** – a dedicated server has no Steam user, so its build reads an extra config file (`CustomConfig = "Server"` in its build target) that sets `DefaultPlatformService=EOS` and turns Steam off. It uses the game's own server credentials instead. Two more lines make it work:

- **`MappedUniqueNetIdTypes=(("EOSPlus","EOS"))`** – players' IDs arrive marked "EOSPlus", but the server only has EOS. This tells it to read an EOSPlus ID as an EOS ID, so it can recognise players when they connect.
- **Secrets out of Git** – the server's credentials live only in that server-only config. The repository holds just a `.txt` template without the keys, so the public repo never contains anything that would let someone else run servers as my game.

**Links to other sections**

- **Creating & finding sessions** (below) – what the logged-in player can now do.
- **Match stats & leaderboard** (below) – where the Product User ID and Steam name end up.
- **[UI](../ui-architecture/)** – the login page, waiting screen and error messages.

#### Why I designed it this way

- **No account to make** – asking players for a new Epic account is a big drop-off point. Steam players are already signed in, so the login is invisible.
- **EOS for sessions anyway** – EOS sessions are free, cross-platform and work with dedicated servers, so Steam handles identity and EOS handles everything online.
- **Config, not code** – which service is used is a config choice, which is how I switched from Account Portal to Steam without rewriting the session code.
- **One translator** – only the game instance touches EOS. The UI gets three plain values, so it's simpler, and online changes don't ripple through the menus.
- **Hide the wait** – logging in during the intro turns a few seconds of network time into time the player was spending anyway.

### Creating & finding sessions

<figure class="diagram">
  <a href="../../diagrams/ob-sessions.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ob-sessions.svg" alt="How creating, finding and joining a session works. Create, one click to a running server: 1, the client's RequestCreateAndJoinSession invents an ID with FGuid NewGuid and posts the session name and that GUID as JSON to the coordinator's /Session endpoint; 2, the coordinator's CreateServer finds the next free port, runs docker run server with the GUID on its command line, and replies 200 with the port; 3, the new server's Init calls CreateSession, and GenerateOnlineSessionSettings puts the GUID, the name and the port into the EOS session, then the server travels to the lobby map with listen; 4, the client polls EOS every second with FindCreatedSession, searching for SESSION_SEARCH_ID equal to its GUID, where not found is normal while the server boots, giving up at 120 seconds. Join: 5, FindCreateSessionCompleted stops both timers and calls JoinSessionWithSearchResult, which reads the name and port; 6, JoinSession joins the EOS session, with a 30 second join timeout in case nothing comes back, and the answer arrives in JoinSessionCompleted; 7, GetResolvedConnectString gives the address, ReplacePort sets the port, and ClientTravel takes the player to the lobby on that server. Browsing, closing and cancelling: the server browser's StartGlobalSessionSearch runs FindGlobalSessions every 8 seconds, up to 30 results sorted by id so the list doesn't reshuffle; closing a lobby with SetSessionJoinable false sets bShouldAdvertise false so it drops out of searches, and PreLogin refuses anyone still joining; cancelling with CancelSessionCreation stops searching and posts to /SessionCancel, and the coordinator kills that server's container." /></a>
  <figcaption>One click starts a real server in the cloud. The client invents a GUID, the coordinator hands it to the new server, the server advertises it on EOS, and the client searches EOS for exactly that GUID.</figcaption>
</figure>

<figure class="media">
  <video data-loop muted loop playsinline preload="none" poster="../../media/clips/OB3-UI5_browser-join.jpg" aria-label="The second client finds the lobby in the server browser and joins it."><source src="../../media/clips/OB3-UI5_browser-join.mp4" type="video/mp4"></video>
  <figcaption>The second client finds the lobby in the server browser and joins it.</figcaption>
</figure>

#### What it does

On the multiplayer page, a player can **create a lobby** by typing a name, or **join one** from the server browser.

Creating a lobby doesn't make the player the host. It asks my coordinator to start a brand-new **dedicated server** for that lobby, waits for it to come online, then joins it, all behind one "creating lobby" screen. The server browser refreshes every 8 seconds without the list jumping around. A lobby disappears from the browser once its teams are locked, and pressing cancel while a lobby is being created shuts its server down.

#### The short version

Creating a lobby involves three machines that can't see each other directly:

- **The client** – my game on the player's PC.
- **The coordinator** – my Python web service, which can start servers.
- **The new server** – a dedicated server running in a container.

EOS sits in the middle as the public list of sessions. The trick that ties them together is a **GUID** (a random ID so long that no two are ever the same):

1. The client makes up a GUID and sends it to the coordinator.
2. The coordinator starts a server and gives it that GUID on its command line.
3. The server creates an EOS session with the GUID written into it.
4. The client keeps searching EOS for a session with that exact GUID. When it appears, that's **its** server, and it joins.

#### Step by step

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Invent an ID, ask for a server | [`RequestCreateAndJoinSession`](code:UChrisGameInstance::RequestCreateAndJoinSession): `FGuid::NewGuid()` → JSON → `POST /Session` | Client |
| 2 | Launch the server | `CreateServer` → next free port → `docker run server -SESSION_SEARCH_ID=… -PORT=…` → reply 200 with the port | Coordinator |
| 3 | Advertise it | [`Init`](code:UChrisGameInstance::Init) → [`CreateSession`](code:UChrisGameInstance::CreateSession) with [`GenerateOnlineSessionSettings`](code:UChrisNetStatics::GenerateOnlineSessionSettings) | Server |
| 4 | Poll EOS for it | [`SessionCreationRequestCompleted`](code:UChrisGameInstance::SessionCreationRequestCompleted) → [`StartFindingCreatedSession`](code:UChrisGameInstance::StartFindingCreatedSession) → every 1 s [`FindCreatedSession`](code:UChrisGameInstance::FindCreatedSession) | Client |
| 5 | Found it | [`FindCreateSessionCompleted`](code:UChrisGameInstance::FindCreateSessionCompleted) → stop polling → [`JoinSessionWithSearchResult`](code:UChrisGameInstance::JoinSessionWithSearchResult) | Client |
| 6 | Join the EOS session | `JoinSession` → [`JoinSessionCompleted`](code:UChrisGameInstance::JoinSessionCompleted) | Client, EOS |
| 7 | Travel | `GetResolvedConnectString` → [`ReplacePort`](code:UChrisNetStatics::ReplacePort) → `ClientTravel` | Client |

#### How it works

**Why not just let a player host?** – in a hosted game, one player's PC runs the match, so that player has no lag, everyone depends on their connection, and the match dies if they leave. A dedicated server is neutral and always the authority, which is what my whole networking design assumes. The cost is that something has to **start** a server for each lobby. That's the coordinator's job.

**1. The client asks over HTTP** – the coordinator is my own web service, not part of EOS, so the client talks to it the way a browser talks to a website: an **HTTP request**. `RequestCreateAndJoinSession` builds one:

- **The address** – `POST {coordinator}/Session`. `POST` is the HTTP verb for "create something".
- **The body** – JSON (a simple text format for data): `{"SESSION_NAME": "Chris's lobby", "SESSION_SEARCH_ID": "<GUID>"}`.
- **The answer** – arrives later in `SessionCreationRequestCompleted`. The GUID is **bound** to that callback (`BindUObject(this, …, SessionSearchId)`), so the answer arrives together with the GUID it belongs to, without storing it anywhere else.

The key names come from one place in C++ (`GetSessionNameKey()` and so on), and the coordinator's `consts.py` uses the same strings, so both sides agree on the format.

**Why the client invents the GUID** – the client needs a way to recognise **its** server among every session on EOS. If the coordinator or the server made up the ID, the client would have to wait to be told it. Because the client makes it up front, it knows what to search for from the start. A GUID is 128 random bits, so two lobbies will never pick the same one.

**2. The coordinator launches a server** – it picks the next free port from 7777 up, and runs a new container with the GUID, name and port on the server's **command line**. It replies `200` (HTTP for "OK") with the port. That reply means "launched", **not** "ready": the server still has to boot.

**3. The server advertises itself** – when the new server starts, `UChrisGameInstance::Init` sees it's a dedicated server (`IsSessionServer`) and calls `CreateSession`. It reads its name, GUID and port from the command line with `GetCommandLineArgsAsString`. `GenerateOnlineSessionSettings` describes the session for EOS:

- **Public and searchable** – not a LAN match, and `bShouldAdvertise = true`.
- **Room for 10** – 5 per team.
- **Its own details as searchable data** – the name, the GUID and the port, each written with `ViaOnlineServiceAndPing`, which means "store this on EOS so searches can filter by it".

When EOS confirms (`OnSessionCreated`), the server loads the lobby map with `?listen` on its port, ready for players.

**4. The client polls EOS for its GUID** – the client can't know exactly when the server will be ready, so it **polls**: asks again and again until the answer is yes. `StartFindingCreatedSession` sets two timers:

- **The poll** – every 1 second, `FindCreatedSession` runs one EOS search: `QuerySettings.Set(SESSION_SEARCH_ID, GUID, Equals)` with `MaxSearchResults = 1`. That means "only sessions whose GUID equals mine, and I only need one".
- **The timeout** – a one-off 120-second deadline, so a server that never comes up can't leave the client searching forever.

Each search answers in `FindCreateSessionCompleted`. "Not found" is **normal** while the server boots, so it just returns and the next poll tries again. When the session is found, it stops both timers and joins.

`SessionSearch` is a **member** of the game instance, not a local variable, because the search finishes after `FindCreatedSession` has returned. A local would be destroyed while EOS was still filling it in.

**5–7. Join and travel** – `JoinSessionWithSearchResult` reads the session name and port back out of the search result: the other side of what the server wrote in step 3. Then:

- **`JoinSession`** registers the player in the EOS session, with a 30-second timeout in case no answer ever comes.
- **`JoinSessionCompleted`** checks the result, asks EOS for the server's address (`GetResolvedConnectString`), sets the port (`ReplacePort`) and calls `ClientTravel`. That's the moment the player actually connects to the server and the lobby map loads.
- **`TESTING_URL`** is a command-line override that replaces the address when I'm testing two clients against a server on my own PC.

**Joining from the server browser** – the same join path, just found differently. While the player is on the multiplayer page, `StartGlobalSessionSearch` runs `FindGlobalSessions` every 8 seconds: an EOS search with no filter, up to 30 results. `OnGlobalSessionSearchCompleted` hands the results to the menu, which **sorts them by session ID** before drawing the list, because EOS returns them in any order and the list would otherwise reshuffle on every refresh. Picking an entry calls `JoinSessionWithId`, which finds that result and joins it.

**Only one search at a time** – EOS's session interface runs one search at once, and both kinds of search answer through the same `OnFindSessionsCompleteDelegates`. So `StopAllSessionFindings` stops the browse when a targeted find starts, and every search removes its own subscription when it finishes (`RemoveAll(this)`).

**Closing a lobby** – once teams are locked and hero selection starts, nobody new should be able to join. `SetSessionJoinable(false)` copies the session's settings, sets `bShouldAdvertise` and `bAllowJoinInProgress` to `false`, and calls `UpdateSession`, so the lobby drops out of everyone's search results. It also reports `"started"` to the coordinator. Search results can be a few seconds stale, so the lobby's `PreLogin` also refuses any connection that arrives late.

**Cancelling** – if the player presses cancel while waiting, `CancelSessionCreation`:

1. stops searching and removes its EOS subscriptions
2. sends `POST /SessionCancel` with the GUID, so the coordinator kills that server's container instead of letting it boot and advertise a lobby nobody will join
3. restarts the server browser

**Leftover sessions** – the client also keeps a local record of the EOS session it joined. Before joining a new one, `JoinSessionWithId` checks for a stale one from a previous lobby and destroys it first, then joins from the destroy's callback, because EOS refuses to join a second session while the first still exists. `HandleNetworkFailure` does the same cleanup when a connection fails, and sends the player back to the multiplayer page with a message.

**Links to other sections**

- **The coordinator service** (below) – the `/Session` and `/SessionCancel` endpoints.
- **Server lifecycle** (below) – what the new server does after advertising.
- **[UI](../ui-architecture/)** – the server browser, sorting and the waiting screen.
- **[Networking & replication](../networking-and-replication/)** – what happens once the player has travelled to the server.

#### Why I designed it this way

- **Dedicated servers for every lobby** – fair, always authoritative, and a match survives any player leaving.
- **A GUID the client owns** – it ties one button press to one exact server, across three machines that never talk to each other directly.
- **EOS as the meeting point** – the server advertises itself and the client finds it, so the coordinator doesn't have to track addresses or relay anything to the client.
- **Poll with a deadline** – the simplest way to wait for something that has no "I'm ready" message, and the timeout means it can't hang.
- **Cancel means cancel** – a cancelled lobby kills its server, instead of leaving a server running for 100 seconds with nobody coming.

### The coordinator service

<figure class="diagram">
  <a href="../../diagrams/ob-coordinator.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ob-coordinator.svg" alt="The coordinator: one small Python web service with seven endpoints. POST /Session, called by the client, launches a server container on the next free port, remembers it as open and replies with the port. POST /SessionCancel, called by the client, kills the container it launched for that GUID and forgets it. POST /SessionStatus, called by the server, takes alive every 30 seconds as a heartbeat, open or started, or ended, which removes it. GET /Sessions, called by the client, lists the GUIDs still open, first pruning any server silent for 90 seconds. POST /MatchResults, called by the server with a secret, checks the secret and every player row and adds the results to SQLite. GET /Leaderboard, called by the client, returns the top 100 players sorted by wins, then win rate, then K/D. POST /AdminReset, called by me by hand with a secret, wipes the test stats before launch, and the game never calls it. What it remembers: running servers are kept in memory in a Python dictionary from GUID to name, port, status, last seen time and process, which is fast and simple but empty again if the coordinator restarts; player stats are kept on disk in an SQLite file on a Docker volume, so they survive the container being rebuilt or restarted, and secrets come from a .env file, never from code." /></a>
  <figcaption>The coordinator is about 260 lines of Python. It starts and tracks match servers, and stores the leaderboard.</figcaption>
</figure>

#### What it does

The coordinator is a small **web service** I wrote in Python with **Flask**. It's the one part of the backend that's always running. It has two jobs:

- **Start match servers** – when a client asks for a lobby, it launches a new dedicated server in a Docker container on a free port, and kills it again if the lobby is cancelled.
- **Keep the leaderboard** – match servers send it results, it checks them and adds them to an SQLite database, and clients ask it for the top 100.

It also keeps a live list of running servers, using **heartbeats** from each server to spot any that have crashed.

#### The short version

- **Flask** – a small Python library for web services. You write a normal Python function and put `@app.route('/Session', methods=['POST'])` above it, and Flask calls that function whenever an HTTP request arrives at that address.
- **Endpoints** – the seven addresses in the diagram. Each one is one Python function.
- **JSON both ways** – requests and replies are JSON. The key names live in `consts.py`, and the C++ uses the same strings.
- **Two kinds of memory** – running servers are tracked in a Python dictionary in memory. Player stats are stored on disk in SQLite.
- **Secrets** – only real match servers may post results, and only I may reset the leaderboard. Both are checked with a secret header, and the secrets come from a `.env` file, never from the code.

#### Step by step

| Endpoint | Called by | Does |
|---|---|---|
| `POST /Session` | client | `CreateServerImplementation`: `FindNextAvailablePort()` → `docker run --rm -p PORT …` → stored as `"open"` → reply with the port |
| `POST /SessionCancel` | client | `activeSessions.pop(GUID)` → `proc.terminate()` on that server's process |
| `POST /SessionStatus` | server | updates `last_seen`; `"open"`/`"started"` set the status; `"ended"` deletes the entry |
| `GET /Sessions` | client | `PruneStaleSessions()` → the GUIDs whose status is `"open"` |
| `POST /MatchResults` | server, with `X-Server-Secret` | `HasSecret` → `ParseMatchPlayer` per row → `RecordMatch` |
| `GET /Leaderboard` | client | `GetLeaderboard()` → top 100, sorted |
| `POST /AdminReset` | me, with `X-Admin-Secret` | `ResetLeaderboard()`: wipes the test stats before launch |

#### How it works

**Starting a server** – `CreateServer` reads the name and GUID from the JSON body, and `CreateServerImplementation` does the work:

1. **Find a free port.** `GetUsedPorts` runs `docker ps` and reads every published port from its output with a regular expression (a text pattern). `FindNextAvailablePort` then walks up from 7777 to the first port not in that set.
2. **Run the container.** `subprocess.Popen` runs `docker run --rm -p PORT:PORT/tcp -p PORT:PORT/udp server -server -SESSION_NAME=… -SESSION_SEARCH_ID=… -PORT=… -SERVER_SECRET=…`.
   - `-p` publishes the port so players can reach the server.
   - `--rm` deletes the container when the server exits.
   - Everything after `server` is passed to Unreal as its command line, which is how the server learns its name, GUID, port and secret.
3. **Remember it.** It stores `{name, port, status: "open", last_seen, proc}` under the GUID. `proc` is the running process, kept so `/SessionCancel` can stop it.
4. **Reply** `200` with the port.

**Knowing which servers are alive** – a server's process can die without saying goodbye (a crash, or a power cut). So every server calls `POST /SessionStatus` every 30 seconds with `"alive"`: a **heartbeat**. Any message refreshes `last_seen`:

- **`"open"` or `"started"`** – changes the status. A plain `"alive"` never overwrites `"started"`, so a heartbeat can't make a full lobby look joinable again.
- **`"ended"`** – the server is shutting down cleanly, so its entry is deleted at once.

`PruneStaleSessions` deletes any server not heard from in 90 seconds: **two missed heartbeats**, so one dropped message doesn't kill a live lobby.

**The joinable list** – `GET /Sessions` returns only `"open"` GUIDs, pruning stale ones first. The client fetches it on every browser refresh, ready to hide lobbies that EOS still advertises after they've started. In this version that filter is switched off in the menu: closing a lobby on EOS itself (`bShouldAdvertise = false`) turned out to be enough, so the list is fetched but not yet used.

**Results, and why there's a secret** – anyone who finds the coordinator's address could send fake results ("I won 500 games"). So `POST /MatchResults` only accepts requests carrying the right `X-Server-Secret` header:

- **Only real servers know it.** The secret is in the coordinator's environment and passed only to servers it launched, on their command line. Clients never see it.
- **`HasSecret` uses `hmac.compare_digest`**, which takes the same time whether a guess is nearly right or completely wrong, so an attacker can't work the secret out one character at a time by timing the replies.
- **An unset secret rejects everything.** If the secret is empty, every request is refused, rather than an empty header being accepted as a match.

Even with the right secret, every player row is checked (`ParseMatchPlayer`): the ID and name must be non-empty text, kills and deaths whole numbers from 0 to 999, and `WON` a real true/false. A bad row is skipped on its own, so one broken entry doesn't cost everyone else their stats. `ToWholeNumber` accepts `5.0` as `5`, because Unreal's JSON writer sends every number as a decimal.

**Secrets from the environment** – `SERVER_SECRET = os.environ.get("SERVER_SECRET", "")` reads it from an environment variable, which Docker Compose fills from a `.env` file on the server machine. The file isn't in Git, so the secrets never appear in the code or the repository.

**Links to other sections**

- **Creating & finding sessions** (above) – the client side of `/Session` and `/SessionCancel`.
- **Server lifecycle** (below) – the server side of `/SessionStatus`.
- **Match stats & leaderboard** (below) – `/MatchResults`, `/Leaderboard` and the SQLite database.
- **Deployment** (below) – how the coordinator runs on AWS and starts containers.

#### Why I designed it this way

- **Small and readable** – one Python file with seven short functions. Each endpoint does one job, which made it quick to build and easy to debug from its log.
- **EOS does the matchmaking list, the coordinator does the work** – EOS already lists and searches sessions, so the coordinator never relays addresses. It only does what EOS can't: start servers and store stats.
- **Heartbeats over trust** – servers can die silently, so liveness comes from regular messages, with a margin for a lost one.
- **Trust nothing that arrives** – a secret for who may write, checks on every value, and a cap on what a single match can add.

### Server lifecycle

<figure class="diagram">
  <a href="../../diagrams/ob-server-life.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ob-server-life.svg" alt="A dedicated server's life in eight numbered steps, plus the failure paths. Birth, from docker run to a lobby: 1, the coordinator launches it with docker run server, passing the session name, the search GUID, the port and the server secret on the command line; 2, UChrisGameInstance Init checks IsSessionServer and calls CreateSession, reading its name, GUID and port from the command line; 3, OnSessionCreated loads the lobby with LoadLevelAndListen, and starts a 100 second nobody-came timer and a heartbeat; 4, as players arrive, AChrisGameSession RegisterPlayer calls PlayerJoined, which clears the 100 second timer and adds the player's ID to PlayerRecord, a set so nobody is counted twice. Life and death, from locked teams to exit: 5, when teams are locked, SetSessionJoinable false hides the session from EOS searches and tells the coordinator started; 6, when players leave, UnregisterPlayer calls PlayerLeft, which removes them, and the last one out shuts the server down; 7, TerminateSessionServer reports ended to the coordinator first, because a queued request would die with the process, then calls EndSession and RequestExit; 8, docker run with --rm means the stopped container deletes itself and its port is free for the next match. When things go wrong, every path still ends: if nobody joins within 100 seconds, for example because the creator cancelled, WaitPlayerJoinTimeoutReached calls TerminateSessionServer; if CreateSession is refused or OnSessionCreated reports failure, it terminates too, so there are no half-alive servers; and if the server crashes, no ended message arrives, heartbeats stop, and after 90 seconds PruneStaleSessions forgets it on the next list." /></a>
  <figcaption>A match server is started for one lobby and always shuts itself down, whether the match finishes, nobody joins, or something fails.</figcaption>
</figure>

#### What it does

Every lobby gets its own dedicated server, and every server looks after its own life. It creates its EOS session, opens the lobby, keeps the coordinator updated, counts players in and out, and **shuts itself down** when the last player leaves or nobody turns up. Nothing has to tidy up after it, which matters when each running server costs memory and CPU on the cloud machine.

#### The short version

- **The same game, run as a server** – a dedicated server is my game built without graphics or sound. When it starts, `UChrisGameInstance::Init` sees it's a server and creates the session.
- **It learns who it is from its command line** – name, GUID, port and secret, put there by the coordinator.
- **`AChrisGameSession` counts players** – Unreal calls `RegisterPlayer` when a player joins and `UnregisterPlayer` when they leave. My overrides pass that on to the game instance, which keeps a set of who's connected.
- **Every path ends in one function** – `TerminateSessionServer` tells the coordinator "ended", ends the EOS session and exits the process. Docker then deletes the container.

#### Step by step

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Launched | `docker run server -server -SESSION_NAME=… -SESSION_SEARCH_ID=… -PORT=… -SERVER_SECRET=…` | Coordinator |
| 2 | Create the session | [`Init`](code:UChrisGameInstance::Init): `IsSessionServer()` → [`CreateSession`](code:UChrisGameInstance::CreateSession) | Server |
| 3 | Open for players | [`OnSessionCreated`](code:UChrisGameInstance::OnSessionCreated): 100 s timer → [`LoadLevelAndListen`](code:UChrisGameInstance::LoadLevelAndListen)`(LobbyLevel)` → heartbeat every 30 s | Server |
| 4 | Players arrive | [`RegisterPlayer`](code:AChrisGameSession::RegisterPlayer) → [`PlayerJoined`](code:UChrisGameInstance::PlayerJoined): clear the timer, `PlayerRecord.Add` | Game session |
| 5 | Teams locked | [`SetSessionJoinable`](code:UChrisGameInstance::SetSessionJoinable)`(false)` → `UpdateSession` → report `"started"` | Server |
| 6 | Players leave | [`UnregisterPlayer`](code:AChrisGameSession::UnregisterPlayer) → [`PlayerLeft`](code:UChrisGameInstance::PlayerLeft): last one out → shut down | Game session |
| 7 | Shut down | [`TerminateSessionServer`](code:UChrisGameInstance::TerminateSessionServer): report `"ended"` → `EndSession` → `RequestExit` | Server |
| 8 | Container gone | `--rm` deletes the stopped container; its port is free again | Docker |

#### How it works

**One class, two jobs** – `UChrisGameInstance` runs on both clients and servers. Its server-only code starts in `Init`:

```cpp
if (UChrisNetStatics::IsSessionServer(this))   // GetNetMode() == NM_DedicatedServer
{
    CreateSession();
}
```

`IsSessionServer` checks the **net mode**: a dedicated server reports `NM_DedicatedServer`, while a player's game never does. So the same build of the class knows which half of its job to do.

**Reading the command line** – `UChrisNetStatics::GetCommandLineArgsAsString("SESSION_NAME")` looks for `SESSION_NAME=` in the text the process was started with and returns what follows. The same helper reads the GUID, the port and the coordinator's address. This is how one server build can run any number of different lobbies: everything specific to a lobby arrives at launch, nothing is baked in.

**Opening the lobby** – when EOS confirms the session (`OnSessionCreated`), the server:

- **Starts a 100-second timer.** If nobody has joined by then, the server assumes nobody's coming (the creator cancelled, or their game crashed) and shuts down.
- **Loads the lobby map** with `LoadLevelAndListen`, which calls `ServerTravel("LobbyMap?listen?port=7777")`. `?listen` tells Unreal to accept connections on that map, on the port the coordinator gave it.
- **Starts the heartbeat**, `SendHeartbeat` every 30 seconds, so the coordinator knows it's alive.

If creating the session fails at any point, the server calls `TerminateSessionServer` straight away rather than sitting there half-alive.

**Counting players** – Unreal's `AGameSession` is told about every player who joins and leaves. `AChrisGameSession` overrides two of its functions:

```cpp
void AChrisGameSession::RegisterPlayer(APlayerController* NewPlayer, const FUniqueNetIdRepl& UniqueId, bool bWasFromInvite)
{
    Super::RegisterPlayer(NewPlayer, UniqueId, bWasFromInvite);   // keep Unreal's own behaviour
    if (UChrisGameInstance* GameInstance = GetGameInstance<UChrisGameInstance>())
    {
        GameInstance->PlayerJoined(UniqueId);
    }
}
```

`Super::` calls the parent's version first, so Unreal still registers the player with the session, and then my code adds its own step (`virtual`/`override`, Phase 2). `PlayerJoined` clears the 100-second timer (someone came) and adds the player's ID to `PlayerRecord`. `PlayerRecord` is a `TSet`: a collection where each value can appear only once. If a player were ever registered twice, the set would still hold them once, so the count can't drift and the "last one out" check stays correct.

**Locking the lobby** – when every player has readied up with even teams, the game state calls `SetSessionJoinable(false)`. The session is hidden from searches, and the coordinator is told `"started"`.

**The last one out shuts down** – `PlayerLeft` removes the player from the set. When it's empty, the match is over for everyone, so it calls `TerminateSessionServer`.

**Shutting down, in the right order:**

```cpp
void UChrisGameInstance::TerminateSessionServer()
{
    // Sent first: every path below can reach RequestExit, and a queued HTTP request won't survive that
    ReportSessionStatusToCoordinator(TEXT("ended"));
    ...
    if (!SessionPtr->EndSession(FName{ ServerSessionName }))
    {
        FGenericPlatformMisc::RequestExit(false);
    }
}
```

The `"ended"` report goes **first**, because every path below it ends with `RequestExit`, which closes the process. An HTTP request still waiting to be sent would die with it, and the coordinator would then have to wait 90 seconds to notice the server was gone. Then it ends the EOS session, so the lobby disappears from EOS. `EndSessionCompleted` calls `RequestExit` once EOS confirms, or straight away if `EndSession` couldn't even start. When the process exits, `--rm` makes Docker delete the container, freeing its port.

**Every path ends** – a server shuts down when:

- **the last player leaves** – `PlayerLeft`
- **nobody joins within 100 seconds** – `WaitPlayerJoinTimeoutReached`
- **the session can't be created** – `CreateSession` and `OnSessionCreated` both fall back to terminating
- **the creator cancels** – the coordinator kills the process directly
- **it crashes** – no `"ended"` arrives, so the coordinator prunes it after 90 seconds without a heartbeat

**Links to other sections**

- **The coordinator service** (above) – the launch, the heartbeats and the prune.
- **Match stats & leaderboard** (below) – what the server sends before players leave.
- **[Gameplay framework](../gameplay-framework/)** – the lobby, hero selection and match flow the server runs in between.

#### Why I designed it this way

- **Servers clean up after themselves** – every way a match can end leads to one shutdown function, so no server is left running and using memory with nobody in it.
- **Everything at launch** – one server build, configured entirely by its command line, so the coordinator can start any number of lobbies from the same image.
- **Tell the coordinator first** – the last message goes out before the process can close, so the coordinator's list stays accurate without waiting for a timeout.
- **A set, not a counter** – counting players with a set means duplicate joins or leaves can't make the count wrong.

### Match stats & leaderboard

<figure class="diagram">
  <a href="../../diagrams/ob-leaderboard.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ob-leaderboard.svg" alt="How match results reach the leaderboard. Writing, where the server sends results once at match end: 1, AChrisGameState SubmitMatchResultsToLeaderboard runs with the winning team, on the server only, once, and never in the practice arena; 2, SeedStatsForAllPlayers makes sure every player has a row, because a player with no kills still needs their win or loss counted, while leavers have already sent theirs; 3, MakePlayerResult builds each player's JSON with their PUID, name, kills, deaths and whether they won, where the PUID is the Product User ID, which stays the same even if names change; 4, PostResultsToCoordinator sends it with an X-Server-Secret header taken from the server's command line, and its reply lambda doesn't capture this. Storing, trust nothing and add it up: 5, HasSecret checks the sender with hmac compare_digest, refusing a wrong or missing secret with 403, and an unset secret rejects everything rather than accepting an empty one; 6, ParseMatchPlayer checks every row for the right types, kills and deaths from 0 to 999, and cuts the name to 12 characters, skipping a bad row rather than the whole match; 7, RecordMatch uses an insert with on conflict do update, so a player's first match makes their row and later ones add on, with the name overwritten. Reading, and the leaver rule: 8, GET /Leaderboard calls GetLeaderboard, which sorts by wins, then win rate, then K/D, and returns the top 100 rows already sorted; 9, the client's FetchLeaderboard and LeaderboardFetched broadcast OnLeaderboardFetched, and the overlay fills its rows with gold, silver and bronze on top. Leaving counts as a loss: SubmitLeaverLoss sends a loss the moment a player leaves, with their kills and deaths so far, and after the result is in, leaving is free." /></a>
  <figcaption>Results go from the match server to the coordinator once, with a secret, and are added to each player's lifetime row in SQLite. The client only ever reads.</figcaption>
</figure>

<figure class="media">
  <a href="../../media/shots/OB6_match-stats-both.jpg" target="_blank" rel="noopener"><img src="../../media/shots/OB6_match-stats-both.jpg" alt="Two clients side by side, each showing the Match MVP and Match Stats panels with a Leave Match button." loading="lazy" /></a>
  <figcaption>Match stats on both clients at the end of a match.</figcaption>
</figure>

#### What it does

Every player who finishes a match gets a win or a loss, plus their kills and deaths, added to a **lifetime leaderboard** that lives on my server, not on anyone's PC. Leaving a match early counts as a loss. The leaderboard overlay in the menus shows the top players, sorted by wins, then win rate, then kill/death ratio, with each player's Steam name. Practice matches never count.

#### The short version

- **Only the match server writes** – when the match ends, the dedicated server, which saw every kill itself, sends everyone's results to the coordinator in one request. Clients never send stats, so nobody can send in fake results from their own PC.
- **A secret proves it's a real server** – the request carries a secret that only servers launched by the coordinator know.
- **Stats are keyed on the player's permanent ID** – the EOS Product User ID, not their name, so changing your Steam name keeps your stats.
- **SQLite adds it up** – one row per player. The first match creates the row; every later match adds to it.
- **The client only reads** – `GET /Leaderboard` returns the top 100, already sorted, and the overlay displays them.

#### Step by step

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Match ends | `AChrisGameMode` → [`SubmitMatchResultsToLeaderboard`](code:AChrisGameState::SubmitMatchResultsToLeaderboard)`(WinningTeamId)` | Server |
| 2 | A row for everyone | [`SeedStatsForAllPlayers`](code:AChrisGameState::SeedStatsForAllPlayers), skipping bots and spectators | Server |
| 3 | Build the JSON | [`MakePlayerResult`](code:AChrisGameState::MakePlayerResult)`(Puid, Name, Kills, Deaths, bWon)` per player | Server |
| 4 | Send with the secret | [`PostResultsToCoordinator`](code:AChrisGameState::PostResultsToCoordinator): `X-Server-Secret` → `POST /MatchResults` | Server |
| 5 | Check the sender | `HasSecret` → `403` if wrong | Coordinator |
| 6 | Check every row | `ParseMatchPlayer` → skip bad rows | Coordinator |
| 7 | Add it up | `RecordMatch`: `INSERT … ON CONFLICT(puid) DO UPDATE` | SQLite |
| 8 | Read and sort | `GET /Leaderboard` → `GetLeaderboard`: wins, win rate, K/D → top 100 | Coordinator |
| 9 | Show it | [`FetchLeaderboard`](code:UChrisGameInstance::FetchLeaderboard) → [`LeaderboardFetched`](code:UChrisGameInstance::LeaderboardFetched) → `OnLeaderboardFetched` → overlay | Client |
| – | Leaving early | [`AChrisGameMode::Logout`](code:AChrisGameMode::Logout) → [`SubmitLeaverLoss`](code:AChrisGameState::SubmitLeaverLoss): a loss, sent at once | Server |

#### How it works

**When results are sent** – the game mode calls `SubmitMatchResultsToLeaderboard` the moment a team wins the match, **not** when the stats screen appears a minute later. Whoever is connected at that moment finished the match, and anyone who leaves during the stats screen still gets their result. The function only runs:

- **on the server** – `HasAuthority()`
- **once per match** – `bMatchResultsSubmitted` guards it
- **never in the practice arena** – solo games against AI shouldn't earn leaderboard wins

**Every player gets a row** – match stats are normally created the first time a player scores or dies. A player who did neither would have no entry, and their win or loss would never be sent. `SeedStatsForAllPlayers` creates an entry for every real player first, so the result always counts. Bots and spectators are skipped, as they have no leaderboard identity.

**Which ID?** – EOS player IDs print as `EpicAccountId|ProductUserId`. With Epic accounts turned off, the first half is empty, so `ExtractProductUserId` keeps the part after the `|`: the **Product User ID (PUID)**. It's permanent per player for my game, so it's the key the database stores against. Names are capped at 12 characters by `AChrisPlayerState::SetPlayerName` (and again by the coordinator), so a long Steam name can't break the layout.

**Building and sending** – `MakePlayerResult` builds one JSON object per player: `PUID`, `NAME`, `KILLS`, `DEATHS` and `WON`. `PostResultsToCoordinator` wraps them in `{"PLAYERS": [...]}` and sends them:

- **The secret** – read from the server's own command line (`-SERVER_SECRET`), and sent as the `X-Server-Secret` header. If it's missing, nothing is sent, and an error is logged.
- **A 10-second timeout** – so a coordinator that's down can't leave the request hanging.
- **A reply handler that doesn't capture `this`** – the answer is only logged. By the time it arrives, the match may be over and the level torn down, so a lambda holding a pointer to the game state could be pointing at a deleted object. With nothing captured, it's always safe to run.

**Leaving counts as a loss** – my rule is that leaving after hero selection counts as a loss, so players can't dodge a defeat by quitting. `AChrisGameMode::Logout` is called whenever a player disconnects. If the match isn't over yet, it calls `SubmitLeaverLoss`, which sends that player a loss immediately, with their kills and deaths so far (zero if they left during hero selection). It's sent now because their player state is about to be destroyed. At match end, `SubmitMatchResultsToLeaderboard` skips anyone whose player state is gone, so a leaver is never counted twice. Once the result is in, leaving is free.

**The coordinator trusts nothing** – the secret and per-row checks are covered in the coordinator section: the right sender, whole numbers from 0 to 999, a real name and a real true/false, with bad rows skipped individually.

**Adding it up in one SQL statement** – `RecordMatch` uses an **upsert** (update or insert):

```sql
INSERT INTO players (puid, name, wins, losses, kills, deaths, updated_at)
VALUES (?, ?, ?, ?, ?, ?, ?)
ON CONFLICT(puid) DO UPDATE SET
    name   = excluded.name,                -- latest Steam name
    wins   = wins   + excluded.wins,
    losses = losses + excluded.losses,
    kills  = kills  + excluded.kills,
    deaths = deaths + excluded.deaths
```

- **A player's first match** inserts a new row.
- **Every later match** hits the `ON CONFLICT` because the PUID already exists, so it **adds** the new numbers to the old ones and updates the name, so a Steam name change shows up.
- **The `?` placeholders** are filled in by SQLite itself, never pasted into the SQL text, so a player named `'); DROP TABLE players; --` is just a strange name, not a command (**SQL injection** can't happen).
- **One transaction** – all players in a match are written together. The `with … conn:` block commits at the end, or rolls everything back if something fails, so a match is never half-recorded.

**Reading it** – `GetLeaderboard` reads every row and sorts in Python: most wins first, then the best win rate (wins ÷ games), then the best K/D (kills ÷ deaths, or just kills if they've never died, to avoid dividing by zero). It returns the top 100. On the client, `FetchLeaderboard` sends `GET /Leaderboard` with a 10-second timeout. `LeaderboardFetched` turns each JSON row into an `FLeaderboardEntry` and broadcasts `OnLeaderboardFetched(true, Entries)`. If anything fails (no reply, a bad status, unreadable JSON), it broadcasts `false` with an empty list, so the overlay can show "couldn't load" instead of waiting forever.

**Links to other sections**

- **The coordinator service** (above) – the secret and the per-row checks.
- **[UI](../ui-architecture/)** – the leaderboard overlay: drop-in animation, medal colours, paging.
- **[Gameplay framework](../gameplay-framework/)** – match end, the stats screen and leaving.

#### Why I designed it this way

- **The server is the only witness** – it saw every kill, so it's the only machine allowed to report them. Clients can't send in stats at all.
- **Keyed on an ID that never changes** – stats follow the player, not their name.
- **Sent at the moment the match is won** – the fairest point to say who finished, and before anyone can leave.
- **Leaving still counts** – a loss on disconnect stops players quitting to protect their record.
- **A tiny database that's enough** – SQLite is one file, needs no database server, and an upsert does all the maths in one statement.

### Deployment

<figure class="diagram">
  <a href="../../diagrams/ob-deploy.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ob-deploy.svg" alt="How the backend is deployed. Players' PCs run the Windows client build with Steam running, talk to the coordinator over HTTP, and send game traffic to a match server. Epic's EOS handles login with EOS Connect, the session list and search by GUID. Everything else runs on one AWS EC2 instance running Amazon Linux with Docker and Docker Compose. The coordinator container is python 3.9 slim with Flask and the Docker command line, has port 80 open to players, and has the host's Docker socket mounted so it can start sibling containers; its secrets come from a .env file, not the image, and a volume called leaderboard-data is mounted at /data. The coordinator starts server containers, one per match: a distroless image with the Linux server build, run with --rm and its port published, using ports 7777, 7778 and up, TCP and UDP, which delete themselves when they exit. The leaderboard-data volume holds the SQLite file, outside the container, so rebuilds and restarts keep every player's stats. It got there by packaging a Linux server and a Windows client, copying the ServerDeploy folder to EC2 with scp, and running docker compose up, which builds both images there. One command brings up the coordinator, and the coordinator brings up every match server. Clients find the coordinator from a COORDINATOR_URL command-line option or DefaultGame.ini, so a build can point at my PC or at AWS." /></a>
  <figcaption>One AWS machine runs everything. Docker Compose starts the coordinator, and the coordinator starts a server container for each match.</figcaption>
</figure>

#### What it does

The whole backend runs on **one Amazon EC2 instance** (a rented Linux machine in Amazon's cloud). One command, `docker compose up`, starts the coordinator. From then on, players anywhere can create lobbies, and the coordinator starts and stops match servers on that same machine. The leaderboard survives restarts and rebuilds, and the secrets live only on that machine.

#### The short version

- **Two builds of the game** – a **Windows client** for players, and a **Linux dedicated server**, built with the server target. Linux, because cloud machines run Linux and it's cheaper.
- **Docker** – packs a program and everything it needs into an **image**, which runs as a **container**: an isolated box that starts in seconds and is identical on my PC and on AWS.
- **Two images** – `coordinator` (Python, Flask and the Docker tools) and `server` (the Linux server build).
- **Docker Compose** – one file, `docker-compose.yaml`, that says how to build and run the coordinator: its port, its secrets, its storage, and access to Docker.
- **The coordinator starts its siblings** – it's given access to the host's Docker, so it can run `docker run server …` to start a new server container next to itself.

#### Step by step

| # | Step | What happens |
|---|---|---|
| 1 | Package | Build the Linux server (`AnimationTestingServer` target) and the Windows client |
| 2 | Copy | `scp` the `ServerDeploy` folder (both Dockerfiles, the compose file, the server build, the coordinator code) to the EC2 instance |
| 3 | Install | Docker, Docker Compose and the buildx plugin on Amazon Linux |
| 4 | Secrets | A `.env` file next to the compose file with `SERVER_SECRET` and `ADMIN_SECRET` |
| 5 | Start | `docker compose up`: builds both images, starts the coordinator on port 80 |
| 6 | Play | Clients send HTTP to the coordinator on port 80; it starts servers on ports 7777 and up; players connect to those ports directly |

#### How it works

**The server image** – `ServerDeploy/server/Dockerfile` is three lines:

```dockerfile
FROM gcr.io/distroless/cc-debian10:nonroot
COPY --chown=nonroot ./server /home/nonroot/server
ENTRYPOINT ["/home/nonroot/server/AnimationTesting/Binaries/Linux/AnimationTestingServer", "AnimationTesting"]
```

- **`distroless`** – a base image with almost nothing in it: no shell, no package manager, just the C++ libraries the server needs. That makes the image small, and there's very little for an attacker to use if they ever got in.
- **`nonroot`** – the server runs as an ordinary user, not as the all-powerful root user.
- **`ENTRYPOINT`** – the program the container runs. Anything after the image name in `docker run` (the session name, GUID, port and secret) is added on as its command line.

**The coordinator image** – a slim Python image, plus Flask, plus the Docker command-line tool. It needs the Docker tool because starting servers means running `docker run`.

**Docker Compose** – the compose file runs the coordinator with four important settings:

- **`ports: '80:80'`** – the coordinator listens on the machine's port 80, the normal web port, so clients reach it at the machine's address.
- **`environment: SERVER_SECRET=${SERVER_SECRET}`** – the secrets are read from the `.env` file on the machine when it starts. They're never written into an image or into Git.
- **`/var/run/docker.sock:/var/run/docker.sock`** – this hands the coordinator the host machine's Docker connection. When it runs `docker run server`, the new server is started **on the host**, as a sibling of the coordinator, not inside it. Servers can then publish their own ports to the outside world.
- **`leaderboard-data:/data`** – a **named volume**: storage that lives outside any container. The SQLite file is in `/data`, so rebuilding or restarting the coordinator keeps every player's stats.

**Ports** – each match server gets its own port, from 7777 up, published for both TCP and UDP (Unreal's game traffic is UDP), and the EC2 security group allows that range in. When a server exits, `--rm` deletes its container, and its port is free for the next match.

**Pointing a build at a coordinator** – the client finds the coordinator with `GetCoordinatorURLString`: a `-COORDINATOR_URL=` on the command line wins, otherwise it reads `CoordinatorURL` from `DefaultGame.ini`. So the same code can talk to a coordinator on my own PC while I'm developing, or to the one on AWS, without recompiling.

**Testing before the cloud** – the same pieces run on my PC. The `launchScripts` folder starts a local server and two clients side by side. The coordinator originally launched servers as plain processes (`CreateServerLocalTest`) before moving to Docker, and the old local coordinator is still in the repo.

**Links to other sections**

- **The coordinator service** (above) – what runs inside the coordinator container.
- **Server lifecycle** (above) – what runs inside each server container.
- **[Networking & replication](../networking-and-replication/)** – the dedicated server build and the testing setup on my PC.

#### Why I designed it this way

- **Containers, so it runs the same everywhere** – what works in Docker on my PC works on AWS, and a server that crashes takes nothing else down with it.
- **One container per match** – matches are isolated from each other, start in seconds, and delete themselves when they're done.
- **One machine, one command** – for a solo project, one EC2 instance with Docker Compose is cheap, simple to understand, and rebuilt in minutes.
- **Stats and secrets live outside the images** – a volume for data and a `.env` file for secrets, so images can be rebuilt freely and never contain anything private.

## How it connects

<figure class="diagram">
  <a href="../../diagrams/ob-connects.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ob-connects.svg" alt="How the online backend connects to the rest of the game. At the centre is the online backend: login, sessions, the coordinator, the server lifecycle and the leaderboard, built in UChrisGameInstance and coordinator.py. UI: the login page with its error and retry, the server browser and waiting screen, and the leaderboard overlay. Gameplay framework: locking the teams closes the session, the match end posts results, and leaving records a loss. Networking: the dedicated server and ClientTravel, PreLogin refusing late joins, and a network failure returning the player to the menu. Steam and EOS: Steam says who the player is, EOS holds the sessions and searches by GUID, and EOSPlus wraps both. Docker and AWS: the coordinator runs in a container, each match gets its own server container, and one EC2 instance runs it all. Audio and menus: menu music lives per level, and returning from a match keeps the login, so the intro doesn't replay." /></a>
  <figcaption>The online backend sits between the player's menus and everything outside the game: Steam, EOS, the coordinator and the cloud.</figcaption>
</figure>

- **[UI](../ui-architecture/)** – the login page with its error and retry, the server browser, the "creating lobby" waiting screen and the leaderboard overlay all listen to the game instance's delegates.
- **[Gameplay framework](../gameplay-framework/)** – locking the teams closes the session; the game mode sends results when the match is won and a loss when someone leaves.
- **[Networking & replication](../networking-and-replication/)** – once `ClientTravel` connects a player, the dedicated server runs the match. The lobby's `PreLogin` refuses late joins, and a network failure sends the player back to the menu.
- **Steam and EOS** – Steam says who the player is; EOS holds the sessions and finds a lobby by its GUID.
- **Docker and AWS** – the coordinator runs in a container and starts one container per match, all on one EC2 instance.

## Built to extend

#### Easy to add today

- **A new stat** – add a field to `MakePlayerResult`, a check in `ParseMatchPlayer` and a column in the SQL. The upsert pattern adds it up the same way.
- **A new endpoint** – one Python function with an `@app.route` line, and one HTTP request in C++.
- **More matches at once** – the coordinator hands out ports from 7777 to 8000, so one machine can run as many matches as its memory and CPU allow, with no code changes.
- **A different coordinator** – any build can be pointed at a new address with `-COORDINATOR_URL`, without recompiling.
- **More lobby details** – anything the server writes into its session settings, the client can read back from the search result, the same way as the name and port.

#### Would need work first

- **More than one machine** – the coordinator starts servers with its local Docker, so all matches run on the same EC2 instance. Spreading them across machines would need a fleet service (such as Amazon GameLift) or a coordinator that can start containers elsewhere.
- **Matchmaking** – players choose lobbies by name. Matching players by skill or region would need a queue on the coordinator.
- **Reconnecting** – a player who drops can't rejoin their match, because the session stops advertising once teams are locked.
- **Locking down the lobby endpoints** – `/Session` and `/SessionCancel` don't check who's asking (see below).

## Challenges & bugs

### Cancelling a lobby left its server running

- **Symptom** – after pressing cancel on the "creating lobby" screen, the server still booted and advertised a lobby that nobody would ever join, until its 100-second timeout.
- **Cause** – cancelling only stopped the client's search. The coordinator had launched a process it had no way to stop.
- **Fix** – the coordinator now keeps the process handle for each server it launches. Cancel sends `POST /SessionCancel` with the GUID, and the coordinator terminates that process and forgets it.
- **Lesson** – "cancel" has to reach every machine that started work, not just the one where the button was pressed.

### Players with no kills and no deaths were missing from the results

- **Symptom** – some players finished a match but their win or loss never reached the leaderboard.
- **Cause** – match stats were only created the first time a player scored or died. A quiet player had no entry, so nothing was sent for them.
- **Fix** – `SeedStatsForAllPlayers` creates an entry for every real player before results are built, skipping bots and spectators.
- **Lesson** – build results from the list of players, not from the list of things that happened.

### The coordinator rejected every player's stats

- **Symptom** – results reached the coordinator, but every row was refused as invalid.
- **Cause** – the coordinator checked that kills and deaths were whole numbers, and Unreal's JSON writer sends every number as a decimal: 5 arrives as `5.0`.
- **Fix** – `ToWholeNumber` accepts a decimal with nothing after the point as a whole number (and rules out `true`/`false`, which Python treats as numbers).
- **Lesson** – when two languages talk, check what's actually on the wire, not what you think you sent.

### Playing the arena directly sent me back to the menu

- **Symptom** – starting the arena map on its own, for quick solo testing, loaded the main menu instead.
- **Cause** – the EOS network driver uses peer-to-peer sockets that can only open for a logged-in user. Without a login it failed, and Unreal fell back to the default map.
- **Fix** – turned off EOS's peer-to-peer sockets (`bIsUsingP2PSockets=false`), so normal sockets are used, and set up a stand-in pawn and tagged spawn points for solo play.
- **Lesson** – online settings change how offline testing behaves too. Keep a way to test without the full login flow.

### Dedicated servers needed a source-built engine

- **Symptom** – the engine from the Epic launcher can't build a dedicated server at all.
- **Cause** – Epic only ships the server build targets with the engine's source code.
- **Fix** – built Unreal from source and moved the project to it. That broke asset compatibility (materials, clothing, animation references), which I recovered from Git and fixed by resaving the packages with the old engine.
- **Lesson** – decide on dedicated servers early, and switch engines on a branch with everything committed first.

## Optimisations

- **Polling at two speeds** – the targeted search for your own server runs every second (you're waiting for it) and asks for one result. The server browser runs every 8 seconds (raised from 3), because a lobby list doesn't need to be instant.
- **Everything has a deadline** – 120 s to find a created server, 30 s to join, 100 s for a server to get a player, 10 s for leaderboard requests, so nothing waits forever.
- **Heartbeats with slack** – one heartbeat every 30 s, pruned after 90 s: two missed beats, cheap for the server and tolerant of a lost message.
- **Sorted once, on the server** – the coordinator sorts the leaderboard and sends only the top 100, so the client just displays it.
- **Small, disposable servers** – the distroless image holds only what the server needs, and `--rm` means stopped containers never pile up.
- **Login hidden behind the intro** – the network round trip happens while the intro is playing.
- **To measure** – time from pressing "create" to arriving in the lobby (coordinator launch plus server boot plus EOS), locally and on AWS, and how many matches one EC2 instance can run at once.

## What I'd do differently

- **Check who's asking on every endpoint** – `/Session` and `/SessionCancel` accept any request, so anyone who found the address could start servers or cancel someone else's. Requiring the player's EOS login token, plus a rate limit, would close that.
- **HTTPS** – the coordinator speaks plain HTTP on port 80, so the server secret travels unencrypted. HTTPS, or keeping server-to-coordinator traffic on Docker's internal network, would protect it.
- **Pick ports safely** – two lobby requests arriving at the same moment can both see port 7777 as free before either container has started. Reserving the port in the coordinator's own list before launching would stop that.
- **Remember servers across restarts** – the list of running servers is only in memory, so restarting the coordinator forgets servers that are still running. It could rebuild the list from `docker ps`, or store it in SQLite.
- **Use the joinable list or delete it** – the client fetches `/Sessions` on every browser refresh, but the filter that would use it is switched off. One of them should go.
- **A production web server** – Flask's built-in server is meant for development. A proper one, such as gunicorn, handles many requests at once.
- **Smaller classes** – `UChrisGameInstance` holds login, sessions, server lifecycle, HTTP and the leaderboard in about 950 lines. Splitting it into a login service, a session service and a coordinator client would make each part easier to read and test.
