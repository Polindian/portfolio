---
title: "Networking & Replication"
summary: "Server-authoritative multiplayer on dedicated servers: who decides what, what replicates, who owns what, how abilities are predicted, and how I test it."
order: 3
tags: ["Dedicated server", "Replication", "RPCs", "Prediction", "EOS sessions"]
glance:
  - "A dedicated server is the only authority: damage, rewards, purchases and the match are decided there"
  - "Clients predict their own abilities and movement; menus like the shop wait for the server"
  - "Five replication and session bugs found and fixed; bandwidth measurement with Networking Insights is next"
keyFiles:
  - { path: "Framework/ChrisGameState.cpp", note: "Replicated match state" }
  - { path: "Player/ChrisPlayerState.cpp", note: "Replicated player data" }
  - { path: "Player/ChrisPlayerController.cpp", note: "Client/server RPCs" }
  - { path: "GAS/ChrisAbilitySystemComponent.cpp", note: "Ability replication" }
status: draft
---

## Features

### Authority model

<figure class="diagram">
  <a href="../../diagrams/net-authority.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/net-authority.svg" alt="Authority in eleven numbered steps, coloured by the machine that runs them. Every hero exists three times: the server's authority copy changes the rules and skips cosmetics, your PC's autonomous proxy is driven by you and predicts, and a friend's simulated proxy copies what the server sends. Waiting for the server, buying from the shop: 1, the client calls Server_Purchase with only the item; 2, the server checks the shop phase through its own Game Mode, the souls against the price, and free slots; 3, GrantItem, guarded by HasAuthority, changes the server's inventory; 4, Client_ItemAdded or Client_PurchaseFailed updates the shop UI. Predicting, a heavy attack: 5, the client starts the ability straight away with a prediction key; 6, the server runs the same checks and only it applies damage; 7, if it disagrees the ability ends and the predicted mana and cooldown are undone; 8, other players see the replicated montage about one ping later. Same code on every machine: 9, the replicated dead tag runs StartDeathSequence everywhere; 10, only the dying player's machine shows the banner and plays the death sound; 11, the dedicated server skips particles and sounds. Links: the framework and GAS foundations feed in; properties versus RPCs and GAS over the network follow. The table below lists every function." /></a>
  <figcaption>The server decides, the owning client predicts, and every machine runs the same code with the personal and cosmetic parts gated.</figcaption>
</figure>

<figure class="media">
  <video data-loop muted loop playsinline preload="none" poster="../../media/clips/NW1-GC15_pvp-both.jpg" aria-label="One fight on two clients at once: each screen shows the same server-decided result."><source src="../../media/clips/NW1-GC15_pvp-both.mp4" type="video/mp4"></video>
  <figcaption>One fight on two clients at once: each screen shows the same server-decided result.</figcaption>
</figure>

#### What it does

The game runs on a dedicated server, so no player is the host. The server is the only machine that changes the rules: damage, deaths, rewards, purchases, levelling and the match itself. Clients send it what the player wants to do and show the result. Two styles sit side by side. Menu actions like buying from the shop wait for the server's answer, because a short wait there is invisible. Combat doesn't wait: a player's own abilities and movement start instantly on their machine and the server checks them a moment later.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Runs on |
|---|---|---|---|
| 1 | Ask to buy | Shop UI → [`Server_Purchase`](code:UInventoryComponent::Server_Purchase_Implementation) with only the item | Owning client → server |
| 2 | Check | `GetAuthGameMode()` → `IsInShopPhase`, then `GetSoul()` against the item's `GetPrice()`, then free slot and stack checks | Server |
| 3 | Change | [`GrantItem`](code:UInventoryComponent::GrantItem), which refuses to run without authority | Server |
| 4 | Reply | [`Client_ItemAdded`](code:UInventoryComponent::Client_ItemAdded_Implementation) or [`Client_PurchaseFailed`](code:UInventoryComponent::Client_PurchaseFailed_Implementation) | Owning client |
| 5 | Start an attack | [`HandleAbilityInput`](code:AChrisPlayerCharacter::HandleAbilityInput) → `AbilityLocalInputPressed`: the ability, montage, mana cost and cooldown start straight away under a prediction key | Owning client |
| 6 | Real check | GAS runs the same activation checks on the server; inside the ability, [`HasAuthorityOrPredictionKey`](code:UStabAbility::ActivateAbility) lets both sides play the montage, and `K2_HasAuthority()` keeps damage on the server ([`StartCombo`](code:UStabAbility::StartCombo)) | Server |
| 7 | Agree or undo | Accepted: nothing visible changes. Rejected: the ability ends and the predicted cost and cooldown are removed | Owning client |
| 8 | Everyone else | GAS replicates the montage; each machine's notifies play the VFX and sounds | Other clients |
| 9 | Run everywhere | The dead tag replicates → [`DeathTagUpdated`](code:AChrisCharacter::DeathTagUpdated) → [`StartDeathSequence`](code:AChrisCharacter::StartDeathSequence) | Every machine |
| 10 | Personal bits | [`IsLocallyControlledByPlayer`](code:AChrisCharacter::IsLocallyControlledByPlayer) gates the death banner, the 2D death sound and the music effect | Dying player's machine |
| 11 | Skip on the server | `GetNetMode() == NM_DedicatedServer` returns early from cosmetic work, e.g. [`SpawnImpactVFX`](code:AProjectileActor::SpawnImpactVFX) | Server skips |

#### How it works

**Three copies of every hero** – each machine has its own copy of every character, and each copy has a role. The server's copy is the authority: the real one. On the player's own PC it's the autonomous proxy, which takes their input and predicts. On everyone else's PC it's a simulated proxy, which only copies what the server sends. The same C++ runs on all three, so the code asks which copy it is before doing anything that belongs in one place.

**Three questions** – `HasAuthority()` (in abilities, `K2_HasAuthority()`) asks "am I the server's copy?" and guards every rule change, more than 80 times in the code. `IsLocallyControlledByPlayer()` asks "is a human controlling this, on this machine?" and gates the HUD, 2D sounds and the camera. `GetNetMode() == NM_DedicatedServer` asks "am I a program with no screen?" and skips particles and sounds.

**Why my own local check** – Unreal's `IsLocallyControlled()` is true on the server for every skeleton, because their AI controllers live on the server. Skeletons share the hero's base class, so with the engine's check a skeleton dying in the practice arena would trigger the player's death banner and death music. [`IsLocallyControlledByPlayer`](code:AChrisCharacter::IsLocallyControlledByPlayer) asks for a local *player* controller instead.

**Replicate the state, react locally** – the death tag is the only thing that travels. Each machine sees it arrive and plays the death montage, dissolve and freeze itself, so everyone watches the hero die. Only the dying player's machine adds the banner and the death sting. Respawning works the same way when the tag is removed.

**The shop trusts nothing from the client** – the client sends which item it wants and nothing else. The server reads the price from its own copy of the item asset, the souls from its own attribute, and whether the shop is open from its own Game Mode. `GetAuthGameMode()` returns `nullptr` on a client, because the Game Mode only exists on the server. `GrantItem` is only ever called from inside `Server_Purchase` on the server, and it still checks `HasAuthority()` itself. If client code ever called it by mistake, it would refuse instead of creating an item that only the client believes in.

**Setting up a hero on each machine** – the server runs [`OnPossess`](code:AChrisPlayerController::OnPossess) the moment its controller takes over the newly spawned hero. That calls [`ServerSideInit`](code:AChrisCharacter::ServerSideInit), which wires up the ability system and then fills it: base stats, starting effects and every ability ([`UChrisAbilitySystemComponent::ServerSideInit`](code:UChrisAbilitySystemComponent::ServerSideInit)). A moment later, when the owning client's controller sees its new hero arrive, Unreal calls [`AcknowledgePossession`](code:AChrisPlayerController::AcknowledgePossession) there. That runs [`ClientSideInit`](code:AChrisCharacter::ClientSideInit) and spawns the HUD. Both run once per spawn; respawning reuses the same hero. Skeletons are set up from [`PossessedBy`](code:AChrisCharacter::PossessedBy) instead, because their AI controller exists only on the server and no client ever acknowledges possessing them.

**How abilities reach the client** – both init functions call `InitAbilityActorInfo`, but that only tells GAS on that machine which actor owns the ability system and which body it drives. It gives nothing. Only the server calls `GiveAbility`, which adds the ability to the ability system's list of granted abilities. That list is replicated, so it arrives on the owning client by itself. Stats arrive the same way, through the attribute sets' replicated properties. GAS refuses `GiveAbility` on a client, and even if a modified client added one to its own list, the server's list wouldn't have it and every activation would be rejected.

**Links to other sections**

- **[GAS foundations](../gas-and-combat/#gas-foundations)** – the same startup in full: which stats, effects and abilities the server gives, and how a key press finds its ability.
- **[The shop](../gas-and-combat/#the-shop-buying-an-item)** – what happens after `GrantItem`: skills, upgrades and consumables.
- **[Death, stun, knockback & rewards](../gas-and-combat/#death-stun-knockback--rewards)** – the full death sequence that step 9 starts on every machine.
- **Replicated properties vs RPCs** (next) – how the shop's request and reply, and the dead tag, actually travel.
- **GAS over the network** – prediction keys and what a rollback undoes.

#### Why I designed it this way

- **A dedicated server, not a listen server** – with a listen server one player is the host. The host plays with no lag, its machine is the authority so it can cheat, a bad host connection lags everyone, and if the host quits the match ends. A dedicated server is neutral: a player with a bad connection only lags themselves.
- **Wait in menus, predict in combat** – waiting costs nothing in the shop and keeps the code simple, with nothing to undo. Waiting a full round trip before a sword swing starts would make combat feel broken at 100 ms of ping, so abilities are predicted and the rare rejection is rolled back.
- **The server owns the result, not just the check** – damage, rewards and items are only ever applied on the server. A client can say what it wants to do; it can never say what happened.
- **Guards inside each function** – server-only functions check authority themselves rather than trusting their callers, so a mistake elsewhere fails safely.
- **No lag compensation** – the server checks hits against its own current positions. Shooters rewind time so a shot that looked like a hit counts; for a close-range melee arena the difference is small, and rewinding would add a lot of complexity.

### Replicated properties vs RPCs

<figure class="diagram">
  <a href="../../diagrams/net-props-rpcs.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/net-props-rpcs.svg" alt="Replicated properties and RPCs in fourteen numbered steps. State: 1, GetLifetimeReplicatedProps registers each property and says who receives it and when its OnRep runs; 2, only the server changes it, for example AddDeath or SetArenaAmbienceActive; 3, it arrives at the next network update only if it differs from the last value sent, and late joiners receive the current value; 4, the client's OnRep reacts, broadcasting match stats to the UI or starting the ambience loop. Attributes take the same path into GAS: 5, OnRep_Health runs after the number is already copied; 6, GAMEPLAYATTRIBUTE_REPNOTIFY tells the ability system component the old and new value; 7, it re-applies any still-pending predicted change so bars don't flicker; 8, it fires the attribute-changed delegate that the health bars and HealthUpdated listen to. Messages: 9, Server RPCs such as Server_Purchase go from a client to the server, only on actors the client owns; 10, Client RPCs such as Client_OnRoundStart go from the server to one client; 11, all 36 RPCs are reliable; 12, there are no multicasts, because cosmetics travel through GAS montages and cues. Patterns: 13, OnRep never runs on the server, so setters call the same function themselves; 14, a counter that goes up for every reset can't be missed the way a bool flipped on and off can. A property holds lasting state that late joiners receive; an RPC is a moment that anyone not connected misses. The table below lists every function." /></a>
  <figcaption>Lasting state travels as replicated properties that every client reacts to; one-off moments travel as RPCs.</figcaption>
</figure>

<figure class="media">
  <video data-loop muted loop playsinline preload="none" poster="../../media/clips/NW3_round-banners-both.jpg" aria-label="The round result reaches both clients together: ROUND LOST on one, ROUND WON on the other."><source src="../../media/clips/NW3_round-banners-both.mp4" type="video/mp4"></video>
  <figcaption>The round result reaches both clients together: ROUND LOST on one, ROUND WON on the other.</figcaption>
</figure>

<figure class="media">
  <video data-loop muted loop playsinline preload="none" poster="../../media/clips/NW3_match-end-both.jpg" aria-label="Match end: MATCH LOST / MATCH WON, then the same team banner on both screens."><source src="../../media/clips/NW3_match-end-both.mp4" type="video/mp4"></video>
  <figcaption>Match end: MATCH LOST / MATCH WON, then the same team banner on both screens.</figcaption>
</figure>

#### What it does

Everything the server decides has to reach the clients one of two ways. **Replicated properties** carry state that lasts, like match stats, the arena ambience and every attribute: the server changes the value and Unreal keeps each client's copy up to date, including players who connect later. **RPCs** carry moments: a client asking to buy something, or the server telling one player the round has started. The game has 36 RPCs and no multicasts: anything every player should see travels as state or through GAS.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Runs on |
|---|---|---|---|
| 1 | Register | [`GetLifetimeReplicatedProps`](code:AChrisGameState::GetLifetimeReplicatedProps) → `DOREPLIFETIME_CONDITION_NOTIFY(..., COND_None, REPNOTIFY_Always)` | Every machine (set-up) |
| 2 | Server changes it | [`AddDeath`](code:AChrisGameState::AddDeath), [`SetArenaAmbienceActive`](code:AChrisGameState::SetArenaAmbienceActive) | Server |
| 3 | It arrives | At the actor's next network update, only if the value differs from the last one sent to that client | Every client |
| 4 | React | [`OnRep_MatchStatsArray`](code:AChrisGameState::OnRep_MatchStatsArray) → `OnMatchStatsUpdated.Broadcast`; [`OnRep_ArenaAmbienceActive`](code:AChrisGameState::OnRep_ArenaAmbienceActive) → `ApplyArenaAmbienceState` | Every client |
| 5 | Health arrives | [`OnRep_Health`](code:UChrisAttributeSet::OnRep_Health) | Every client |
| 6 | Tell GAS | `GAMEPLAYATTRIBUTE_REPNOTIFY(UChrisAttributeSet, Health, OldValue)` → the ASC's `SetBaseAttributeValueFromReplication` | Every client |
| 7 | Keep predictions | The ASC re-applies any predicted change still waiting for the server | Owning client |
| 8 | Fire the delegate | `GetGameplayAttributeValueChangeDelegate` → [`UValueGauge::ValueChanged`](code:UValueGauge::ValueChanged), [`HealthUpdated`](code:UChrisAbilitySystemComponent::HealthUpdated) | Every client |
| 9 | Server RPC | [`Server_Purchase`](code:UInventoryComponent::Server_Purchase_Implementation), [`Server_VoteContinue`](code:AChrisPlayerController::Server_VoteContinue_Implementation), [`Server_ReportLoaded`](code:AChrisPlayerController::Server_ReportLoaded_Implementation) | Owning client → server |
| 10 | Client RPC | [`StartRound`](code:AChrisGameMode::StartRound) → `ForEachPlayerController` → [`Client_OnRoundStart`](code:AChrisPlayerController::Client_OnRoundStart_Implementation); [`Client_ShowBanner`](code:AChrisPlayerController::Client_ShowBanner_Implementation) | Server → one client |
| 11 | All reliable | Every `UFUNCTION(Server, …)` and `UFUNCTION(Client, …)` is `Reliable` | Both |
| 12 | No multicasts | Replicated montages fire notifies on each machine; gameplay effects carry cues | Every client |
| 13 | No OnRep on the server | [`SetArenaAmbienceActive`](code:AChrisGameState::SetArenaAmbienceActive) and [`ServerResetToUnequipped`](code:USwordEquipComponent::ServerResetToUnequipped) call the same function their OnRep calls | Server |
| 14 | A counter as an event | [`ServerResetToUnequipped`](code:USwordEquipComponent::ServerResetToUnequipped) → `++ResetCount` → [`OnRep_ResetCount`](code:USwordEquipComponent::OnRep_ResetCount) → `ResetToUnequipped` | Server → every client |

#### How it works

**Registering a property** – a variable marked `Replicated` or `ReplicatedUsing = OnRep_…` only replicates once it's listed in `GetLifetimeReplicatedProps`. `DOREPLIFETIME_CONDITION_NOTIFY` adds two choices: a condition for who receives it (`COND_None` means everyone) and when the OnRep runs (`REPNOTIFY_Always` runs it on every update that arrives, even one that looks unchanged).

**Snapshots, not a stream of changes** – the server doesn't send a message for every change. At each of an actor's network updates it compares every replicated property's current value with the last value it sent to each client, and sends only the ones that differ. Anything that changes and changes back between two updates is never seen. A newly connected player receives the current value of everything, so a late joiner hears the arena ambience straight away: the value arrives as `true`, the OnRep runs, and the loop starts.

**OnRep is the client's hook** – a replicated value changes silently. The OnRep function is where a client reacts. `OnRep_MatchStatsArray` broadcasts a delegate that the scoreboard and match stats screen listen to, so the Game State never needs to know which widgets exist.

**Attributes: why the macro is needed** – by the time `OnRep_Health` runs, the new number has already been copied into the variable, but nothing else knows. Everything that shows health listens to GAS, not to the variable: the health bars bind to `GetGameplayAttributeValueChangeDelegate` and so does the low-health vignette. `GAMEPLAYATTRIBUTE_REPNOTIFY` hands the new and old values to the ability system component, which then fires that delegate. Without the one line, the value would be correct on every client while their health bars and vignette stayed frozen. On the server it isn't needed, because the server changes attributes through GAS in the first place.

**Attributes: why predictions are re-applied** – a hero's own client predicts some changes before the server has seen them. Casting a heavy attack spends its mana on the client immediately: the bar shows 100 → 70. The server may still send Mana = 100 for a moment, because it hasn't processed the cast yet. If that value simply replaced the client's, the bar would jump back to 100 and then drop to 70 again when the server caught up. Instead, the ability system takes the server's 100 and re-applies the still-pending predicted −30, so the player keeps seeing 70. Once the server confirms the cast, the prediction is cleared and the server's own 70 is used. If the server rejects the cast, the prediction is removed and the bar goes back up to 100. That's the rollback a player sees.

**OnRep never runs on the server** – in C++ an OnRep only runs when an update arrives, and the server is where updates come from. Any setter whose OnRep does real work calls the same function itself: `SetArenaAmbienceActive` calls `ApplyArenaAmbienceState`, which matters on a listen server where the host is also a player, and returns early on a dedicated server. `ServerResetToUnequipped` resets the server's own swords directly for the same reason.

**A counter as an event** – resetting swords at the start of a round is a one-off event that should reach every client, including on the next round and the one after. A `bool` can't do this: after the first reset it stays `true`, and setting `true` again isn't a change, so nothing is sent; switching it off and on again between two network updates looks like no change at all. `ResetCount` goes up by one for every reset, so each reset is a new value the client can't miss. It's a `uint8`, so it wraps from 255 to 0, which is still a change.

**RPCs, and why all of them are reliable** – a Server RPC runs on the server when a client calls it, but only on actors that client owns, which the next section covers. A Client RPC runs on the one player who owns the actor it's called on. All 36 are `Reliable`: guaranteed to arrive, in order, resent if lost. That's right for phase changes, banners and purchases, where a missed message breaks the game. The cost is that a client with too many reliable messages queued up during a lag spike gets disconnected, so frequent, quickly outdated messages should be unreliable.

**Why there are no multicasts** – everything every player should see already travels another way. GAS replicates the montages abilities play, and each machine's anim notifies spawn the VFX and sounds. Gameplay effects carry gameplay cues. Deaths travel as a replicated tag. A multicast would only repeat what those already deliver.

**Links to other sections**

- **Authority** (previous) – only the server writes replicated state; clients only read it.
- **[Match flow](../gameplay-framework/)** – the phase changes these Client RPCs announce come from the Game Mode's match loop.
- **[Attributes, XP & levelling](../gas-and-combat/#attributes-xp--levelling)** – the attribute sets whose properties replicate here.
- **Ownership & relevancy** (next) – which actors a client is allowed to call Server RPCs on, and which actors each client receives at all.

#### Why I designed it this way

- **State on the Game State, moments as RPCs** – match stats and the ambience are state, so anyone who connects gets them. Purchases and requests are moments, so they're RPCs. The one exception I'd change is the round timer: it's announced by RPC, so a player who reconnects mid-round misses it (see What I'd do differently).
- **Delegates on the OnRep, not UI code** – the Game State broadcasts and widgets subscribe. It never needs to know what UI exists, and a new widget is one more listener.
- **Everyone gets every attribute today** – every attribute uses `COND_None`, which kept set-up simple, but it sends private values like souls and proc counters to every player. Owner-only replication is on my list.
- **Reliable everywhere, deliberately for now** – every RPC is a state change or a request, where losing one is worse than resending it. The countdown tick is the one I'd remove: the client already knows the countdown's length and can count itself.

### Ownership & relevancy

<figure class="diagram">
  <a href="../../diagrams/net-ownership.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/net-ownership.svg" alt="Ownership and relevancy in fourteen numbered steps. Possession sets the owner: 1, the engine's RestartPlayer asks GetDefaultPawnClassForController for the hero the player picked; 2, SpawnDefaultPawnFor sets the team and start spot and spawns it; 3, Possess calls PossessedBy, which sets the hero's owner to the player controller; 4, ownership chains from the inventory component to the hero, the player controller and the player's connection, while skeletons are owned by server-only AI controllers. One connection only: 5, Server_Purchase is accepted only from the connection that owns the inventory; 6, Client_ItemAdded is sent down the same chain to that one player; 7, actors with no player owner, like the flag and skeletons, can't receive Server RPCs from clients. Who receives what: 8, the flag is always relevant, so every client gets it however far away; 9, its capture maths run only on the server; 10, the PlayerState is checked up to 100 times a second instead of the default once. The projectile: 11, it spawns with the hero as owner and always spawns; 12, it aims along the owner's camera; 13, it replicates only direction, speed and team, with the start position sent in the spawn; 14, every machine moves it itself and only server hits count. The table below lists every function." /></a>
  <figcaption>Possession makes each hero belong to one player's connection; relevancy and update frequency decide who receives an actor and how often.</figcaption>
</figure>

#### What it does

Every actor has an owner, and ownership decides two things: which player may call a Server RPC on it, and which single player a Client RPC reaches. A hero belongs to the player controlling it from the moment it's possessed, so only that player can buy with its inventory. Separately, relevancy and update frequency decide which clients receive an actor at all and how often the server checks it for changes: the flag reaches everyone wherever they stand, and the projectile sends only where it started and which way it's going.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Runs on |
|---|---|---|---|
| 1 | Need a hero | Engine `RestartPlayer` → [`GetDefaultPawnClassForController`](code:AChrisGameMode::GetDefaultPawnClassForController_Implementation) → the hero picked in hero select | Server |
| 2 | Spawn | [`SpawnDefaultPawnFor`](code:AChrisGameMode::SpawnDefaultPawnFor_Implementation) → team ID, `FindNextStartSpotForTeam`, spawn | Server |
| 3 | Possess | Engine `Possess` → `APawn::PossessedBy` → `SetOwner(controller)` → [`OnPossess`](code:AChrisPlayerController::OnPossess), [`PossessedBy`](code:AChrisCharacter::PossessedBy) | Server |
| 4 | Owning connection | Inventory component → hero → player controller → that player's connection | Server |
| 5 | Server RPC accepted | [`Server_Purchase`](code:UInventoryComponent::Server_Purchase_Implementation), only from the owning connection | Owning client → server |
| 6 | Client RPC delivered | [`Client_ItemAdded`](code:UInventoryComponent::Client_ItemAdded_Implementation), only to the owning connection | Server → owning client |
| 7 | No owner, no RPCs | The flag and skeletons have no player owner; skeletons are owned by [server-only AI controllers](code:AChrisAIController::OnPossess) | Server |
| 8 | Always relevant | [`AFlag`](code:AFlag::AFlag) sets `bAlwaysRelevant = true` | Every client |
| 9 | Rules on the server | [`AFlag::Tick`](code:AFlag::Tick) returns unless `HasAuthority()` | Server |
| 10 | Update frequency | [`AChrisPlayerState`](code:AChrisPlayerState::AChrisPlayerState) → `SetNetUpdateFrequency(100.f)` | Server |
| 11 | Spawn with an owner | [`UGA_Shoot::ShootProjectile`](code:UGA_Shoot::ShootProjectile) → `SpawnParams.Owner = hero`, `AlwaysSpawn` | Server |
| 12 | Aim | [`AProjectileActor::ShootProjectile`](code:AProjectileActor::ShootProjectile) → `GetOwner()->GetActorEyesViewPoint` | Server |
| 13 | Send three values | `MoveDirection`, `ProjectileSpeed`, `TeamId`; the start position travels with the spawn | Every client |
| 14 | Every machine moves it | [`AProjectileActor::Tick`](code:AProjectileActor::Tick) → `location += direction × speed × DeltaTime` | Every machine |

#### How it works

**Possession creates the ownership chain** – when a player needs a hero, the engine's `RestartPlayer` asks the Game Mode which hero class to spawn (the one picked in hero select) and where (the team's next start spot), spawns it, and calls `Possess`. Inside the engine's `APawn::PossessedBy`, the hero's owner is set to the player controller. From then on, Unreal can follow owners upwards from anything on the hero: the inventory component belongs to the hero, the hero to the player controller, and the player controller to that player's network connection. Skeletons are possessed the same way by an AI controller, which exists only on the server, so no player owns them.

**What ownership controls** – when a Server RPC arrives, the server only runs it if it came from the connection at the end of that chain, so one player can never buy with another player's inventory. A Client RPC goes the other way: the server follows the same chain and sends it to that one connection, so `Client_ItemAdded` reaches the buyer and nobody else. Actors with no player owner, like the flag, can't be called into from clients at all.

**The inventory component doesn't need to replicate** – a component created in its actor's constructor can send and receive RPCs as long as its actor replicates, because both sides can find it by name. The inventory has no replicated properties, only RPCs, so it isn't set to replicate. The sword component is, because it has a replicated property.

**Relevancy: who receives an actor** – the server only sends an actor to clients it considers relevant, mostly decided by distance. A player far from a flag would stop receiving its updates and see a frozen capture bar. `bAlwaysRelevant` sends the flag to every client wherever they are, which suits an objective that every HUD shows.

**One capture result for everyone** – the flag's overlap sphere fires on clients too, but its `Tick` does nothing unless it's the server's copy. Clients see overlaps at slightly different moments, so if each counted capture time they'd disagree; the server's numbers are replicated to everyone instead.

**Net update frequency: how often the server checks** – an actor's net update frequency is how many times per second the server checks it for changed properties to send. It only sends when something has changed. A PlayerState defaults to once a second, which would make picks in hero select appear up to a second late, so I raised it to 100. The cost is that the server keeps checking it 100 times a second for the whole match, although the hero selection only changes during hero select. The better version is to leave it low and call `ForceNetUpdate()` right after the selection changes, which sends the actor straight away.

**The projectile replicates its start, not its path** – the projectile is spawned on the server with the shooter as its owner. It aims along `GetActorEyesViewPoint`, which for a player is their camera's direction, so shots go where the crosshair points. A replicated actor's starting position and rotation travel with its spawn message, so only three values are replicated on top: direction, speed and team. Every machine then moves its own copy each frame. A client receives the spawn about one ping late, so its copy starts slightly behind the server's, and its sweeps may look like a hit or a miss a little differently, but only the server's hit applies damage.

**Links to other sections**

- **Authority** – possession is where the server-side and client-side set-up start.
- **Replicated properties vs RPCs** – the RPCs whose routing ownership decides.
- **[Ranged & area abilities](../gas-and-combat/#ranged--area-abilities)** – what happens when the projectile hits.
- **[The capture zones](../gameplay-framework/)** – the flag's capture rules in full.
- **GAS over the network** (next) – how abilities use the same ownership for prediction.

#### Why I designed it this way

- **Ownership through possession, not by hand** – the engine sets the owner when a hero is possessed, so every component on the hero gets the right connection for its RPCs without any extra code.
- **The flag is always relevant** – the arena is small and the flag drives every player's HUD, so the cost of always sending it is tiny compared with a capture bar that freezes for someone across the map.
- **The projectile sends three values** – sending its position every update would cost bandwidth for every shot in flight. A straight line at a fixed speed is fully described by where it started, which way it's going and how fast, so every machine can draw it from those.
- **Raised update frequency, for now** – making hero select feel instant was the priority. `ForceNetUpdate()` on change would keep that and stop the constant checks; it's on my list.

### GAS over the network

<figure class="diagram">
  <a href="../../diagrams/net-gas.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/net-gas.svg" alt="GAS over the network in fourteen numbered steps. Predict on your own PC: 1, HandleAbilityInput calls AbilityLocalInputPressed to find the bound ability; 2, CanActivateAbility checks blocking tags, mana and cooldown locally; 3, K2_CommitAbility spends the mana and starts the cooldown straight away under a prediction key; 4, HasAuthorityOrPredictionKey lets the montage and combo listener start instantly. The server's real run: 5, the activation request arrives with the prediction key about half a ping later; 6, the server checks and pays again with its own values; 7, damage, rewards and pushes only happen behind K2_HasAuthority; 8, if the server agrees nothing changes, and if it rejects, the ability ends and the predicted cost and cooldown are undone. Presses while an ability is running: 9, the client sends the input event to its own predicted ability; 10, Server_SendGameplayEventToSelf sends it to the server's copy, which deals the damage; 11, its validation accepts any tag and any target data, so the fix is input tags only with no data. Server-only and cosmetic: 12, GAP_Dead and GAP_Launched are server-only because only the server sends the events that start them; 13, hit sparks use local gameplay cues because every machine plays the montage; 14, the replication mode is the default Full, and Mixed for heroes and Minimal for skeletons would send less. The table below lists every function." /></a>
  <figcaption>The owning client predicts its own ability straight away; the server runs it again for real, owns every result, and rolls the client back if it disagrees.</figcaption>
</figure>

#### What it does

Abilities feel instant at any ping because the player's own machine predicts them: the montage starts, the mana drops and the cooldown begins the moment the key is pressed. The server runs the same ability a moment later with its own values, and only the server applies damage, rewards and pushes. If the server disagrees, the client's prediction is undone. Passive reactions like dying and being launched run only on the server, and cosmetic hit sparks are played locally on every machine instead of being sent over the network.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Runs on |
|---|---|---|---|
| 1 | Press | [`HandleAbilityInput`](code:AChrisPlayerCharacter::HandleAbilityInput) → `AbilityLocalInputPressed(InputID)` | Owning client |
| 2 | Can I? | `CanActivateAbility`: blocking tags, cost, cooldown | Owning client |
| 3 | Pay, predicted | [`ActivateAbility`](code:UStabAbility::ActivateAbility) → `K2_CommitAbility` under a prediction key | Owning client |
| 4 | Play now | `HasAuthorityOrPredictionKey` → `PlayMontageAndWait`, `WaitGameplayEvent` | Owning client and server |
| 5 | Request arrives | GAS sends the activation with its prediction key | Server |
| 6 | Check and pay again | `CanActivateAbility` → `ActivateAbility` → `K2_CommitAbility` with the server's values | Server |
| 7 | Results | `K2_HasAuthority()` around damage in [`StartCombo`](code:UStabAbility::StartCombo) | Server |
| 8 | Agree or roll back | Accepted: nothing changes. Rejected: the ability ends and the predicted cost and cooldown are removed | Owning client |
| 9 | Tell my copy | `SendGameplayEventToActor` → the predicted ability's `WaitGameplayEvent` | Owning client |
| 10 | Tell the server's copy | [`Server_SendGameplayEventToSelf`](code:AChrisCharacter::Server_SendGameplayEventToSelf_Implementation) → `SendGameplayEventToActor` | Owning client → server |
| 11 | The hole | `_Validate` returns `true` for any tag and any event data | Server |
| 12 | Server-only passives | [`UGAP_Dead`](code:UGAP_Dead::UGAP_Dead), [`UGAP_Launched`](code:UGAP_Launched::UGAP_Launched) → `NetExecutionPolicy = ServerOnly` | Server |
| 13 | Local cues | [`SendLocalGameplayCue`](code:UAN_SendTargetGroup::SendLocalGameplayCue) → the cue manager's `HandleGameplayCue` | Every client |
| 14 | Replication mode | No `SetReplicationMode` in [`AChrisCharacter`](code:AChrisCharacter::AChrisCharacter), so the default, Full | Server |

#### How it works

**Predicting on the player's machine** – pressing a key calls `AbilityLocalInputPressed`, which finds the ability bound to that input. GAS first asks `CanActivateAbility`: is the player blocked by a tag like stun, and do they have the mana and no cooldown? If so, the ability starts on the player's own machine without waiting. `CommitAbility` then pays for it: it applies the mana cost and starts the cooldown, but on the client both are predictions, tagged with a prediction key, so the bar drops and the cooldown icon starts immediately.

**Why the server checks again** – the client's checks only decide whether it's worth predicting. The server never takes the client's word for anything, so when the activation request arrives it runs `CanActivateAbility` and `CommitAbility` again with its own mana, tags and cooldowns. The two can disagree: the player may have been stunned on the server a moment before their press arrived. Checking before paying also matters on its own, because an ability can commit some time after it starts and the cost or cooldown may have changed in between.

**Agree or roll back** – if the server agrees, nothing visible happens, because the player has been attacking all along. If it rejects the activation, it tells the client which prediction key failed, and everything predicted under that key is removed: the ability ends, and the mana and cooldown go back. Honest players rarely see this, because their client ran the same checks first.

**`HasAuthorityOrPredictionKey`** – inside the ability, this asks: "am I the server, or the client that predicted this activation?" Both pass, so both start the montage and the combo listener. Using `HasAuthority()` alone would make the player's own attack wait a full round trip for the server's montage to replicate back.

**Both sides change the walk speed** – attacks slow the hero down by setting `MaxWalkSpeed`, and the ability does it on both machines. Character movement is predicted too: the client moves with its own speed and sends its moves, and the server replays them with its speed and compares. If only the server changed the speed, the two positions would drift apart and the server would correct the client, which the player sees as rubber-banding. Lag on its own doesn't cause that; the moves carry timestamps, so they're replayed in step. A difference in the rules each side uses does. The speed-override tag added alongside it is a loose tag that doesn't replicate, which is fine: only the two machines running the ability need it, and other players see the slowdown through the hero's replicated position.

**Presses during an ability** – the first press of an attack goes through the normal input path. Further presses while it's running, which advance a combo or keep shooting, are sent as gameplay events: once to the player's own copy, so the predicted combo continues instantly, and once to the server's copy through `Server_SendGameplayEventToSelf`, because the server's ability is waiting for the same event before it deals the combo damage. Without the first, the combo would lag by a round trip; without the second, the server's ability would never continue and the combo would deal no damage.

**The hole in that RPC** – `Server_SendGameplayEventToSelf` accepts a tag and a full event payload from the client, and its validation accepts everything. The payload can carry target data, a list of hit actors. A modified client could send the stab's damage event with every enemy in the list, and the server would damage them all. The fix is to accept only the known input tags and no payload: a client should only ever tell the server what it wants to do, never what happened.

**Server-only passives** – dying and being launched are abilities with the `ServerOnly` execution policy. Only the server sends the events that start them (the dead event from the health check, the push event from server-side damage), so a client copy would never start anyway, and everything they do (rewards, match stats, launching) is server work whose results replicate.

**Gameplay cues: cosmetic feedback** – a gameplay cue is GAS's way of playing cosmetic feedback like particles, sounds and camera shake, named by a tag such as `GameplayCue.blinded`. Gameplay logic never depends on a cue, and a dedicated server doesn't play them. A cue can be replicated, sent from the server to everyone through the ability system component, or played locally on one machine through the cue manager. The sword's hit sparks are local: the hit-detection notify runs on every machine playing the attack, because GAS replicates the montage, so each machine detects its own hit and sparks it without any network message. Very occasionally that means a spark for a hit the server decided missed, which is acceptable for something cosmetic.

**How much the ability system sends** – GAS has three replication modes. Full sends every gameplay effect to every client. Mixed sends effects only to their owner and tags and cues to everyone, which is Epic's recommendation for player-controlled characters. Minimal sends no effects at all, only tags and cues, which suits AI. The game uses the default, Full, so every buff, potion and cooldown effect on every hero and skeleton reaches every client.

**Links to other sections**

- **Ownership & relevancy** – the hero owns its ability system, which is what lets its client predict.
- **[GAS foundations](../gas-and-combat/#gas-foundations)** – input IDs, granting abilities, and the ability list that replicates to the client.
- **[Melee combos & hit detection](../gas-and-combat/#melee-combos--hit-detection)** – what the server does with each combo event and hit.
- **[Death, stun, knockback & rewards](../gas-and-combat/#death-stun-knockback--rewards)** – the two server-only passives in full.
- **Testing setup** (next) – checking prediction and rollback under simulated lag.

#### Why I designed it this way

- **Predict the player's own actions, decide everything else on the server** – an attack that waits a round trip feels broken, but its results affect other players, so only the start of an ability is predicted and every result stays on the server.
- **Server-only for reactions** – dying and being launched happen to a player, not because of their input, so nothing needs predicting and nothing should be decided by the client.
- **Local cues for hit sparks** – every machine already knows about the swing, so sending sparks over the network would only repeat what each machine can work out. It was a measurable saving on busy fights.
- **Known gaps** – the gameplay-event RPC trusts its payload, and the replication mode is the default. Both are on my list (see What I'd do differently).

### Testing setup

<figure class="diagram">
  <a href="../../diagrams/net-testing.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/net-testing.svg" alt="Testing multiplayer in ten numbered steps. Three ways to run a match: play in the editor as client, with a dedicated server and clients connected directly and no backend; the online flow on one PC, with launch scripts, the local coordinator and Epic Online Services; and the same flow on AWS with packaged Linux servers in Docker. The online flow on one PC: 1, a script launches two game clients, each logged in as a different Epic test account through the Dev Auth Tool; 2, a client invents a search ID and asks the coordinator for a match, and the coordinator launches a dedicated server; 3, the server takes the next free port, advertises an EOS session tagged with the search ID and port, and sends heartbeats; 4, the client finds that session, uses 127.0.0.1 with the server's port, and travels. On AWS: 5, the coordinator runs in a container at a public address; 6, it starts a server container per match with its port opened, reading free ports from Docker; 7, a secret lets only those servers post match results. Making tests realistic: 8, network emulation adds lag and packet loss; 9, the practice arena with skeletons, and planned debug tools, replace a second player; 10, a networking trace measures bytes per actor, property and RPC. The table below lists every function." /></a>
  <figcaption>Play-in-editor for gameplay, the full online flow on one PC for the backend, and the same flow on AWS over the real internet.</figcaption>
</figure>

#### What it does

I test multiplayer three ways. Playing in the editor as a client starts a dedicated server and several clients connected directly, which is the fastest way to check gameplay and replication. Launch scripts run the full online flow on one PC: two game clients log in as different Epic accounts, the local coordinator starts a real dedicated server, and the clients find it through EOS sessions. The same flow runs on AWS with packaged Linux servers in Docker containers, so the last checks happen over the real internet.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Runs on |
|---|---|---|---|
| 1 | Two clients | `launchTwoClients.bat` → `UnrealEditor.exe -game -log -epicapp=GameClient -TESTING_URL="127.0.0.1:7777" -DevAuthCred=Chris1` (and `Chris2`) `-windowed -ResX=1280 -ResY=720` | My PC |
| 2 | Ask for a match | [`RequestCreateAndJoinSession`](code:UChrisGameInstance::RequestCreateAndJoinSession) → `POST /Session` with a session name and a new search ID → the coordinator's `CreateServerLocalTest` → `UnrealEditor.exe -server -SESSION_NAME -SESSION_SEARCH_ID -PORT` | Client → coordinator |
| 3 | Server advertises | The game instance sees it's a session server → [`CreateSession`](code:UChrisGameInstance::CreateSession) on EOS with the search ID and port; heartbeats to `POST /SessionStatus` | Server |
| 4 | Find and travel | EOS search for the search ID → [`FindCreateSessionCompleted`](code:UChrisGameInstance::FindCreateSessionCompleted) → [`JoinSessionWithSearchResult`](code:UChrisGameInstance::JoinSessionWithSearchResult) → [`JoinSessionCompleted`](code:UChrisGameInstance::JoinSessionCompleted): [`GetTestingURL`](code:UChrisNetStatics::GetTestingURL) overrides the address, [`ReplacePort`](code:UChrisNetStatics::ReplacePort), `ClientTravel` | Client |
| 5 | Coordinator in a container | The same Flask endpoints; `CoordinatorURL` points at the AWS machine | AWS |
| 6 | A server per match | `docker run --rm -p N:N/tcp -p N:N/udp server -server ... -PORT=N`; `FindNextAvailablePort` reads used ports from `docker ps` | AWS |
| 7 | Only real servers post | `-SERVER_SECRET` passed only to launched servers, checked when match results are posted | AWS |
| 8 | Fake lag and loss | Editor Preferences → Level Editor → Play → Multiplayer Options → Enable Network Emulation; console `NetEmulation.PktLag 150`, `NetEmulation.PktLoss 5` | Any build |
| 9 | Test without a second player | The practice arena with skeletons; a training dummy and debug commands are planned | Any build |
| 10 | Measure | `-trace=net -NetTrace=1` → Unreal Insights → Networking Insights | Server and client |

#### How it works

**What the launch flags do** – `-game` runs the project as the game, with no editor windows, from the editor executable. `-log` opens a log window. `-epicapp` picks which EOS app settings to use: clients use the client ones and servers the server ones. `-DevAuthCred=Chris1` logs in as an Epic account saved under that name in Epic's Dev Auth Tool, a small program that keeps test accounts signed in so the game can log in without a browser. `-windowed -ResX -ResY` make two clients fit side by side. `-TESTING_URL` is the address to connect to, not a port to launch on.

**Why each client is a different account** – EOS knows players by their account. Two clients signed in as the same account would be the same player to EOS and to the server, so the second would clash with the first when joining.

**The coordinator: four endpoints** – the coordinator is a small Python (Flask) web service of my own. `POST /Session` launches a dedicated server with a session name, a search ID and a port, and remembers the session as open. Servers call `POST /SessionStatus` on a heartbeat timer to say they're alive, open, started or ended. `GET /Sessions` lists open sessions for the lobby browser, after pruning any that have missed heartbeats for 90 seconds. `POST /SessionCancel` removes a session and stops its server when a player backs out.

**The search ID is a tracking number** – the client invents it before asking for a match. The coordinator passes it to the server it launches, the server advertises it on its EOS session, and the client searches EOS for exactly that ID. That's how a client finds the server made for it among every session on EOS. The server takes a moment to start, so the client polls until its session appears.

**Why every server gets its own port** – an address has two parts: the machine and the port, which picks a program on that machine. Only one program can listen on a port, so on one machine each new server needs the next free one. On AWS the coordinator asks Docker which ports are in use instead of counting up, so ports are reused once matches end, and each container's port is opened to the internet for TCP and UDP.

**127.0.0.1 and the port swap** – normally the client asks EOS for the server's address. With the server on the same PC, that address may not lead back to it, so a `-TESTING_URL` on the command line replaces it with 127.0.0.1, which always means "this computer". The port in that URL is only a placeholder: the server advertises its own port in its session, and `ReplacePort` swaps it in, so a test URL ending in 7777 connects to a server on 7779.

**Which to use when** – playing in the editor as a client tests gameplay and replication quickly, with breakpoints, but skips logging in, sessions and travel. The launch scripts test the whole online flow and catch backend bugs, like sessions that stay joinable or rejoining after leaving. AWS adds real distance between machines.

**Making tests realistic** – on one PC every message arrives almost instantly, which hides the bugs players meet. Network emulation adds delay and packet loss, either from the editor's Average and Bad profiles or with console commands while playing. That's where prediction rollbacks, movement corrections, abilities firing twice and messages arriving after a round has ended show up.

**Links to other sections**

- **Authority** and **GAS over the network** – what to watch for under fake lag: rollbacks, corrections and late messages.
- **[Online backend](../online-backend/)** – the coordinator, EOS login and sessions, and the AWS deployment in full.

#### Why I designed it this way

- **A coordinator instead of fixed servers** – starting a server only when a lobby asks for one means no servers sit idle, and each match is isolated in its own process or container.
- **The same flow locally and on AWS** – the local coordinator mirrors the deployed one, so most backend bugs can be found on one PC before anything is deployed.
- **Overrides on the command line** – `-TESTING_URL` and `-DevAuthCred` change behaviour for tests without any test-only code paths in the shipped build.
- **Not yet** – there's no automated test, no training dummy and no bandwidth measurement yet. Network emulation and a Networking Insights trace are my next testing steps.

## How it connects

<figure class="diagram">
  <a href="../../diagrams/net-connects.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/net-connects.svg" alt="How networking connects to the rest of the game. One rule runs across every system: the server decides, clients predict their own actions, and each machine draws its own. The gameplay framework's Game Mode exists only on the server, its Game State replicates match stats, and phase changes arrive as Client RPCs. In GAS and combat, abilities are predicted by their owner, damage, deaths and rewards happen on the server, and attributes, tags and cues replicate. The online backend launches a server per match, EOS sessions find it by search ID, and possession sets every owner. UI widgets listen to OnRep and attribute-changed delegates, and the HUD exists only on its own PC. Skeletons are owned by server-only AI controllers, and clients see their replicated movement and montages. Audio and VFX play on each machine through notifies and local cues, 2D sounds only for the local player. What travels: replicated properties for lasting state, RPCs for requests and moments, and nothing for cosmetics each machine works out." /></a>
  <figcaption>The same three choices run through every system: what the server decides, what the owner predicts, and what each machine draws for itself.</figcaption>
</figure>

Networking isn't a system of its own so much as a rule every other system follows. The server decides anything that changes the game, a player's own machine predicts that player's actions so they feel instant, and every machine draws its own cosmetics.

- **[Gameplay framework](../gameplay-framework/)** – the Game Mode only exists on the server and runs the match; the Game State replicates the match stats and arena state; phase changes reach each player as Client RPCs.
- **[GAS & combat](../gas-and-combat/)** – abilities are predicted by their owner and run again on the server, which applies every hit, death and reward; attributes, tags and cues carry the results to everyone.
- **[Online backend](../online-backend/)** – the coordinator starts a server for each match and EOS sessions lead players to it; possession then sets the ownership every RPC depends on.
- **UI** – widgets subscribe to OnRep delegates and attribute-changed delegates rather than polling, and the HUD only exists on its own player's PC.
- **AI** – skeletons are controlled by AI controllers that live only on the server; clients see their replicated movement and montages.
- **Audio and VFX** – notifies and local cues play on each machine, 2D sounds only for the local player, and the dedicated server skips all of it.

## Built to extend

#### Easy to add today

- **New shared state** – a replicated property on the Game State with an OnRep that broadcasts a delegate. Widgets subscribe; nothing on the server needs to know they exist.
- **A new request from a player** – a Server RPC on a component the player's hero owns, like the inventory. Ownership already routes it, and the reply goes back as a Client RPC.
- **A new ability** – abilities are predicted by default, so a new one feels instant without extra work, as long as its results stay behind `K2_HasAuthority()`.
- **A new effect or sound** – a notify or a local cue plays on every machine with no network cost.
- **A new test scenario** – the launch scripts take command-line overrides, and network emulation needs no code.

#### Would need work first

- **Reconnecting mid-match** – the round timer and phase arrive as Client RPCs and the inventory reaches clients only as RPCs, so a player who rejoins misses both. The phase and round end time need to move onto the Game State, and the inventory into an owner-only replicated array.
- **Many more players or regions** – one coordinator on one machine launches every server, using ports 7777 to 8000. Scaling past that means a fleet of machines and a matchmaker, such as a managed game server service.
- **Fair hits at high ping** – the server checks hits against its own current positions. Long-range or fast abilities would need lag compensation: rewinding targets to where the attacker saw them.
- **Stricter anti-cheat** – the server owns every result, but the gameplay-event RPC trusts its payload. That has to be closed before anything else is built on top of it.

## Challenges & bugs

### Match stats showed every rank as zero

- **Symptom** – the end-of-match screen showed rank 0 for everyone, the MVP panel showed its placeholder values, and the player panel showed 0 on every stat.
- **Cause** – the screen read the stats once, when the RPC that shows it arrived. That RPC comes down the player controller's channel and the stats array down the Game State's, and nothing guarantees which arrives first. The screen read the array before the ranked version had replicated.
- **Fix** – the screen subscribes to the Game State's stats delegate ([`HandleMatchStatsUpdated`](code:UMatchStatsWidget::HandleMatchStatsUpdated)) and redraws whenever the array replicates.
- **Lesson** – an RPC on one actor and a property on another can arrive in either order. Draw from the data when it arrives, not when you're told to look.

### Lobbies stayed joinable after hero selection

- **Symptom** – a player could still find and join a lobby after its players had moved on to hero selection.
- **Cause** – the session was still advertised, and EOS search results stay stale for a few seconds after a change.
- **Fix** – [`SetSessionJoinable`](code:UChrisGameInstance::SetSessionJoinable) stops advertising the session and refuses join-in-progress when the lobby moves to hero selection, the server tells the coordinator the session has started so it drops out of the lobby list, and [`ALobbyGameMode::PreLogin`](code:ALobbyGameMode::PreLogin) refuses anyone who still gets through.
- **Lesson** – search results are a snapshot. The server has to enforce the rule at the door as well as hide the session.

### Rejoining a lobby always failed

- **Symptom** – after leaving a lobby, joining another one failed every time.
- **Cause** – the client joined under the lobby's advertised session name, but leaving destroyed a session under the default name. The old session was never destroyed, so every new join clashed with it.
- **Fix** – the game instance remembers the name it joined under and destroys that session on leaving and before any new join ([`JoinSessionWithId`](code:UChrisGameInstance::JoinSessionWithId)).
- **Lesson** – whatever name something is created under is the name it must be cleaned up under.

### Cooldown counters ran into negative numbers on the dedicated server

- **Symptom** – ability cooldown counters on the HUD counted below zero, but only against the dedicated server.
- **Cause** – the gauge asked how long the cooldown effect had left before that effect had replicated to the client, so it worked from a missing duration.
- **Fix** – the gauge falls back to the ability's configured cooldown length until the replicated effect arrives ([`StartCooldown`](code:UAbilityGauge::StartCooldown)).
- **Lesson** – in the editor everything arrives instantly. On a real server, UI has to cope with data that hasn't arrived yet.

### Dead players kept holding capture zones

- **Symptom** – a hero or skeleton that died inside a capture zone kept counting towards capturing it.
- **Cause** – the zone added influence when a character entered and removed it when they left. A character dying inside never left, and a destroyed actor never fires an exit event at all.
- **Fix** – [`RecalculateCaptureRates`](code:AFlag::RecalculateCaptureRates) rebuilds the capture rates from the current overlaps every tick on the server, skipping dead characters and dropping destroyed ones.
- **Lesson** – keeping a running total from enter and exit events breaks when an exit never comes. Recalculating from the current state can't drift.

## Optimisations

- **Local cues for hit effects** – the hit notify runs on every machine, so each plays its own sparks and no cue is sent for each hit.
- **Projectiles replicate three values** – direction, speed and team, once, instead of a position every frame.
- **Cosmetics skipped on the server** – VFX, sounds and the low-health effects return early on a dedicated server or only start on the local player's machine.
- **No multicasts** – everything every player sees already travels as state, a replicated montage or a cue, so nothing is sent twice.

I haven't measured network traffic yet, so there are no numbers here. A Networking Insights trace of a practice match is the next step, then these, measured before and after: capture time written into the match stats once a second instead of every frame; `ForceNetUpdate()` on the PlayerState instead of checking it 100 times a second; owner-only attributes; and the Mixed and Minimal GAS replication modes.

## What I'd do differently

- **Accept intent, never results** – `Server_SendGameplayEventToSelf` takes any tag and any event payload, and its validation accepts everything, so a modified client could send a damage event listing every enemy. It should accept only the known input tags, with no payload, or be replaced by GAS's own replicated input.
- **Put the match phase and round end time on the Game State** – phase changes arrive as Client RPCs, so a player who reconnects mid-round gets no timer and no input until the next round. A replicated phase and end time, with each client working out the time left from the server's clock, would fix it.
- **Send private attributes only to their owner** – every attribute goes to every client, including souls, upgrade points and proc counters. Owner-only replication would cut traffic and stop a modified client reading them.
- **Use the right GAS replication modes** – Mixed for heroes and Minimal for skeletons, instead of sending every effect to everyone.
- **Make the countdown tick local** – a reliable RPC every second for a number the client could count itself.
- **Check where the server's sword is** – a character mesh only refreshes its bones on the server when it's drawn, and a dedicated server never draws. Sweeps may be starting from a sword that never moves on the server; I'm testing this before switching the meshes to always refresh their bones.
- **Measure before optimising** – I made the optimisations above by reasoning, not measurement. I'd record a networking trace first next time.
