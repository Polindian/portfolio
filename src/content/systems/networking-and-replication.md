---
title: "Networking & Replication"
summary: "Server-authoritative multiplayer on dedicated servers: what replicates, who owns what, and how I measured and reduced network cost."
order: 3
tags: ["Dedicated server", "Replication", "RPCs", "Prediction", "Unreal Insights"]
glance:
  - "A dedicated server is the only authority: damage, rewards, purchases and the match are decided there"
  - "Clients predict their own abilities and movement; menus like the shop wait for the server"
  - "TODO: e.g. Measured bandwidth with Networking Insights and cut X%"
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

<div class="placeholder">GIF / screenshot: Replicated properties vs RPCs</div>

#### What it does

TODO: examples from the game and when I chose each.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

### Ownership & relevancy

<div class="placeholder">GIF / screenshot: Ownership & relevancy</div>

#### What it does

TODO: who owns which actors and why it matters for RPCs.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

### GAS over the network

<div class="placeholder">GIF / screenshot: GAS over the network</div>

#### What it does

TODO: replication mode and prediction for abilities and effects.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

### Testing setup

<div class="placeholder">GIF / screenshot: Testing setup</div>

#### What it does

TODO: dedicated server + multiple clients locally, Dev Auth Tool, launch scripts, network emulation.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

## How it connects

- GAS & Combat
- Gameplay Framework
- Online Backend — server lifecycle

## Built to extend

#### Easy to add today

TODO: what this system makes easy to add, and which part of the design makes it easy.

#### Would need work first

TODO: honest limits, and what would need changing to remove them.

## Challenges & bugs

**Symptom → cause → fix → lesson** – TODO: TODO: pick a replication bug — symptom, cause, fix, lesson.

## Optimisations

TODO: before/after, with numbers where possible.

## What I'd do differently

TODO: honest self-critique and planned refactors.
