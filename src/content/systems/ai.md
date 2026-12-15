---
title: "AI"
summary: "Behaviour-tree enemies that pick goals, take tactical positions and fight using the same ability system as players."
order: 6
tags: ["Behaviour Trees", "BT Services", "BT Tasks", "GAS"]
glance:
  - "TODO: e.g. AI uses the same abilities as players by sending input to the ASC"
  - "TODO: e.g. Services update goals and combat mode each tick interval"
  - "TODO: e.g. Barracks spawn and manage skeleton waves"
keyFiles:
  - { path: "AI/ChrisAIController.cpp", note: "AI controller" }
  - { path: "AI/BTService_UpdateGoal.cpp", note: "Goal selection" }
  - { path: "AI/BTService_TacticalPosition.cpp", note: "Positioning" }
  - { path: "AI/BTTask_SendInputToAbilitySystem.cpp", note: "AI \u2192 abilities" }
  - { path: "AI/SkeletonBarrack.cpp", note: "Spawner" }
status: draft
---

## Features

### The brain: controller, sight & behaviour tree

<figure class="diagram">
  <a href="../../diagrams/ai-brain.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ai-brain.svg" alt="How a skeleton's brain works, in fourteen numbered steps. Setting up: 1, in OnPossess the AI controller copies the skeleton's team, because the eyes ask the controller who is an enemy; 2, ClearAndDisableAllSenses then EnableAllSenses wipes old memories and clears the Target; 3, RegisterGameplayTagEvent asks to be told when the dead, stun and fallback tags are added or removed; 4, BeginPlay calls RunBehaviorTree, which gives the skeleton its own copy of the BB_Skeleton blackboard and starts the tree. Seeing and forgetting, with sight 1000, lose sight 2000, a 5 second memory and 350 degree vision: 5, TargetPerceptionUpdated sets the first enemy seen as the target if there is none; 6, out of sight the sighting ages to 5 seconds, then TargetForgotten picks the first other enemy seen, or none; 7, ForgetActorIfDead sets a dead target's sighting age to the maximum so it is forgotten at once; 8, the CheckCombatMode service re-scores targets and only switches if one is 150 better, and CheckForLowHealthHeroes runs every half second. The tree, where the selector tries each branch left to right and then starts again: 9, dodge, gated by bMustDodge with aborts Both, moves to the dodge location with a 300 radius so the skeleton stops and waits at the edge of the danger; 10, chase and attack, gated by Target with aborts Both and bShouldMoveToTarget with aborts Self, moves to the target with a 100 radius then sends input to the ability system; 11, go to the zone has no gate and moves to the spread position worked out from the goal flag; 12, the attack task, the last step of branch 10, releases then presses the Basic Attack input, returns Succeeded so the tree restarts, and the next press moves the combo on. Pausing the brain: 13, when the dead, stun or fallback tag is added the brain stops, and when removed it starts again unless the body is dead or the round has ended; 14, at round end StopAIBehavior stops the brain, clears the half-second timer, cancels all abilities, stops movement and turns the senses off." /></a>
  <figcaption>The controller gives the skeleton eyes and a team, the behaviour tree decides what to do from the notes on its blackboard, and the brain is paused whenever the body can't act.</figcaption>
</figure>

#### What it does

Every skeleton is run by its own AI controller: a brain that lives only on the server. The brain sees enemies within 1000 units in almost every direction, keeps chasing them up to 2000 away, and remembers someone who disappears for 5 seconds. Every fraction of a second it decides one of three things: get out of a heavy attack, chase and hit its target, or go to its team's flag and take a spot there. When the skeleton dies, is stunned or knocked back, or the round ends, the brain is paused so the body stays still.

#### The short version

The controller is the **brain**, the skeleton is the **body**. The brain keeps a **notepad** (the blackboard). **Helpers** (services) keep writing notes on it: who to fight, whether to dodge, where to stand. The **behaviour tree** reads the notes and picks an action. It always tries the most urgent option first: dodge, then fight, then go to the flag.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Copy the team | [`OnPossess`](code:AChrisAIController::OnPossess) → `SetGenericTeamId(pawn's team)` | AI controller |
| 2 | Fresh eyes | [`ClearAndDisableAllSenses`](code:AChrisAIController::ClearAndDisableAllSenses) → [`EnableAllSenses`](code:AChrisAIController::EnableAllSenses) | AI controller |
| 3 | Watch the body | `RegisterGameplayTagEvent` for `stats.dead`, `stats.stun` and the fallback tag | AI controller → skeleton's ASC |
| 4 | Start the brain | [`BeginPlay`](code:AChrisAIController::BeginPlay) → `RunBehaviorTree(BT_Skeleton)` | AI controller |
| 5 | Enemy seen | [`TargetPerceptionUpdated`](code:AChrisAIController::TargetPerceptionUpdated): sensed and no target → [`SetCurrentTarget`](code:AChrisAIController::SetCurrentTarget) | AI controller |
| 6 | Out of sight | Sighting ages to 5 s → [`TargetForgotten`](code:AChrisAIController::TargetForgotten) → [`GetNextPerceivedActor`](code:AChrisAIController::GetNextPerceivedActor) | AI controller |
| 7 | Target died | [`ForgetActorIfDead`](code:AChrisAIController::ForgetActorIfDead) → `SetStimulusAge(max)` | AI controller |
| 8 | Target re-scored | [`UBTService_CheckCombatMode::TickNode`](code:UBTService_CheckCombatMode::TickNode) (see Services); [`CheckForLowHealthHeroes`](code:AChrisAIController::CheckForLowHealthHeroes) every 0.5 s | Service, controller |
| 9 | Dodge | Gate `bMustDodge` (aborts Both) → Move To `DodgeLocation`, acceptable radius 300 | Behaviour tree |
| 10 | Chase and attack | Gates `Target` (aborts Both) and `bShouldMoveToTarget` (aborts Self) → Move To `Target`, radius 100 → attack task | Behaviour tree |
| 11 | Go to the zone | No gate → Move To `SpreadPosition`, radius 100 | Behaviour tree |
| 12 | Press the button | [`ExecuteTask`](code:UBTTask_SendInputToAbilitySystem::ExecuteTask): `ReleaseInputID` → `PressInputID(BasicAttack)` → `Succeeded` | Attack task → skeleton's ASC |
| 13 | Pause and resume | [`PawnDeadTagUpdated`](code:AChrisAIController::PawnDeadTagUpdated), [`PawnStunTagUpdated`](code:AChrisAIController::PawnStunTagUpdated), [`PawnFallBackTagUpdated`](code:AChrisAIController::PawnFallBackTagUpdated) → `StopLogic` / `StartLogic` | AI controller |
| 14 | Round end | [`StopAIBehavior`](code:AChrisAIController::StopAIBehavior): `StopLogic`, clear the timer, `CancelAllAbilities`, `StopMovement`, `ClearAndDisableAllSenses` | Game mode → AI controller |

#### How it works

**A brain only the server has** – the AI controller doesn't replicate (`Replicates` is off in its Blueprint). Clients never need the brain; they only see the body, whose movement and animations replicate like any character's. All the thinking happens once, on the server.

**The team lives on the body, the eyes live on the brain** – the barrack gives each skeleton its team before it finishes spawning. But sight belongs to the controller, and it decides whether something is an enemy, a friend or neutral by asking the **controller's** team. So `OnPossess` copies the skeleton's team onto the controller. Without that, every skeleton would see everyone as neutral and ignore them, because sight is set to detect enemies only.

**Fresh eyes for a reused body** – skeletons are reused from a pool (see Spawning), so a body can come back with memories from its last life. `ClearAndDisableAllSenses` ages every memory past its limit, so they're all forgotten, turns the senses off and clears `Target`; `EnableAllSenses` turns them back on, now with the new team.

**What sight remembers** – each time the eyes notice something, they keep a small record called a **stimulus**: where it was, when, and whether it's being seen right now. The stimulus has an **age**: how many seconds since it was last seen.

- **Seen** – `TargetPerceptionUpdated` fires with "successfully sensed". If the skeleton has no target yet, this enemy becomes it.
- **Lost** – when a hero goes out of sight, the event fires again with "not sensed". The target is **not** dropped. The stimulus starts ageing, and only when it passes **Max Age (5 seconds)** is the hero forgotten and `TargetForgotten` called. A hero who breaks line of sight for a moment is still chased.
- **Dead** – a dead hero isn't worth 5 seconds of attention. `ForgetActorIfDead` sets that hero's stimulus age to the largest number a float can hold, so it's past Max Age instantly and forgotten now. Otherwise skeletons would stand over a corpse for 5 seconds.
- **Next** – after forgetting, `GetNextPerceivedActor` takes the first enemy in the list of everyone currently seen. That's not the closest or most dangerous one, just the first; the combat service corrects it on its next tick (see Services). If nobody is in sight, `Target` is cleared and the tree sends the skeleton to its flag.

**Sight settings** – sight radius 1000, lose-sight radius 2000, Max Age 5 s, 350° vision:

- **Lose sight further than you see** – a skeleton spots you at 1000 but its eyes only let go at 2000, so you can't shake it off by stepping just out of range. Past 1000, the combat service re-scores everyone it can see (see Services): a better target nearby can take over, but if you're still the best, or the only one, the chase goes on. Skeletons run faster than heroes, so the real way to deal with one is to fight it.
- **350°** – the arena is open, so skeletons notice you behind them almost straight away. It makes them feel aware rather than easy to sneak past.

**The blackboard** – `RunBehaviorTree` reads which blackboard the tree uses (`BB_Skeleton`, shown on the tree's root), gives this skeleton its **own copy** of that notepad, and starts the tree. Every skeleton has its own notes, so one skeleton's target never affects another's. **Services write** the notes; the tree's **gates read** them.

| Key | Written by | Read by |
|---|---|---|
| `Goal` | UpdateGoal | TacticalPosition |
| `Target` | Controller, CheckCombatMode | Branch 10's gate and Move To |
| `bMustDodge`, `DodgeLocation` | CheckCombatMode | Branch 9 |
| `bShouldMoveToTarget` | CheckCombatMode | Branch 10's second gate |
| `SpreadPosition` | TacticalPosition | Branch 11 |
| `bLockedToMidZone` | UpdateGoal, controller (reset on respawn) | UpdateGoal |

**The tree** – the root has one **Selector** with the three services on it. A Selector tries its children from left to right and runs the **first one whose gates let it in**. When that branch finishes, the tree starts again from the top, so the skeleton is constantly re-deciding. Left means more urgent:

1. **Dodge** – a single Move To behind a `bMustDodge` gate.
2. **Chase and attack** – a **Sequence** (do these steps in order, stop if one fails): Move To the target, then the attack task.
3. **Go to the zone** – a Move To with no gate. When nothing more urgent applies, this always runs.

**Gates and "aborts"** – each blue gate (a Blackboard Based Condition) checks one note, and re-checks it whenever that note changes (*Notify Observer: On Value Change*). Its **Observer aborts** setting says what happens when the answer changes **while something else is running**:

| Setting | When my gate **closes** while I'm running | When my gate **opens** while a branch to my right is running |
|---|---|---|
| **Self** | Stop me | Nothing: I wait for my turn |
| **Both** | Stop me | Interrupt that branch and run me now |

- **Dodge uses Both** – the moment a hero starts a heavy attack nearby, the skeleton drops whatever it's doing, chasing, swinging or walking, and gets out.
- **"Target is set" uses Both** – a skeleton walking to the flag stops and turns to fight the moment it has a target.
- **"Should move to target" uses Self** – when a skeleton holding a zone is told not to chase (see Services), it stops chasing straight away and goes back to its spot.

**The dodge stops at the edge, on purpose** – the dodge point is 100 units past the edge of the danger zone (the attack's radius plus a 250 buffer). The Move To counts as "arrived" within **300**, so the skeleton stops about 200 short of it: just outside the attack's radius, where it waits until the attack ends. That makes dodging fair: a skeleton that was already at the edge escapes; one standing right next to the hero doesn't have time to get out.

**Attacking by pressing a button** – the attack task doesn't start an ability by its class. It does what a player's controller does: `ReleaseInputID` then `PressInputID(BasicAttack)`.

- **The tree doesn't need to know which ability it is** – when the skeleton is given its abilities, each one is stored with an input ID (`GiveAbility` puts it in the ability's spec), and "Basic Attack" is mapped to the skeleton's combo. Pressing that input ID starts whatever ability has it. A different enemy could map the same input to a different attack and use the same tree.
- **Release, then press** – a real button goes down and comes up. Releasing first makes every press a clean tap, instead of the ability system thinking the button has been held down since the first swing.
- **The task succeeds immediately** – it doesn't wait for the swing. The Sequence ends, the tree restarts, the Move To succeeds at once if the hero is still within 100, and the task presses again. If the hero has stepped away, the skeleton follows first.
- **Presses mid-combo do nothing** – the combo blocks itself from starting a second time while it's playing (it blocks its own basic-attack tag). A hero's combo moves on to its next swing when the player presses again, but that comes from gameplay events the **player's** input code sends alongside the press, and a skeleton never sends them. The skeleton's combo montage plays its two swings through on its own; once it ends, the next press starts a new combo. Those extra presses are harmless but wasted, so a task that waits for the combo to end is on my list.

**Pausing the brain** – when the body is dead, stunned or knocked back, it must stay still. The controller listens for those three tags on the skeleton's ability system component: tag added → `StopLogic`; tag removed → `StartLogic`. Two checks stop the brain waking up when it shouldn't:

- **`bIsPawnDead`** – a stun can wear off **after** the skeleton has died. Without this check, that would restart the brain of a corpse. Only the dead tag decides when a dead skeleton's brain comes back.
- **`bBehaviorStoppedForRound`** – a stun used just before the round ends would wear off during the round-end screen and restart the brain, and skeletons would start attacking again after the round was over. This flag is set when the round stops the AI, and every "start again" checks it.

**Stopping everything at round end** – stopping the tree isn't enough on its own, so `StopAIBehavior` does four more things:

- **Clears the 0.5 s low-health timer**, so nothing keeps rewriting `Target` while the brain is off.
- **Cancels all abilities** – stopping the tree doesn't stop an ability that's already running, so a combo swing started just before the round ended would carry on.
- **Stops movement**, so the skeleton stops dead with no leftover speed.
- **Turns the senses off** – with the brain stopped, the eyes would still run and keep writing `Target` from their events.

**Something to tidy: one branch that never runs** – `BT_Skeleton` has a fourth branch, between "chase and attack" and "go to the zone", whose two gates ask for "Target is set" **and** "Target is not set". Both can never be true at once, so it always fails and nothing depends on it. It's left over from an earlier version of the tree, and it's on my list to delete. In its place I'm planning a branch that lets skeletons holding a zone still attack an enemy standing at its edge.

**Something to tidy: three things pick the target** – the controller's sight events, a 0.5 s low-health check and the combat service's scoring all write `Target`. The scoring only switches when a new enemy scores 150 more, so skeletons don't flicker between two heroes, but the low-health check ignores that rule. I'm making the scoring the only writer and adding a limit of four skeletons per hero (see What I'd do differently).

**Links to other sections**

- **Services** (below) – how every note the tree reads is written.
- **AI using GAS** (below) – the combo the button press starts, and how skeletons spot heavy attacks.
- **Spawning** (below) – why a reused body needs fresh eyes.
- **[Gameplay framework](../gameplay-framework/)** – the match loop that stops the AI at round end.
- **[Networking](../networking-and-replication/)** – why the brain only exists on the server.

#### Why I designed it this way

- **Decisions in C++ services, the tree kept small** – the tree only says what to do in what order; the "why" lives in services I can debug and tune. Three branches are easy to read at a glance.
- **Priority from left to right, with aborts** – dodging must interrupt everything, and spotting an enemy must interrupt a walk. "Aborts Both" does that without any extra code.
- **Press the input like a player** – skeletons use the same ability system and the same combo ability as heroes, so a fix to the combo fixes both, and the tree works for any enemy whatever its attack is.
- **Remember for 5 seconds, forget the dead at once** – skeletons stay committed to a chase, but never waste time on a corpse.
- **Pause the brain, don't fight the body** – stopping the tree while dead, stunned or knocked back means the abilities that play those reactions never have to compete with Move To.

### Services: goals, combat mode, tactical position

<figure class="diagram">
  <a href="../../diagrams/ai-services.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ai-services.svg" alt="The three behaviour tree services in eleven numbered steps. Update Goal, every 0.4 to 0.6 seconds, decides which flag: 1, CacheFlags finds the three flags once with an actor iterator, team 0's base being zone 1 and team 1's zone 3; 2, if two flags are captured the skeleton goes to the last one, and if one is captured it prefers mid, otherwise the base that needs it most; 3, with none captured it defends its base if the enemy has 50 percent or more there, goes to mid if locked to it, locks to mid if the enemy has 50 percent or more there, and otherwise goes to its own base; 4, if the chosen flag already has the ceiling of 80 percent of living skeletons going to it, counted by CountAlliesAssignedTo, GetSecondaryGoal picks another, and the result is written to Goal. Check Combat Mode, every 0.25 to 0.35 seconds: 5, CheckForAoEDanger looks for a seen enemy with a heavy-attack ability running, the danger zone being the larger of the smash and stun radius plus 250; 6, the escape point is away from that enemy at the danger zone plus 100, written to bMustDodge and DodgeLocation; 7, inside a zone with a capture-rate lead of 4 or more and the target outside, bShouldMoveToTarget is set false; 8, ScoreTarget gives up to 500 for distance, 200 for a hero, 400 for standing on a flag, 300 for low health and 80 per level, re-checking every 2 seconds and switching only if 150 better, written to Target. Tactical Position, every 0.25 to 0.35 seconds: 9, inside the zone with no target, GetSpreadSlot sorts allies in the zone by unique ID, uses the skeleton's place as its slot and stands on a ring at 0.6 times the zone radius; 10, outside the zone, GetConsistentOffset uses a random stream seeded with the unique ID to give the same angle and a 75 to 250 distance every tick; 11, the spot is written to SpreadPosition, which branch 11 of the tree walks to. The server ticks each skeleton one after another, so skeletons read teammates' goals from their last decisions; sticky decisions stop flicker; and random deviation spreads the work across frames." /></a>
  <figcaption>Three services keep the skeleton's notes up to date: which flag, whether to dodge, stay or chase, who to fight, and exactly where to stand.</figcaption>
</figure>

#### What it does

Skeletons don't just run at the nearest player. They defend their base when it's under threat, commit to the middle flag when the enemy is taking it, and split up so no flag gets everyone. In a fight they back away from heavy attacks, refuse to be pulled off a flag they're winning, and go after whoever matters most, preferring heroes who are capturing a flag or nearly dead. Once at a flag they spread out around it, and on the way there each one takes its own route.

#### The short version

Three helpers write the notes the tree reads. **Update Goal** picks the flag. **Check Combat Mode** decides whether to dodge, whether to stay on the flag, and who to fight. **Tactical Position** turns the flag into an exact spot to stand. Each runs on a timer, a few times a second, with a little randomness so 40 skeletons don't all think in the same frame.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Writes |
|---|---|---|---|
| 1 | Find the flags once | [`CacheFlags`](code:UBTService_UpdateGoal::CacheFlags): `TActorIterator<AFlag>`, `switch` on zone ID; [`GetMyBaseFlag`](code:UBTService_UpdateGoal::GetMyBaseFlag) | – |
| 2 | Some flags captured | [`TickNode`](code:UBTService_UpdateGoal::TickNode): 2 captured → the last one; 1 captured → mid first, otherwise the base that needs it most | – |
| 3 | None captured | [`GetEnemyProgress`](code:UBTService_UpdateGoal::GetEnemyProgress) on my base and mid, compared with `TerritoryThreshold` (50) | `bLockedToMidZone` |
| 4 | Spread the team | `CeilToInt(alive × 0.8)` → [`CountAlliesAssignedTo`](code:UBTService_UpdateGoal::CountAlliesAssignedTo) → full? [`GetSecondaryGoal`](code:UBTService_UpdateGoal::GetSecondaryGoal) | `Goal` |
| 5 | Heavy attack nearby? | [`CheckForAoEDanger`](code:UBTService_CheckCombatMode::CheckForAoEDanger): running ability with a heavy-attack tag; zone = `Max(SmashRadius, StunRadius) + 250` | – |
| 6 | Where to escape | Away from the enemy × (zone + 100) | `bMustDodge`, `DodgeLocation` |
| 7 | Hold the zone? | [`TickNode`](code:UBTService_CheckCombatMode::TickNode): in a zone, lead ≥ 4, target outside → false | `bShouldMoveToTarget` |
| 8 | Who to fight | [`ScoreTarget`](code:UBTService_CheckCombatMode::ScoreTarget) for every enemy seen; every 2 s, switch only if 150 better; `SetFocus` | `Target` |
| 9 | Inside the zone, no target | [`GetSpreadSlot`](code:UBTService_TacticalPosition::GetSpreadSlot): sort by unique ID → slot → angle → ring at 0.6 × radius | – |
| 10 | Outside the zone | [`GetConsistentOffset`](code:UBTService_TacticalPosition::GetConsistentOffset): `FRandomStream(GetUniqueID())` → angle, 75–250 away | – |
| 11 | Write the spot | [`TickNode`](code:UBTService_TacticalPosition::TickNode) → `SetValueAsVector` | `SpreadPosition` |

#### How it works

**Services on a timer** – a service is a small C++ class that inherits from `UBTService` and overrides `TickNode`. All three sit on the tree's top Selector, so they run the whole time the brain is on. Each has an **Interval** and a **Random Deviation**: Update Goal runs every 0.5 ± 0.1 s, the other two every 0.3 ± 0.05 s.

- **Goals change slowly, fights change fast** – flag progress moves over seconds, so twice a second is plenty for choosing a flag. A heavy attack starts in an instant, so dodging and targeting need quicker checks.
- **The random part** – without it, every skeleton spawned in the same wave would think in exactly the same frame: they'd all turn at the same moment, which looks robotic, and the server would get all the work in one spike instead of spread across frames.

**Finding the flags once** – flags never change during a match, so each service finds them the first time it runs with `TActorIterator<AFlag>` (it walks through every flag in the level), stores them by zone ID, and never searches again. The layout is built in: zone 1 is team 0's base, zone 2 is the middle, zone 3 is team 1's base. A map with a different number of flags would need this service changed, not just flags placed.

**Choosing a flag** – first count how many flags are captured:

- **Two captured** – go to the last one; it decides the match.
- **One captured** – the middle flag comes first. If the middle is already ours, go to whichever base is still open; if the enemy holds it, go to the base where my team has less progress.
- **None captured** – in this order:
  1. The enemy has **50% or more** on my base → defend it. Losing your base is the biggest setback, and it's closest to where skeletons spawn.
  2. Already **locked to mid** → go to mid.
  3. The enemy has 50% or more on mid → **lock to mid**, and go there.
  4. Otherwise → my base.

**The mid lock stops skeletons flip-flopping** – imagine the enemy's progress on mid going 49 → 51 → 49 → 51 as players step in and out of the zone. Without the lock, skeletons would change their goal every time it crossed 50%, running back and forth between base and mid and reaching neither. Once a skeleton commits to mid it stays committed until it dies (the controller clears the note on respawn) or a flag is captured. It's the same idea as the 150-point rule for switching targets: **make a decision sticky so it doesn't flicker.** Defending the base is checked **before** the lock, so a threat to your own base always wins.

**Not everyone at one flag** – no more than 80% of a team's living skeletons, rounded **up**, go to the same flag. With 10 alive, `ceil(10 × 0.8) = 8`: the 9th and 10th are sent to a secondary goal (mid, then my base, then the enemy base, skipping the full one and any captured flag).

- **How a skeleton knows where its teammates are going** – it reads their notepads. `CountAlliesAssignedTo` goes through every other AI controller on the team and counts how many have this flag as their `Goal`, leaving itself out.
- **One after another, not all at once** – it can look as if 10 skeletons decide at the same moment, but the server ticks each skeleton's tree **one after another**. Each reads its teammates' goals as they were at their **last** decision. The first 8 to decide find room; the 9th sees 8 already going and picks the secondary goal.
- **A setting that does nothing** – `MinSkeletonsForDistribution` (4) is meant to stop tiny groups being split. But with 4 or fewer alive, `ceil(n × 0.8)` already equals the whole team, so nobody would ever be moved anyway. Splitting really starts at 5. Working through the maths is how I found that; it's on my list.

**Spotting a heavy attack** – `CheckForAoEDanger` has two loops, one inside the other:

```cpp
for (AActor* Enemy : PerceivedEnemies)               // outer: each enemy I can see
{
    bool bHeavyAttackActive = false;
    for (const FGameplayAbilitySpec& Spec : EnemyASC->GetActivatableAbilities())   // inner: their abilities
    {
        if (Spec.IsActive() && Spec.Ability->AbilityTags.HasAny(HeavyAttackTags))
        {
            bHeavyAttackActive = true;
            break;        // leave the INNER loop: no need to check this enemy's other abilities
        }
    }
    if (!bHeavyAttackActive) continue;   // skip to the NEXT ENEMY
    // ...this enemy is dangerous: work out the zone and the escape point
}
```

- **`break`** leaves only the loop it's in: here, "found a heavy attack on this enemy, stop checking their other abilities".
- **`continue`** doesn't carry on with the rest of the function, and doesn't restart it. It jumps back to the **top of the loop** for the **next item**, skipping the rest of the loop body for this one: "this enemy isn't attacking, move on to the next enemy".
- **Why not return early?** The *next* enemy might be the dangerous one.

An **ability spec** is the ability system's record of one ability a character owns, including whether it's running right now. The skeleton reads the attacker's smash and stun radius attributes, uses the bigger one, and adds a 250 buffer.

**The escape point** – `PawnLocation - EnemyLocation` is an arrow from the hero to the skeleton. `GetSafeNormal` shrinks it to length 1, keeping only the direction (and returns zero instead of crashing if the two are in the same spot). Multiplying by the flee distance, zone + 100, puts the dodge point straight away from the hero: with a 560 radius, 560 + 250 + 100 = **910** units out. Where the skeleton stops on the way is explained in The brain.

**Two answers from one function** – `CheckForAoEDanger` needs to say two things: **is there danger?** and **where should I go?** The second only exists if the first is yes. A C++ function returns one value, so it returns the `bool` and hands back the location by writing into a variable the caller owns, passed in as `FVector& OutDodgeLocation` (a reference). The caller only reads it when the function returned `true`. A reference can't be null, so there's nothing to check; another option would be returning a `TOptional<FVector>`, a box that either holds a location or is empty. The function is also marked `const`: it reads the world but never changes the service.

**Holding the zone** – if a skeleton is standing in a flag's zone, its team's capture rate beats the enemy's by **4 or more**, and its target is **outside** the zone, `bShouldMoveToTarget` is set to false. The tree's chase branch stops (its gate aborts Self) and the skeleton goes back to its spot. This stops a player pulling skeletons off a flag they're winning by standing just outside it.

**Scoring targets** – every enemy in sight gets points:

| Reason | Points |
|---|---|
| Distance: `Clamp(1 − distance ÷ 1000, 0, 1) × 500` | 500 at 0 · 300 at 400 · 0 at 1000+ |
| Is a hero | +200 |
| Standing on an uncaptured flag | +400 |
| Below 25% health | +300 |
| Hero level | +80 per level |

A level 3 hero 600 units away, on a flag, at full health: 200 + 200 + 400 + 240 = **1040**. A skeleton 100 away: **450**. The hero wins. The +400 is the biggest bonus on purpose: the match is won by flags, not kills, so skeletons go after whoever is capturing.

**Sticky targets** – the current target is kept while it's alive and within 1000 units. Every 2 seconds the service re-scores everyone and only switches if someone scores **150 more**, so a skeleton between two similar heroes doesn't turn back and forth. If the target dies or gets further than 1000 away, everyone in sight is scored again straight away; when the same hero is still the best (often the only one in sight), the chase simply continues. The 1000 is written into the code rather than taken from the sight settings, which is on my list.

**Spreading out at the flag** – inside the zone, with no target, each skeleton takes a seat on a ring at 0.6 × the zone's radius:

1. Collect every ally inside this zone.
2. Sort them by **unique ID**, a number every object keeps for as long as it exists.
3. My **slot** is my place in that sorted list (`IndexOfByKey`).
4. Angle = slot × (360 ÷ number of skeletons). With 4: 0°, 90°, 180° and 270°.
5. `Cos` and `Sin` turn the angle into a point on the ring.

Every skeleton builds its own list, so they all have to agree on the order. If two sorted differently, both could decide they're slot 1 and walk to the same spot. A unique ID is the same number whoever looks at it, so everyone gets the same order and a different place. When a skeleton leaves, the others shift one seat: a short step around a small ring. The same "place in a list" idea is what made my first flanking attempt swap sides in mid-fight, because there the ring is around a running hero (see What I'd do differently).

**Different routes to the same flag** – outside the zone, each skeleton walks to a point near the flag rather than its centre: a random angle, 75–250 units out. The randomness comes from an `FRandomStream` **seeded** with the skeleton's unique ID, so it produces the **same** "random" numbers every time. Each skeleton gets its own route, and keeps it on every tick. With `FMath::FRandRange` it would get a new point every 0.3 seconds and zigzag. Pooled skeletons keep their ID, so a skeleton even takes the same route in every life, which makes bugs easy to reproduce.

**A bug I found while writing this up** – Unreal makes **one** copy of each service and shares it between every skeleton running the tree; anything a skeleton needs to remember for itself should live in per-skeleton node memory. The 2-second re-check timer (`TargetReevalTimer`) is a normal member variable, so every skeleton adds to the **same** timer. Re-checks still happen about every 2 seconds per skeleton on average, but not on a steady rhythm for each one, and one skeleton resetting the timer delays the others. The fix is to move the timer into node memory, one per skeleton. The cached flags are safe to share, because they're the same for everyone.

**Links to other sections**

- **The brain** (above) – the gates and Move Tos that read these notes.
- **AI using GAS** (below) – the heavy-attack tags and radius attributes the dodge check reads.
- **Spawning** (below) – where skeletons start, and why they keep their unique ID.
- **[Gameplay framework](../gameplay-framework/)** – flags, capture rates and how a match is won.

#### Why I designed it this way

- **Three services, three questions** – which flag, how to fight, where to stand. Each is small enough to read in one go, and runs as often as its question needs.
- **Flags over kills** – the goal logic and the +400 bonus both push skeletons towards the objective, which is how the match is actually won.
- **Sticky decisions** – the mid lock and the 150-point rule stop skeletons flickering between two choices.
- **Read teammates' notes, no manager** – skeletons coordinate by reading each other's blackboards. It's simple and needed no extra class, at the cost of a loop through the team on every tick.
- **Seeded randomness** – variety that stays the same for each skeleton, so it looks natural and is easy to debug.

### AI using GAS

<figure class="diagram">
  <a href="../../diagrams/ai-gas.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ai-gas.svg" alt="How skeletons use the Gameplay Ability System, in eleven numbered steps and a planned improvement. Set up on the server with the same ability system as heroes: 1, ServerSideInit skips the stats table, which skeletons don't have, and ApplyInitialEffects applies GE_FullStatAI and GE_Init_Skeleton; 2, GiveInitialAbilities puts the combo on the Basic Attack input, and the passives GAP_Launched and GAP_Dead on input minus 1; 3, a half-second timer from OnPossess adds the WeaponsEquipped loose tag, which the combo requires; 4, MoveSpeedUpdated calls ClampMoveSpeed, which keeps skeletons at 700 or below while heroes have no cap. Swinging with the same hit pipeline as heroes: 5, PressInputID starts the combo, which blocks its own tag so presses mid-combo do nothing; 6, the montage plays combo01 into combo02, because heroes chain swings with input events the AI never sends; 7, the AN_SendTargetGroup notify sweeps from socket to socket, keeps hostile pawns once each in a set, and sends the ability.combo.damage event; 8, on the server only, DoDamage applies the effect for the current section, so armour, hit reactions and death work as for heroes. Dying, where passives start from events rather than buttons: 9, the dead event starts GAP_Dead, the dead tag makes the controller stop the brain, and a smash's launched event starts GAP_Launched; 10, rewards need a hero killer, a skeleton reward may be doubled by Stacked Odds, and with heroes nearby the killer gets half and they split the other half; 11, the dead tag replicates so ASkeletonAI OnDead runs on each client and plays the sounds at the body, not on the server, and DeathTime makes the pool wait 4 seconds. Planned: an attack task that presses once and returns InProgress, sends the combo event each tick only if the same target is still in range so combo02 plays only when it can hit, lets the combo end otherwise, finishes when the combo ends, and cancels the combo if the dodge gate aborts." /></a>
  <figcaption>Skeletons are built on the same ability system as heroes: the same stats, the same combo ability, the same hit pipeline and the same death, set up differently through a data asset.</figcaption>
</figure>

#### What it does

Skeletons fight with the same systems as the heroes. They have health and armour, swing a two-hit sword combo, take knock-backs from a smash, and die and drop experience and souls for the hero who killed them. A skeleton's hit on a hero goes through exactly the same damage, armour and hit-reaction code as a hero's hit on a skeleton.

#### The short version

Every character in the game, hero or skeleton, has the same ability system component. A **data asset** decides what each one starts with: skeletons get their stats from two gameplay effects, one attack on the Basic Attack input, and two passive abilities that start from events instead of buttons. The tree from The brain only ever presses Basic Attack; everything after that, swinging, hitting, dying and rewards, is the same code heroes use.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Starting stats | [`ServerSideInit`](code:UChrisAbilitySystemComponent::ServerSideInit) → [`InitializeBaseAttributes`](code:UChrisAbilitySystemComponent::InitializeBaseAttributes) (no table → returns) → [`ApplyInitialEffects`](code:UChrisAbilitySystemComponent::ApplyInitialEffects): `GE_FullStatAI`, `GE_Init_Skeleton` | Ability system component |
| 2 | Abilities on buttons | [`GiveInitialAbilities`](code:UChrisAbilitySystemComponent::GiveInitialAbilities): Basic Attack → combo; passives with input −1 | Ability system component |
| 3 | Sword out | [`OnPossess`](code:AChrisAIController::OnPossess): 0.5 s timer → `AddLooseGameplayTag(WeaponsEquipped)` | AI controller |
| 4 | Speed capped | [`MoveSpeedUpdated`](code:AChrisCharacter::MoveSpeedUpdated) → [`ClampMoveSpeed`](code:ASkeletonAI::ClampMoveSpeed): at most `MaxAIWalkSpeed` (700) | Character → skeleton |
| 5 | Press | Attack task → `PressInputID(BasicAttack)` → [`UGA_Combo::ActivateAbility`](code:UGA_Combo::ActivateAbility) | Combo |
| 6 | Two swings | The montage plays combo01 → combo02; heroes advance with input events in [`HandleAbilityInput`](code:AChrisPlayerCharacter::HandleAbilityInput) | Combo |
| 7 | Sweep the blade | Anim notify `AN_SendTargetGroup`: sphere sweeps socket to socket, hostile pawns, `TSet` → `ability.combo.damage` event | Notify |
| 8 | Damage | Server only: [`DoDamage`](code:UGA_Combo::DoDamage) → [`GetDamageEffectForCurrentCombo`](code:UGA_Combo::GetDamageEffectForCurrentCombo) → `ApplyGameplayEffectToHitResultActor` | Combo |
| 9 | Health reaches 0 | Dead event → `GAP_Dead`; dead tag → [`PawnDeadTagUpdated`](code:AChrisAIController::PawnDeadTagUpdated) stops the brain | Passive, controller |
| 10 | Rewards | [`UGAP_Dead::ActivateAbility`](code:UGAP_Dead::ActivateAbility): hero killer only → reward × Stacked Odds → [`GetFriendlyAlliesNearKiller`](code:UGAP_Dead::GetFriendlyAlliesNearKiller) → 100% or 50/50 | Passive |
| 11 | Everyone hears it | Dead tag replicates → [`ASkeletonAI::OnDead`](code:ASkeletonAI::OnDead) on each client: `DeathTime`, sounds at the body | Skeleton |

#### How it works

**One ability system for every character** – heroes and skeletons both inherit from `AChrisCharacter`, which owns a `UChrisAbilitySystemComponent`. What a character starts with comes from its **data asset** (`AbilitySystemGenerics`): initial effects, passive abilities, a full-stats effect, a death effect, and an optional stats table. A new enemy type is mostly a new data asset and a Blueprint, not new C++.

**Only the server sets it up** – `ServerSideInit` runs on the server. Stats, effects and abilities all replicate to clients from there. A client never grants itself an ability or sets its own health, so a modified client can't give itself extra moves.

**Starting stats, without a stats table** – heroes read their base health, mana, damage and armour from a data table row for their class. The skeleton's data asset has **no** table, so `InitializeBaseAttributes` returns straight away, and the skeleton's numbers come from its initial effects instead: `GE_Init_Skeleton` sets its attributes, and `GE_FullStatAI` fills health up to the maximum. The same full-stats effect is applied again on every respawn, so a reused body always comes back at full health. Skeletons don't need mana, levels or experience, so a gameplay effect with a handful of numbers is simpler than a table row full of hero-only stats.

**Abilities on buttons** – `GiveInitialAbilities` creates an **ability spec** for each ability: the record of "this character owns this ability, at this level, on this input". The skeleton's `BasicAbilities` map has one entry, Basic Attack → the combo, so the spec stores input ID `BasicAttack`. When the attack task calls `PressInputID(BasicAttack)`, the ability system looks through the character's specs for that input ID and starts the matching ability. That's why the tree never needs to know which ability it's starting.

**Passives on input −1** – `GAP_Launched` (the knock-back from a smash) and `GAP_Dead` get input ID −1: no button can start them. Instead, each lists a **trigger**: a gameplay event tag that starts it automatically. When health reaches 0 the dead event fires and starts `GAP_Dead`; when a smash hits, the launched event fires and starts `GAP_Launched`. Things that **happen to** a character are reactions, decided by the server, never pressed by anyone.

**The sword has to be out** – the combo has `ActivationRequiredTags = WeaponsEquipped`: it can't start unless the character has that tag. Heroes get it by drawing their sword. Skeletons always fight with theirs out, but the sword component's `BeginPlay`, which runs while the skeleton spawns, sets it to "unequipped" and removes the tag. Without a fix, skeletons would walk up to heroes and never swing. The controller adds the tag itself, 0.5 seconds after it takes over the body, late enough that every `BeginPlay` has finished. (A next-tick timer still lost the race.)

The timer runs a **lambda**, a small nameless function written in place, and the `[WeakPawn]` at its start says which outside variable it takes a copy of:

```cpp
TWeakObjectPtr<APawn> WeakPawn = NewPawn;
GetWorld()->GetTimerManager().SetTimer(EquipTagTimerHandle, [WeakPawn]()
{
    if (!WeakPawn.IsValid()) return;   // the skeleton was destroyed in the last 0.5 s
    // ...add WeaponsEquipped, remove WeaponsUnequipped
}, 0.5f, false);
```

The lambda copies a **weak** pointer, not the raw `NewPawn` pointer. Half a second is long enough for the skeleton to be **destroyed**: at the end of a round, every skeleton is removed. A raw pointer would still hold the address of memory that no longer contains a skeleton, and using it would crash the server. A weak pointer knows when its object has gone: `IsValid()` returns false and the lambda does nothing. A fixed half-second delay is still a guess at timing; giving the sword component a "start equipped" option for skeletons would remove the race altogether, and it's on my list.

**Presses mid-combo do nothing** – the combo has `BlockAbilitiesWithTag = basic attack`, and it carries that tag itself, so while it's playing nothing with the basic-attack tag can start, **including another copy of itself**. A hero's combo moves on to its next swing because the player's input code sends a gameplay event with every press (`BasicAttackInputPressed`), and the combo listens for it during its combo window. The skeleton's attack task only presses the input; it never sends that event. So the skeleton's presses while swinging do nothing, and its montage plays combo01 into combo02 on its own. A smarter attack task is planned (below).

**Slower while swinging** – the combo sets the attacker's walk speed to `AttackMoveSpeed` and adds a speed-override tag until it ends, for heroes and skeletons alike. Attacking at full running speed would be too strong.

**Skeletons capped at 700** – whenever the `MoveSpeed` attribute changes, `MoveSpeedUpdated` applies it through `ClampMoveSpeed`, a `virtual` function. Heroes don't limit it, because thrusts and upgrades are meant to make them faster. `ASkeletonAI` overrides it to clamp at `MaxAIWalkSpeed` (700). It came out of a real bug: skeletons were sometimes running at over 1000. `GE_FullStatAI` **added** 700 to `MoveSpeed` on every respawn instead of **setting** it, so a reused body got faster with every life. I changed the effect's modifier from Add to Override, and moved the clamp behind one virtual function so there's a single place walk speed is written. A skeleton has to stay catchable.

**Hitting someone** – an animation notify on each swing, `AN_SendTargetGroup`, sweeps a sphere from one socket on the blade to the next until it runs out of sockets, so the whole arc of the swing is covered rather than one point. It only keeps pawns whose team attitude is **hostile**, and collects them in a `TSet`, a list that can't hold the same actor twice, so a hero caught by two parts of the sweep is only hit once. It sends the hits to its owner as the `ability.combo.damage` gameplay event.

**Damage on the server only** – only the server's copy of the combo listens for that event. `DoDamage` looks up the damage effect for the **current montage section** (combo01 and combo02 can hit differently) and applies it to each target at the ability's level. Clients never calculate damage, so a modified client can't decide how much it took or dealt.

**The same pipeline both ways** – because skeletons use the same combo and the same effects, a skeleton's hit on a hero goes through the hero's armour, plays the same hit reaction, and can kill them the same way. Balancing one side balances both.

**Rewards** – `GAP_Dead` reads who caused the killing blow:

- **The killer must be a hero.** A skeleton killing a skeleton gives nobody anything: the killer is set to `nullptr` and the ability ends.
- **How much** – `IsHero(victim) ? HeroReward : BaseReward`: killing a hero is worth more than killing a skeleton.
- **Stacked Odds** – an upgrade that gives a chance to double the reward. `FMath::FRand()` returns a random number from 0 to 1; with a 0.15 chance, `FRand() < 0.15` is true about 15% of the time.
- **Sharing** – heroes on the killer's team within range share it: alone, the killer gets 100%; otherwise the killer gets 50% and the others split the other 50% (two nearby → 25% each).

**Death sounds without an RPC** – the dead tag replicates to every client, so `ASkeletonAI::OnDead` runs on every machine. Each client plays the death sound and the death scream locally at the body, with attenuation so far-away players hear less, and with voice limits so a mass death doesn't turn to noise. The dedicated server returns before the sounds, because it has no speakers. `OnDead` also records `DeathTime` and stops the idle screams; the pool won't reuse a body until it has been dead for 4 seconds, so the death animation and dissolve always finish first (see Spawning).

**Next: an attack task that waits** – today the attack task presses and returns `Succeeded` straight away, so the tree presses again a moment later even though nothing can happen until the combo ends. The planned version:

1. Press once and return `InProgress`, so the tree waits. The target and the combo's handle are stored in **node memory**, one copy per skeleton (services and tasks are shared between every skeleton running the tree, see Services).
2. Every tick, if the **same** target is still within attack range, send the same combo event a player's press sends. The combo only commits during its combo window, so combo02 plays only if the hero is still close enough to hit.
3. If the target has stepped away or changed, send nothing. With combo01 no longer linked to combo02 in the montage, the combo ends after the first swing.
4. When the combo ends, `FinishLatentTask(Succeeded)`. If the dodge gate aborts the branch, cancel the combo and return `Aborted`, so the skeleton can run straight away.

**Links to other sections**

- **The brain** (above) – the attack task, and pausing the brain on the dead tag.
- **Services** (above) – how the dodge check reads heroes' heavy-attack tags and radius attributes.
- **Spawning** (below) – reusing a dead body, `DeathTime` and full stats on respawn.
- **[GAS & combat](../gas-and-combat/)** – the combo, damage effects, armour and rewards in full.
- **[Networking](../networking-and-replication/)** – why damage only happens on the server, and replicated tags.

#### Why I designed it this way

- **One ability system for heroes and enemies** – every fix and balance change to combat applies to both sides, and a new enemy is mostly data.
- **Data assets over code** – skeletons differ from heroes by which effects and abilities their data asset lists, not by special-case C++.
- **Press the input, don't call the ability** – the tree stays the same whatever attack an enemy has.
- **Reactions as passives on events** – death and knock-backs can only be started by the server, never by a button.
- **Server-only damage, client-side sounds** – the result is authoritative, and the sound costs the network nothing.

### Spawning

<div class="placeholder">GIF / screenshot: Spawning</div>

#### What it does

TODO: SkeletonBarrack and SkeletonAI.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

## How it connects

- GAS & Combat
- Gameplay Framework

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
