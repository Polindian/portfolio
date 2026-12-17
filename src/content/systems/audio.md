---
title: "Audio"
summary: "Original music plus a sound system that decides who hears each sound over the network, and whether it plays in 2D or 3D."
order: 7
tags: ["Audio subsystem", "Gameplay Tags", "Anim Notifies", "Original music"]
glance:
  - "TODO: e.g. One routing rule per sound: owner only, team, or everyone"
  - "TODO: e.g. Sounds are looked up by gameplay tag, not hard-coded assets"
  - "TODO: e.g. All music composed by me"
keyFiles:
  - { path: "Audio/ChrisAudioSubsystem.cpp", note: "Central audio subsystem" }
  - { path: "Audio/ChrisSoundLibrary.cpp", note: "Tag \u2192 sound lookup" }
  - { path: "Audio/AnimNotify_ChrisSound.cpp", note: "Sounds from animations" }
  - { path: "Audio/ChrisGameUserSettings.cpp", note: "Volume settings" }
status: draft
---

## Features

### Audio subsystem & tag-driven sound library

<figure class="diagram">
  <a href="../../diagrams/audio-library.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/audio-library.svg" alt="How the audio subsystem and tag-driven sound library work, in ten numbered steps. Set up once when the game starts: 1, UChrisAudioSubsystem is a game instance subsystem, made once by the game instance, whose Initialize runs once and which lives through every map change; 2, it reads UChrisAudioSettings with GetDefault, which comes from DefaultGame.ini and Project Settings, Chris Audio, and loads the soft pointers to the sound library, the volume buses and the music submix with LoadSynchronous; 3, ApplyVolumeSettings sends the saved master, music and sound effect volumes to the control buses with a 0.1 second fade, and runs again after every slider change. Asking for a sound, from any code: 4, UChrisAudioSubsystem Get goes from the world to the game instance to the subsystem, returning null instead of crashing if a widget asks during a level load; 5, the sound is named with one of 69 native gameplay tags declared in C++, such as Audio_UI_Confirm, so a typo will not compile; 6, Play2D checks the hero's own voice library first if one is passed, then the global library; 7, FindSound looks for the exact tag, then each parent tag in turn, skipping rows with no sound. Playing it: 8, a sound definition holds the sound, volume, pitch, attenuation for 3D sounds and concurrency, Play2D plays it with PlaySound2D, and PlayAtLocation and PlayAttached play it in 3D; 9, PlayLooping2D returns an audio component that is not auto-destroyed, which the caller stores so it can stop it later; 10, StopLoopingSound fades it out and sets the caller's own pointer to null so it can't be stopped twice. Example: FindSound for audio.ui.shop.unlock.skill finds no row, moves up to audio.ui.shop.unlock, finds a row with a sound and plays it; if no tag up the tree has a sound it returns null and nothing plays, without crashing." /></a>
  <figcaption>Every sound in the game goes through one subsystem, by gameplay tag. Which file plays, how loud, and how it fades with distance all live in one data asset.</figcaption>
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

### Original music

<div class="placeholder">GIF / screenshot: Original music</div>

#### What it does

TODO: what you composed, tools and how it is used in game.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

### Animation-timed sounds

<div class="placeholder">GIF / screenshot: Animation-timed sounds</div>

#### What it does

TODO: AnimNotify_ChrisSound and ChrisSoundCueNotify.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

### Settings & volume

<div class="placeholder">GIF / screenshot: Settings & volume</div>

#### What it does

TODO: ChrisGameUserSettings and volume sliders.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

## How it connects

- GAS & Combat — abilities trigger sounds
- Networking — routing depends on ownership

## Built to extend

#### Easy to add today

TODO: what this system makes easy to add, and which part of the design makes it easy.

#### Would need work first

TODO: honest limits, and what would need changing to remove them.

## Challenges & bugs

**Symptom → cause → fix → lesson** – TODO: TODO

## Optimisations

TODO: before/after, with numbers where possible.

## What I'd do differently

TODO: honest self-critique and planned refactors.
