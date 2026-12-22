---
title: "Audio"
summary: "One audio subsystem playing every sound by gameplay tag, each sound reaching only the players who should hear it, and my own 5-minute orchestral arena track timed to the round."
order: 7
tags: ["Audio subsystem", "Gameplay Tags", "Anim Notifies", "Gameplay Cues", "Original music"]
glance:
  - "Every sound is a gameplay tag; the file, volume, range and voice limits live in one data asset"
  - "Each sound reaches the right players from what the game already replicates, with one check and no extra network traffic"
  - "My own orchestral arena track, written to the round's length, with its drop landing on FIGHT"
keyFiles:
  - { path: "Audio/ChrisAudioSubsystem.cpp", note: "Play functions, loops, volume, muffle" }
  - { path: "Audio/ChrisSoundLibrary.cpp", note: "Tag \u2192 sound, parent fallback" }
  - { path: "Audio/AnimNotify_ChrisSound.cpp", note: "Sounds on animation frames" }
  - { path: "Audio/ChrisSoundCueNotify.cpp", note: "Sounds on gameplay cues" }
  - { path: "GAS/ChrisAbilitySystemComponent.cpp", note: "Low-health heartbeat" }
  - { path: "Player/ChrisPlayerController.cpp", note: "Arena music timing" }
  - { path: "Audio/ChrisGameUserSettings.cpp", note: "Saved volumes" }
status: draft
---

## Features

### Audio subsystem & tag-driven sound library

<figure class="diagram">
  <a href="../../diagrams/audio-library.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/audio-library.svg" alt="How the audio subsystem and tag-driven sound library work, in ten numbered steps. Set up once when the game starts: 1, UChrisAudioSubsystem is a game instance subsystem, made once by the game instance, whose Initialize runs once and which lives through every map change; 2, it reads UChrisAudioSettings with GetDefault, which comes from DefaultGame.ini and Project Settings, Chris Audio, and loads the soft pointers to the sound library, the volume buses and the music submix with LoadSynchronous; 3, ApplyVolumeSettings sends the saved master, music and sound effect volumes to the control buses with a 0.1 second fade, and runs again after every slider change. Asking for a sound, from any code: 4, UChrisAudioSubsystem Get goes from the world to the game instance to the subsystem, returning null instead of crashing if a widget asks during a level load; 5, the sound is named with one of 69 native gameplay tags declared in C++, such as Audio_UI_Confirm, so a typo will not compile; 6, Play2D checks the hero's own voice library first if one is passed, then the global library; 7, FindSound looks for the exact tag, then each parent tag in turn, skipping rows with no sound. Playing it: 8, a sound definition holds the sound, volume, pitch, attenuation for 3D sounds and concurrency, Play2D plays it with PlaySound2D, and PlayAtLocation and PlayAttached play it in 3D; 9, PlayLooping2D returns an audio component that is not auto-destroyed, which the caller stores so it can stop it later; 10, StopLoopingSound fades it out and sets the caller's own pointer to null so it can't be stopped twice. Example: FindSound for audio.ui.shop.unlock.skill finds no row, moves up to audio.ui.shop.unlock, finds a row with a sound and plays it; if no tag up the tree has a sound it returns null and nothing plays, without crashing." /></a>
  <figcaption>Every sound in the game goes through one subsystem, by gameplay tag. Which file plays, how loud, and how it fades with distance all live in one data asset.</figcaption>
</figure>

<figure class="media">
  <a href="../../media/shots/AU2_sound-library.jpg" target="_blank" rel="noopener"><img src="../../media/shots/AU2_sound-library.jpg" alt="The DA_SoundLibrary data asset with rows for audio.world.skeleton.scream, audio.world.skeleton.death, audio.ambience.multiplayerwind and audio.ui.banner, each with Sound, Volume Multiplier, Pitch Multiplier, Attenuation and Concurrency." loading="lazy" /></a>
  <figcaption>Rows from DA_SoundLibrary: each tag names a sound, its volume and pitch, attenuation and concurrency.</figcaption>
</figure>

#### What it does

Any code in the game can play a sound with one line, naming it by a gameplay tag instead of a sound file, for example `Audio->Play2D(ChrisGameplayTags::Audio_UI_Confirm)`. That covers menus, the shop, combat, skeletons, flags and music. Which sound file that tag plays, and its volume, pitch, how it fades with distance and how many copies may play at once, is set in one **sound library** asset in the editor. I can swap a sound, or rebalance the whole mix, without touching code or recompiling.

#### The short version

There are four pieces:

- **The subsystem** (`UChrisAudioSubsystem`) – one object for the whole game, with the play functions.
- **The settings** (`UChrisAudioSettings`) – a Project Settings page that says which library, volume buses and music submix to use.
- **The library** (`UChrisSoundLibrary`) – a data asset holding a map from tag → sound row.
- **The tags** (`ChrisGameplayTags`) – 69 `audio.*` tags declared in C++.

Code asks the subsystem for a tag. The subsystem finds the row in the library, falling back to a parent tag if there's no exact match, and plays it in 2D, at a place in the world, attached to an actor, or as a loop that the caller keeps and stops later.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | One subsystem | The game instance creates it → [`Initialize`](code:UChrisAudioSubsystem::Initialize) | Subsystem |
| 2 | Read the settings | `GetDefault<UChrisAudioSettings>()` → `LoadSynchronous()` on the library, buses, submix and effect chains | Subsystem, settings |
| 3 | Volumes on | [`ApplyVolumeSettings`](code:UChrisAudioSubsystem::ApplyVolumeSettings) → `SetGlobalBusMixValue` per bus, 0.1 s fade | Subsystem |
| 4 | Find the subsystem | [`Get`](code:UChrisAudioSubsystem::Get)`(this)`: world (`ReturnNull`) → game instance → `GetSubsystem` | Subsystem |
| 5 | Name it | A native tag such as `ChrisGameplayTags::Audio_UI_Confirm` | Tags |
| 6 | Which library | [`Play2D`](code:UChrisAudioSubsystem::Play2D): `OverrideLibrary` first (a hero's voice), then the global `Library` | Subsystem |
| 7 | Find the row | [`FindSound`](code:UChrisSoundLibrary::FindSound): exact tag → `RequestDirectParent()` → … → invalid tag ends it | Library |
| 8 | One-shots | `PlaySound2D`, or [`PlayAtLocation`](code:UChrisAudioSubsystem::PlayAtLocation) / [`PlayAttached`](code:UChrisAudioSubsystem::PlayAttached) with the row's attenuation | Subsystem |
| 9 | Loops | [`PlayLooping2D`](code:UChrisAudioSubsystem::PlayLooping2D) / [`PlayLooping2DFadeIn`](code:UChrisAudioSubsystem::PlayLooping2DFadeIn) → `SpawnSound2D(…, bAutoDestroy false)` → returns the component | Subsystem |
| 10 | Stop a loop | [`StopLoopingSound`](code:UChrisAudioSubsystem::StopLoopingSound)`(Component, Fade)` → `FadeOut` → caller's pointer = `nullptr` | Subsystem |

#### How it works

**Why a game instance subsystem** – a **subsystem** is an object Unreal creates and destroys for you, alongside something it belongs to. Mine belongs to the **game instance**, the one object that exists from the moment the game starts until it closes, through every map change. So there is exactly one audio subsystem: the main menu, the lobby and the arena all use the same one, and it loads its assets once rather than on every map. Nobody has to create it, store it, or pass it around.

**Finding it from anywhere** – `UChrisAudioSubsystem::Get(this)` is a `static` function: it belongs to the class, not to an object, so any code can call it without already having a subsystem. It walks from whatever object asked, to its world, to the world's game instance, and asks the game instance for its subsystem. It asks for the world with `ReturnNull`, meaning "give me `nullptr` if there's no world" instead of stopping the game with an assert. That matters for widgets: during a level load a widget can be set up while there's briefly no valid world. Every caller then writes `if (UChrisAudioSubsystem* Audio = UChrisAudioSubsystem::Get(this))`, which makes the pointer **and** checks it in one line, so a missing subsystem means silence, never a crash.

**Settings in Project Settings, not in code** – `UChrisAudioSettings` is a `UDeveloperSettings` class marked `Config = Game`. That gives it its own page in **Project Settings > Chris Audio**, and whatever I pick there is saved to `DefaultGame.ini`. It holds **soft pointers** (`TSoftObjectPtr`) to the library, the three volume buses, the music submix and two effect chains. A soft pointer stores an asset's **path**, not the loaded asset, so nothing is pulled into memory just because the settings class exists. `Initialize` calls `LoadSynchronous()` on each one: load it now, and wait until it's loaded. Waiting would cause a hitch mid-match, but this runs once at startup, before any level, so the wait is free. If no library is set, it logs a warning saying exactly where to set it.

**The library: one row per tag** – `UChrisSoundLibrary` is a `UPrimaryDataAsset` with one property: `TMap<FGameplayTag, FChrisSoundDef> Sounds`. A **map** stores key → value pairs, and finding a key is fast however many rows there are. Each value, `FChrisSoundDef`, describes how one sound plays:

- **Sound** – the file or MetaSound to play.
- **Volume and pitch** – multipliers, with editor sliders.
- **Attenuation** – how it fades with distance. Only the 3D play paths read it; 2D sounds leave it empty.
- **Concurrency** – voice limiting: how many copies may play at once, and what happens to the extra ones. For example, all UI rows share a "max 1, stop oldest" asset, so scrolling fast through a menu never stacks clicks.

`meta = (Categories = "audio")` on the map means the editor's tag picker only offers `audio.*` tags, so a gameplay tag like `ability.combo` can't end up there by mistake.

**Falling back up the tag tree** – gameplay tags are **hierarchical**: `audio.ui.shop.unlock.skill` is a child of `audio.ui.shop.unlock`, which is a child of `audio.ui.shop`, and so on. `FindSound` uses that:

```cpp
for (FGameplayTag Current = Tag; Current.IsValid(); Current = Current.RequestDirectParent())
{
    if (const FChrisSoundDef* Found = Sounds.Find(Current))
    {
        if (Found->Sound) { return Found; }   // a row with no sound doesn't count
    }
}
return nullptr;
```

It tries the exact tag, then its parent, then its parent's parent. At the top, `RequestDirectParent()` returns an **invalid** tag, `IsValid()` is false, and the loop ends. A row that exists but has no sound file yet is skipped, so a half-filled-in row falls back instead of playing silence. This means I can add a new, more specific tag in C++ before I have a sound for it: it plays its parent's sound until I fill the row in. It returns a **pointer** to the row, not a copy, and `nullptr` means "nothing found", which every play function checks before doing anything.

**Character voices first** – `Play2D` and `PlayLooping2D` take an optional `OverrideLibrary`. Each hero can have their own **voice library**, so the same tag (say, a grunt) plays that hero's voice. The function looks in the override library first, then the global one, so a hero's library only needs the rows that are different. The animation notifies in Animation-timed sounds pass `Character->GetVoiceLibrary()` here.

**Tags declared in C++** – the 69 tags are **native** tags: declared in `ChrisGameplayTags.h` with `UE_DECLARE_GAMEPLAY_TAG_EXTERN` and defined once in the `.cpp` with `UE_DEFINE_GAMEPLAY_TAG_COMMENT`, which also gives each its string (`"audio.ui.confirm"`) and a comment shown in the editor. **Extern** means "this variable exists, and its one real definition is in another file", so every file that includes the header shares the same tag. Code uses `ChrisGameplayTags::Audio_UI_Confirm`, a C++ name, not the string, so a typo is a compile error instead of a silent missing sound, and the editor autocompletes them.

**Four ways to play** – each reads the row and hands it to Unreal's sound functions:

- **`Play2D`** – no position: it sounds the same in both ears, at full volume, wherever the camera is. Used for UI and for sounds that are "yours" (your level-up, your death). It only plays on the machine that calls it.
- **`PlayAtLocation`** – a one-shot at a fixed point in the world, using the row's attenuation, so it's quieter further away and comes from the right direction. Used for skeleton deaths and the flag slam.
- **`PlayAttached`** – 3D, but attached to a component (and optionally a socket), so the sound moves with a moving actor. `bStopWhenAttachedToDestroyed` stops it if the actor is removed.
- **`PlayLooping2D` / `PlayLooping2DFadeIn`** – for loops and music, which need stopping later (below).

**Loops: the caller keeps the component** – a one-shot plays and cleans itself up. A loop never ends by itself, so whoever starts one must be able to stop it. `PlayLooping2D` creates an **audio component** with `bAutoDestroy = false`, so it isn't destroyed the moment it stops, and **returns** it. The caller stores it in a `UPROPERTY` member (for example `LowHealthAudio` or `ArenaMusic`). `UPROPERTY` matters: it tells Unreal's garbage collector "something is using this", so the component isn't deleted while it's still playing.

**Stopping a loop, and the reference to a pointer** – `StopLoopingSound(UAudioComponent*& Component, float FadeOutTime)`. The `*&` means the function gets a **reference to the caller's pointer** variable, not a copy of the address inside it. So when it ends with `Component = nullptr`, it's the caller's own `ArenaMusic` that becomes `nullptr`. Without the `&`, it would set its own copy to null, the caller would still hold the old address, and a second stop call would use a component that may no longer exist. With it, the caller can't forget to clear its pointer, a second call does nothing (`if (!Component) return;`), and `if (!ArenaMusic)` tells the truth about whether music is playing. It's `static` too, so it works without a subsystem, and it's safe to call with null.

#### Example: the low-health heartbeat

<figure class="diagram">
  <a href="../../diagrams/audio-lowhealth.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/audio-lowhealth.svg" alt="A worked example of the low-health heartbeat. The rule, in HealthUpdated on the player's own machine only: from 0 to 30 percent health is the start zone, where a loop starts if none is playing; 30 to 35 percent is a gap where nothing changes; 35 to 100 percent is the stop zone, where a playing loop stops; it also stops at 0 health or while the dead tag is on. One life with 1000 maximum health: at full health and after a hit to 40 percent, the stop branch runs with nothing to stop, and loop and vignette are off. A hit to 28 percent: start zone with no loop, so PlayLooping2D starts it, and the vignette is on at 0.35. A hit to 15 percent: the loop is already set, so it is skipped and the same loop plays on; vignette 0.65. A heal to 32 percent: in the gap, no branch runs, so the loop keeps playing, but the vignette, which has no gap, turns off. A hit to 29 percent: already set, skipped; vignette 0.32. A heal to 36 percent: stop zone, the loop is stopped, destroyed and the pointer set to null. Hits to 20 percent: the pointer is null again, so a new loop starts; vignette 0.53. The killing blow to 0: stopped, and DeathTagUpdated also stops it. Respawn: health is refilled in steps under the dead tag, so it stops and never starts. Vignette strength is a blend from 0.3 to 1.0 as health goes from 30 percent to 0. Why each check is there: the null check stops a new loop starting on every hit or heal, which would lose the old pointer and leave a heartbeat nobody can stop; the 30 to 35 percent gap stops health bouncing around 30 percent from restarting the heartbeat each time; the dead-tag check stops a blip during respawn; and the locally controlled check means only the player's own machine plays their heartbeat, because every machine receives every character's health." /></a>
  <figcaption>The low-health loop through one life: it starts under 30%, keeps going through the 30–35% gap, and only stops above 35%, on death or during respawn.</figcaption>
</figure>

<figure class="media">
  <video controls playsinline preload="none" poster="../../media/clips/GC7-AU5_elixir-heartbeat.jpg" aria-label="In game: below 30% the heartbeat and red edges start; the Elixir heals above 35% and both stop."><source src="../../media/clips/GC7-AU5_elixir-heartbeat.mp4" type="video/mp4"></video>
  <figcaption><span class="sound">With sound</span>In game: below 30% the heartbeat and red edges start; the Elixir heals above 35% and both stop.</figcaption>
</figure>

Under 30% health, the player hears a heartbeat loop and the screen edges go red. It's the clearest example of a loop the caller owns, and the details are easy to get wrong, so here it is in full. It lives in [`UChrisAbilitySystemComponent::HealthUpdated`](code:UChrisAbilitySystemComponent::HealthUpdated), which the ability system calls **every time the health attribute changes**: every hit, every heal, and each step of a respawn.

**1. Only the player's own machine** – the health attribute replicates, so `HealthUpdated` runs on the server and on **every** client that has a copy of this character. The first check is:

```cpp
APawn* OwnerPawn = Cast<APawn>(GetOwner());
if (OwnerPawn && OwnerPawn->IsLocallyControlled() && OwnerPawn->IsPlayerControlled())
```

`IsLocallyControlled()` is true only on the machine whose player is driving this character. `IsPlayerControlled()` rules out skeletons, which are controlled by AI on the server. Without these checks, every player would hear every other low-health player's heartbeat in 2D, as if it were their own.

**2. Work out the percentage** – `HealthPercent = ChangeData.NewValue / MaxHealth`. `ChangeData.NewValue` is the health **after** this change, so 280 out of 1000 is 0.28. The function returns early at the top if `MaxHealth` isn't set yet, so it can't divide by zero while the character is still being set up.

**3. Three branches, checked in order:**

```cpp
if (HasMatchingGameplayTag(DeadTag))                          // a: dead
{
    StopLowHealthLoop();
}
else if (HealthPercent > 0.f && HealthPercent <= LowHealthThreshold)   // b: 0–30%
{
    if (!LowHealthAudio)
    {
        LowHealthAudio = Audio->PlayLooping2D(ChrisGameplayTags::Audio_Player_LowHealth);
    }
}
else if (HealthPercent <= 0.f || HealthPercent >= LowHealthAudioStopThreshold)   // c: 0 or 35%+
{
    StopLowHealthLoop();
}
// 30–35%: none of them run
```

- **a, dead** – respawning refills health in several steps, and some of them land under 30% while the dead tag is still on. Checking the tag first means a respawning player never hears a blip of heartbeat.
- **b, under 30%** – start the loop, **but only if there isn't one already**. `LowHealthAudio` is the stored component pointer, so `if (!LowHealthAudio)` means "no loop is playing". This check matters because `HealthUpdated` runs on every hit: at 28% it starts the loop, at 15% it would otherwise start a **second** one and overwrite the pointer to the first. The first would then play forever, because nothing holds its address to stop it.
- **c, 0% or 35% and above** – stop it.
- **30–35%: nothing** – this gap is **hysteresis**: the line for starting (30%) is lower than the line for stopping (35%). If both were 30%, health bouncing around the line (29%, a heal to 31%, a hit to 29%) would stop and restart the heartbeat each time, restarting the sound from the beginning. With the gap, the heartbeat has to be clearly over before it stops.

**4. Stopping cleanly** – [`StopLowHealthLoop`](code:UChrisAbilitySystemComponent::StopLowHealthLoop) does three things: `Stop()` the sound, `DestroyComponent()` (the component was made with `bAutoDestroy` off, so nothing else will), and set `LowHealthAudio = nullptr`, so the next time health drops under 30%, branch **b** sees "no loop" and starts a fresh one. It's safe to call when nothing is playing, which is why it's called from four places: branch **a** and **c** above, `DeathTagUpdated` when the character dies, `Respawn`, and `EndPlay`, so a heartbeat can never carry over into the menu after leaving a match.

**5. The red vignette** – the same function sets a post-process effect on the player's camera. It finds the post-process component tagged `LowHealthVignette`, turns it on under 30%, and sets an `Intensity` value on a **dynamic material instance**, a copy of the material whose values can change while the game runs. The intensity blends from 0.3 at 30% health to 1.0 at 0%: `Lerp(0.3, 1.0, (0.30 − health) / 0.30)`, so it gets stronger as you get closer to death. The vignette uses only the 30% line, with no gap, so between 30% and 35% the heartbeat can still be playing after the red edges have gone. Both read the same `LowHealthThreshold`, so changing one moves both.

**Links to other sections**

- **Sound routing over the network** (below) – why `Play2D` here is only heard by this player, and how other sounds reach everyone.
- **Animation-timed sounds** (below) – the notifies that pass a hero's voice library as the override.
- **Settings & volume** (below) – the buses that `ApplyVolumeSettings` sets, and the music submix.
- **[GAS & combat](../gas-and-combat/)** – the health attribute and the dead tag that drive the heartbeat.
- **[UI](../ui-architecture/)** – the menus that play most of the `audio.ui.*` sounds.

#### Why I designed it this way

- **Tags instead of sound files in code** – code says what happened (`audio.ui.confirm`); the library says what it sounds like. I can change or rebalance a sound in the editor without recompiling, and code never holds hard references that load every sound.
- **One library, one place to mix** – volume, attenuation and voice limits for the whole game sit side by side in one asset, so the mix is consistent and easy to review.
- **Fall back to the parent tag** – new, more specific tags can go into code before their sound exists, and families of sounds can share one row until they need their own.
- **One subsystem on the game instance** – no setup, no passing references around, one load at startup, and it outlives every map.
- **The caller owns its loops** – whoever starts a loop knows when it should end. The subsystem stays simple, and `StopLoopingSound` clears the caller's pointer so a loop can't be stopped twice or left playing.

### Sound routing over the network

<figure class="diagram">
  <a href="../../diagrams/audio-routing.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/audio-routing.svg" alt="A table of which machines run each kind of code in Champions Arena, and so who hears the sounds it plays. Columns: the server, you (the player the code is about), and everyone else. Server-only code, such as damage, rewards and AI, runs only on the server; no sounds are played there, because Play2D on a dedicated server plays to no speakers. An ability, such as GA_Combo or StabAbility, runs on the server and on you; the combo chime in TryCommitNextCombo and HandleComboCommit is filtered with IsLocallyControlled, so only you hear it. An OnRep of a value copied to everyone runs on you and everyone else but not the server; the level-up in OnRep_Level is filtered with IsLocallyControlled so only you hear it, and the flag slam in OnRep_BannerState uses PlayAtLocation so everyone hears it. A replicated tag's event, such as stats.dead, runs on every machine; the hero death sound in DeathTagUpdated is filtered with IsLocallyControlledByPlayer, and the skeleton death in OnDead skips the server and plays at the body. An attribute changing, such as health, runs on every machine; the heartbeat in HealthUpdated is filtered with IsLocallyControlled and IsPlayerControlled so only you hear it. A Client RPC goes from the server to one owner and runs only on you; the skill upgrade in Client_AbilitySpecLevelUpdated and the arena music in Client_OnCountdownStart need no filter. Each machine's own timer is not networked and runs on every player's machine but is skipped on the server; the skeleton scream in TryScream plays in 3D if the skeleton is near that machine's player, at random times, so players hear different screams. The dedicated server runs code but has no speakers. The rule: my play functions send nothing over the network, so a sound plays only on a machine whose code calls it. Find which machines run the code, then filter: for only mine, IsLocallyControlled and Play2D; for everyone near it, no filter and PlayAtLocation, skipping the dedicated server." /></a>
  <figcaption>Every sound in a match, sorted by how its code reaches each machine, and the one check that decides who hears it.</figcaption>
</figure>

#### What it does

In a multiplayer match, each sound has to reach the right players. Your level-up chime, heartbeat and combo chime are only for you. A skeleton dying, or the flag slamming down, is for everyone nearby, and it gets quieter with distance. The dedicated server, which has no speakers, should play nothing at all.

#### The short version

None of my play functions send anything over the network. `Play2D` and `PlayAtLocation` just play through the speakers of the machine that calls them. So the question for every sound is never "how do I send this sound?" but **"which machines already run this code?"** Then one check narrows it down:

- **For "only mine"** – `IsLocallyControlled()`, then `Play2D`.
- **For "everyone near it"** – no check, `PlayAtLocation`, and an early return on the dedicated server.

The game already sends the facts that matter (a dead tag, a level, a flag state), and each machine turns those facts into sound by itself.

#### Step by step

Each row is one way code reaches a machine, matching the rows in the diagram.

| How the code gets there | Runs on | Sound | Check | Who hears it |
|---|---|---|---|---|
| Server-only code | Server | none | – | nobody (no speakers) |
| An ability | Server + the player using it | Combo chime: [`TryCommitNextCombo`](code:UGA_Combo::TryCommitNextCombo), [`HandleComboCommit`](code:UStabAbility::HandleComboCommit) | `IsLocallyControlled()` | the attacker |
| OnRep, copied to everyone | Every client, **not** the server | Level-up: [`OnRep_Level`](code:UCHeroAttributeSet::OnRep_Level) | `IsLocallyControlled()` | the player who levelled |
| | | Flag slam: [`OnRep_BannerState`](code:AFlag::OnRep_BannerState) → [`ApplyBannerState`](code:AFlag::ApplyBannerState) | none, 3D | everyone, by distance |
| A replicated tag's event | Every machine | Hero death: [`DeathTagUpdated`](code:AChrisCharacter::DeathTagUpdated) | `IsLocallyControlledByPlayer()` | the player who died |
| | | Skeleton death: [`OnDead`](code:ASkeletonAI::OnDead) | skip the dedicated server, 3D | everyone, by distance |
| An attribute changing | Every machine | Heartbeat: [`HealthUpdated`](code:UChrisAbilitySystemComponent::HealthUpdated) | `IsLocallyControlled() && IsPlayerControlled()` | the low-health player |
| A Client RPC | Only the owning player | Skill upgrade: `Client_AbilitySpecLevelUpdated`; arena music: `Client_OnCountdownStart` | none needed | that player |
| Each machine's own timer | Every client | Skeleton scream: [`TryScream`](code:ASkeletonAI::TryScream) | near **my** player? 3D | each player, at different times |

#### How it works

**First, the words** – the **server** runs the real match: damage, AI, movement, who captured a flag. A **dedicated server** is a server with no player, no screen and no speakers. A **client** is each player's game. To **replicate** is for the server to copy a value or tag to the clients. An **RPC** (remote procedure call) is a function call sent from one machine to another. `IsLocallyControlled()` asks "is the player sitting at **this** machine driving this character?", which is true on exactly one machine for each hero.

**`Play2D` is local, on purpose** – inside, `Play2D` calls `UGameplayStatics::PlaySound2D`, which plays through this machine's speakers and nothing else. If server-only code called `Play2D`, nobody would hear it: the dedicated server has no speakers, and nothing tells the clients. That's why no sound in the game starts on the server and gets sent out. Every sound is played by the machine that should hear it, when that machine finds out something happened.

**Abilities: the server and you, never the others** – when you attack, the combo ability runs in two places: on the **server**, which makes it real (damage, effects), and on **your machine**, which **predicts** it so it responds instantly without waiting for the server. It never runs on other players' machines; they just see your character's animation, which the server replicates.

So the combo chime in `TryCommitNextCombo` is inside `if (IsLocallyControlled())`. On a dedicated server, removing that check would change nothing you could hear: your copy would still play it once, and the server's copy would play to no speakers. The check matters on a **listen server**, where one player's PC **is** the server. That PC runs the server copy of **every** player's combo, so without the check, the host would hear everyone's chime as if it were their own. The check makes the chime belong to the attacker, whatever kind of server is running.

**OnRep: every client, never the server** – `Level` is replicated with `COND_None`, meaning "copy it to everyone", so every player can see everyone's level. When a new value **arrives** on a client, Unreal calls `OnRep_Level` there. That means it runs on **every client, for every hero**. It **never runs on the server**: in C++, an OnRep only fires when a value arrives over the network, and the server is where the value was changed. This is the path of a level-up, start to finish:

1. On the server, you gain experience, and `ExperienceUpdated` raises your `Level` from 2 to 3.
2. The server copies the new `Level` to every client.
3. On every client, `OnRep_Level` runs with `OldValue` = 2.
4. Each machine runs three checks:
   - `OldValue >= 1` – skip the very first copy, when a client's level goes from its default of 0 to the server's 1 on joining. Otherwise everyone would hear a level-up the moment the match starts.
   - `GetLevel() > OldValue` – only an actual increase plays it, not a reset.
   - `IsLocallyControlled()` – is this **my** hero? Without it, you'd hear a 2D level-up chime whenever **anyone** levelled up. Skeletons don't come into it: they don't have the hero attribute set at all.
5. Only your machine passes all three and calls `Play2D(LevelUp)`.

**The flag: set the value, then call it yourself** – when a flag is captured, the server's `PlayBannerSlam` sets `BannerState`, and clients get it through `OnRep_BannerState` → `ApplyBannerState`, which plays the slam with `PlayAtLocation`. Because OnRep doesn't fire on the server, `PlayBannerSlam` also calls `ApplyBannerState()` directly. On a dedicated server that only keeps the server's own state up to date, but on a listen server it's the only way the host sees and hears the slam. "Set the replicated value, then call what the OnRep calls" is the normal Unreal pattern for this. On the dedicated server the slam itself plays to no speakers: harmless, though an `NM_DedicatedServer` early-out like the skeletons' would skip the lookup and the Niagara effect.

**Tags: one fact, many reactions** – when a character dies, the server adds the `stats.dead` tag, and gameplay tags replicate. Every machine has registered a **tag event** with `RegisterGameplayTagEvent`, so `DeathTagUpdated` runs on every machine when the tag arrives. From there:

- `StartDeathSequence` runs everywhere, because everyone should see the body fall.
- The hero's death sound, music muffle and YOU DIED banner are inside `IsLocallyControlledByPlayer()`, so only the player who died gets them.
- For skeletons, `ASkeletonAI::OnDead` returns early with `if (GetNetMode() == NM_DedicatedServer)`, then plays the death and scream with `PlayAtLocation` at the body. That gives a 3D sound, louder up close and from the right direction, on every client.

I could have sent a `NetMulticast` RPC ("play the death sound") from the server instead, but the tag is better:

- **It's free** – the tag is already being sent, so a multicast would be a second message for every death.
- **It's in sync** – the sound and the collapse start from the same tag arriving. A separate message could land a moment before or after.
- **It's state, not an event** – a multicast is a one-off. If it's unreliable it can be dropped, and it only reaches players who can see that actor at that moment. The tag is a fact the server keeps sending until every client has it.

**Client RPCs: already only yours** – a Client RPC goes from the server to the **one** player who owns that actor, and its `_Implementation` runs only on that player's machine. `Client_AbilitySpecLevelUpdated` runs when the server confirms a skill upgrade from the shop, and `Client_OnCountdownStart` starts the arena music. Unreal has already picked the right machine, so neither needs a check. That's the difference from abilities and OnReps, which run on several machines and have to ask "is this mine?".

**Each machine on its own** – skeleton screams aren't networked at all. Each client gives each skeleton its own random timer (`ScheduleNextScream`), and `TryScream` only plays if the skeleton is near **that machine's** player (`IsNearLocalPlayer`). Two players next to each other may hear the same skeleton scream at different moments. That doesn't matter for ambient noise, and it costs no network traffic. The dedicated server never starts the timer.

**Links to other sections**

- **Audio subsystem & tag-driven sound library** (above) – the play functions this section decides when to call.
- **Animation-timed sounds** (below) – notifies and gameplay cues have the same choice, as a dropdown: only mine, or 3D for everyone.
- **[GAS & combat](../gas-and-combat/)** – abilities, prediction and the dead tag.
- **[Networking & replication](../networking-and-replication/)** – replication, OnReps and RPCs in the rest of the game.

#### Why I designed it this way

- **Send facts, not sounds** – the game already replicates what happened (a tag, a level, a flag state). Each machine turning that into sound costs no extra network traffic, and the sound always matches what that player sees.
- **One question per sound** – "which machines run this code?", then one check. Every sound in the game fits one row of the table, which makes a wrong one easy to find.
- **Checks that work on any server** – `IsLocallyControlled()` gives the right answer on a dedicated server, a listen server or in single player, so the same code works everywhere.
- **Skip the dedicated server** – it has no speakers, so 3D world sounds return early there instead of doing work nobody hears.

### Animation-timed sounds

<figure class="diagram">
  <a href="../../diagrams/audio-notifies.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/audio-notifies.svg" alt="How animation-timed sounds work, in eight numbered steps and two notes. Animation notify, a marker on the montage timeline: 1, a Chris Sound marker is placed on a montage with a sound tag, a mode and a use-character-voice option, and GetNotifyName shows the tag on the timeline; 2, montages replicate, so every machine plays the montage, and when it reaches the frame Unreal calls Notify on the one shared object for that marker; 3, by mode, owner-only 2D plays only if IsLocallyControlledByPlayer is true or it is the editor preview, and the world modes have no check and play in 3D; 4, it plays with Play2D and the character's voice library, PlayAtLocation at the mesh's position, or PlayAttached to the mesh, so it follows sockets and dashes. Gameplay cue, an effect saying this happened: 5, on the server, a hit reaction, heavy hit, consumable or projectile impact carries a cue tag and calls ExecuteGameplayCue; 6, every machine gets the cue, handled by UChrisSoundCueNotify, a static cue where one shared object handles every target, so its functions are const; 7, instant effects such as hits and heals call OnExecute, and duration effects such as timed buffs call OnActive, which calls OnExecute; 8, by mode, the 2D mode requires IsLocallyControlled and IsPlayerControlled, and the at-location mode uses the impact point if one is given, otherwise the actor. Whose voice, with one montage and three heroes: the notify asks the character playing the montage for its own voice library, set per hero blueprint, and Play2D searches it first. For audio.player.grunt.heavy: Yuri's library has no row for the exact tag; Yuri's library has a row for the parent audio.player.grunt, so Yuri's plays; the global library is never checked, being used only if the voice library has nothing. The shared-object rule: there is one notify object per marker and one cue object per cue, used by every character on every machine, so they hold settings only; anything per character, like a cooldown, lives on the character, or the cue becomes instanced, which can keep an audio component for a buff that loops until OnRemove." /></a>
  <figcaption>Two ways a sound lands at exactly the right moment: a marker on an animation, or a gameplay cue from an effect. Both pick "only mine" or "everyone near it" with the same dropdown.</figcaption>
</figure>

<figure class="media">
  <a href="../../media/shots/AU3_montage-notifies.jpg" target="_blank" rel="noopener"><img src="../../media/shots/AU3_montage-notifies.jpg" alt="The montage editor for AM_ChrisRightStab with notify tracks: Targetting with AN_SendTargetGroup, ComboChange, Audio with audio.player.attack.swoosh, and three sword trail tracks." loading="lazy" /></a>
  <figcaption>AM_ChrisRightStab: the Audio track's sound notify sits on the swing, next to the hit-detection and trail notifies.</figcaption>
</figure>

#### What it does

Sword swooshes, attack grunts, rolls and skill sounds play on the exact frame of the animation: as the blade moves, not when the button is pressed. Hit grunts, consumables and projectile impacts play the moment the effect lands. All three heroes share the same montages, but each one grunts in their own voice. All of this is set up in the editor: I drop a marker on a montage or pick a cue, choose a tag and a mode, and no code changes.

#### The short version

- **`UAnimNotify_ChrisSound`** – a marker I place on a montage's timeline. When the animation reaches it, Unreal calls the notify's `Notify` function. It plays its tag through the audio subsystem, using the voice library of whichever character is playing the montage.
- **`UChrisSoundCueNotify`** – a **gameplay cue** handler. A gameplay cue is a cosmetic "this happened" message that GAS sends to every machine when an effect is applied, such as being hit or drinking a consumable. It plays its tag for instant effects (`OnExecute`) and when duration effects start (`OnActive`).

Both have the same **Mode** dropdown (`EChrisCueSoundMode`): `OwnerOnly2D` (only the player it belongs to), `WorldAtLocation` (3D at a fixed point) or `WorldAttached` (3D, following the character).

#### Step by step

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Place the marker | "Chris Sound" on a montage: `SoundTag`, `Mode`, `bUseCharacterVoice`; [`GetNotifyName`](code:UAnimNotify_ChrisSound::GetNotifyName_Implementation) shows the tag | Notify |
| 2 | The frame is reached | The replicated montage plays on every machine → Unreal calls [`Notify`](code:UAnimNotify_ChrisSound::Notify) on the marker's shared object | Notify |
| 3 | Pick by mode | `switch (Mode)`: `OwnerOnly2D` → `IsLocallyControlledByPlayer()` or the editor preview; world modes → no check | Notify |
| 4 | Play it | [`Play2D`](code:UChrisAudioSubsystem::Play2D)`(Tag, GetVoiceLibrary())`, `PlayAtLocation(mesh position)` or `PlayAttached(mesh)` | Subsystem |
| 5 | Effect on the server | A hit reaction, heavy hit, consumable or projectile impact carries a cue tag (`ExecuteGameplayCue` for impacts) | GAS |
| 6 | Every machine gets it | GAS sends the cue → [`UChrisSoundCueNotify`](code:UChrisSoundCueNotify::OnExecute_Implementation), one shared object | Cue |
| 7 | Instant or duration | Instant → `OnExecute`; duration → [`OnActive`](code:UChrisSoundCueNotify::OnActive_Implementation) → `OnExecute` | Cue |
| 8 | Pick by mode, play | 2D → `IsLocallyControlled() && IsPlayerControlled()`; at location → `Parameters.Location`, else the actor | Cue, subsystem |

#### How it works

**Why a marker, not the ability** – an ability starts the moment you press the button, but the blade doesn't move until a few frames into the animation. A **notify** is a marker on the animation's timeline. Animators use them to fire events on exact frames. Playing the swoosh from a notify means it lands with the swing every time, even if I change the animation's speed. If the montage is cancelled before the swing, the swoosh never plays at all.

**Unreal calls it, not me** – `UAnimNotify_ChrisSound` inherits from Unreal's `UAnimNotify` and **overrides** its `virtual` `Notify` function. `virtual` in the parent means "a child class may replace this"; `override` in mine says "I'm replacing it", and the compiler errors if no matching parent function exists. I never call `Notify` myself. The animation system reaches the marker's frame and calls `Notify` on whatever notify sits there, holding it as a plain `UAnimNotify*`, and my version runs. That's **polymorphism**: the engine's code runs my code without knowing my class exists. `GetNotifyName_Implementation` is overridden the same way, so the timeline shows `audio.player.swoosh.light` instead of "Chris Sound".

**One object, shared by everyone** – this is the part that's easy to miss. Unreal does **not** create a notify for each character. There is **one** `UAnimNotify_ChrisSound` object for each marker I place, stored inside the montage asset, and **every** character playing that montage uses it: all three heroes, on every machine.

That decides what the class is allowed to hold. Its members are **settings**, the same for everyone: `SoundTag`, `Mode` and `bUseCharacterVoice`. It must never hold **state** that belongs to one character. Say I added `float LastPlayTime` to stop a grunt repeating too quickly. It would compile, but Christos's grunt would set it, and Yuri's grunt a moment later would see that time and be skipped. Players would silence each other. It's the same bug as the shared `TargetReevalTimer` in the AI's behaviour-tree service. Per-character state goes on the character, which is why the notify asks the character for its voice library rather than storing one.

`UCLASS(const)` backs this up: it makes the class's properties and functions `const`, so Blueprints can't change the notify's values while the game runs. Its settings stay as I set them in the editor.

**"Only mine": who has a controller** – montages replicate, so my attack animation plays on the server and on every player's machine, and the notify fires on all of them. For `OwnerOnly2D` sounds (grunts, swooshes, rolls), only I should hear them, so the notify checks `Character->IsLocallyControlledByPlayer()`:

```cpp
bool AChrisCharacter::IsLocallyControlledByPlayer() const
{
    return GetController() && GetController()->IsLocalPlayerController();
}
```

This works because of **where controllers exist**: only on the server and on the owning player's machine. Other players' machines have no copy of my `PlayerController` at all.

- **My machine** – my hero has a controller, and it's a local player controller → the sound plays.
- **Another player's machine** – `GetController()` returns `nullptr` for my hero → it stops at `GetController() &&`.
- **The server** – my controller exists there, but it isn't local; it belongs to my connection → false.
- **A skeleton on the server** – its `AAIController` *is* local on the server, so plain `IsLocallyControlled()` would say true, but it isn't a **player** controller → false.

**Hearing it in the editor** – the montage editor's preview character has no controller, so the "only mine" check would silence every `OwnerOnly2D` notify there, and I'd be placing swooshes by eye. `bIsPreview` (`World->WorldType == EWorldType::EditorPreview`) lets them play in the preview, so I can scrub the timeline and hear exactly where each sound lands.

**3D modes: everyone, no check** – the montage already plays on every machine, so for a sound everyone should hear, the notify just plays it on each one:

- **`WorldAtLocation`** – `PlayAtLocation` at the mesh's position when the frame is hit. The sound stays at that spot. **Smash** uses this: the sound belongs to the place the ground was hit.
- **`WorldAttached`** – `PlayAttached` to the **mesh**, not the root, so it can sit on a weapon socket and follows the animation exactly. **Thrust** uses this: with its speed boost, a fixed-point sound would be left behind mid-dash.

**Voices: one montage, three heroes** – each hero blueprint has its own `VoiceLibrary` (Class Defaults → Audio), a sound library holding just that hero's rows. The notify asks the character playing the montage for it, `Character->GetVoiceLibrary()`, and passes it to `Play2D` as the override. Same marker, different character, different voice.

The lookup order is worth spelling out, because it's not "exact tag wins":

```cpp
Def = OverrideLibrary->FindSound(Tag);      // 1. the hero's library, including its parent walk
if (!Def) Def = Library->FindSound(Tag);   // 2. the global library, only if the hero had nothing
```

`FindSound` walks up the tag tree **inside** the hero's library before the global library is ever tried. So if a notify plays `audio.player.grunt.heavy`, Yuri's library has only `audio.player.grunt`, and the global library has the exact `audio.player.grunt.heavy`, then **Yuri's** plays. His library has no exact row, so it walks up to `audio.player.grunt`, finds it, and stops. That's deliberate: one `audio.player.grunt` row in a hero's library means every grunt that hero makes uses their voice. Anything the hero's library doesn't cover at all falls back to the shared global sound. Grunts also share a voice **concurrency**, limited per character, so in a fast combo each grunt replaces the last instead of stacking.

The voice only applies in 2D. `PlayAtLocation` and `PlayAttached` don't take an override library yet, so other players hear 3D sounds from the global library.

**Gameplay cues: "this happened"** – some sounds aren't tied to my animation: being hit, drinking a consumable, a projectile landing. For those, GAS has **gameplay cues**: when a gameplay effect is applied on the server, it can carry a cue tag, and GAS sends that cue to every machine. Cues are cosmetic only; they never change gameplay. Each `UChrisSoundCueNotify` asset picks a tag and a mode, and is placed on a cue:

- **Light hit grunt** – plays off the existing hit-reaction cue.
- **Heavy hit grunt** – plays off a new cue I added to the heavy damage effects.
- **Each consumable** – plays its own sound from the effect the item already applies, so no new code was needed.
- **Projectile impacts** – fired with `ExecuteGameplayCue`, on their own cue tag so they can't clash with the hit cues.

**Instant vs duration** – gameplay effects come in two kinds, and cues tell their handler which happened:

- **Instant** effects, like a hit or a heal, happen once and are gone. Their cue calls **`OnExecute`**.
- **Duration** effects, like a timed buff, stay on the character for a while. Their cue calls **`OnActive`** when the effect is added, and **`OnRemove`** when it ends.

My cue first only handled `OnExecute`, which is why the healing consumables made a sound and the timed buffs were silent. The fix was `OnActive_Implementation` calling `OnExecute_Implementation`: both mean "play once, at the start", so they share one piece of code. For a sound that should **loop for the whole buff**, I'd start it in `OnActive` and stop it in `OnRemove`. But something has to keep the audio component in between, and that's where cue types matter.

**Static cues are shared too** – `UChrisSoundCueNotify` inherits from `UGameplayCueNotify_Static`: there's **one** object that handles that cue for every target, just like the notify. That's why both functions are `const` member functions: they promise not to change the object's own variables, because that object is shared by everyone. A looping buff sound would need the instanced kind, `AGameplayCueNotify_Actor`, which spawns an actor per target that can hold its own audio component. My stun field already works this way: its cue is an actor notify with an opening, a looping middle and a closing sound, and the loop fades out over 0.4 seconds when the cue is removed. Its smash cue is static, so it uses only local variables. This is the same rule as the heartbeat: whoever starts a loop has to own the component, and the heartbeat's owner is that character's ability system component, not a shared object.

**Skeletons and the listen server** – cues run on **every** machine, including the server, and skeletons get hit cues too. On the server a skeleton's AI controller counts as local, so `IsLocallyControlled()` alone is **true** there. On a dedicated server that would be harmless (no speakers), but on a **listen server** the host's PC is the server, so the host would hear every hit skeleton's grunt in 2D, as if they'd been hit. `IsPlayerControlled()` rules AI out:

```cpp
if (!Pawn || !Pawn->IsLocallyControlled() || !Pawn->IsPlayerControlled()) { return false; }
```

**The impact point** – for `WorldAtLocation`, the cue plays at `Parameters.Location` when the effect provided one: the exact point a projectile hit, like a shield's edge or the ground beside someone. Otherwise it falls back to `MyTarget->GetActorLocation()`, the middle of the target. A cue fired without a location leaves `Parameters.Location` at its default of (0, 0, 0), the centre of the map, so `IsNearlyZero()` spots "no location given". It says "nearly" to allow for tiny floating-point errors. Without that check, those sounds would play from the middle of the arena.

**Links to other sections**

- **Audio subsystem & tag-driven sound library** (above) – the play functions, the voice library override and `FindSound`'s parent walk.
- **Sound routing over the network** (above) – why "only mine" is a local-controller check, and why 3D sounds need no check at all.
- **[GAS & combat](../gas-and-combat/)** – the montages, gameplay effects and cues these sounds hang off.
- **[AI](../ai/)** – the shared-service timer bug, the same mistake a shared notify would make.

#### Why I designed it this way

- **Sounds belong to the animation** – a notify on the frame keeps sound and motion in sync, survives speed changes, and is placed by ear in the editor, not tuned in code.
- **One dropdown instead of many classes** – the same notify and the same cue cover "only mine" and "everyone near it", so the network decision from the routing section is one choice in the editor.
- **Voices as data** – a hero's voice is a data asset on their blueprint. Adding a hero means a new voice library, not new montages or new code.
- **Reuse what GAS already sends** – hits, heals and buffs already have effects, and effects already carry cues to every machine. Hanging sounds off them meant no new networking, and consumable sounds needed no code at all.
- **Shared objects hold settings only** – notifies and static cues are shared by every character, so they keep only what's the same for everyone and read everything else from the character.

### Music & ambience

<figure class="diagram">
  <a href="../../diagrams/audio-music.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/audio-music.svg" alt="Two parts. First, who owns each loop: the owner starts it, keeps it and stops it. Menu music is owned by AMainMenuPlayerController, started by StartMenuMusic after the intro video and stopped in EndPlay. Pre-match music is owned by ALobbyPlayerController, started in BeginPlay and stopped in EndPlay. The arena music, my own composition, is owned by AChrisPlayerController, started by Client_OnCountdownStart plus 2 seconds and stopped by StopArenaMusic. The arena ambience is owned by AChrisGameState, started by OnRep_ArenaAmbienceActive and stopped when the same bool is turned off. The multiplayer-page wind is owned by UMainMenuWidget, started when that page opens and stopped when you leave it. The loading-screen loop is owned by ULoadingScreenWidget, started when the screen appears and stopped when it goes. Controllers and widgets belong to one level, so their loops die with it; the game state is copied to every player. Second, the arena track and the countdown on a timeline from 0 to 6 seconds. Normally: the countdown runs from 0 to 5 seconds, with FIGHT at 5. Step 1, at 0 seconds, Client_OnCountdownStart calls StopArenaMusic to clear leftovers and sets a 2 second timer with a lambda capturing this. Step 2, at 2 seconds, the timer fires and the lambda calls PlayLooping2DFadeIn for the arena music with no fade. The track's 3 second intro runs from 2 to 5 seconds. Step 3, at 5 seconds, FIGHT, the drop lands as input turns on, at full strength because there is no fade-in. Without ClearTimer, if StopArenaMusic is called during the 2 second wait, because you leave the match or the round is ended: at 0 seconds the countdown starts the timer; at 1.2 seconds StopArenaMusic calls StopLoopingSound, but ArenaMusic is still null so there is nothing to stop; at 2 seconds the timer fires anyway and the track starts after the only stop call has happened, so the track starts after it was stopped and nothing will stop it. With ClearTimer inside StopArenaMusic, that never happens. CreateWeakLambda covers the other case: if the controller is destroyed in those 2 seconds, the lambda is skipped instead of crashing." /></a>
  <figcaption>Every long loop has one owner that starts it, keeps it and stops it. The arena track is timed so its drop lands on FIGHT.</figcaption>
</figure>

<figure class="media">
  <video controls playsinline preload="none" poster="../../media/clips/AU1_countdown-music-drop.jpg" aria-label="The countdown into FIGHT, with the arena track&#x27;s drop landing on it."><source src="../../media/clips/AU1_countdown-music-drop.mp4" type="video/mp4"></video>
  <figcaption><span class="sound">With sound</span>The countdown into FIGHT, with the arena track's drop landing on it.</figcaption>
</figure>

<figure class="media">
  <figcaption>The arena theme, which I composed: the full track.</figcaption>
  <audio controls preload="none" src="../../media/audio/arena-theme.mp3"></audio>
</figure>

#### What it does

Each part of the game has its own sound bed: menu music, pre-match music in the lobby, wind on the multiplayer page, a loop under the loading screen, arena ambience from the shop phase onwards, and the arena track during each round.

The arena track is **my own composition**: a 5-minute orchestral piece I wrote in Cakewalk Sonar over about six days, using around 50 orchestral instruments and over 20 sound effects. The round is 5 minutes long to match it. The track starts 2 seconds into the 5-second countdown, so its 3-second intro ends with **the drop landing exactly on FIGHT**, as input turns on.

#### The short version

A loop never ends by itself, so each one needs an **owner**: the object that starts it, keeps the audio component in a member, and stops it. I give each loop to whatever object lives exactly as long as the loop should:

- **A level's music** – that level's player controller (`MenuMusic`, `PreMatchMusic`, `ArenaMusic`).
- **Something every player should share** – the game state, through a replicated bool (arena ambience).
- **A screen's loop** – that widget (the multiplayer-page wind, the loading screen).

#### Step by step

| # | Loop | Started by | Stopped by |
|---|---|---|---|
| 1 | Menu music | [`StartMenuMusic`](code:AMainMenuPlayerController::StartMenuMusic), called by the menu widget once the intro video ends | `EndPlay` on the menu controller |
| 2 | Pre-match music | `BeginPlay` on `ALobbyPlayerController` | `EndPlay` |
| 3 | Arena music | `Client_OnCountdownStart` → 2 s timer → `PlayLooping2DFadeIn(…, 0 s)` | [`StopArenaMusic`](code:AChrisPlayerController::StopArenaMusic): round end, leaving the match, the next countdown |
| 4 | Arena ambience | [`SetArenaAmbienceActive`](code:AChrisGameState::SetArenaAmbienceActive)`(true)` on the server → replicated bool → `OnRep` → [`ApplyArenaAmbienceState`](code:AChrisGameState::ApplyArenaAmbienceState) | the same bool set to false |
| 5 | Wind, loading loop | The widget when its page or screen appears (with a fade-in) | The widget when it goes |

#### How it works

**The owner keeps the component** – every one of these uses `PlayLooping2DFadeIn`, which returns the audio component, and `StopLoopingSound`, which fades it out and sets the owner's pointer back to `nullptr` (see the sound library section). Each owner guards its start with "is mine already playing?", so a second call can't start a second copy on top. For example, `StartMenuMusic` begins with `if (MenuMusic) { return; }`.

**Why a level's music belongs to its player controller** – the main menu, lobby and arena each use their own player controller class, and a controller lives exactly as long as its level. So "menu music plays in the menu" needs no extra rules: the menu's controller starts it, and travelling to the lobby destroys that controller and its `EndPlay` stops the track. Music can't leak into the wrong level, because its owner doesn't exist there. Menu music starts from the widget **after the intro video**, so the two never overlap.

There's one catch I found while writing this up. `EndPlay` asks for a fade-out, but the old level is destroyed straight after, and the music wasn't set to survive a level change, so the fade is cut off. It's logged: fade out first and then travel, or let the menu track survive the travel and fade it from the next level.

**The arena track and the countdown, step by step** – this is the trickiest code in the audio system, because it waits.

```cpp
void AChrisPlayerController::Client_OnCountdownStart_Implementation(int32 Seconds)
{
    ...
    StopArenaMusic();                                       // a: clear anything left over

    GetWorldTimerManager().SetTimer(ArenaMusicStartTimerHandle,      // b: start it in 2 s
        FTimerDelegate::CreateWeakLambda(this, [this]()
        {
            if (UChrisAudioSubsystem* Audio = UChrisAudioSubsystem::Get(this))
            {
                ArenaMusic = Audio->PlayLooping2DFadeIn(ChrisGameplayTags::Audio_Music_Arena, 0.f);
            }
        }),
        ArenaMusicStartDelay, false);                       // 2 s, play once (no repeat)
}

void AChrisPlayerController::StopArenaMusic()
{
    GetWorldTimerManager().ClearTimer(ArenaMusicStartTimerHandle);   // c: cancel a start that hasn't happened
    UChrisAudioSubsystem::StopLoopingSound(ArenaMusic, ArenaMusicFadeOutTime);
}
```

The server tells each player "the countdown has started" with a **Client RPC**, so this runs on each player's own machine (see Sound routing). Then:

- **a. Stop first** – each round's countdown starts by clearing anything left from the last round: last round's track if it's still fading out, or a start timer still waiting. Whatever happened before, there can never be two arena tracks at once.
- **b. Wait 2 seconds, then start it** – a **timer** calls a function later without stopping the game. `SetTimer` takes a handle (so it can be cancelled), what to call, the delay (`ArenaMusicStartDelay`, 2 s, editable in the Blueprint so I can nudge the timing between tests) and `false` for "don't repeat".
- **What it calls: a lambda** – a **lambda** is a small function written right where it's needed, with no name (Phase 4 of my roadmap). This one runs 2 seconds **after** `Client_OnCountdownStart` has finished. By then its local variables are gone, so anything the lambda needs has to be **captured**: copied into it when it's made. `[this]` captures the controller's own pointer, which is how the lambda can still reach `ArenaMusic` and pass `this` to `Get`.
- **Why `CreateWeakLambda(this, …)`** – a plain lambda would hold `this` blindly. If the controller is destroyed in those 2 seconds (the player leaves and the level unloads), the timer would call the lambda on a deleted object and crash. `CreateWeakLambda` ties the lambda to `this` **weakly**: when the timer fires, it first checks the controller still exists, and skips the lambda if not. It's the same idea as the `TWeakObjectPtr` in the barrack's sword timer (Phase 3, memory).
- **No fade-in** – the fade-in time is `0.f` on purpose. The track was written to hit hard, and a swell would blunt the drop. It starts at full volume, 3 seconds before FIGHT, and the drop lands as the countdown ends.
- **c. Why stopping also clears the timer** – this covers the gap between "the countdown started" and "the track started". Say `StopArenaMusic` is called 1.2 seconds in, because I left the match or the round was ended. `StopLoopingSound(ArenaMusic)` finds `ArenaMusic` is still `nullptr`, because the track hasn't started, so it stops nothing. At 2 seconds the timer fires anyway and **starts** the track, after the only stop call has already happened, and nothing will stop it. `ClearTimer` cancels the waiting start, so a stop really means stop, whether the track has started yet or not.

**Looping is set on the asset** – `PlayLooping2DFadeIn` doesn't make anything loop. Looping is a tickbox on the sound asset itself. The menu and pre-match tracks have it ticked. The arena track doesn't, so if a round runs its full 5 minutes the song simply ends with it. If the round ends early, which is usually the case, `StopArenaMusic` fades it out over 2 seconds, and nothing restarts it until the next countdown.

**Ambience: shared state, not a message** – the arena ambience is turned on and off by the game mode on the server, through a replicated bool on the game state:

- **Server** – `SetArenaAmbienceActive` returns early if nothing changed, sets the bool, and calls `ApplyArenaAmbienceState` itself. OnRep never fires on the server, and a listen-server host needs to hear it.
- **Clients** – `OnRep_ArenaAmbienceActive` calls the same `ApplyArenaAmbienceState`, which returns on a dedicated server, then starts the loop if it isn't playing, or stops it.

Because it's **state** (a fact the server keeps sending), a player who joined late would still get the ambience. The arena music is a **one-off message** (a Client RPC at the countdown), so a late joiner would miss it. That's fine today, because matches are filled from the lobby and nobody joins mid-round. Making the music late-join-safe would mean starting the track partway through, at the time since the round began, so the drop still lines up.

**Links to other sections**

- **Audio subsystem & tag-driven sound library** (above) – `PlayLooping2DFadeIn`, `StopLoopingSound` and why the owner keeps the component.
- **Sound routing over the network** (above) – Client RPCs vs replicated state.
- **Settings & volume** (below) – the Music bus that every track goes through, and the death muffle on the music.
- **[Gameplay framework](../gameplay-framework/)** – the countdown, round start and round end that drive the arena music.

#### Why I designed it this way

- **Owners that match lifetimes** – music given to the object that lives exactly as long as it should never leaks into the wrong level, and needs no "which screen am I on?" logic.
- **Music written for the round** – composing the track to the round's length and timing it to the countdown makes FIGHT land with the music, instead of music just playing behind the game.
- **Tuning without re-editing audio** – the start delay is a Blueprint value, so lining up the drop took test runs, not re-exporting the track.
- **Every wait can be cancelled** – a delayed start is cleared by the same function that stops the music, so a stop always means stop.

### Settings & volume

<figure class="diagram">
  <a href="../../diagrams/audio-mix.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/audio-mix.svg" alt="How volume settings and the death muffle work, in ten numbered steps. A slider, from drag to next launch: 1, dragging the music slider calls HandleMusicVolumeChanged, which calls SetMusicVolume, clamped from 0 to 1, then PlayVolumeTick, at most once per tick interval; 2, ApplyVolumeSettings runs the ApplyBus lambda, which captures World by reference and calls SetGlobalBusMixValue with the bus, the volume and a 0.1 second fade, so you hear it straight away; 3, when the panel closes, ApplySettings saves the Config properties to GameUserSettings.ini in the Saved folder; 4, on the next launch, a line in DefaultEngine.ini makes the engine create UChrisGameUserSettings and read the ini back, then the subsystem's Initialize calls ApplyVolumeSettings. How one number reaches every sound: 5, three control buses, CB_Master, CB_Music and CB_SFX, each one number from 0 to 1, a volume knob that sounds are plugged into; 6, sound classes, SC_Master over SC_Music, SC_Ambience and SC_SFX, which has UI, Player and World, and each class lists its own buses because modulation ignores the class tree; 7, every sound has a sound class, so it follows that class's buses, including sounds that start after the slider moved. The death muffle, only on the music submix: 8, when you die, SetMusicDeathEffect true swaps SM_Music's effect chain to SFX_DeathFilter, a low-pass filter, faded in over 1.5 seconds; 9, when you respawn, SetMusicDeathEffect false swaps to SFX_OpenFilter, a chain that changes nothing, over 1.5 seconds, never clearing the override, which fades to silence first; 10, effects are untouched, because only music is mixed through SM_Music, so hits, kills and flags stay clear and you still hear the fight while dead. A submix is a channel sounds are mixed through before the speakers, and an effect chain is the effects applied to everything in that channel. Volume is a bus, how loud; the muffle is a submix effect, how it sounds; neither touches a single sound." /></a>
  <figcaption>Three sliders become three bus values, saved between launches. The death muffle is an effect on the music's channel only.</figcaption>
</figure>

<div class="media-grid">
<figure class="media">
  <video controls playsinline preload="none" poster="../../media/clips/AU8_volume-sliders.jpg" aria-label="Dragging the Master, SFX and Music sliders while the menu music plays."><source src="../../media/clips/AU8_volume-sliders.mp4" type="video/mp4"></video>
  <figcaption><span class="sound">With sound</span>Dragging the Master, SFX and Music sliders while the menu music plays.</figcaption>
</figure>
<figure class="media">
  <video controls playsinline preload="none" poster="../../media/clips/GC16-AU6_death-muffle.jpg" aria-label="The death muffle: the music goes hollow while the effects stay clear, then clears on respawn."><source src="../../media/clips/GC16-AU6_death-muffle.mp4" type="video/mp4"></video>
  <figcaption><span class="sound">With sound</span>The death muffle: the music goes hollow while the effects stay clear, then clears on respawn.</figcaption>
</figure>
</div>

#### What it does

The settings menu has **Master**, **Music** and **SFX** volume sliders. Moving one changes the game's sound straight away, with a soft tick so you can hear the level you're picking, and the values are still there the next time the game launches. When you die, the music goes muffled and hollow while every sound effect stays clear. When you respawn, it smoothly comes back.

#### The short version

- **Saved settings** – `UChrisGameUserSettings` holds the three volumes as `Config` properties, which Unreal saves to and loads from `GameUserSettings.ini` for me.
- **Control buses** – each slider sets one **control bus**, a volume knob that sounds are plugged into in the editor through their **sound class**. One number changes every connected sound, including ones that haven't started yet.
- **The death muffle** – all music is mixed through its own **submix**. Dying swaps that submix's effects to a low-pass filter; respawning swaps them to a filter that changes nothing.

#### Step by step

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Drag a slider | [`HandleMusicVolumeChanged`](code:USettingsWidget::HandleMusicVolumeChanged) → `SetMusicVolume` (clamped 0–1) → [`PlayVolumeTick`](code:USettingsWidget::PlayVolumeTick) | Settings widget |
| 2 | Hear it now | [`ApplyVolumeSettings`](code:UChrisAudioSubsystem::ApplyVolumeSettings) → `ApplyBus` lambda → `SetGlobalBusMixValue(World, Bus, Volume, 0.1 s)` | Subsystem |
| 3 | Save | Closing the panel → `ApplySettings(false)` → `GameUserSettings.ini` | Settings |
| 4 | Next launch | The engine creates [`UChrisGameUserSettings`](code:UChrisGameUserSettings::GetChrisSettings), loads the `.ini` → `Initialize` → `ApplyVolumeSettings` | Engine, subsystem |
| 5–7 | Reach every sound | Bus → each sound class lists its buses → every sound has a class | Editor assets |
| 8 | Die | [`SetMusicDeathEffect`](code:UChrisAudioSubsystem::SetMusicDeathEffect)`(true)` → `SetSubmixEffectChainOverride(SM_Music, DeathEffectChain, 1.5 s)` | Subsystem |
| 9 | Respawn | `SetMusicDeathEffect(false)` → the override set to `OpenEffectChain` | Subsystem |

#### How it works

**Buses, not sounds** – I never change the volume of a playing sound. In the editor I built:

- **Sound classes** – a tree of categories: `SC_Master` at the top, then `SC_Music`, `SC_Ambience` and `SC_SFX`, which splits into UI, Player and World. Every sound asset is given a class.
- **Three control buses** – `CB_Master`, `CB_Music` and `CB_SFX`. Each holds one number from 0 to 1.
- **Links between them** – each sound class lists the buses it listens to. They have to be listed on **every** class, because Unreal's modulation system doesn't pass buses down the class tree, so a child class wouldn't inherit its parent's bus.

So when the Music slider moves, one line sets `CB_Music`, and every music sound plugged into it follows: the track playing now, and any that starts later. The alternative, looping over every playing sound and changing each one, would need a list of everything playing, would miss sounds that start a moment later, and would have to be repeated whenever a new sound starts.

**`ApplyVolumeSettings` and its lambda, line by line:**

```cpp
void UChrisAudioSubsystem::ApplyVolumeSettings()
{
    const UChrisGameUserSettings* Settings = UChrisGameUserSettings::GetChrisSettings();
    if (!Settings) { return; }
    UWorld* World = GetWorld();
    if (!World) { return; }

    // 0.1s fade rather than instant: stepping a bus value clicks audibly while a slider is being dragged
    auto ApplyBus = [&](USoundControlBus* Bus, float Volume)
    {
        if (Bus)
        {
            UAudioModulationStatics::SetGlobalBusMixValue(World, Bus, Volume, 0.1f);
        }
    };

    ApplyBus(MasterBus, Settings->GetMasterVolume());
    ApplyBus(MusicBus,  Settings->GetMusicVolume());
    ApplyBus(SFXBus,    Settings->GetSFXVolume());
}
```

- **The two early returns** – no saved settings or no world means there's nothing to apply yet, so it stops instead of crashing.
- **`auto ApplyBus = [&](…) { … };`** – this makes a lambda (a small unnamed function, Phase 4) and stores it in a local variable called `ApplyBus`. `auto` lets the compiler write the lambda's type, which has no name you could type.
- **The parameters `(USoundControlBus* Bus, float Volume)`** – what changes on each call: which bus, and what volume.
- **The capture `[&]`** – a lambda can only use variables from the code around it if it **captures** them. `[&]` means "use any of them **by reference**": the real variables, not copies. The one it needs is **`World`**, which is used inside the lambda but isn't one of its parameters. `MasterBus` and the other buses aren't captured: each call passes one in as `Bus`. By reference is safe here because the lambda is used straight away, inside this function, while `World` still exists. That's the opposite of the arena music's timer lambda, which runs later and so has to capture `this` and check it weakly.
- **`if (Bus)`** – a bus not set in Project Settings is skipped, so one missing asset can't crash the game.
- **`SetGlobalBusMixValue(World, Bus, Volume, 0.1f)`** – sets the bus to the new value, gliding there over 0.1 seconds. Jumping instantly makes a small audible click, and dragging a slider makes dozens of jumps a second.
- **Why a lambda at all** – the same four lines would otherwise be written three times. As a lambda, the null check and the 0.1-second fade live in one place, so changing the fade is one edit. Because it's inside the function, nothing else in the class sees it.

**Saving between launches** – `UChrisGameUserSettings` inherits from Unreal's `UGameUserSettings` (the class that already saves resolution and graphics quality). The three volumes are `UPROPERTY(Config)`, meaning "save me to the config file". From drag to next launch:

1. Dragging calls `SetMusicVolume(0.4)`. The setter **clamps** the value to 0–1, which protects against every caller, not just the slider: keyboard or controller stepping past the end, a hand-edited `.ini`, or future code. A value above 1 or below 0 would push a bus past full volume, or below silence.
2. `ApplyVolumeSettings` runs, so you hear the change straight away.
3. Closing the panel calls `ApplySettings(false)`, which writes every `Config` property to `GameUserSettings.ini` in the Saved folder.
4. On the next launch, the engine creates the settings object and reads that file back. The line `GameUserSettingsClassName=/Script/AnimationTesting.ChrisGameUserSettings` in `DefaultEngine.ini` tells it to create **my** class instead of the default one. Without that line, `GetChrisSettings()`'s `Cast` would fail and return `nullptr`.
5. The audio subsystem's `Initialize` calls `ApplyVolumeSettings`, so the saved volumes are on before the first menu sound plays.

**The tick** – each slider plays a soft navigation sound as it moves, but `PlayVolumeTick` only lets one through every `VolumeTickInterval`. Without that, dragging with a mouse would fire dozens of overlapping clicks a second. The tick is an SFX, so while you drag the SFX or Master slider you hear it at the new volume, and you can hear the level you're choosing.

**The death muffle** – volume decides how **loud** something is. The muffle changes how it **sounds**, so it uses a different tool:

- **A submix** – a channel that sounds are mixed through before reaching the speakers. All music is sent through its own submix, `SM_Music`, and nothing else is.
- **An effect chain** – a list of effects applied to everything in a submix. `SFX_DeathFilter` is a **low-pass filter**: it cuts the high frequencies, which is what makes music sound muffled, as if heard through a wall.

When you die, `SetMusicDeathEffect(true)` swaps `SM_Music`'s effects to the death chain, faded in over 1.5 seconds (`DeathEffectFadeTime` in Project Settings), so the score goes from heroic to hollow. **Only the music** is affected, because sound effects are information: while you're dead you still want to hear kills, flag slams and the fight you're about to rejoin.

On respawn, I don't **clear** the override. Clearing it fades the submix down to **silence** before removing the effects, which you'd hear as the music dropping out for a moment. Instead `SetMusicDeathEffect(false)` swaps to `OpenEffectChain`, a filter set up to change nothing, so the music cross-fades straight from muffled back to normal over the same 1.5 seconds.

It lives in the audio subsystem because it acts on the **channel**, not on one sound: whichever track is playing, now or later, is muffled. The subsystem loaded the submix and both chains at startup from Project Settings, and any code can call it with one line.

**Links to other sections**

- **Audio subsystem & tag-driven sound library** (above) – `Initialize`, which loads the buses, submix and chains, and applies the saved volumes.
- **Sound routing over the network** (above) – why only the player who died hears the muffle.
- **[UI](../ui-architecture/)** – the settings panel, its tabs and its keyboard and controller navigation.

#### Why I designed it this way

- **Three sliders, not one per sound** – Master, Music and SFX are the settings players expect, and sound classes let me split effects finer (UI, Player, World) without adding more sliders.
- **Let Unreal save it** – `Config` properties on the game user settings class are saved and loaded by the engine, so there's no save code of my own to get wrong.
- **Smooth changes** – a 0.1-second glide on sliders and a 1.5-second cross-fade on the muffle, because instant changes to audio are heard as clicks and dropouts.
- **Mood without losing information** – muffling only the music makes death feel different while keeping every gameplay sound readable.

## How it connects

<figure class="diagram">
  <a href="../../diagrams/audio-connects.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/audio-connects.svg" alt="How audio connects to the rest of the game. At the centre is the audio subsystem with the sound library, mapping tags to sounds: Play2D, PlayAtLocation, PlayAttached, loops, volume buses and the death muffle. GAS and combat: montage notifies play swooshes and grunts, cues on effects play hits and consumables, health drives the heartbeat and the dead tag drives the death sound. Networking: tags, OnReps and Client RPCs decide which machines run the code, and local checks decide who hears it. Gameplay framework: the countdown and round end start and stop the arena music, the game state runs the arena ambience, and a captured flag plays the flag slam. UI: every menu, shop and banner sound, the settings sliders feeding saved volumes, and a death banner that opens silently. AI: skeleton death and scream in 3D, the same montages so the same grunts, and screams per machine with a distance check. Characters: each hero's voice library, IsLocallyControlledByPlayer, and the low-health loop on their own ability system component." /></a>
  <figcaption>Audio doesn't drive anything. It listens to the rest of the game and asks one subsystem to play by tag.</figcaption>
</figure>

Audio never changes gameplay. Every sound is a reaction to something another system already does, through one subsystem and one library.

- **[GAS & combat](../gas-and-combat/)** – notifies on the attack montages play swooshes and grunts. Cues on gameplay effects play hit grunts, consumables and impacts. The health attribute drives the heartbeat, and the dead tag drives the death sound and the music muffle.
- **[Networking](../networking-and-replication/)** – replicated tags, OnReps and Client RPCs decide which machines run each piece of sound code. A local-player check, or a 3D sound with no check, decides who hears it.
- **[Gameplay framework](../gameplay-framework/)** – the countdown and round end start and stop the arena music. The game mode turns the arena ambience on and off through the game state, and a captured flag plays the slam.
- **[UI](../ui-architecture/)** – every menu, shop, banner and settings sound plays by tag. The settings panel feeds the saved volumes.
- **[AI](../ai/)** – skeleton deaths and screams play in 3D. Skeletons share the heroes' montages and hit-reaction cues, so they get the same grunts.
- **Characters** – each hero blueprint has its own voice library, and `IsLocallyControlledByPlayer()` decides "is this mine?" for notifies.

## Built to extend

#### Easy to add today

- **A new sound** – a native tag and a library row. Every play function, the mode dropdowns and the volume buses work with it straight away.
- **A sound on an animation or effect** – drop a Chris Sound notify on the montage, or a sound cue notify on the cue, and pick a tag and a mode. No code.
- **A new hero's voice** – a new voice library with only the rows that differ. Everything else falls back to the global sounds.
- **A family of sounds** – add a more specific tag before its sound exists; it plays its parent's row until the new row is filled in.
- **A new volume slider** – a control bus, listed on the sound classes it should affect, and one more line in `ApplyVolumeSettings`.

#### Would need work first

- **Hero voices in 3D** – `PlayAtLocation` and `PlayAttached` don't take a voice library, so other players hear 3D sounds from the global library only.
- **Looping sounds on effects** – the shared sound cue can only play one-shots. A sound that lasts as long as a buff needs an actor cue per effect, like the stun field's.
- **Music for late joiners** – the arena track starts from a one-off message at the countdown, so someone joining mid-round would need it started partway through, at the round's elapsed time.
- **Music that reacts to the fight** – one track per round, with no layers or switching on intensity. That would need MetaSound layers driven by game state.

## Challenges & bugs

### Timed buffs made no sound

- **Symptom** – healing consumables played their sound, but timed buffs were silent.
- **Cause** – the sound cue only handled `OnExecute`, which only fires for **instant** effects. Duration effects fire `OnActive` instead. Separately, any buff whose modifier was clamped "failed", so with *require modifier success* on, it fired no cue at all.
- **Fix** – `OnActive_Implementation` calls the same code as `OnExecute`, and *require modifier success* is off on the consumable effects.
- **Lesson** – instant and duration effects reach cues through different functions. Test one of each kind whenever a cue is added.

### The music dropped out when the death muffle ended

- **Symptom** – on respawn, the music went silent for a moment before coming back unmuffled.
- **Cause** – turning the muffle off by **clearing** the submix effect override fades the submix to silence before removing the effects.
- **Fix** – instead of clearing, swap to a neutral "open" filter chain that changes nothing, so the music cross-fades straight from muffled to normal.
- **Lesson** – in audio, "remove the effect" and "go back to normal" aren't always the same operation. Listen to the transition, not just the end state.

### Some menu sounds ignored the volume sliders

- **Symptom** – the menu music and the page-change sound stayed at full volume whatever the sliders said.
- **Cause** – those sounds existed as duplicate files in two folders, and the copies in use had the wrong sound class, so they weren't connected to the right buses.
- **Fix** – set the duplicates to the correct sound classes.
- **Lesson** – a sound with the wrong sound class (or none) silently skips the volume settings. An editor check that every library sound has the right class would catch this.

### Hit reactions and hit grunts stopped playing

- **Symptom** – being hit stopped playing the reaction animation and the grunt; skeletons never had them at all.
- **Cause** – the hit-reaction cue asset had stopped firing entirely, despite its graph being correct, and the skeletons' damage effect didn't carry the hit-reaction cue.
- **Fix** – rebuilt the cue, moved the light hit grunt onto the hit-reaction montage as an owner-only notify like the attack grunts, and added the cue to the skeleton damage effect.
- **Lesson** – when an asset that looks correct does nothing, rebuilding it is a valid test. And one shared path for heroes and skeletons means fixing it once fixes both.

### Footsteps played twice on direction changes

- **Symptom** – double footsteps when changing direction while running; one run animation never played footsteps at all.
- **Cause** – during a blend between two run animations, both fired their footstep notifies. The broken animation had notifies that never triggered.
- **Fix** – raised the notifies' trigger weight threshold, so only the animation that's mostly playing fires them, and replaced the broken sequence with a fresh duplicate.
- **Lesson** – notifies fire from every animation in a blend, not just the one you can see.

### The death muffle lifts when anyone respawns (found while writing this page)

- **Symptom** – expected, from reading the code: while you're dead, the music unmuffles early, whenever a skeleton is reused or another player respawns.
- **Cause** – the respawn half of `DeathTagUpdated` calls `SetMusicDeathEffect(false)` **outside** the local-player check. That function runs on every machine for every character, and the muffle acts on whichever machine runs it.
- **Fix (planned)** – move the call inside the local-player check, which covers both respawn and the round-end reset, and remove the duplicate calls in the player character.
- **Lesson** – ask "which machines run this line, and whose state does it change?" for every line in shared code, not just the ones that play sounds.

## Optimisations

- **Load once** – the library, buses, submix and effect chains load once at startup into a subsystem that lives through every map, never per level or per sound.
- **Buses, not loops over sounds** – a volume change is one bus value, whatever is playing.
- **Voice limits** – concurrency rules cap how many copies can play: UI sounds are one at a time (oldest stopped), grunts replace each other per character, and hit grunts have a retrigger gap.
- **Nothing on the dedicated server** – skeleton deaths, ambience and screams return early on a server with no speakers. Screams are also only scheduled on clients, and only played if the skeleton is near that player.
- **No extra network traffic** – every sound comes from information the game already replicates (tags, attributes, montages, cues, a few RPCs).
- **Variety without more files** – MetaSounds pick grunts and screams at random from pools, never the same one twice in a row, with small pitch changes.
- **To measure** – voice counts in a full fight with 40 skeletons, using Unreal's audio debug stats, to check the concurrency limits are doing their job.

## What I'd do differently

- **Fix the muffle and give it one home** – on in one place, off in one place, both inside the local-player check.
- **Clean stops** – `StopLoopingSound` should let a faded-out loop destroy itself, and the menu music should fade out before the level changes, not during it.
- **Skip the server in every 3D path** – notifies and cues still look up 3D sounds on the dedicated server.
- **Voices in 3D** – an optional voice library on `PlayAtLocation` and `PlayAttached`, so other players hear each hero's own grunts.
- **Editor checks** – flag library sounds with a missing or wrong sound class, and rows with no sound, before they reach a build.
- **One rule for low health** – the heartbeat stops at 35% but the red vignette at 30%. They should share the same gap.
- **Tidy logs** – a few warning-level logs left over from testing run every scream and every map change.
