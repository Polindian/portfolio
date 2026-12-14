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

- **Lose sight further than you see** – a skeleton spots you at 1000 but only lets go at 2000. Once it starts chasing, it commits; you can't shake it off by stepping just out of range. Skeletons run faster than heroes, so the real way to deal with one is to fight it.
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

**Attacking by pressing a button** – the attack task doesn't start an ability by its class. It does exactly what a player's controller does: `ReleaseInputID` then `PressInputID(BasicAttack)`.

- **The combo is built around presses** – the skeleton's one ability is a combo montage, and it moves from combo01 to combo02 when the button is pressed again **while it's running**. Pressing the input starts the ability if it isn't running, or tells the running one "pressed again", which moves the combo on. Activating it by class while it's already running would just fail, and the skeleton would never get past the first swing.
- **Release, then press** – a real button goes down and comes up. Releasing first makes every press a clean tap, instead of the ability thinking the button has been held down since the first swing.
- **The tree doesn't know which ability it is** – "Basic Attack" is mapped to the combo on the skeleton's ability system component. A different enemy could map the same input to a different attack, with the same tree.
- **The task succeeds immediately** – it doesn't wait for the swing to finish. The Sequence ends, the tree restarts, the Move To succeeds at once if the hero is still within 100, and the next press moves the combo on. If the hero has stepped away, the skeleton follows first.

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
- **Press the input like a player** – skeletons use the same ability system and the same combo as heroes, so a fix to the combo fixes both, and the tree works for any enemy whatever its attack is.
- **Remember for 5 seconds, forget the dead at once** – skeletons stay committed to a chase, but never waste time on a corpse.
- **Pause the brain, don't fight the body** – stopping the tree while dead, stunned or knocked back means the abilities that play those reactions never have to compete with Move To.

### Services: goals, combat mode, tactical position

<div class="placeholder">GIF / screenshot: Services: goals, combat mode, tactical position</div>

#### What it does

TODO: what each BTService decides and how often.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

### AI using GAS

<div class="placeholder">GIF / screenshot: AI using GAS</div>

#### What it does

TODO: BTTask_SendInputToAbilitySystem.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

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
