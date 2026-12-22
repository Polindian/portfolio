# Improvement log

Changes found while studying the Champions Arena code. Each one becomes a refactor branch off `develop` and a "What I'd do differently" / "Optimisations" entry on the site.

## Open to-dos (keep this list current)

**Editor checks and tests still to do (combat & GAS page):**
- Delete the 10 s `GE_Death` once Reference Viewer shows nothing uses it (heroes now use the Infinite one and it works).
- Test the fall-back kill bug: smash an enemy hero, then kill them while they're knocked down. Do you get XP, souls and the kill? (see "Killing a knocked-down hero")
- 16c: open `DA_ElixirOfLife` (and one other potion) and check its Granted Ability field. If it's `GA_GrantAbility`, potions set two payloads (the buff as Consumed Effect, the cooldown via the granted ability), and the website's "each item sets exactly one" line in the shop section needs correcting.
- 17b: the stun test needs a real stun: skeleton hits only play a hit reaction. With a second client, stun-skill or right-stab the hero while they aim Shoot and while they're mid-combo. Does the aim stick?
- Burn total: watch Health to confirm 40 or 44 per burn.
- Server bone test (see the "server bone updates" entry below), then fix.

**Code changes (Christopher writes them, in about two weeks, branch off `develop`):**
- **Reward ability fix, part 1:** in the `UGAP_Dead` constructor, replace `ActivationBlockedTags.RemoveTag(GetStunStatsTag())` with `ActivationBlockedTags.Reset();` (rewards and K/D must count however the victim died: stunned, knocked down, anything). After compiling, check `GAP_Dead_BP`'s Activation Blocked Tags is empty; remove `stats.fallback` by hand if it's still there.
- **Reward ability fix, part 2:** in `UGAP_Dead::GetFriendlyAlliesNearKiller`, after the "must be a hero" check, skip dead teammates:
  `const UAbilitySystemComponent* OtherASC = UAbilitySystemBlueprintLibrary::GetAbilitySystemComponent(OtherActor);`
  `if (!OtherASC || OtherASC->HasMatchingGameplayTag(UChrisAbilitySystemStatics::GetDeadStatsTag())) continue;`
  and change `Allies.Add` to `Allies.AddUnique`. A killer who's already dead still gets rewarded.
- **Death in the air:** wait until the hero lands before the death animation (see "Dying in the air").
- **Expected Player Count from the URL** (see that entry).
- `IncomingDamage` meta attribute rewrite, with Armour applied once on the target (fixes the killing-blow bug, heavies and skeletons ignoring Armour). Good PR story.
- Additive bonus bucket; Blood Serum `!bIsDot`; MMC merge (one light MMC, Double Down on tagged combo hits); GA_Combo merged into Stab; Mode A dead code removed; Thrust onto `PushTarget`; `stats.stun` on Thrust; renames (Scorched effects, `StabDamageEffect`, `RightStabMontage`); projectiles stop on walls; Fleetfoot balance; mesh tick option; smash camera shake epicenter; potions only consumed if the ability activates.
- Planned feature: combo-hit stun (0.5–0.75 s) and small push (e.g. 400, 0, 100). `GAP_Launched` has no cooldown, so pushes won't be blocked.
- **Lock down `Server_SendGameplayEventToSelf` (security, high priority):** see "Clients can send any gameplay event".
- **Rolls:** merge the eight roll Blueprints into one `GA_Roll` (direction → montage map, direction sent in the activation event's data), and add i-frames (an anim notify state adds a tag for part of the roll; hit code skips targets with it). See "Rolls" and "Rolls don't dodge anything yet".
- Skeleton death point light: turn it off about 1 s after death, back on when the pooled skeleton is reused.
- Rename `GE_TestCooldown` / `ability.test.cooldown` to something like `GE_Consumable_SharedCooldown` / `cooldown.consumable`.
- **Pause the practice arena** when the pause menu opens (see "Practice arena doesn't pause" under UI).
- **Move once-only bindings to `NativeOnInitialized`** in `UMainMenuWidget` (fade events, button clicks, `OnLoginCompleted`); see "Main menu binds in NativeConstruct" under UI.
- **Virtual keyboard length:** pass the bar's `MaxLength` (12) into `OpenKeyboard` instead of the keyboard's own 20 (see "Virtual keyboard allows longer names than the bar" under UI).
- **Refocus fallback** when the focused session disappears from the list (see "Focus lost when the focused lobby closes" under UI).
- **Profanity filter false positives:** "Assassin", "Classic", "Pass" and "Title" are blocked (see "Profanity check blocks innocent names" under UI).
- **UI code tidy-ups** from the code-quality review (see "UI code quality review" under UI): `TGuardValue` for the focus-sound flag, a `GetOrCreateWidget<T>` template, split `UMainMenuWidget`, named ZOrder and tab constants, remove the duplicate `SetVisibility` line and the commented-out joinable check.
- **Leaderboard improvements** (see "Leaderboard findings" under UI): highlight your own row by PUID, a final tie-breaker so equal players don't swap, and a loading state on the first open.
- **Controller focus safety net:** when a controller key reaches the player controller because no widget took it, put focus back on the current screen's default button (see "Focus safety net" under UI).
- **Value gauge ticking:** only tick while the damage trail is draining (see "Value gauges tick every frame" under UI). Measure first.
- **Ability gauge fixes** (see "Ability gauge findings" under UI): clear the update timer in `CooldownFinished`, no upgrade glow at max level, and stop the stats gauges binding twice.
- **Tag-driven cooldown display** shared by ability icons and potions (see "Simpler cooldown display" under UI). Would replace most of the ability gauge fixes above.
- **UI text not translatable:** move `FText::FromString` messages and the leaderboard's `Printf` numbers to `LOCTEXT` or string tables and `FText::Format` (see "UI: Localisation" under UI).
- **AI tree right branch never runs:** delete sequence 11 and its attack task in BT_Skeleton; nothing needs it (see "AI: Behaviour tree findings").
- **Improve flanking:** finish `GetFlankSlot` / `FlankPosition` so chasers surround a target instead of stacking (see "AI: Behaviour tree findings").
- **Skeletons attack at the zone edge:** when holding a zone, still attack a target in melee range just outside it (new `bTargetInAttackRange` key + branch; planned for improvements week).
- **One place picks targets:** merge `CheckForLowHealthHeroes` into `CheckCombatMode`'s scoring (see "AI: Three systems write Target").
- **Cap chasers per hero:** when picking a target, skip a hero that already has 4+ skeletons on it and take the next best score (see "AI: Target cap and dodge margin").
- **Dodge stop margin:** test whether dodging skeletons stop just inside the heavy-attack sphere; lower the dodge Move To radius to ~200 if so.
- **End-of-match skeleton deaths:** play staggered deaths instead of making skeletons vanish; keep it cheap (see "AI: Target cap and dodge margin").
- **Per-skeleton re-check timer (bug):** move `TargetReevalTimer` into node memory; it is shared by every skeleton (see "AI: Shared service timer").
- **Attack task waits for the combo:** make the AI attack task stay InProgress until the combo ends, instead of pressing again on every tree pass (see "AI: Attack presses mid-combo").
- **Skeleton sword starts equipped:** give the sword equip component a "start equipped" option for skeletons and delete the 0.5 s tag timer in `OnPossess`.
- **Editor check, skeleton initial effects order:** `GE_FullStatAI` is index 0 and `GE_Init_Skeleton` index 1; if FullStat sets Health = MaxHealth, it runs before MaxHealth is set. Swap them unless Init also sets Health.
- **Busier practice arena:** in practice, run the player's own barrack with 2 per group and the enemy's with 4 (today the player's barrack is skipped).
- **Barrack tidy-up:** turn off the barrack's empty Tick; rename `SpawnIntervalTimerHnadle`; fetch the spawn spot only after a skeleton is found (see "AI: Barrack findings").
- **Spawn health lambda:** capture a `TWeakObjectPtr` instead of the raw `NewSkeleton`, or delete the lambda once the initial-effects order is fixed (see "AI: Barrack findings").
- **Test: reused skeletons still attack (likely bug):** `AChrisCharacter::Respawn` calls `ResetToUnequipped`, which removes `WeaponsEquipped`, and nothing adds it back for a pooled skeleton (see "AI: Reused skeletons may lose their sword").
- **Skeletons skip the respawn timer:** let `ASkeletonAI` opt out of the `RespawnDelay` timer instead of setting it to 9999.
- **Simpler SpawnNewGroup:** collect the ready bodies in one pass first, then wake them, then spawn the rest; removes `ClaimedThisPass` (see "AI: One-pass group filling").
- **Music muffle lifts early (likely bug):** move the respawn `SetMusicDeathEffect(false)` in `DeathTagUpdated` inside the local-player check, and remove the duplicate calls in `AChrisPlayerCharacter::OnDead`/`OnRespawn` (see "Audio: music muffle lifts when anyone respawns").
- **Audio tidy-ups:** `StopLoopingSound` never destroys loop components; vignette has no 30–35% gap; leftover `[LowHealth]` and `[AI Speed]` warning logs (see "Audio: Part 1 findings").
- **Planned feature: level number over heroes' health bars, gold for the match leader** (see "Planned feature: overhead level and leader").
- **Start hero Level at 1 on every machine:** `InitLevel(1.f)` in a `UCHeroAttributeSet` constructor, so clients never see 0 → 1 (see "Audio: level-up sound and the 0 → 1 copy").
- **Sound notifies and cues: skip the dedicated server in the 3D modes; optional 3D voices** (see "Audio: Part 3 findings").
- **Menu music fade-out is cut by travel:** fade before travelling, or let the menu track persist across the level change (see "Audio: Part 4 findings").
- **Check volumes survive a level change:** set Music to 20%, travel menu → lobby → arena, confirm it stays at 20% (see "Audio: volumes after travel").
- **Backend: lock down /Session and /SessionCancel** (anyone can start or cancel servers), and protect the server secret (plain HTTP). See "Online backend findings".
- **Backend: port race, in-memory session list, unused /Sessions filter, Flask dev server, stale -DevAuthCred in launchTwoClients.bat.** See "Online backend findings".
- **Upgrade glow vs cost:** make the ability icon's upgrade glow only show when you can afford the next level (points ≥ level + 1) and the ability isn't maxed (see "Ability upgrades" below).
- **Input after dying at round end:** stop the dead-player clean-up from re-enabling input once the round is over, then re-record the WorkingMatch 4:25 – 4:50 moment as the "after" clip (see "Input comes back after dying at round end" below).
- **Upgrade points per level:** decide how many points each level gives, since with 1 per level and "cost = level being bought" no ability can reach level 4 in a match (see "Upgrade points vs upgrade cost" below).
- **Redeploy the match server:** the EC2 server image is the 18 Sept build, so online matches run old server rules (see "EC2 match server is out of date" below).
- **Volume slider Right key:** decide whether Right should move focus to the quality options at all (see "Slider Right only navigates at full volume" under UI). Test both routes with a controller.

**Learning and website:**
- Combined mock: gameplay framework + combat & GAS (score 0–10 each, review at the end).
- Concise comments for the hard parts of each feature (file, function, line), added on a branch off `develop`.
- Remaining tabs, each with a ~10-question quiz: Networking, AI, UI, Audio, Online backend. Then a final mixed mock.
- After the code changes: update "What I'd do differently" entries that become "Challenges & bugs" stories, and add profiling numbers to Optimisations.

## 1. Move match phase and timers into the Game State

- **System:** Gameplay Framework (also Networking)
- **Found:** 2026-10-20
- **Status:** Planned

**Now:** `CurrentPhase` lives in `AChrisGameMode` (server only). Each phase change and every countdown second is pushed to clients with `Client_` RPCs on `AChrisPlayerController`.

**Problem:** RPCs are one-off messages. A player who reconnects mid-round never receives the current phase or time. One RPC per second per player is also more network traffic than needed.

**Plan:** Replicate `CurrentPhase` and `PhaseEndServerTime` in `AChrisGameState`. Clients compute the remaining time locally using `GetServerWorldTimeSeconds()`, and react to phase changes in `OnRep_MatchPhase`.

**Benefit:** One update per phase instead of per second; late joiners and reconnects see the correct state; smooth timers.

## 2. Move lobby decisions from the Game State to the Lobby Game Mode

- **System:** Gameplay Framework
- **Found:** 2026-10-20
- **Status:** Planned

**Now:** `AChrisGameState` holds lobby rules (`StartMatch`, `AbortMatch`, the hero-selection timer, `AssignRandomCharactersToEmptySlots`), guarded with `HasAuthority()`. `ALobbyGameMode` only handles seamless travel and `PreLogin`.

**Problem:** The Game State exists on every client, so decision-making code has to protect itself from running there. It blurs "Game Mode decides, Game State shares".

**Also move (they contain decisions):** `RequestPlayerSelectionChange`, `SetCharacterSelected`, `SetCharacterDeselected`, `RequestPlayerLockIn`, `RequestPlayerReadyChange`.

**Plan:** Move the actions, validation and the timer to `ALobbyGameMode`. Keep the replicated selection data and read-only queries (`CanStartMatch`, `HasValidTeamsForMatch`, `IsSlotOccupied`) in the Game State, plus rule-free write helpers the Game Mode calls after validating. Client requests go Server RPC (Player State / Controller) -> `GetAuthGameMode<ALobbyGameMode>()` -> Game State.

**Benefit:** Clear ownership, no authority guards needed for lobby rules, and a thinner Game State.

## 3. Start spots are claimed twice per player

- **System:** Gameplay Framework
- **Found:** 2026-10-20
- **Status:** Planned (confirm with a UE_LOG in `FindNextStartSpotForTeam` first)

**Now:** `FindNextStartSpotForTeam` marks a Player Start as "Taken" each time it runs. It runs in `HandleSeamlessTravelPlayer` (or `SpawnPlayerController` for fresh joins) and again in `SpawnDefaultPawnFor`. The second call overwrites `PC->StartSpot`, so the first spot is wasted.

**Problem:** Each player uses two Player Starts. With bigger teams (e.g. 4v4), later players can get `nullptr` and spawn in the wrong place or fail to spawn. The team-ID + start-spot block is also copy-pasted in three functions.

**Plan:** Move "set team ID + claim start spot" into one helper. In `SpawnDefaultPawnFor`, reuse `NewPlayer->StartSpot` if it is already valid; only claim a new spot if not.

**Benefit:** One spot per player, no duplicated code, safe for larger teams.

## 4. Guard against spawning the menu widget twice

- **System:** Gameplay Framework
- **Found:** 2026-10-27
- **Status:** Planned (one line)

**Now:** `AMenuPlayerController::SpawnWidget` runs from `OnRep_PlayerState`, which fires every time the Player State reference changes, not just the first time.

**Problem:** If it fires again (e.g. a reconnect), a second menu widget is created on top of the first.

**Plan:** Return early at the top of `SpawnWidget` if `IsValid(MenuWidget)`.

**Benefit:** Duplicate menus become impossible, whatever order replication arrives in.

## 5. Report "loaded" only when background loading has finished

- **System:** Gameplay Framework (match loop)
- **Found:** 2026-10-28
- **Status:** Planned

**Now:** Each client sends `Server_ReportLoaded` one frame after `AChrisPlayerController::BeginPlay`. That proves the map has loaded and the controller has started, not that textures, hero meshes, grooms and shaders have finished streaming. The 15-second minimum hold covers the gap.

**Plan:** Send the report once async loading has finished (e.g. wait until `IsAsyncLoading()` is false), combined with the planned async preload of hero soft assets.

**Benefit:** "Loaded" means loaded; the minimum hold becomes purely a design choice (time to read the hint).

## 6. Make the fallback team predictable

- **System:** Gameplay Framework (teams)
- **Found:** 2026-10-29
- **Status:** Planned (confirm with a UE_LOG of the team first)

**Now:** `AChrisGameMode::GetTeamIDForPlayer` falls back to `static int PlayerCount; return PlayerCount++ % 2;` when no hero was picked (solo PIE, practice mode). The function runs twice per player, and the `static` counter never resets, so it carries over between PIE sessions and practice runs.

**Problem:** A solo player's team can differ from one session to the next, and the first call claims a start spot for the wrong team.

**Plan:** Return a fixed team for the no-lobby case (e.g. team 0), or derive it from the player's index in the current match; never from a counter that outlives the match.

**Benefit:** Solo and practice behave the same every time; one less source of "it worked last time" bugs.

## 7. Make StartMatch run once

- **System:** Gameplay Framework (lobby)
- **Found:** 2026-10-29
- **Status:** Planned (do together with improvement 2, when lobby rules move to `ALobbyGameMode`)

**Now:** `AChrisGameState::StartMatch` is called from two routes: the last `RequestPlayerLockIn`, and the hero-selection timer reaching zero (which force-locks everyone). Nothing records that the match has already started.

**Problem:** If the timer starts the match and a lock-in request already in flight arrives just after, `CanStartMatch()` is still true, so `StartMatch` runs again and calls `ServerTravel` a second time mid-travel.

**Plan:** Add a `bMatchStarting` flag set on the first call; return early on any later call, and ignore lock-in requests once it is set. Same pattern as `bLoadingHoldFinished`.

**Benefit:** Travel to the arena is triggered exactly once, whatever order requests arrive in.

## 8. Banner state as an enum, chosen by team

- **System:** Flag capture
- **Found:** 2026-11-03
- **Status:** Planned

**Now:** `AFlag::BannerState` is a replicated number: 0 hidden, 1 neutral, 2 team one, 3 team two. `PlayBannerSlam` decides which by comparing the colour it was given against `TeamOneBannerColor` / `TeamTwoBannerColor`.

**Problem:** Magic numbers are hard to read and easy to get wrong, and matching on colour breaks if a team's colour is changed in the Blueprint.

**Plan:** Replace the number with `enum class EBannerState : uint8 { Hidden, Neutral, TeamOne, TeamTwo }`. Pass the team (or `EFlagOwnership`) into the banner functions and look the colour up from it.

**Benefit:** Readable, compiler-checked states; colours can change freely; a step towards supporting more than two teams.

## Noted for later

- **Countdown input lock is client-side only:** `Client_OnCountdownStart` calls `DisableInput` on the client. The server should also refuse actions during the countdown. (Networking page)
- **RPC validation accepts everything:** every `_Validate` in `ALobbyPlayerController` returns `true`. Reject impossible values (e.g. slot ID beyond the max, null hero on select) so tampered clients are kicked; keep normal rule checks (slot occupied) in `_Implementation`. (Networking page)
- **Stale entries in `LoadedPlayers`:** if a player who already reported loaded leaves during the hold, their entry still counts in `LoadedPlayers.Num()`, so the hold could finish while someone else is still loading. Count only valid entries. (Match loop)
- **Two definitions of a kill:** the round tiebreak (`ReportKill`) counts hero kills on anything, minions included; the leaderboard (`AddHeroKill`) counts heroes killing heroes only. Confirm this is intended and document it. (Rounds & scoring)
- **No feedback when teams are uneven:** if everyone readies up with unequal teams, `CanStartHeroSelection` just returns false and nothing happens. Show a message such as "Teams must be even to start" to every player. (UI page)
- **Unused flag delegate:** `AFlag::OnTeamInfluenceUpdated` is broadcast (only when rates change) but nothing binds to it; the gauges and AI read the replicated values directly. Remove it: the gauges animate every frame anyway, so polling the replicated values is the right fit. (Flag capture)
- **Zone edge mismatch:** the server counts a hero as soon as their capsule overlaps the sphere, but `UFlagProgressWidget::FindLocalPlayerFlag` only shows the bar when the character's centre is inside the radius, so at the very edge you can be capturing with no bar. Add the capsule radius to the widget's check. (Flag capture)
- **Random heroes on a dedicated server may only pick from heroes someone chose:** `AssignRandomCharactersToEmptySlots` uses `GetLoadedCharacterDefinitions`, which only returns definitions already in memory. The server never runs the lobby widget, so it may only have the heroes players picked loaded (and none if nobody picked). Confirm with a UE_LOG of `AllDefinitions.Num()` on the packaged server; fix by calling `LoadCharacterDefinitions` on the server when the lobby starts. (Characters & hero data)
- **Unused hero-pick RPC:** `ALobbyPlayerController::Server_RequestCharacterSelected` is never called; the lobby uses `AChrisPlayerState::Server_SetSelectedCharacterDefinition`. Remove one so there is a single route, ideally through the controller like the other lobby requests. (Characters & hero data)
- **Two copies of the pick can drift:** `Server_SetSelectedCharacterDefinition` writes the Player State's own copy before the Game State checks lock-in, so a pick that arrives after a forced lock-in changes the Player State (which decides the spawn) but not the Game State (which the lobby shows). Let the Game State decide and have the Player State copy only from it. (Characters & hero data)
- **Redundant deselect before select:** `AChrisPlayerState::Server_SetSelectedCharacterDefinition` calls `SetCharacterDeselected` and then `SetCharacterSelected`, but selecting already overwrites the row, so the first call only fires an extra `OnPlayerSelectionUpdated`. It is the only caller of `SetCharacterDeselected`. Remove the call (keep the function only if a "clear pick" action is added). (Characters & hero data)
- **`EndRound` has no guard of its own:** it sets `RoundEnd` without checking the phase first, so it relies on every caller (the timer, `OnFlagCapturedCallback`) to protect it. Add `if (CurrentPhase != EMatchPhase::InRound) return;` at the top, like the other phase functions. (Match loop)
- **Ready-up lock is client-side only:** `ULobbyWidget::SlotSelected` refuses to switch slots while `bIsReady`, but `AChrisGameState::RequestPlayerSelectionChange` only checks authority and whether the slot is taken. A modified client could switch while readied up. Check the player's ready state on the server too. (Rounds, teams & scoring / Networking page)
- **Base stats fall back to the last table row:** `UChrisAbilitySystemComponent::InitializeBaseAttributes` reuses `BaseStats` inside the loop, so if no row matches the character's class, `BaseStats` is still the last row checked and that row's stats are applied. Set it back to `nullptr` when a row doesn't match (or keep the match in a separate variable), and log a warning. (GAS foundations)
- **Upgrade points don't match the design:** `ExperienceUpdated` gives one point per level gained (`NewLevel - CurrentLevel`), but the tutorial and design say reaching level N gives N points. With one per level, levels 1 to 10 give 9 points in total, which isn't enough to fully upgrade even one heavy ability (1 + 2 + 3 + 4 = 10). Fix: add every level number passed (e.g. loop from `CurrentLevel + 1` to `NewLevel` and add each). With the fix, levels 2 to 10 give 54 points, and all four heavy abilities (40 points) can be maxed by level 9. (Attributes, XP & levelling)
- **Two paths reset the swords:** `ServerResetToUnequipped` (replicated `ResetCount`) already resets every client, and `AChrisPlayerController::Client_OnReturnToArena` also calls `ResetToUnequipped` on the owning client. Harmless, but one job has two routes; keep the replicated one. (Weapon equip)
- **Skill tier order is only enforced in the widget:** `UShopWidget::UpdateSkillLockStates` greys out tier 2 until tier 1 is owned, but `UInventoryComponent::Server_Purchase` has no tree-order check, so a modified client could buy tier 3 first. Add the prerequisite to the item asset (or a tier index) and check it on the server. (Shop)
- **No reason on a failed purchase:** every failure plays one reject sound; `Client_PurchaseFailed` could carry a reason enum so the shop can show "not enough souls" or "shop closed". (Shop / UI)
- **Potion rules (design decided):** after ANY consumable is used (all five, including Elixir of Life and Nightflare), no consumable can be used for 10 seconds, and none while another potion's buff is still active. Today `UInventoryItem::IsOnCooldown` is per item and returns 0 for items without a granted ability, so neither rule exists. Plan: `GE_ConsumableCooldown` (10 s, grants `Cooldown.Consumable`) applied after every use; every potion's `ConsumedEffect` grants `Consumable.Active` while it lasts; `Server_ActivateItem` refuses if the hero has either tag; the HUD reads the cooldown effect's remaining time. Reason: stops players chaining different potions to become near-invincible. (Inventory)
- **A failed ability activation still consumes the item:** `Server_ActivateItem` calls `TryActivateGrantedAbility` and then `ConsumeItem` regardless of the result, so a Nightflare thrown while stunned is lost. Only consume when the ability activated (or when there is no ability). (Inventory)
- **The skill-tree layout is written out three times:** `UShopWidget::UpdateSkillLockStates`, `FindSkillIndices` and `RestoreShopState` each build the same `TArray<TArray<UItemWidget*>> Categories`. Build it once (a member filled in `NativeConstruct`) so adding or moving a skill only changes one place. (Skill trees)
- **`OnSkillPurchased` is bound twice:** `UShopWidget::NativeConstruct` calls `OnSkillPurchased.AddUObject(this, &UShopWidget::OnSkillPurchasedCallback)` on two identical lines, so every skill purchase runs the callback twice: two branch-fill animations on the same branch, two lock refreshes and two shimmers. Delete one line. (Skill trees)
- **Server tree-order check (design):** add `TObjectPtr<const UPA_ShopItem> RequiredItem` to `UPA_ShopItem` (tier 2 points at tier 1, set in the editor), and in `Server_Purchase` refuse when `RequiredItem` is set and not in `PurchasedItems`. The widget's `Categories` array can't be used because widgets don't exist on a dedicated server. (Skill trees)
- **Merge GA_Combo into Stab:** `UGA_Combo` hard-codes its buttons (`HandleComboCommitLeftSlashEvent` / `HandleComboCommitRightSlashEvent` plus `bStartsWithRightHand`), while `UStabAbility` does the same job from data (`ComboInputMap`, `ComboDamageMap`). Move the dual slash onto Stab Blueprints (one per starting hand) and delete GA_Combo. Remember GA_Combo's constructor adds the basic-attack ability tag and blocks other basic attacks; set those on the new Blueprints or the slash could overlap other attacks. (Melee combos)
- **GA_Combo doesn't clear `NextComboName` on activation:** `UStabAbility::ActivateAbility` sets `NextComboName = NAME_None`, but `UGA_Combo::ActivateAbility` doesn't, so a combo interrupted while the window was open could carry the old section name into the next swing. Add the reset (goes away anyway if GA_Combo is merged into Stab). (Melee combos)
- **Rename `RightStabMontage`:** `UStabAbility` now plays every kind of attack, so call it something like `AttackMontage`. Add a property redirect in `DefaultEngine.ini` (`+PropertyRedirects=(OldName="StabAbility.RightStabMontage",NewName="StabAbility.AttackMontage")`) so the montages already set in the Blueprints aren't wiped. (Melee combos)
- **Empty `Swipe` class:** `Swipe.cpp` / `Swipe.h` contain nothing. Delete them. (Melee combos)
- **Debug log in `HandleComboCommit`:** the `UE_LOG` at the top runs on every combo button press and repeats the map lookups. Remove it or put it behind a verbose log category. (Melee combos)
- **Editor check: server bone updates for hit detection:** `AN_SendTargetGroup` reads `GetSocketLocation` on the server, but a dedicated server renders nothing, so with the wrong setting it may not refresh bone positions and the sweep would use stale sword positions. Checked 2026-11-25: hero and skeleton Blueprints use **Always Tick Pose** (the `ACharacter` default). That ticks the animation, so notifies still fire, but it only refreshes bone positions when the mesh is rendered, and a dedicated server never renders. So the server's sockets are probably stale (the reference pose, moved along with the actor), and sweeps start from the wrong sword position.
  - **Test first:** in `AN_SendTargetGroup`, log `GetSocketLocation` on the server and on the attacking client for the same swing (or draw a debug sphere on each). If the server's position doesn't follow the swing, it's confirmed.
  - **Fix:** set the mesh to **Always Tick Pose and Refresh Bones** on the hero and skeleton Blueprints (or in the constructors). Other server-side socket users benefit too: Thrust's detection actor attached to `target_ThrustCneter`, and the projectile spawn socket.
  - **Cost and optimisation:** the server now computes bone positions every frame for every character. Fine for an arena this size; if profiling shows it, switch to refreshing bones only while an attack is playing, or use Animation Update Rate Optimisation.
  - If confirmed, it's a strong Challenges / Optimisations story for the site. (Melee hit detection / Networking)
- **One-frame sweeps can miss fast swings:** each `AN_SendTargetGroup` checks the blade's position on a single frame only, so an enemy the blade passed through between frames isn't counted. Upgrade: an anim notify state that sweeps every tick from last tick's socket positions to this tick's, keeping one hit list for the whole window. (Melee hit detection)
- **Light attacks do a wasted sweep:** `UStabAbility::HandleComboDamageEvent` calls `GetHitResultFromSweepLocationTargetData` (one extra sphere sweep per hit) before checking the mode, but only Mode A (smash/stun) uses the results; Mode B (light attacks) throws them away. Move the call inside the `bUseAoESweepResults` branch. (Melee / Optimisations)
- **To verify (area section): Mode A airborne check looks reversed:** the comment says "Skip airborne targets", and `StartCombo` skips targets that are falling, but Mode A in `HandleComboDamageEvent` does `if (TargetCharacter && !IsFalling()) continue;`, which skips grounded targets and only damages airborne ones. Design confirmed: smash and stun should ignore airborne players so they can be dodged by jumping, so if Mode A runs for any smash/stun hit, flip it to `if (TargetCharacter && TargetCharacter->GetCharacterMovement()->IsFalling()) continue;`. Test a smash combo's later hits on a grounded enemy. (Ranged & area)
- **Zero push still fires a launch (confirmed in the editor: the right stab's combo02 push is 0, 0, 0):** in `UStabAbility::HandleComboDamageEvent` (Mode A and Mode B), `PushTarget` is called on every hit even when the section's `PushVelocity` is zero, so the target's `UGAP_Launched` activates (commits, then `LaunchCharacter` with zero velocity) for nothing; if that ability has a cooldown, a real knockback straight after could be blocked. Add the same `IsNearlyZero()` check `StartCombo` uses. Check the `ComboDamageMap` push values on the light attacks. (Melee / Knockback)
- **Projectiles fly through walls:** `AProjectileActor`'s collision sphere ignores every channel except Pawn, so the `SetActorLocation` sweep never stops on geometry. Block `ECC_WorldStatic` (and `WorldDynamic` if needed), and on a blocking hit spawn the impact VFX and destroy the projectile with no damage. (Ranged & area)
- **Delete `UBlindBombExecution`:** Nightflare uses its `GrantedAbility` (`UGA_BlindBomb`), so the execution calculation is a leftover copy of the same overlap logic, with a hard-coded asset path. (Ranged & area)
- **Planned feature: blind affects AI too:** confirmed 2026-11-25 that `GE_Nightflare_Blind` (3 s, one stack, refreshes) has no components, so it grants no tag and is cues only (`GameplayCue.blinded`, `.sound.blinded`, `.vfx.blinded`). Give it a granted tag (e.g. `stats.blinded`), and have the skeletons' behaviour tree or perception drop their target while they have it, so Nightflare works against AI as well as players. (Ranged & area / AI)
- **Projectile lingers on clients after hitting:** clients run `NotifyActorBeginOverlap` too and play the impact VFX, but `Destroy()` does nothing on a client for a server-spawned replicated actor, so the projectile keeps flying until the server's destroy arrives. Call `SetActorHiddenInGame(true)` (and disable collision) locally on overlap so the hit looks instant. (Ranged & area)
- **Unused projectile code:** in `AProjectileActor`, the `HitResult` built in `NotifyActorBeginOverlap` is never used, `SendLocalGameplayCue` is never called, and `Target` is stored but never read. Remove them or use the cue for impact sparks. (Ranged & area)
- **`ATargetActor_Around::GetLifetimeReplicatedProps` doesn't call `Super`:** the actor's own replicated properties (owner, attachment, movement) aren't registered, and `TargetDetectionRadius` has an `OnRep` but is never registered either. It works today only because every machine configures its own sphere. Call `Super::GetLifetimeReplicatedProps` and register the radius, or delete the unused `OnRep`. (Ranged & area)
- **Thrust pushes differently from melee:** `UThrust::TargetReceived` calls `LaunchCharacter` directly, while melee sends `PushTarget` (the target's launched ability). Use one path so knockback rules (and any future hit reactions or stagger) apply to every attack. (Ranged & area / Knockback)
- **Mode A in `UStabAbility::HandleComboDamageEvent` is probably dead code:** smash and stun only send `ability.stab.right` (they can't be comboed), so they never reach `HandleComboDamageEvent`, and light attacks always take Mode B. Confirm in the smash/stun montages, then delete Mode A, `bUseAoESweepResults` and the radius lookup there. That also removes the reversed airborne check and the wasted sweep logged earlier. (Ranged & area)
- **Commented-out impact cue in `UStabAbility::StartCombo`:** the `ImpactCueTag` block is commented out, so the `ImpactCueTag` setting does nothing. Bring it back or delete both. (Ranged & area)
- **Rename `StabDamageEffect`:** `UStabAbility` runs light attacks, heavy attacks, smash and stun, so the name no longer fits. It's the damage effect for the first hit, so `InitialHitDamageEffect` pairs with the existing `InitialHitPushVelocity`. Add a property redirect in `DefaultEngine.ini`, same as the `RightStabMontage` rename, so the Blueprints keep their values. (Melee / Ranged & area)
- **Bug: reductions can't save you from a killing blow, but leave you alive-looking:** damage effects modify `Health` directly, so GAS applies the base damage first and `UChrisAbilitySystemComponent::HealthUpdated` fires straight away. If that takes Health to 0, the death effect and the dead event go out before `PostGameplayEffectExecute` runs the stage-2 reductions, which then heal some Health back onto a hero who is already dying. The damage credit is also wrong on overkill, because `HealthBeforeEffect` is worked out after the clamp. Fix with a meta attribute: add an unreplicated `IncomingDamage` attribute, point every damage effect at it instead of `Health`, and in `PostGameplayEffectExecute` read it, apply every bonus and reduction to that one number, then `SetHealth` once and clamp. Health changes once, so death is decided on the final value. (Damage pipeline / Death)
- **Armour doesn't reduce heavy damage:** `MMC_HeavyAttackBuffDamage` only returns `1 + HeavyAttackBuffDamage`, and the damage comes from the curve value in the effect's Coefficient, so smash, stun, thrust and shoot ignore the target's Armour. Capture the target's `Armour` in the heavy MMC and return `(1 + bonus) * (1 - Armour / (Armour + 100))`. (Damage pipeline)
- **Double Down isn't tied to combos:** its roll lives in `MMC_BaseAttackDamage`, so it applies to whichever effects use that MMC, and never to effects using `MMC_LightAttackBuffDamage`. The skill says "combos". Tag only the follow-up combo hit effects, the `ComboDamageMap` effects reached after the combo flash (not the first hit's `StabDamageEffect`), with e.g. `damage.type.combo`, and roll Double Down in `PostGameplayEffectExecute` when the effect has that tag, the same way Bonebreaker and Deadeye check theirs. (Damage pipeline)
- **Two near-identical damage MMCs (confirmed in the editor: first hits use the light MMC with a Coefficient, e.g. 1.2 on the right stab; follow-up combo hits use the base MMC, so Bladed Edge never reaches a combo hit):** `MMC_BaseAttackDamage` and `MMC_LightAttackBuffDamage` share the same captures and formula; base only adds the Double Down roll. Once Double Down moves to stage 2, delete the base MMC and point every light damage effect at the light MMC. Check first whether the skeletons' attack effects use the base MMC; if they do, point them at the light MMC too. (Damage pipeline)
- **Reminder: hero tooltip typo:** Christopher put a typo in one of the hero tooltips on purpose. Remind him to fix it during the improvements batch. (Characters & hero data)
- **Blood Serum boosts burn ticks:** step 2.5 in `UChrisAttributeSet::PostGameplayEffectExecute` (Consumable Damage Bonus) has no `!bIsDot` check, so a hero with Blood Serum active makes their Scorched burn ticks hit 20% harder. Add `&& !bIsDot` like Loaded Dice, Stealth Strike and Deadeye. (Damage pipeline)
- **Decide how stage-2 bonuses stack:** bonuses in `PostGameplayEffectExecute` multiply (each is a percentage of the damage including earlier bonuses), so they compound: Loaded Dice × Stealth Strike × Blood Serum × Deadeye = ×6.55 on a third shot. Reductions also multiply, which keeps them below 100%. **Decided: add the bonuses in one bucket.** Collect every stage-2 bonus into one `TotalBonus` (Loaded Dice +0.3, Stealth Strike +0.4, Blood Serum +0.2, Bonebreaker +0.5, Deadeye +2.0) and apply `Damage *= (1 + TotalBonus)` once; reductions keep multiplying so they never reach 100%. The MMC-stage bonuses (Bladed Edge, Juggernaut, Double Down) stay a separate bucket. Worst case drops from ×6.55 to ×3.9. Do it during the `IncomingDamage` rewrite. Still to consider after playtesting: Deadeye ×3 → ×2, and a per-hit cap (e.g. 40% of max Health) as a no-one-shot safety net. (Damage pipeline / balance)
- **Balance: buff the Gambler skills:** on average Double Down (20% chance of +30% on combo hits ≈ +6%) and Loaded Dice (every 4th hit, 30% chance of +30% ≈ +2%) fall well behind Bladed Edge's guaranteed +10%. Planned: Double Down to a 50% chance (≈ +15% on follow-up combo hits, about +10% across light hits), and Loaded Dice to a 60% chance with a +50% bonus on the 4th hit (≈ +7.5% per hit, on every hit type). Change the chance in Double Down's effect (`DoubleDownChance`) and the `0.3f` chance and `0.3f` bonus in the Loaded Dice block (both move into the additive bonus bucket). (Skill trees / balance)
- **Planned feature: Loaded Dice and Deadeye counters on the HUD:** `LoadedDiceHitCounter` and `DeadeyeHitCounter` already replicate, so the HUD only needs a small widget bound with `GetGameplayAttributeValueChangeDelegate` on the local ASC: 4 pips for Loaded Dice (3rd pip glows, flash on a proc), shown only when `LoadedDiceActive > 0`, and a 1/3 to 3/3 tracker for Deadeye. Lets players plan the 4th hit onto a smash or a third shot. Both counters could switch to `COND_OwnerOnly`, since only the owner needs them. (Skill trees / UI)
- **Dead allies can share kill rewards:** `UGAP_Dead::GetFriendlyAlliesNearKiller` keeps any friendly hero inside `AllyShareRadius`, with no check for the dead tag, so a teammate lying dead near the killer still takes a share of the souls and XP (and shrinks everyone else's). Skip allies with `GetDeadStatsTag()`. (Death & rewards)
- **`PushTarget` carries the velocity in `ImpactNormal`:** it builds a fake hit result and stores the push velocity in `ImpactNormal`, which `UGAP_Launched` reads back. It works, but the field means something else. A small custom target data struct (or the event's own payload) would say what it is. (Knockback)
- **Ragdoll is never switched on:** `AChrisCharacter::SetRagdollEnabled(true)` is never called (death uses the montage and the dissolve), so only the "off" half runs, on respawn. Delete the ragdoll path or use it. (Death)
- **To test: getting stunned mid-ability:** nothing cancels a running ability when the stun tag lands (`ActivationBlockedTags` only stops new ones starting). Abilities that play their montage through `PlayMontageAndWait` end when the stun montage interrupts it (if they share a slot), but `GA_Shoot` plays its aim montage with `PlayAnimMontage` and has no task waiting on it, and input is off while stunned, so letting go of aim during a stun may never arrive: the hero could come out of the stun still aiming. Test it; if so, cancel abilities in `StunTagUpdated` / `FallBackTagUpdated` on the server (excluding the passives), or give the stun effect a "cancel abilities with tags" setting. (Stun)
- **Thrust can be activated while stunned:** the Thrust Blueprint's Activation Blocked Tags list only `stats.attacking`; the Blueprint's list replaced the C++ default that adds `stats.stun`. The right stab Blueprint lists `stats.stun` explicitly. Input is off while stunned, so players can't press it, but add `stats.stun` to Thrust. The other heavy attacks already list it. (Ranged & area / Stun)
- **Thrust's attach socket name is misspelled in both places:** `target_ThrustCneter` on the Blueprint and the skeleton, so it works. Optional: rename both together. (Ranged & area)
- **Scorched's effects are named the wrong way round:** `GE_Scorched_Equipped` is the burn itself (Has Duration, −4 Health, `GameplayCue.vfx.burning`, stacks once per target and refreshes), while `GE_ScorchedActive` is the shop's infinite flag (`ScorchedActive` = 1). Rename the burn to something like `GE_Scorched_Burn`. Confirmed: Period 0.5 s, Duration 5 s, so 10 ticks of 4 = 40, or 44 if "Execute Periodic Effect On Application" is ticked (an extra tick the moment it lands). Check the total with a log or by watching Health. Ticks skip Armour but Bulwark and the other reductions reduce each one. Confirmed: its asset tags include `damage.type.dot`, so the bonus exclusions work (except Blood Serum, logged above). (Ranged & area / Damage pipeline)
- **Editor values found:** right stab move speed 100, sweep radius 35; Thrust detection radius 100 (C++ default 150), push speed 5000, cost and cooldown effects set; smash damage −85 at level 1 (`CT_Smash`), Thrust −50 (`CT_Thrust`); smash and Thrust damage effects apply fall-back effects; the right stab's first hit applies a 0.5 s stun (`GE_StabStun`); Bulwark = `DamageReduction` +0.1 (10% off every hit, any source); Fleetfoot = `MoveSpeed` Multiply (Additive) 1.05 (+5%); Iron Clad = `MaxHealth` +100 (Add Base), and `RescaleHealth` keeps the health percentage. All three Infinite. (Reference)
- **Fleetfoot may be too small to feel:** +5% move speed is hard for players to notice (most notice around 10%). Playtest and consider 1.08–1.10. (Balance)
- **Armour does nothing against skeletons:** the skeleton's combo damage effect (`GE_ComboDamage_Skeleton`) is a fixed −8 Scalable Float, with no MMC, so a hero's Armour (and the skeleton's own Attack Damage) never affect it. It also means no damage effect uses `MMC_BaseAttackDamage` except the light combo hits, so the MMC merge is safe. Decided: Armour should reduce every hit, not just heroes'. (Bulwark and the other reductions already apply to skeletons, since step 3 of `PostGameplayEffectExecute` has no source check.)
  - **Quick fix (small C++):** a tiny MMC, e.g. `MMC_ArmourOnly`, that captures only the target's Armour and returns `1 − Armour / (Armour + 100)`. In `GE_ComboDamage_Skeleton`, switch to Custom Calculation Class with Coefficient −8, so the final value is −8 × the armour multiplier. Works for any future fixed-damage source (traps, hazards) without giving skeletons an AttackDamage attribute.
  - **Proper fix (with the IncomingDamage rewrite):** apply Armour once, on the target's side, in `PostGameplayEffectExecute` for every incoming hit, and take it out of the MMCs. Then every damage source gets Armour automatically, which also fixes heavies ignoring Armour. Decide whether burn ticks skip it (they can check `damage.type.dot`).
  (Damage pipeline / AI)
- **Planned feature: reward landing a combo:** give the follow-up combo hits a short stun and a small push, so the attacker gets an opening. Editor only: add a stun effect under the combo damage effects' Additional Effects (like `GE_StabStun` on first hits) and set each `ComboDamageMap` entry's `PushVelocity`. Guard against stun-lock: start around 0.5–0.75 s rather than 1 s, and consider a short stun-immunity window after a stun ends, since teammates can chain stuns. Push values are local to the attacker (X forward, Y right, Z up) and are a launch velocity, so 30 barely moves anyone; try something like (400, 0, 100). Checked: `UGAP_Launched` is a plain C++ passive with no cooldown or cost, and it doesn't block on stun, so combo pushes will always go through. If chains get silly, adding a short cooldown to it is the one-place fix. (Melee / Balance)
- **Smash camera shake starts from the world origin:** in the smash impact anim notify Blueprint, `Play World Camera Shake`'s Epicenter pin isn't connected, so it's (0, 0, 0). Players are shaken by how close they are to the middle of the map, not to the smash. Fix: wire the `target_JumpSmashEnd` socket location (already used for the VFX) into Epicenter. Check the stun notify too. (Ranged & area / VFX)
- **Smash VFX scaling could live in Niagara:** the notify sets nine Niagara variables, each with its own multiplier (2.5, 100, 125, 75, 7, 5…). Optional: pass one `Scale` user parameter and do the multipliers inside the Niagara system, so the artist side owns the ratios and the Blueprint shrinks to one call. The 260 fallback radius is also hard-coded here; read it from the same base value as the curve. (VFX / Optimisation)
- **Editor values found (2):** `GE_StunRadius` is Instant, Override `StunSweepRadius` from `CT_SkillStun` → Radius (320 at level 1); the smash notify falls back to 260 if the attribute isn't found. (Reference)
- **Two death effects:** there's an Infinite death effect and a 10 s Has Duration one, both granting `stats.dead`. Respawn is driven by a timer (`DeathMontageFinished` → `RespawnDelay`, 8 s by default → `RespawnImmediately` removes the effect), so death must be Infinite. The 10 s one looks like a leftover from the course's design, where the effect's duration *was* the respawn timer. If it's still assigned anywhere, that character has two respawn triggers racing each other (the effect expiring, and the timer). Checked 2026-11-25: the **hero** data asset (`PA_GenericHeroAbilitySystem`) uses the 10 s `GE_Death`, and the skeleton one uses the Infinite one. So for heroes the two triggers really do race: the timer fires at death montage − 0.8 s + 8 s, the effect expires at 10 s, and whichever comes first respawns the hero. Deaths look fine because both paths end in the same `Respawn`. But `RespawnDelay` can only make respawns *shorter* than 10 s, never longer, and `CancelDeathTimers` can't stop the effect expiring. Fix: put the Infinite death effect on the hero data asset too, test, then delete the 10 s one if nothing else references it. **Done 2026-11-25:** heroes now use the Infinite one and deaths work; only the delete is left. (Death & respawn)
- **Editor values found (3):** stun effect `StunDuration` from `CT_SkillStun` (4 s at level 1), Grant Tags, no stacking (two stuns overlap rather than refresh); stun ability: Attack Move Speed 250, no push, `GE_VFX_stun` for the VFX, blocked by `stats.attacking` and `stats.stun`; fall back effects grant `stats.fallback`, fixed 3.5 s (smash) and 3 s (Thrust), not levelled; smash push (800, 0, 300). (Reference)
- **Killing a knocked-down hero gives no rewards (bug, found in code 2026-11-25):** `UChrisGameplayAbility`'s constructor blocks every ability on `stats.stun` **and** `stats.fallback`. `UGAP_Dead` removes only the stun tag (`ActivationBlockedTags.RemoveTag(GetStunStatsTag())`), and its Blueprint shows `stats.fallback` still blocking. So if a hero dies while knocked down by smash or Thrust, the reward ability can't activate: the killer gets no XP or souls, and `AddDeath` / `AddHeroKill` never run, so the scoreboard's K/D is wrong too. Being finished off while on the ground is a very common way to die. Test it, then fix in the constructor with `ActivationBlockedTags.Reset();` (the reward ability must always run, whatever state the victim was in, and this also covers future status tags like a blind tag), then check the Blueprint's Activation Blocked Tags is empty after compiling. In the same change, skip dead allies in `GetFriendlyAlliesNearKiller` (an `IsDead()` check) and use `AddUnique`. Decide whether a killer who's already dead (e.g. a burn finishing someone after the attacker died) still gets rewards; my suggestion is yes, since they earned it. Good Challenges story: "a reward ability inherited a block from its parent class". (Death & rewards)
- **Launch is blocked during fall back:** `UGAP_Launched` also only removes the stun tag, so a hero who's already knocked down can't be launched again. Probably good (no juggling a downed player), but make it a deliberate decision and note it. (Knockback)
- **Unused reward settings:** `ExperienceRewardPerExperience` (0.05) and `SoulRewardPerExperience` (20) on `UGAP_Dead` aren't read anywhere; they're from the course, where rewards scaled with the victim's experience. Delete them, or use them for a catch-up rule (killing a higher-level hero pays more). (Death & rewards)
- **Expected Player Count is 1 for real matches:** in the Game Mode Blueprint it's 1, and in C++ it's only set in `InitGame` for practice. `PostLogin` starts the match when the player count reaches it, and the Continue vote passes at it, so a real match starts as soon as the first player loads in and one vote continues. Christopher keeps it at 1 because solo PIE testing needs it. Plan: read it from the URL in `InitGame`, `ExpectedPlayerCount = UGameplayStatics::GetIntOption(Options, TEXT("Players"), ExpectedPlayerCount);`, keep the Blueprint default at the real match size (2 or more), and:
  - **Editor:** Editor Preferences → Level Editor → Play → Multiplayer Options → Server → Additional Server Game Options: `?Players=1` for solo tests (change to 2 for two-client tests). No editor code needed. Optional upgrade: under `#if WITH_EDITOR`, read `ULevelEditorPlaySettings::GetPlayNumberOfClients` so it matches the PIE client count automatically (needs `UnrealEd` as an editor-only module dependency).
  - **Shipped server:** whatever launches the dedicated server for a lobby passes `?Players=N` with the lobby's real player count, so 1v1 and 2v2 both work.
  (Gameplay framework / Online backend)
- **Editor values found (5):** hero death: `AM_ChrisDeath`, finish time shift −1.0 (C++ default −0.8), respawn delay 8. Blood Serum: 5 s, `ConsumableDamageBonus` Add (Base) 0.2 (+20%), one stack that refreshes, cues `sound.consumable.bloodserum` and `buff.bloodserum`. (Reference)
- **Editor values found (4):** `GAP_Dead_BP`: skeleton kill 100 XP / 5 souls, hero kill 300 XP / 30 souls, ally share radius 400, `GE_KillReward`. Game Mode: best of 3 (Rounds to Win 2), round 300 s, shop 60 s, countdown 10 s, round end wait 12 s, death cleanup delay 2 s; winner 50 souls, loser 100 (a deliberate catch-up rule?). (Reference)
- **Dying in the air:** `StartDeathSequence` plays the death montage and sets the movement mode to `MOVE_None` straight away, so a hero killed mid-jump freezes in the air and dies there. Fix: if `GetCharacterMovement()->IsFalling()`, skip `MOVE_None` and the montage for now (input is already off from `OnDead`), let them fall, and run the rest when they land. `StartDeathSequence` runs on every machine (from the dead tag), so listen for landing in a way simulated proxies also get: `MovementModeChangedDelegate` (previous mode Falling) rather than `Landed`, which may not fire on other players' copies. Add a safety timer (e.g. 2 s) that finishes the death anyway, for falls that never land. Alternative: switch to the unused ragdoll (`SetRagdollEnabled(true)`) when killed mid-air; simpler, but each machine simulates its own ragdoll, so bodies land in slightly different places. Test with two clients. Every machine already starts the death at a slightly different moment (the dead tag arrives with each player's ping), and positions come from the server, so everyone sees the body land in the same place; only the start time differs by a few frames, like today. The respawn timer runs on the server, so it starts from the server's landing. One knock-on: today `MOVE_None` also stops a dead body being launched; while a dead hero falls they could be pushed, so add `stats.dead` to `UGAP_Launched`'s blocked tags in the same change. (Death & respawn)
- **Shared potion cooldown:** potions don't have cooldowns of their own. Each potion's data asset grants the same generic ability, `GA_GrantAbility`, and `UInventoryItem::IsOnCooldown` asks the ASC for any active effect of that ability's cooldown class (`UChrisAbilitySystemStatics::GetCooldownRemainingFor`). One class, one cooldown effect, so drinking any potion puts every potion on cooldown. Confirmed: `GA_GrantAbility`'s cooldown is `GE_TestCooldown`, Has Duration 10 s, granting `ability.test.cooldown` (rename both). Christopher thought only Nightflare had a granted ability, so check the potion data assets (to-do 16c). (Inventory)
- **Potions are used up even if their ability fails:** `UInventoryComponent::Server_ActivateItem_Implementation` ignores `TryActivateGrantedAbility()`'s result and always calls `ConsumeItem`. If the ability is blocked (it inherits the stun and fall-back blocks), the potion's effect still applies and the stack goes down, but no cooldown starts. Players can't press keys while stunned today (input is off), so it's not reachable in normal play, but the server shouldn't rely on the client's input state. Fix: return early if the item has a granted ability and `TryActivateGrantedAbility()` returns false. (Inventory)
- **Rolls:** eight Blueprint children of `UStabAbility` (one per direction), each with its own montage. `AChrisPlayerCharacter::GetRollDirectionFromInput` turns the stick angle into one of eight input IDs on the client, and the input ID is what tells the server which direction was chosen. Fine as it is: each Blueprint is only a few settings, so there's no real performance cost. The costs are maintenance (a tag or cooldown change means editing eight assets) and a roll carrying melee fields it doesn't use (combo maps, sweep radius). Cleaner: one `GA_Roll` with a direction → montage map, with the direction sent in the activation event's data. Low priority. (Movement / Abilities)
- **Rolls don't dodge anything yet:** nothing in C++ reads `stats.rolling`, and the capsule keeps its full half height (92) during a roll; `Crouched Half Height` (40) is only used when crouching. So a roll repositions but doesn't avoid hits. Options: i-frames (an anim notify state on the roll montages adds a tag for part of the roll, and the hit code skips targets with it; the common action-game approach) or shrinking the capsule with `Crouch()`, which already replicates but could let melee sweeps and projectiles miss in odd ways. I'd pick i-frames for a short window. (Movement / Combat)
- **Clients can send any gameplay event, with any target data (security bug, found 2026-12-07):** `AChrisCharacter::Server_SendGameplayEventToSelf` takes a tag and a full `FGameplayEventData` from the client, `_Validate` returns `true`, and `_Implementation` passes both straight to `SendGameplayEventToActor`. Honest clients only send input tags with empty data, but a modified client could send the stab's damage event tag (the one `UStabAbility` waits for on the server) with target data listing every enemy on the map, and the server would damage them all, because `StartCombo` applies damage to whatever is in `EventData.TargetData`. It could also send `stats.dead` to itself. Fix: drop the `EventData` parameter (every caller passes an empty one), and in `_Validate` return `false` (which disconnects the client) unless the tag is one of the attack input tags. Rule: the server should only accept *intent* from a client ("I pressed attack"), never *results* ("I hit these players"). Great interview story. (Networking / Security)
- **Network cost can be measured without Steam:** run the dedicated server locally with `-trace=net -NetTrace=1` (and a client with the same), play a practice match against skeletons, then open the trace in Unreal Insights → Networking Insights to see bytes per actor, property and RPC. `stat net` in the console gives a live view. Use PIE's network emulation profiles (Average / Bad) for lag tests. Do this before writing the Optimisations section. (Networking / Testing)
- **Capture time dirties the match stats every tick:** the Flag calls `AChrisGameState::AddCaptureTime` every tick for each hero in an uncaptured zone, so `MatchStatsArray` changes every frame. It replicates at the Game State's next net update each time, and because of `REPNOTIFY_Always` every client re-runs `OnRep_MatchStatsArray` and broadcasts to the UI. Fix: add capture time to a server-only float and copy it into the replicated stats about once a second (or at round end). Measure before and after in Networking Insights; a good Optimisations entry. (Networking / Framework)
- **`Client_OnCountdownTick` doesn't need to be reliable, or to exist:** a reliable RPC every second for a number the client could count itself. `Client_OnCountdownStart(Seconds)` already tells the client the length, so count down locally; or, if the tick stays, make it `Unreliable` (a lost tick is corrected by the next). Keep phase changes (`Client_OnRoundStart`, `Client_OnRoundEnd`, banners) reliable. (Networking)
- **Owner-only attributes:** every attribute uses `COND_None`, so every client receives every hero's souls, upgrade points, XP, Loaded Dice / Deadeye counters, proc chances and consumable bonuses. That's wasted bandwidth and leaks private information to a modified client (e.g. when an enemy's Loaded Dice is about to proc). Use `COND_OwnerOnly` for anything only its owner's HUD shows; keep `COND_None` for what other players see or other machines compute with (Health, MaxHealth, Level if shown overhead, `SmashSweepRadius` / `StunSweepRadius` for the VFX scaling). Check every widget that reads another hero's attributes first. (Networking / GAS)
- **Reconnecting mid-round:** phase changes reach clients only as Client RPCs at the moment they happen, and `AcknowledgePossession` disables input until `Client_OnRoundStart`. A player who (re)joins mid-round would get no round timer and no input until the next round starts; the round itself still ends on time because the timer runs on the server. Fixed by entry #1 (phase and round end time replicated on the Game State; the client works out time left from `GetServerWorldTimeSeconds()` and enables input from the replicated phase). Check first how the online backend handles rejoining. (Networking / Framework)
- **PlayerState checked 100 times a second all match:** `AChrisPlayerState` sets `SetNetUpdateFrequency(100.f)` (Unreal's PlayerState default is 1), presumably so hero-select picks show instantly. That makes the server consider it for sending up to 100 times a second for the whole match, though `PlayerSelection` only changes during hero select. Better: leave the frequency low and call `ForceNetUpdate()` right after `PlayerSelection` changes. Small CPU saving per player; good to measure in Networking Insights. (Networking)
- **Inventory reaches clients only through Client RPCs:** the inventory has no replicated properties; `Client_ItemAdded`, `Client_ItemRemoved` and so on rebuild a client-side copy. A reconnecting player would see an empty inventory until something changes. If reconnecting is supported, replicate the items as an owner-only array (`COND_OwnerOnly`, ideally an `FFastArraySerializer` so only changed items are sent) and drive the UI from its callbacks. Not urgent while players can't rejoin mid-match. (Networking / Inventory)
- **GAS replication mode is the default (Full):** no `SetReplicationMode` call, so every gameplay effect on every character is replicated to every client. Epic's guidance: Mixed for player-controlled characters (effects only to the owner; tags and cues to everyone), Minimal for AI (no effects; tags and cues to everyone). Heroes → `Mixed`, skeletons → `Minimal`, set in each constructor. Mixed needs the ASC owner's owner to be the controller, which possession already does for an ASC on the pawn. Check widgets that read other heroes' active effects (e.g. buff icons on enemies) before switching; attributes still replicate through the attribute sets either way. Measure before and after in Networking Insights. (Networking / GAS)
- **Combo inputs could use GAS's own replicated input:** instead of a custom RPC per press, GAS has `UAbilityTask_WaitInputPress` (input presses replicate for active abilities through the ability system) and replicated generic events (`ServerSetReplicatedEvent` / `InvokeReplicatedEvent`). Either removes the custom `Server_SendGameplayEventToSelf` route entirely and keeps the press tied to the ability's prediction key. Consider when fixing the RPC hole. (Networking / GAS)
- **Low-health stop call outside the local check (tidy):** `DeathTagUpdated` calls `StopLowHealthLoop()` on every machine. It's harmless (it only stops a sound that only the local player's machine ever starts), but moving it inside the `IsLocallyControlledByPlayer()` block makes the intent clear. (Networking / Audio)
- **Skeleton death leaves a point light on the ground:** when a skeleton dies, the dissolve Niagara effect plays, but the skeleton's point light stays lit where the body is. Turn the light off (or fade its intensity to 0) about 1 second into the death, e.g. from the skeleton's death sequence with a timer, or drive it from the dissolve so they finish together. Remember the skeletons are pooled: switch the light back on when a skeleton is reused (`Activate`), or recycled skeletons will come back dark. Lights are cosmetic, so skip it on the dedicated server. (AI / VFX)

## UI: Practice arena doesn't pause

**Found:** 10 Dec 2026, UI page part 1.

**What happens:** opening the pause menu (`AChrisPlayerController::ToggleGameplayMenu`) shows `UGameplayMenu`, disables the character's input and switches to Game and UI input mode, but nothing calls `SetPause`. In the practice arena the skeletons keep attacking and the barracks keep spawning while the menu is open. That's correct for a live match (the world can't stop for one player), but the practice arena is single-player.

**Fix (planned):**
- In `ToggleGameplayMenu`, when `GameplayMenuWidget->IsPracticeArena()` is true, call `SetPause(true)` on open and `SetPause(false)` on close. Practice runs as a standalone world, so the local controller is allowed to pause it.
- Tick **Trigger when Paused** on the `ToggleGameplayMenuAction` Input Action, or the key that closes the menu won't fire while paused.
- `UGameplayMenu::FocusDefaultButton` uses `SetTimerForNextTick` on the world timer manager. World timers stop while the game is paused, so the default focus may never arrive. Pause after the focus is set, or focus without a world timer. The leave-practice confirmation (`OpenGeneralMenu` also defers its focus with a world timer) needs the same check.
- Test: open the menu in practice, check skeletons freeze, controller focus lands on Return to Arena, the leave confirmation still works, and closing resumes everything.

## UI: Slider Right only navigates at full volume

**Found:** 10 Dec 2026, UI page part 2.

**What happens:** in `UVolumeSliderWidget::NativeOnKeyDown`, Right raises the volume by `KeyStep` (0.05) and returns `Handled`, so it only passes on as navigation once the volume is already 100%. `USettingsWidget::WireVolumeSliderNavigation` sets Right on all three sliders to go to `Option_Low`, so a controller player on a slider below 100% can't reach the quality options with Right; they have to press Down from the SFX slider (also wired to `Option_Low`). Left at 0% is always swallowed, which is fine because Left has nowhere to go.

**The comment is out of date:** it says that without the early `Unhandled` "the quality options are unreachable", but the Down rule from `Row_SFX` was added later and is now the main route.

**Options:**
- Keep it, and rely on Down from SFX as the normal route.
- Or remove the Right rules from the sliders so Right only ever changes volume, which is more predictable: at 100% a jump to the quality options can surprise a player who is just holding Right.
- Update the comment either way.

## UI: Main menu binds in NativeConstruct

**Found:** 10 Dec 2026, UI page part 2 follow-up.

**What happens:** `UMainMenuWidget::NativeConstruct` binds the fade-animation events, the button clicks and `ChrisGameInstance->OnLoginCompleted`. That's safe today only because the main menu is added to the screen once per level and destroyed when the level changes. If it were ever removed and re-added (the way settings is), every binding would stack, exactly the bug `UMenuButtonWidget` avoids. The media players' `OnMediaOpened` bindings are fine: they're bound in `NativeConstruct` and removed in `NativeDestruct`, a matching pair.

**Fix (planned):** move the one-off bindings into a `NativeOnInitialized` override; keep `NativeConstruct` for per-show work (focus, playing the intro, starting music) and keep the media bind/unbind pair as it is.

## UI: Virtual keyboard allows longer names than the bar

**Found:** 11 Dec 2026, UI page part 4.

**What happens:** `UVirtualKeyboardWidget::MaxLength` is 20, but `USessionSearchBarWidget::MaxLength` is 12. A controller player can type 15 letters on the on-screen keyboard, press Done, and only then get "SESSION NAME CANNOT EXCEED 12 CHARACTERS". Reopening the keyboard keeps the 15 letters (`OpenKeyboard(SessionSearchBar->GetText())`), so they have to delete three with X.

**Fix (planned):** give `OpenKeyboard` a max-length parameter and pass `SessionSearchBar->GetMaxLength()`, or have the keyboard read it, so `HandleKeyClicked` stops at 12 and the player can never type a name that will be rejected. Keep the length check in `VirtualKeyboardCommitted` as a safety net.

## UI: Focus lost when the focused lobby closes

**Found:** 11 Dec 2026, UI page part 4.

**What happens:** `UMainMenuWidget::UpdateLobbyList` remembers the focused row's session ID, rebuilds the list and refocuses the row with the same ID. If that lobby has gone, `EntryToRefocus` stays null and nothing is refocused. The old row was destroyed by `ClearChildren`, so a controller player is left with nothing highlighted until they press something.

**Fix (planned):** remember the focused row's index as well as its ID. If the ID is gone, focus the row at the same index (clamped to the new list), or the first row, or Create Lobby if the list is now empty, still with `FocusEntry(false)` / `FocusButton()` so there's no sound.

**Test:** with two clients, focus a lobby with a controller, close that lobby from the other client, wait for the 8 s refresh and check something is still highlighted.

## UI: Profanity check blocks innocent names

**Found:** 11 Dec 2026, UI page part 4.

**What happens:** `UMainMenuWidget::ContainsProfanity` strips everything but letters, lowercases, then checks whether any blocked word appears **anywhere** inside the name. `DefaultGame.ini` has about 400 words, including short ones like `ass`, `tit`, `cum` and `cock`, so normal names are rejected: "Assassin" (one of my own hero names), "Classic", "Pass", "Grass", "Title", "Document", "Peacock". This is known as the Scunthorpe problem.

**Options:** match short words only as whole words (split on spaces before stripping), keep the stripped "contains" check only for longer words, add an allowlist of common words that contain blocked ones, or use the platform's text filter if EOS / Steam offers one for the release.

## UI: Code quality review

**Found:** 11 Dec 2026, while discussing advanced C++ and code quality.

- **Sticky-note flag repeated four times** – `UMenuButtonWidget::FocusButton`, `USessionSearchBarWidget::FocusBar`, `USessionEntryWidget::FocusEntry` and `UShopWidget::FocusDefaultItem` all do "flag on, focus, flag off" by hand. Unreal's `TGuardValue` does it with RAII: `TGuardValue<bool> Guard(bSuppressFocusSound, !bPlaySound);` sets the flag and puts it back automatically when the function ends, even on an early return, so the reset line can't be forgotten.
- **Create-once overlays repeated** – settings, leaderboard, pop-up, virtual keyboard and pause menu each write "if no instance, `CreateWidget`, bind, keep the pointer". A small template, `template <typename T> T* GetOrCreateWidget(TObjectPtr<T>& Instance, TSubclassOf<T> Class)`, would write that once.
- **`UMainMenuWidget` is about 1,200 lines** – it runs pages, the intro, login, ambience, the multiplayer page, the virtual keyboard, settings and the leaderboard. Moving the multiplayer page (create flow, list, join, keyboard, `WireMultiplayerPageNavigation`) into its own `UMultiplayerPageWidget` would make each class one job.
- **Magic numbers** – ZOrders 10, 20, 150, 160, 200, 210, 1000 and the AV tab index `2` are written inline. Named constants (e.g. `UI::ZOrder::Overlay`) or an enum for tabs would explain themselves and stop two places drifting apart.
- **Small leftovers** – `SessionNameContainer->SetVisibility(ESlateVisibility::Visible);` is written twice in a row in `CreateSessionButtonClicked`; the `IsSessionJoinable` filter in `UpdateLobbyList` is commented out (decide whether it's needed, then delete or restore it).
- **Copying the search results** – `UpdateLobbyList` copies the whole results array to sort it every 8 s. With a handful of lobbies that's fine; only worth changing (sort pointers, like `AssignRanks`) if the list ever gets large.

## UI: Leaderboard findings

**Found:** 11 Dec 2026, UI page part 5.

- **"You" highlight is half-built** – `ULeaderboardEntryWidget::InitializeEntry` takes `bIsLocalPlayer` and has a `LocalPlayerHighlight` image, but `ULeaderboardWidget::AppendPage` always passes `false`. The coordinator's `/Leaderboard` response only sends names, and names aren't unique and can change. Fix: add the `puid` to each entry in `GetLeaderboardEntries` (it's already the primary key in `leaderboard_db.py`), add `Puid` to `FLeaderboardEntry`, and pass `Entry.Puid == <my EOS product user ID>`. Optional extra: if you're outside the top 100 (`MAX_LEADERBOARD_ROWS`), have the server also return your own rank and pin it as a last row.
- **No final tie-breaker** – `FLeaderboardEntry::SortLeaderboard` compares wins, then win rate, then K/D. Two players equal on all three compare as equal, and `TArray::Sort` isn't stable, so they can swap places between opens. Add a last rule (name, or PUID) so the order is always the same; match it in the Python `SortKey`.
- **Empty first open** – `OpenLeaderboard` shows `AllEntries` straight away and refreshes when the HTTP answer arrives. The widget is created once per main menu, so the first open after the menu loads (including after every match) shows an empty board until the answer comes back. Either keep the last result in the game instance so it survives level changes, or show a small "LOADING" text while `AllEntries` is empty.
- **Ranking rules written twice** – the same wins → win rate → K/D order is in C++ (`SortLeaderboard`) and Python (`SortKey`). Keeping the client sort is a good safety net, but a rule change has to be made in both places; note it next to both.
- **Misleading comment** – `InitializeEntry` says "recycled rows never start glowing", but rows aren't recycled: `RebuildFromScratch` destroys them and `AppendPage` makes new ones.

## UI: Focus safety net

**Idea:** 11 Dec 2026, UI page part 5. Several bugs found this tab end the same way: focus is lost (the focused lobby closes, a late leaderboard answer, a rule pointing at a disabled button) and a controller player has nothing highlighted.

**Better than a 5-second timer:** a timer would move focus when the player hasn't pressed anything, possibly with a sound, and might fight a mouse player. Instead, react to the moment it matters: the player presses a controller key and **no widget takes it**.

- When nothing has focus, a key press isn't handled by any widget, so it falls through to the player controller. As far as I know, overriding `APlayerController::InputKey` (or binding a "menu navigate" Enhanced Input action) in `AMenuPlayerController` and `AChrisPlayerController` would see exactly those keys.
- If the key is a gamepad key (`FKey::IsGamepadKey()`) or an arrow key, and nothing has user focus (`FSlateApplication::Get().GetUserFocusedWidget(0)` is null or the game viewport), ask the screen on top for its default button and focus it silently. The press that "did nothing" now lands the highlight somewhere sensible.
- Each screen provides its default: a small virtual such as `GetDefaultFocusTarget()` on the main menu (current page's top button), settings, leaderboard (first row), pause menu and shop. CommonUI's activatable widgets work the same way with `GetDesiredFocusTarget`.
- Keep the specific fixes as well (lobby refocus fallback, leaderboard `IsInViewport` check): the safety net is a backstop, not a replacement.
- Test: force focus loss (e.g. close the focused lobby from another client), then press a direction on the controller and check the default button lights up.

## UI: Value gauges tick every frame

**Found:** 11 Dec 2026, UI page part 6.

**What happens:** `UValueGauge::NativeTick` runs every frame on every health and mana bar, on the HUD and over every character's head, and almost always returns on its first `if`. Each call is tiny, but UMG widget ticking has its own per-widget cost, and the number of bars grows with every hero and skeleton on screen.

**Measure first:** check the cost with Unreal Insights (`-trace=cpu`, look for Slate / UMG tick time) in a full match with all skeletons spawned. Only change it if it shows up.

**Fix (if worth it):** set the gauge's Tick Frequency to Never in the Widget Blueprint and drain the trail with a looping timer instead: start it in `SetValue` when damage is taken, clear it in the drain step once `DamageBarPercent` reaches `TargetPercent`. Then idle bars cost nothing.

## UI: Ability gauge findings

**Found:** 14 Dec 2026, UI page part 6.

- **The update timer is never stopped** – `UAbilityGauge::CooldownFinished` clears `CooldownTimerHandle` (the one-shot finish timer, which has already fired) but not `CooldownTimerUpdateHandle`. So after an ability's first cooldown, `UpdateCooldown` keeps running every 0.1 s for the rest of the match: `CachedCooldownTimeRemaining` goes negative and the sweep parameter becomes `1 - (negative / 0)`, which is infinity. The counter text is hidden, so nobody sees it, which is why it went unnoticed. Fix: also `ClearTimer(CooldownTimerUpdateHandle)` in `CooldownFinished` (or call `ResetCooldownVisual()`, which clears both).
- **Upgrade glow shows at max level** – in `UAbilityGauge::UpgradePointUpdated`, the max-level branch sets `UpgradePointAvailable` to 0, but the next line always sets it again from `HasUpgradePoint`, overwriting the 0. A maxed ability glows "upgrade me" whenever you have a point. Fix: `const bool bShowGlow = HasUpgradePoint && !(AbilitySpec && IsAbilityAtMaxLevel(*AbilitySpec));` and set the parameter once.
- **The countdown trusts its own copy** – `UpdateCooldown` subtracts 0.1 from `CachedCooldownTimeRemaining` instead of asking the ability system. If the real cooldown changes after it starts (the server rejects the cast and removes the predicted cooldown, or a cooldown-reduction effect lands), the icon keeps counting the old time. Option: listen for the cooldown tag being removed (`RegisterGameplayTagEvent` on the ability's cooldown tag) and finish early, or re-read the remaining time each update with `GetCooldownTimeRemainingAndDuration`.
- **Stats gauges can bind twice** – `UStatsGauge::NativeConstruct` binds to its `Attribute` (EditAnywhere) and `UGameplayWidget::NativeConstruct` then calls `BindToAttribute` on the same gauge. If the attribute is also set in the Designer, every change updates the text twice. Pick one: bind only in `BindToAttribute`.
- **Smaller notes** – `ConfigureWithWidgetData` loads each icon with `LoadSynchronous()` (a possible hitch when the HUD is built; fine for four icons); `UFlagCaptureGaugeWidget` finds its flag with `GetAllActorsOfClass` and reads it every tick, which is fine for a handful of flags but is polling rather than events.

## UI: Simpler cooldown display

**Idea:** 14 Dec 2026, UI page part 6 follow-up.

**Today:** `UAbilityGauge` listens to every ability commit, matches the instance's class CDO, asks for the remaining time, falls back to the configured duration when a client gets 0, then runs its own finish timer and a 0.1 s countdown of its own copy. `UInventoryItemWidget` has a near-copy of the same timer code for potions (which correctly clears both timers).

**Simpler, standard GAS approach: follow the cooldown tag.** Every cooldown effect grants a cooldown tag, and GAS itself decides "on cooldown" by checking for that tag. The UI can do the same:

- Each icon registers `RegisterGameplayTagEvent(<its ability's cooldown tag>, EGameplayTagEventType::NewOrRemoved)` once. No commit event, no CDO matching.
- Tag added → read the real remaining time and duration from the active effect, show the sweep and number.
- Tag removed → ready. No finish timer: the effect ending **is** the signal, so server rejections, round resets and cooldown reduction are all followed automatically.
- While on cooldown, a 0.1 s timer reads the remaining time from the ASC each update instead of subtracting from its own copy.
- The "client gets 0 at commit" problem disappears, because the widget only reacts once the cooldown effect actually exists on the client.
- Put it in one reusable `UCooldownDisplay` helper (or widget) used by both `UAbilityGauge` and `UInventoryItemWidget`; potions share one tag (the shared potion cooldown), so all potion slots update together.

**Test:** cast against the dedicated server with network emulation on (PktLag 150), check the icon starts immediately and ends exactly when the ability becomes usable; force a server rejection (e.g. get stunned as you press) and check the icon returns to ready; check round start.


## UI: Localisation

**Found:** 14 Dec 2026, UI page wrap-up.

**Today:** most UI text is `FText`, but some on-screen messages are made with `FText::FromString` (for example "CREATING LOBBY" in `UMainMenuWidget`) and the leaderboard builds its win rate and K/D text with `FString::Printf`. Text made that way can't be picked up by the localisation tools.

**Fix (only if the game is ever translated):** use `LOCTEXT` / `NSLOCTEXT` or a string table for fixed messages, and `FText::Format` / `FText::AsNumber` / `FText::AsPercent` for numbers, so they also follow each language's number format.

**Priority:** low. Not needed for the current release; worth knowing for interviews, because it shows why Unreal separates `FText` from `FString`.

## AI: Behaviour tree findings

**Found:** 14 Dec 2026, AI page editor check (BT_Skeleton screenshots).

- **Right branch can never run.** Sequence 11 has two Blackboard Based Conditions on the same key: `Target Is Set` (aborts Both) and `Target Is Not Set` (aborts Self). Both can never be true at once, so the branch always fails and the tree falls through to Move To SpreadPosition. It was probably meant to be `bShouldMoveToTarget Is Not Set` (hold the zone and attack). But `bShouldMoveToTarget` is only false when the target is *outside* the zone, so attacking from there would swing at nothing. Decide what it should do, or delete it. Test: hold a zone with a 4+ capture-rate advantage while a hero stands just outside, and watch with the AI debugger.
- **Flanking is half-built.** `GetFlankSlot`, `FlankDistance`, `MinFlankAngle` and the `FlankPosition` key exist, but nothing calls `GetFlankSlot`, nothing writes `FlankPosition`, and no Move To uses it. Either finish it (spread chasers around the target at different angles) or remove it.
- **`DodgeSpeed` (600) is never used.** Skeletons dodge at their normal walk speed. Use it (e.g. raise MaxWalkSpeed while `bMustDodge` is set) or remove it.
- **SpreadPosition goes stale while a target is set.** Inside the zone, the spread slot is only recalculated when there's no target, so a skeleton holding the zone with a target outside keeps walking to its last spread point. Probably fine, but worth knowing.
- **bShouldMoveToTarget decorator aborts Self only.** If it flips back to true while the skeleton is walking to its spread point, the chase doesn't start until that Move To finishes. Consider "Both" if this feels slow in testing.
- **Attack task logs a Warning on every attack.** `UBTTask_SendInputToAbilitySystem` prints `[AIAttack] Has WeaponsEquipped tag` each press; remove it or move it to Verbose.

**Decision (14 Dec 2026):** Christopher doesn't remember what branch 3 was for. Recommendation: delete it. Branch 2 already chases and attacks, and a skeleton holding the zone already stays on its spread point through branch 4. If "hold the zone but still hit anyone at its edge" is wanted later, build it properly: gates `Target` set + `bShouldMoveToTarget` not set + an "in attack range" check (a new `bTargetInAttackRange` key written by CheckCombatMode), then the attack task with no Move To.

**Dodge radius (confirmed deliberate):** the 300 acceptance radius was chosen so skeletons near the edge of a heavy attack escape, while ones right next to the hero don't make it out.

**Flanking (confirmed weak in playtests):** finish it. Each skeleton on the same target gets a slot from `GetFlankSlot`; slot 0 attacks from the front, others stand at `FlankDistance` around the target, `MinFlankAngle` apart, written to `FlankPosition`. In branch 2, move to `FlankPosition` instead of `Target`, then attack. Test with 4+ skeletons on one hero and watch them surround instead of queueing.

## Future features: skeleton archer and new maps

**Idea:** 14 Dec 2026. For after the website and applications.

- **Archer:** reuse `AProjectileActor` (already used by `UGA_Shoot`). Write a simple skeleton shoot ability (montage + spawn the projectile at a socket) rather than reusing `UGA_Shoot`, which is built around a player holding and releasing aim. Give it its own behaviour tree: keep a distance band, shoot when in range and in line of sight, back off when a hero gets close. The tree is set per AI controller (`BehaviourTree`), so make an archer controller Blueprint. `ASkeletonBarrack` only spawns one `SkeletonClass`, so it needs a second class (or a weighted list) and the pool needs to reuse by class. Needs an archer mesh and bow animations.
- **New maps:** easy in code as long as the map has the same three flags (`UpdateGoal` finds flags by ZoneID 1–3 and treats zone 1 as team 0's base). Each map needs its navmesh, barracks, player starts and flags placed. A map with a different number of flags would need `UpdateGoal` changed. The art and level design are the big time cost.

## AI: Three systems write Target

**Found:** 14 Dec 2026, AI page Part 1 prep.

**Today:** three different pieces of code write the `Target` key:
1. `AChrisAIController::TargetPerceptionUpdated`: the first enemy seen, if there's no target yet (and `TargetForgotten` picks `GetNextPerceivedActor()`, which is just index 0).
2. `AChrisAIController::CheckForLowHealthHeroes`: every 0.5 s, overrides with the closest hero under 25% health.
3. `UBTService_CheckCombatMode`: scores every enemy (distance, hero, on a flag, low health +300, level), rechecks every 2 s, and only switches if the new one scores 150+ more so targets don't flicker.

**Problem:** (2) bypasses (3)'s anti-flicker rule and double-counts low health, and (1) picks an arbitrary enemy that (3) then has to correct. Hard to reason about which one "wins".

**Fix:** let CheckCombatMode be the only writer. Raise its low-health bonus if low-health heroes should matter more, delete `CheckForLowHealthHeroes` and its timer, and have perception events only clear a dead or forgotten target.

**Test:** two heroes in sight, one dropped below 25%; watch the Target key in the AI debugger switch once and stay.

**Note:** Skeleton_BP overrides `MinTimeDeadBeforeReuse` to 4 (code default 5).

## AI: Target cap and dodge margin

**Ideas and findings:** 14 Dec 2026, AI page Part 1 review.

**Target cap (Christopher's idea):** keep choosing by score (not closest), but before locking on, count allies already targeting that hero (the loop in `UBTService_TacticalPosition::GetFlankSlot` already does this count). If 4 or more others are on it, try the next-best score, and so on. Count others, not self, so a skeleton already locked on doesn't drop off when it is the 4th. If every visible hero is full, either attack the best one anyway or go to the flag (decide in testing). Make the cap an `EditAnywhere` value. This is the "attack token" idea many action games use to stop everyone piling on one player.

**Dodge margin:** the dodge point is always `DangerRadius + 250 + 100` from the hero, and the Move To counts as arrived at 300 plus the skeleton's capsule radius. So a skeleton stops with its centre about `DangerRadius + 50 − capsule radius` from the hero, and its capsule edge about 20 units **inside** the danger radius (assuming a ~35 capsule and a sphere centred on the hero). The size of the stun radius doesn't change this; the margin is the same at 300 or 560. Fix options: lower the Acceptable Radius to ~200, raise `DodgeExtraDistance` to ~150, or untick ReachTestIncludesAgentRadius. Test: max-level stun (560) with skeletons at the buffer edge; check who takes the stun.

**Dodge point off the navmesh:** near the arena edge the dodge point can land outside the navmesh. If Move To can't reach it, branch 1 fails and the skeleton falls through to chasing. Test near walls; if it happens, project the point onto the navmesh in `CheckForAoEDanger` (`UNavigationSystemV1::ProjectPointToNavigation`) or pick a sideways escape.

**End-of-match deaths:** death is the death montage, then the dissolve, plus two sounds. There is no ragdoll: `SetRagdollEnabled(true)` is never called, only `SetRagdollEnabled(false)` on respawn, which reattaches the mesh. Decision: stagger each death by a random 0–1 s, keep the existing voice budgets (`SC_SkeletonDeath`, `SC_SkeletonScream`), and skip cosmetic work on the dedicated server. Tidy-up: delete the unused "enable" half of `SetRagdollEnabled` and rename what's left (e.g. `ResetMeshAfterDeath`), since it only resets the mesh. Measure with `stat unit` and Unreal Insights on the weakest test machine, before and after (a possible CV result).

## AI: Flanking that commits

**Why the first try was removed (Christopher, 14 Dec 2026):** skeletons kept swapping who flanked where. Cause: `GetFlankSlot` rebuilds the list of allies on the target every 0.3 s and uses the skeleton's position in that sorted list as its slot. Whenever any ally joins, dies or switches target, the list changes and everyone's slot number shifts, so they all move.

**Design:** claim a slot once and keep it.
1. Give each hero a small set of attack slots (matches the chaser cap, e.g. 4), each an angle around the hero in world space (0°, 90°, 180°, 270°), so they don't spin when the hero turns.
2. When a skeleton locks onto a target, it claims the **free slot closest to its own current angle** around the hero (shortest walk, no crossing paths) and stores the slot in its own blackboard (e.g. `FlankSlot`, -1 = none).
3. Every tick, only the **position** is recalculated (hero location + slot angle × `FlankDistance`), because the hero moves; the slot itself never changes.
4. The slot is released only when the skeleton's target changes, the target dies, or the skeleton dies.
5. Where to keep the claims: a small `UAttackSlotComponent` on heroes (one owner, easy to debug, no race between services) is cleaner than reading every ally's blackboard. The same component can enforce the 4-chaser cap.
6. Branch 2 moves to `FlankPosition`, then attacks.

**Test:** 6 skeletons on one hero, kill one mid-fight; the others should not move, and a newcomer should take the freed slot.

## AI: Minimum for distribution has no effect

**Found:** 14 Dec 2026, AI page Part 2 review.

`MinSkeletonsForDistribution` (4) is meant to stop the "no more than 80% at one flag" rule with small numbers. But the cap is `ceil(alive × 0.8)` and `CountAlliesAssignedTo` leaves the asking skeleton out, so with 1–4 alive the cap already equals the number alive (1, 2, 3, 4) and nobody is ever moved. Distribution only starts at 5 skeletons whatever the minimum says. Not a bug, just a setting that does nothing at 4 or below. Either remove it or explain it in a comment; if smaller groups should split earlier, lower the ratio instead.

## AI: Shared service timer

**Found:** 14 Dec 2026, writing up the services.

**Bug:** behaviour tree services are **not instanced** by default: Unreal creates one `UBTService_CheckCombatMode` object and every skeleton running `BT_Skeleton` shares it. `TargetReevalTimer` is a plain member variable, so every skeleton's tick adds its `DeltaSeconds` to the same timer, and whichever skeleton happens to push it past 2 s gets the re-check and resets it for everyone. Re-checks average out to about every 2 s per skeleton, but at random, and a reset in the "target lost" branch delays all the others.

**Fix:** store per-skeleton state in node memory. Add `struct FCheckCombatModeMemory { float TargetReevalTimer = 0.f; };`, override `GetInstanceMemorySize()` to return `sizeof(FCheckCombatModeMemory)`, and in `TickNode` use `FCheckCombatModeMemory* Mem = CastInstanceNodeMemory<FCheckCombatModeMemory>(NodeMemory);`. (The quick alternative, `bCreateNodeInstance = true` in the constructor, makes one service object per skeleton.) Shared caches (`AllFlags`, `Zone1Flag`…) are fine as they are: they're the same for every skeleton.

**Check the others:** `UBTService_UpdateGoal` and `UBTService_TacticalPosition` only share flag caches, which is fine.

**Related:** `CheckCombatMode` keeps a target only within a hard-coded 1000 units; make it an `EditAnywhere` value (or read the sight radius) so it can't drift from the perception settings.

**Interview point:** "services are shared between every AI running the tree, so per-AI state goes in node memory" is a classic Unreal AI gotcha.

## AI: Attack presses mid-combo

**Found:** 14 Dec 2026, preparing AI Part 3 (correction to what I said in Part 1).

**Today:** `UBTTask_SendInputToAbilitySystem` releases and presses `BasicAttack`, returns `Succeeded` straight away, the tree restarts and presses again a moment later. While `UGA_Combo` is playing, those presses do nothing: the combo has `BlockAbilitiesWithTag = basicattack`, so it can't start twice, and it advances to the next section only on the `BasicAttack1InputPressed` / `BasicAttackInputPressed` gameplay events, which `AChrisPlayerCharacter::HandleAbilityInput` sends for players only. Skeletons never send them, so the combo montage plays its sections through on its own (combo01 into combo02, per Christopher) and a new combo starts after it ends.

**Fix:** make the task latent: on `ExecuteTask`, press, bind to the ASC's `OnAbilityEnded` for the combo's spec, and return `InProgress`; call `FinishLatentTask(Succeeded)` when it ends (and handle `AbortTask`). The tree then waits for each swing instead of spamming presses, and the dodge gate (aborts Both) can still interrupt it. Optional: send the combo-advance gameplay events from the task if skeletons should chain combos by "pressing" like players.

**Check in the editor:** the skeleton's combo montage sections (Montage Sections panel), to confirm combo01 links to combo02.

## AI: Smarter attack task (design)

**Asked for:** 14 Dec 2026 (Christopher): stay InProgress through the combo, and only go from combo01 to combo02 if the same hero is still in range.

1. New task `UBTTask_ComboAttack` (or extend `UBTTask_SendInputToAbilitySystem`) with node memory: `struct FComboAttackMemory { TWeakObjectPtr<AActor> Target; FGameplayAbilitySpecHandle ComboHandle; };` and `GetInstanceMemorySize()`.
2. `ExecuteTask`: read `Target` from the blackboard, store it, release + press `BasicAttack`, find the combo's spec handle (`FindAbilitySpecFromInputID`), bind to the ASC's `OnAbilityEnded`, set `bNotifyTick = true`, return `InProgress`.
3. `TickTask`: if the stored target is valid, still the blackboard target, alive, and within `AttackRange` (an `EditAnywhere` float, capsule to capsule), send `BasicAttackInputPressed` / `BasicAttack1InputPressed` to the pawn with `SendGameplayEventToActor`, exactly as `AChrisPlayerCharacter::HandleAbilityInput` does. `UGA_Combo` already ignores the event outside its combo window (`NextComboName == NAME_None`) and checks the section, so sending it each tick is safe. Out of range or a new target: send nothing.
4. In the skeleton's combo montage, unlink combo01 → combo02 (Montage Sections panel) so the combo ends after one swing unless the event commits the second.
5. On the combo ending: `FinishLatentTask(OwnerComp, EBTNodeResult::Succeeded)` and unbind.
6. `AbortTask` (e.g. the dodge gate aborts Both): `CancelAbilityHandle(ComboHandle)`, unbind, return `Aborted`.
7. Test: a hero steps out of range after the first swing (no second swing); stays in range (both swings); a heavy attack starts mid-combo (the skeleton cancels and dodges).

## AI: Barrack findings

**Found:** 15 Dec 2026, AI page Part 4.

- **Practice idea (Christopher):** practice runs only the enemy barracks with `PracticeAIGroupSize`. Make it two values, e.g. `PracticeAllyGroupSize = 2` and `PracticeEnemyGroupSize = 4`, and run both barracks, so the arena is busier and the player has some allies.
- **Empty Tick:** `ASkeletonBarrack` sets `PrimaryActorTick.bCanEverTick = true` and its `Tick` only calls `Super`. Set it to false and delete `Tick`; spawning is timer-driven.
- **Wasted spawn spot:** in `SpawnNewGroup`, `GetNextSpawnSpot()` is called at the top of each loop, before checking whether a pooled skeleton is available. On the loop that finds none and `break`s, a spot has been used up for nothing, so the new skeletons start one spot further on. Fetch the spot after `GetNextAvailableSkeleton` succeeds.
- **Raw pointer in a timer lambda:** `SpawnNewSkeletons` captures `[NewSkeleton]` (raw) for `SetTimerForNextTick`, then calls `IsValid`. Use `TWeakObjectPtr<ASkeletonAI> WeakSkeleton = NewSkeleton;` and `if (!WeakSkeleton.IsValid()) return;`, the same as the controller's equip timer.
- **Health filled twice, possibly hiding a bug:** the lambda sets Health = MaxHealth one tick after spawning, but `GE_FullStatAI` is already an initial effect. Because `GE_FullStatAI` is index 0 and `GE_Init_Skeleton` index 1 in the data asset, FullStat may run before MaxHealth is set, and this lambda may be what makes health correct. Swap the order in the data asset, test that new skeletons spawn at full health without the lambda, then delete it.
- **Typo:** `SpawnIntervalTimerHnadle` → `SpawnIntervalTimerHandle`.
- **Round-start hitch to measure:** the pool is destroyed every round, so each round's first groups are all new spawns. Record the first seconds of a round with Unreal Insights; if spawning shows a hitch, pre-spawn a few hidden skeletons during the black screen.

## AI: Reused skeletons may lose their sword

**Found:** 15 Dec 2026, AI page Part 4 (needs a test before changing anything).

**Chain:** barrack → `ASkeletonAI::Activate` → `RespawnImmediately` removes the dead tag → `AChrisCharacter::DeathTagUpdated` (count 0) → `AChrisCharacter::Respawn` → `USwordEquipComponent::ResetToUnequipped` → `UpdateEquippedTag` **removes `WeaponsEquipped`**. `UGA_Combo` requires that tag, and the controller only adds it once, in `OnPossess` (the 0.5 s timer). So a skeleton reused from the pool may never be able to start its combo again.

**Test:** kill one skeleton early in a round, follow it (AI debugger or the gameplay debugger's tag list) until the barrack reuses it, and see whether it swings. Check its tags for `WeaponsEquipped`.

**Fix if confirmed:** the "start equipped" option on the sword component (already in the log) should also apply in `ResetToUnequipped`: for skeletons, reset to *equipped*. Or skip the reset for characters that aren't player-controlled.

**Related tidy-up:** `AChrisCharacter::DeathMontageFinished` starts the `RespawnDelay` timer for every character. Skeleton_BP sets it to about 9999 so the barrack always revives first. A pending timer costs almost nothing (the timer manager only checks the soonest one each frame, and `CancelDeathTimers` clears it on reuse), but a `bRespawnsOnTimer` flag that skeletons turn off would make the intent obvious and remove the magic number.

## AI: One-pass group filling

**Idea:** 15 Dec 2026 (Christopher asked why it isn't one loop).

Today `SpawnNewGroup` loops once per skeleton needed, and each pass calls `GetNextAvailableSkeleton`, which scans the whole pool again. Because a woken body still looks dead for a moment, it needs `ClaimedThisPass` to avoid picking the same body twice.

Simpler: **collect first, then act.**

```cpp
TArray<ASkeletonAI*> Ready;
for (ASkeletonAI* Skeleton : SkeletonPool)          // one pass over the pool
{
    if (Ready.Num() == SkeletonPerGroup) break;     // group already full
    if (Skeleton && Skeleton->IsReadyForReuse()) Ready.Add(Skeleton);
}
for (ASkeletonAI* Skeleton : Ready)                  // now wake them
{
    // spot = GetNextSpawnSpot(); SetActorTransform; Activate
}
SpawnNewSkeletons(SkeletonPerGroup - Ready.Num());   // the rest are new
```

Each body is in the pool once, so it can only be collected once: no claimed set needed, and no body is woken until all are chosen, so the dead-tag delay doesn't matter. It also scans the pool once instead of once per skeleton, and only takes a spawn spot for bodies that exist (fixes the wasted-spot finding). Test: same group sizes, no duplicates, no teleporting.


## Audio: music muffle lifts when anyone respawns (found 2026-12-17)

**Where:** `AChrisCharacter::DeathTagUpdated`, the `else` (respawn) branch.

**What:** when you die, your music is muffled with `SetMusicDeathEffect(true)`, inside `if (IsLocallyControlledByPlayer())`. The respawn branch calls `SetMusicDeathEffect(false)` **outside** that check. `DeathTagUpdated` runs on every machine for every character, because the dead tag replicates, so when **any** character loses its dead tag, every machine turns its muffle off. Skeletons count: a pooled skeleton being reused removes its dead tag (`Activate` → `RespawnImmediately`). Groups spawn every 6 s and the hero respawn delay is 8 s, so a dead player will usually hear the muffle lift before they respawn.

**Also:** the muffle is set in two places. `AChrisPlayerCharacter::OnDead`/`OnRespawn` already do it inside the local check. But `ForceResetFromDeath` (round end) makes `Respawn` return early before `OnRespawn`, so at round end only the ungated line turns it off. Deleting that line alone would leave the music muffled after a round-end reset.

**Fix:** in `DeathTagUpdated`, move `SetMusicDeathEffect(false)` into the existing `if (IsLocallyControlledByPlayer())` block in the `else` branch (next to `CancelDeathBanner`), which covers both normal respawn and round-end reset. Then delete the `SetMusicDeathEffect` calls from `AChrisPlayerCharacter::OnDead`/`OnRespawn`, so there's one place for on and one for off.

**Test first:** die near a barrack and listen. If the muffle lifts when a skeleton group spawns (or a teammate respawns) before your own respawn, this is the cause. Retest after the fix, including dying just before round end.

## Audio: Part 1 findings (2026-12-17)

- **`StopLoopingSound` doesn't destroy:** its comment says "FadeOut destroys it when it reaches silence", but every loop comes from `SpawnSound2D(…, bAutoDestroy false)`, so after the fade the component stops and stays alive until the map unloads. A few per match (arena music, wind, loading ambience), so harmless, but the comment is wrong. Fix: `Component->bAutoDestroy = true;` before `FadeOut`, so it destroys itself when the fade finishes. Check in engine source that the completed-playback path reads `bAutoDestroy` at that moment.
- **Vignette has no gap:** the heartbeat starts at 30% and stops at 35%, but the vignette turns off as soon as health is above 30%. Between 30% and 35% you can hear the heartbeat with no red edges. Optional: keep the vignette on while `LowHealthAudio` is playing, or give it the same 35% line.
- **Leftover warning logs:** `[LowHealth] START` in `HealthUpdated`, `[LowHealth] STOP` in `UChrisAbilitySystemComponent::EndPlay` (runs for every character, every map change), and `[AI Speed]` in `ASkeletonAI::TryScream` (every skeleton, every scream). Delete them, or move them to a `Verbose` log category.
- **`StopLowHealthLoop` from `DeathTagUpdated` on every machine:** already logged as a tidy-up (harmless).


## Audio: level-up sound and the 0 → 1 copy (2026-12-17)

**Now:** the server sets `Level` to 1 in `InitializeBaseAttributes`, but each client's copy of `UCHeroAttributeSet` starts at 0 (the default for `FGameplayAttributeData`). The first copy from the server is 0 → 1, so `OnRep_Level` needs `OldValue >= 1.f` to avoid a level-up chime on spawn.

**Change:** give `UCHeroAttributeSet` a constructor that calls `InitLevel(1.f)` (the `ATTRIBUTE_ACCESSORS` macro already makes `InitLevel`). Server and client copies then both start at 1, so the first copy is 1 → 1: `OnRep_Level` still fires (`REPNOTIFY_Always`) but `GetLevel() > OldValue` is false, so no chime. Keep the server's `SetNumericAttributeBase(Level, 1)`, which also covers the "first XP check counts 0 → 1" case its comment mentions. The `OldValue >= 1.f` check can stay as a safety net.

**Test:** join a match, with no chime on spawn. Gain a level, and the chime plays once, only for you. Check the HUD level gauge and the match stats still read 1 at the start.

## Planned feature: overhead level and leader (2026-12-17)

**What:** a level number on each hero's overhead health bar (`UOverheadStatsGauge`), shown in gold on the hero with the most experience in the match.

**Level number:**
- Add an optional `UTextBlock* LevelText` (`BindWidgetOptional`) to the overhead widget.
- In `ConfigureWithASC`, only if the component has a `UCHeroAttributeSet` (skeletons use the same gauge, but have no level): set the text from `Level`, and bind `GetGameplayAttributeValueChangeDelegate(Level)` to update it, the same way `ULevelGaugeWidget` does.
- `Level` already replicates to everyone (`COND_None`), so every client can show every hero's level with no new networking.
- The overhead bar is hidden for your own hero (`ConfigureOverheadStatusWidget`), so you see other players' levels; yours is on the HUD.

**Gold leader: the server decides, everyone reacts:**
- `AChrisGameState`: replicated `TObjectPtr<APlayerState> LeaderPlayer` with `OnRep_LeaderPlayer`, which broadcasts an `OnLeaderChanged` delegate.
- Server: at the top of `UChrisAbilitySystemComponent::ExperienceUpdated` (before the `IsAtMaxLevel` return), ask the game state to recheck. It loops over the players' pawns (like the match-stats snapshot does), finds the highest `Experience`, and sets `LeaderPlayer` if it changed. Also recheck when a player leaves.
- Each overhead gauge listens to `OnLeaderChanged` and sets its text gold if its character's player state is the leader, white otherwise. It also checks once when it's set up, for players who join late.
- Why not let each client work it out: they could (`Experience` replicates to everyone), but each gauge would need to hear about every other hero's change. One replicated value means every screen agrees, matching how the rest of the game works.

**Decide first:** ties (gold for everyone tied, nobody, or whoever got there first), and whether the leader also sees gold on their own HUD level.


## Audio: Part 3 findings (2026-12-17)

- **3D modes run on the dedicated server:** `UAnimNotify_ChrisSound::Notify` and `UChrisSoundCueNotify::OnExecute_Implementation` have no `NM_DedicatedServer` check, so `WorldAtLocation`/`WorldAttached` look up and "play" a sound on a server with no speakers. Harmless waste. Return early in the two world cases (not in `OwnerOnly2D`, which already returns there), matching `ASkeletonAI::OnDead`. Keep the montage-editor preview working: it isn't a dedicated server, so it's unaffected.
- **Optional: voices in 3D.** `PlayAtLocation` and `PlayAttached` take no override library, so a 3D grunt always comes from the global library, never the hero's voice. If other players should hear a hero's own grunt (for example a death grunt at the body), add an `OverrideLibrary` parameter to both (looked up first, like `Play2D`) and pass `Character->GetVoiceLibrary()` from the world modes.


## Audio: Part 4 findings (2026-12-17)

- **Menu and pre-match fade-outs are never heard:** `AMainMenuPlayerController::EndPlay` and `ALobbyPlayerController`'s stop call `StopLoopingSound(…, MusicFadeOutTime)` while the level is being torn down. The loop was spawned with `bPersistAcrossLevelTransition` false, so the component is destroyed with the old world, partway through the fade. Options:
  - **Fade, then travel (simplest):** when the player confirms (e.g. joins a lobby), call a `StopMenuMusic()` that fades over `MusicFadeOutTime`, and start the travel after the fade. It can run alongside a screen fade to black.
  - **Survive the travel:** spawn the menu track with `bPersistAcrossLevelTransition` true, held by the audio subsystem (it outlives every map), so the new level's controller can fade it out or crossfade into its own track.
- **Late joiners get no arena music (low priority):** the music starts from `Client_OnCountdownStart`, a one-off Client RPC, while the arena ambience is replicated state on the game state, so only the ambience reaches someone who connects mid-round. Only matters if mid-match joining or reconnecting is ever supported. To fix it properly the track would have to start partway through (seek to the time since the round started, from a replicated round start time), or the drop won't line up.


## Audio: volumes after travel (2026-12-18)

Commit 2acb29a ("Fixed menu sounds ignoring volume sliders") lists "Reapplied saved volumes after each map load", but at v0.9.0 `ApplyVolumeSettings` is only called from `UChrisAudioSubsystem::Initialize` and the slider handlers; that commit's only code change was whitespace. If the global bus mix values survive travel (likely, as they belong to the audio device, not the world), nothing is needed. **Test:** set Music to 20%, go menu → lobby → arena, and listen. If it resets, call `ApplyVolumeSettings` from `UChrisGameInstance::HandlePostLoadMap` (already bound to `PostLoadMapWithWorld`).


## Online backend findings (2026-12-20)

- **Unauthenticated lobby endpoints:** `POST /Session` and `POST /SessionCancel` accept any request. Anyone with the coordinator's address could start servers until the machine runs out of memory, or cancel another player's lobby by its GUID. Fix: send the player's EOS auth token (or a signed ticket) with the request and check it in Flask; add a per-IP rate limit (e.g. Flask-Limiter).
- **Secret over plain HTTP:** the coordinator listens on port 80 without TLS, so `X-Server-Secret` travels unencrypted if servers reach it by the public address. Fix: HTTPS (e.g. a reverse proxy with a certificate), or have server containers talk to the coordinator over a Docker network.
- **Port race:** `FindNextAvailablePort` reads `docker ps`, so two `/Session` calls a moment apart can both pick 7777 before either container is up; the second `docker run` then fails. Fix: also skip ports already stored in `activeSessions` (reserve before launch), and handle a failed `docker run` by replying with an error.
- **Session list lost on restart:** `activeSessions` lives in memory; restarting the coordinator forgets running servers (they keep running, unlisted). Fix: rebuild from `docker ps` at start-up, or persist the list in SQLite.
- **Joinable filter switched off:** `UMainMenuWidget` has the `IsSessionJoinable` filter commented out, but `FindGlobalSessions` still calls `FetchJoinableSessions` every 8 s. Either re-enable the filter or remove the fetch.
- **Flask development server in production:** `app.run(...)` is Flask's built-in dev server. Use gunicorn (or similar) in the coordinator image.
- **Stale launch script:** `launchScripts/launchTwoClients.bat` still passes `-DevAuthCred=Chris1/Chris2`, but the DevAuth login path was removed in 9f2ad9a. Update the script (or restore a dev-only login path for two-client tests).
- **Large class:** `UChrisGameInstance` (~950 lines) mixes login, sessions, server lifecycle, HTTP and leaderboard. Split into a login service, session service and coordinator client (e.g. game instance subsystems).
- **Leaderboard sort in Python:** `GetLeaderboard` reads every row then sorts; fine now, but at scale use SQL `ORDER BY` + `LIMIT 100` (with computed win rate and K/D columns).


## Ability upgrades (2026-12-22)

Found while recording: heavy abilities couldn't be upgraded in the match, which looked like a cooldown block. There is no cooldown check: `UChrisAbilitySystemComponent::Server_UpgradeAbilityWithID` charges `Level + 1` points (0→1 costs 1, 1→2 costs 2, …), so with one point only an unlearned ability can be bought.

- **Glow shows when you can't afford it:** `UAbilityGauge::UpgradePointUpdated` lights the upgrade glow whenever `UpgradePoint > 0`, so it promises an upgrade the server will refuse. Fix: compare against `Spec->Level + 1`, and re-check when the ability levels up.
- **Max-level glow is overwritten:** in the same function, the max-level branch sets the parameter to 0, then the next line sets it back to `HasUpgradePoint ? 1 : 0`, so a level-4 ability still glows. Fix: `return` after the max-level set (or fold it into one condition).
- **No feedback on a refused upgrade:** the server just returns. Consider a "not enough points" sound or a shake on the icon.


## Input comes back after dying at round end (2026-12-22)

**Evidence:** WorkingMatch.mp4, 4:25 – 4:50 (keep it as the "before" clip), and again in WorkingMatch2.mp4, 2:58 – 3:18.

**What's meant to happen:** if you're dead when the round ends, `AChrisGameMode::CleanUpDeadPlayers` force-respawns you where you fell (`ForceResetFromDeath`). That part is intended, and the clip doubles as the "end of match" shot.

**The bug:** after that respawn you can still move and attack behind the MATCH LOST / BLUE TEAM TRIUMPH banners. `EndRound` calls `Client_OnRoundEnd` (which runs `DisableInput`) straight away, and `CleanUpDeadPlayers` runs later, after `DeathCleanupDelay`. Removing the death tag triggers `AChrisCharacter::DeathTagUpdated` → `AChrisPlayerCharacter::OnRespawn`, which calls `SetInputEnabledFromPlayerController(true)`, so input comes back on after the round turned it off. A player who was alive at round end never hits this.

- **Fix:** keep the forced respawn, but only re-enable input in `OnRespawn` while the round is active (e.g. the controller's `bIsRoundActive`, or the match phase on the game state). Or call `DisableInput` again at the end of `CleanUpDeadPlayers`.
- **Skeletons gone at match end:** check whether `EndMatch` returns the skeletons to the pool on purpose. After a normal round end (1:49 in WorkingMatch) they stay standing.
- **Test:** die a moment before the last flag falls, and try to move after the banner.


## Upgrade points vs upgrade cost (2026-12-22)

Found while recording: Smash can't reach level 4 in a match.

- **What the code does:** `UChrisAbilitySystemComponent::ExperienceUpdated` adds `NewLevel - CurrentLevel` points, so **1 point per level**. Commit c0b5123 (16 Oct, "Fixed upgrades points…") changed the **cost** to the level being bought (1, 2, 3, 4) but didn't change how many points a level gives.
- **The maths:** one ability to level 4 costs 1 + 2 + 3 + 4 = **10 points**, so you'd need hero level 11. All four abilities maxed is 40 points. In the recordings a match ends around hero level 6–7 (5–6 points).
- **Options:**
  - **Points = the level reached** (the plan I remembered): level 2 gives 2, level 3 gives 3… By level 7 that's 2+3+4+5+6+7 = 27 points: enough to max two abilities and part of a third. In `ExperienceUpdated`, loop from `CurrentLevel + 1` to `NewLevel` and add each level number (a jump of two levels at once still pays both).
  - **2 points per level:** 12 points by level 7, enough for one maxed ability plus a bit.
  - **Back to a flat cost of 1:** simplest, but upgrades stop feeling like a choice.
- **Also check:** the same commit says "Upgrade glow checks the next level's cost", but `UAbilityGauge::UpgradePointUpdated` at v0.9.0 still tests `NewValue > 0` (see "Ability upgrades" above). Check whether the widget Blueprint overrides it, or whether that change was lost.


## EC2 match server is out of date (2026-12-22)

Found while recording two-client matches (TwoClientMatch / TwoClientMatch2). The coordinator on EC2 launches the `server` Docker image built from `ServerDeploy.zip` (dated **18 Sept**; the packaged server inside is from 16–17 Sept). Everything the server decides in an online match runs that old code, while the clients run current code.

- **Negative upgrade points (seen on Yuri, down to -2):** the cost check (`UpgradePoint < UpgradeCost`, "Blocked upgrades without enough points") arrived on 16 Oct in c0b5123. The September server still does `UpgradePoint - 1` with no check, so points go below zero. The current code is fine; the server is old.
- **Leaderboard never updates:** match result submission (`SubmitMatchResultsToLeaderboard`) arrived on 21 Sept in 6706873, after this build. That's why the leaderboard is empty.
- **Nightflare didn't blind Christos:** the blind code (`UBlindBombExecution`, `GA_BlindBomb`) hasn't changed since August, so the old build alone may not explain it. Things to check:
  - The execution hard-codes `BlindRadius = 240.f` (2.4 m) from the user's position. If the VFX looks bigger than that, players can stand "inside" the effect and still be missed. Match the radius to the VFX, or expose it.
  - Team check: `GetTeamAttitudeTowards` must return Hostile between the two heroes.
  - The match server's container is started with `--rm`, so its log disappears after the match. During a test, run `sudo docker logs -f <id> | grep BlindBomb` on EC2 to see `[BlindBomb] Blinded N enemies`.
  - Or test the same thing in PIE with 2 clients (current code), to rule out the old server.
- **Fix:** package a fresh Linux server, replace `ServerDeploy/server/server`, upload to EC2, rebuild the `server` image (`sudo docker build -t server ./server` in `~/ServerDeploy`). Also add `restart: unless-stopped` to the coordinator in `docker-compose.yaml` so it comes back after an instance restart, and install the Compose plugin (`docker compose` was missing).
