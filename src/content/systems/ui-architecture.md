---
title: "UI Architecture"
summary: "A page-and-overlay menu system with keyboard/controller focus navigation, reusable C++ widgets and a live server browser."
order: 5
tags: ["UMG", "C++ widgets", "Focus navigation", "Data-driven lists"]
glance:
  - "TODO: e.g. One widget switcher drives every menu page"
  - "TODO: e.g. Reusable MenuButtonWidget with live Designer preview"
  - "TODO: e.g. Server browser builds entries from session search results"
keyFiles:
  - { path: "Widgets/MainMenuWidget.cpp", note: "Menu page system" }
  - { path: "Widgets/MenuButtonWidget.cpp", note: "Reusable button" }
  - { path: "Widgets/SessionSearchBarWidget.cpp", note: "Server search" }
  - { path: "Widgets/SessionEntryWidget.cpp", note: "Server browser entry" }
  - { path: "Widgets/LeaderboardWidget.cpp", note: "Leaderboard overlay" }
  - { path: "Player/MenuPlayerController.cpp", note: "Spawns the menu widget" }
status: draft
---

## Features

### Page & overlay system

<figure class="diagram">
  <a href="../../diagrams/ui-pages.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ui-pages.svg" alt="The page and overlay system in fourteen numbered steps. Changing page: 1, a click calls GoToPage, which is ignored if a fade is already running, makes the full-screen fade image visible and plays FadeOut; 2, when the screen is black, OnFadeOutFinished switches the widget switcher to the new page, focuses its top button, updates the page ambience and starts a hold timer; 3, after 0.35 seconds OnFadeHoldFinished plays FadeIn; 4, HideFadeImage hides the image so clicks reach the page again. Overlays on top: 5, SettingsClicked creates the settings widget only the first time and binds its closed event once; 6, AddToViewport with ZOrder 10 draws it on top, and pop-ups use 20; 7, the menu behind is set to HitTestInvisible so the mouse can't reach it; 8, closing sets the menu back to SelfHitTestInvisible and focuses the button that opened the overlay, using LeaderboardOpener. One reusable pop-up: 9, OpenGeneralMenu creates it once, puts it on layer 20 and freezes the menu; 10, OpenMenu sets the message and buttons, focuses No or Continue on the next tick, clears its closed event and returns it; 11, the caller adds a lambda, and CloseMenu removes the pop-up and broadcasts the result so only that lambda runs. Back button and in-match layers: 12, NativeOnKeyDown sends B or Backspace to the waiting overlay's cancel first, otherwise goes back a page, and returns Handled; 13, in a match the HUD sits under banners at 150, match stats at 160, the pause menu at 200 and the loading screen at 1000; 14, ToggleGameplayMenu disables the hero's input and switches to Game and UI input mode, while the world keeps running. Links: reusable widgets, keyboard and controller navigation, session search and the leaderboard overlay." /></a>
  <figcaption>Pages swap inside one widget switcher while the screen is black; overlays are separate widgets drawn on top, and the menu behind them is frozen until they close.</figcaption>
</figure>

#### What it does

The main menu is one widget with several pages: the main page, multiplayer, story mode and login. Changing page fades the screen to black, swaps the page while nothing is visible, holds for a moment and fades back in, with the top button of the new page already highlighted. Everything that appears *over* a page is an overlay: settings, the leaderboard, the tutorial book, the "Joining session…" waiting screen and a reusable Yes/No or Continue pop-up. While an overlay is open the page behind it can't be clicked, and closing it puts the highlight back on the exact button that opened it. In a match the same idea is used with layers: the HUD at the bottom, then banners, match stats, the pause menu and the loading screen on top.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Click | Button handler → [`GoToPage`](code:UMainMenuWidget::GoToPage): returns early if `PendingPage` is already set; otherwise stores the target, makes `FadeImage` Visible and plays `FadeOut` | Main menu widget |
| 2 | Swap in the dark | `FadeOut` finishes → [`OnFadeOutFinished`](code:UMainMenuWidget::OnFadeOutFinished): `MainSwitcher->SetActiveWidget`, focus the page's top button, `UpdatePageAmbience`, start the hold timer | Main menu widget |
| 3 | Hold, then fade in | After `FadeHoldDuration` (0.35 s) → [`OnFadeHoldFinished`](code:UMainMenuWidget::OnFadeHoldFinished) → `PlayAnimation(FadeIn)` | Main menu widget |
| 4 | Hand back | `FadeIn` finishes → [`HideFadeImage`](code:UMainMenuWidget::HideFadeImage): `FadeImage` Hidden, then any login error that was waiting | Main menu widget |
| 5 | Create once | [`SettingsClicked`](code:UMainMenuWidget::SettingsClicked): `CreateWidget` only if there's no instance yet, and bind `OnSettingsClosed` in the same block | Main menu widget |
| 6 | Draw on top | `AddToViewport(10)`; pop-ups use 20 | Overlay |
| 7 | Freeze the menu | `SetVisibility(ESlateVisibility::HitTestInvisible)` on the main menu | Main menu widget |
| 8 | Close, focus back | [`SettingsClosed`](code:UMainMenuWidget::SettingsClosed) or [`LeaderboardsClosed`](code:UMainMenuWidget::LeaderboardsClosed): back to `SelfHitTestInvisible`, then `FocusButton()` on the opener | Main menu widget |
| 9 | Open the pop-up | [`OpenGeneralMenu`](code:UMainMenuWidget::OpenGeneralMenu): create once, layer 20, freeze the menu, call `OpenMenu` | Main menu widget |
| 10 | Pop-up sets itself up | [`UGeneralMenuWidget::OpenMenu`](code:UGeneralMenuWidget::OpenMenu): message, which buttons show, safe default focus on the next tick, `OnMenuClosed.Clear()`, return the event | Overlay |
| 11 | Caller binds, close fires | e.g. [`SessionNameTooLong`](code:UMainMenuWidget::SessionNameTooLong) adds a lambda to the returned event → the player answers → [`CloseMenu`](code:UGeneralMenuWidget::CloseMenu): `RemoveFromParent`, `Broadcast(bConfirmed)` | Overlay → main menu |
| 12 | Back button | [`NativeOnKeyDown`](code:UMainMenuWidget::NativeOnKeyDown): waiting overlay first (`TriggerCancel`), otherwise back to the main page; returns `FReply::Handled()` | Main menu widget |
| 13 | Layers in a match | HUD (0), banners (150), match stats (160), pause menu (200), its pop-up (210), loading screen (1000) | Player controller |
| 14 | Pause menu | [`ToggleGameplayMenu`](code:AChrisPlayerController::ToggleGameplayMenu): show the menu, `FocusDefaultButton`, `DisableInput` on the hero, Game and UI input mode | Player controller |

#### How it works

**Pages live in one widget switcher** – `MainSwitcher` holds every page as a child and shows one at a time. All the pages are built once when the menu is created, so switching is instant and each page keeps its state, like the server list, while it's hidden. The menu itself is created by [`AMenuPlayerController::SpawnWidget`](code:AMenuPlayerController::SpawnWidget), which also puts the input in UI-only mode and gives the menu keyboard focus.

**One entry point for every page change** – nothing calls `SetActiveWidget` directly except the fade. Every button, the back key and the login flow go through `GoToPage`, so the guard, the page sound, the default focus and the ambience are all in one place. The `PendingPage` check makes it a tiny state machine with two states: idle, or mid-transition. A second click during a fade is ignored, so a double click doesn't restart the fade, and clicking a different button mid-fade can't change where you end up. The first click wins.

**The swap happens while the screen is black** – `OnFadeOutFinished` only runs once `FadeOut` has finished, so the old page disappearing, the new one appearing and the highlight jumping to its top button are all invisible. The 0.35 s hold makes the change feel deliberate rather than a flicker.

**The black image also blocks the mouse** – a Visible image is a hit-test target: it sits on top of every page and catches every click and hover. That means nothing can be clicked while a page change is in progress, which is why it becomes Visible at the start and Hidden at the very end. Hidden widgets don't catch the mouse. Keyboard and controller input don't go through hit-testing at all; they go to whichever widget has **focus**, which is set on purpose in step 2 (see Keyboard & controller navigation).

**The fade events are bound once** – binding an event means adding a function to the list of things to call when the animation finishes. `NativeConstruct` runs once per widget, so the list has one entry forever. If `GoToPage` did the binding, the list would grow by one every page change: the second change would run `OnFadeOutFinished` twice, the third three times, each run restarting the hold timer, replaying the ambience and re-setting the focus. `BindToAnimationFinished` doesn't check for duplicates, so binding in the wrong place is an easy bug to write.

**Overlays are separate widgets, created once** – settings, the leaderboard and the pop-up aren't pages; they're their own widgets added to the screen on top of whatever page is showing. Each is created the first time it's needed and kept: creating a widget builds its whole tree of children, which is wasted work on every click, and the closed event is bound in the same block, so it's also bound exactly once. The pointer to the instance is a `UPROPERTY()`. That tells Unreal's garbage collector the widget is still in use while it's closed, so it isn't deleted and the pointer never points at freed memory.

**ZOrder is a layer, not a size** – the number passed to `AddToViewport` decides which widget draws on top when they overlap. How much of the screen a widget covers comes from its own layout. Overlays use 10 and pop-ups 20, so a pop-up can appear over an open overlay. In a match, the loading screen at 1000 is above everything, so nothing can ever draw over it, and the pause menu at 200 sits above the HUD, banners and match stats, with its own pop-up at 210.

**Freezing the page behind** – overlays like settings don't cover the whole screen, so without help you could hover or click a menu button behind one and, for example, start a page change under an open settings screen. Setting the main menu to **HitTestInvisible** makes it and everything inside it ignore the mouse. Closing the overlay sets it back to **SelfHitTestInvisible**, not Visible: the menu's own background still ignores the mouse, but its children, the buttons, work again. Visible would make the background itself catch clicks.

**Focus goes back to the button you came from** – the leaderboard can be opened from two buttons, one on the main page and one on the multiplayer page. The overlay doesn't change the page underneath, so when it closes, focus has to land on a button on the page that's actually showing. If it always focused the main page's button, a controller player on the multiplayer page would have focus on a hidden page: nothing highlighted, and the stick doing nothing. `LeaderboardOpener` remembers which button opened it, and closing focuses that one. Settings only has one button, so it doesn't need this.

**The pop-up: clear, then return the event** – `FOnGeneralMenuClosed` is a multicast delegate: a list of functions to run when the pop-up closes. `OpenMenu` clears that list and returns a reference to it, and the caller adds its lambda to the reference straight away. The order is:
1. The caller (for example `SessionNameTooLong`) calls `OpenGeneralMenu`.
2. `OpenGeneralMenu` creates the pop-up if needed, adds it at layer 20, freezes the menu and calls `OpenMenu`.
3. `OpenMenu` sets the message and buttons, queues the default focus, **clears the list** and returns it.
4. Back in the caller, `.AddLambda(...)` adds this pop-up's reaction to the now-empty list.
5. When the player answers, `CloseMenu` removes the pop-up and calls `Broadcast`, which runs that one lambda.

The clear is what makes each pop-up single-use. Without it, closing a "join failed" notice would also run the lambda from an earlier "name too long" notice, and with Yes/No questions an old "yes, enter the practice arena" reaction could run again. The message and buttons don't need clearing, because `OpenMenu` sets them every time. The header comment spells out the rule: bind **after** calling. The waiting overlay uses the same pattern, clearing and returning its cancel button's event.

**Why two open functions** – `UGeneralMenuWidget::OpenMenu` is the reusable part: it knows nothing about the main menu, so the pause menu uses the same widget for "leave the match?". `UMainMenuWidget::OpenGeneralMenu` is the main-menu-specific wrapper: when to create it, which layer, and freezing the main menu. Each half has one job.

**The safe default and the next-tick focus** – Yes/No questions focus **No**, and notices focus Continue, so a player mashing A can't confirm something by accident. The focus is set on the next tick because the buttons were Collapsed a moment ago, or the pop-up was only just added to the screen. Slate can't focus a widget it hasn't laid out yet, and one tick later it has.

**Who gets a key press first** – Slate offers a key to the widget with focus first. If that widget doesn't use it, it passes up through the widget's parents and finally to the game, the player controller's input. Returning `FReply::Handled()` means "I've used this key, stop here"; calling `Super` lets it carry on. The main menu claims only B and Backspace, and only when it does something with them; everything else goes to `Super`.

**The waiting overlay comes first** – "Logging in…" and "Joining session…" are an overlay on top of the current page. When B is pressed, `NativeOnKeyDown` checks that overlay before thinking about pages. If it checked pages first, B would fade back to the main page while the join carried on in the background: the waiting screen would sit over the wrong page, and if the join then succeeded, you'd travel to a lobby from a page you thought you'd left. Checking the overlay first means B either cancels the operation properly or, during "Logging in…" where cancelling isn't allowed, does nothing.

**The pause menu** – [`ToggleGameplayMenu`](code:AChrisPlayerController::ToggleGameplayMenu) creates the pause menu once, shows it and focuses its default button ([`UGameplayMenu::FocusDefaultButton`](code:UGameplayMenu::FocusDefaultButton), deferred a tick for the same reason as the pop-up). It also disables the hero's input. Game and UI input mode sends input to both the menu and the game, so without `DisableInput`, the button you press to pick a menu option would also reach the hero's controls, and the stick would walk the hero around while you navigate. Closing it restores whatever the match phase needs: game-only input in a round, or the shop or match stats with their own default focus. The world doesn't pause; in a live match it can't stop for one player.

**Links to other sections**

- **Reusable widgets** (next) – the button, back hint and pop-up widgets every page here is built from.
- **Keyboard & controller navigation** – where focus goes inside a page, and why a hidden or collapsed button can't take it.
- **Session search & server browser** – what the waiting overlay is fronting while a search or join runs.
- **Leaderboard overlay** – one of the overlays opened this way.
- **[Authority model](../networking-and-replication/#authority-model)** – why the in-match HUD and pause menu only exist on the owning player's machine.

#### Why I designed it this way

- **A switcher for pages, separate widgets for overlays** – pages are screens you're on one at a time, so a switcher that keeps them all built is the simplest fit. Overlays have to appear over any page, and settings and the pop-up are reused in the pause menu during a match, so they can't belong to one page.
- **Every change through one function** – one place to guard, add a sound or set the default focus, instead of a dozen button handlers each doing it slightly differently.
- **Fade through black** – it hides the swap and the focus jump, and it gives me a moment where input is safely blocked.
- **Create overlays once** – cheaper, the binding happens exactly once, and the `UPROPERTY` pointer keeps the closed widget alive for next time.
- **Return the event instead of passing a callback in** – callers can write `OpenGeneralMenu(...).AddLambda(...)` in one statement, and clearing on every open means a pop-up can never run an old reaction. The cost is a rule every caller has to follow: bind after calling, never before. It's written in the header comment for that reason.
- **My own system rather than CommonUI** – Unreal's CommonUI plugin offers stacks of "activatable" widgets with a built-in back action and input routing, which covers much of what I wrote by hand: freezing the page behind, restoring focus, the back key. I built my own because the menu is small enough that I understand every line, but on a bigger project, or with a team, CommonUI would be the standard choice.
- **No pause in a match** – it's a live multiplayer game, so the pause menu disables your hero and lets the world carry on. The practice arena is single-player and should pause; that's on my list.

### Reusable widgets

<div class="placeholder">GIF / screenshot: Reusable widgets</div>

#### What it does

TODO: MenuButtonWidget, BackHintWidget and why C++ base classes.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

### Keyboard & controller navigation

<div class="placeholder">GIF / screenshot: Keyboard & controller navigation</div>

#### What it does

TODO: focus paths, default buttons, back input.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

### Session search & server browser

<div class="placeholder">GIF / screenshot: Session search & server browser</div>

#### What it does

TODO: SessionSearchBarWidget → results → SessionEntryWidget population.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

### Leaderboard overlay

<div class="placeholder">GIF / screenshot: Leaderboard overlay</div>

#### What it does

TODO: sorting, paging, animations.

#### How it works

TODO

#### Why I designed it this way

TODO: alternatives considered and trade-offs.

## How it connects

- Online Backend — session search & leaderboard data
- Gameplay Framework — menu player controllers

## Built to extend

#### Easy to add today

TODO: what this system makes easy to add, and which part of the design makes it easy.

#### Would need work first

TODO: honest limits, and what would need changing to remove them.

## Challenges & bugs

**Symptom → cause → fix → lesson** – TODO: TODO: e.g. BindToAnimationFinished stacking callbacks, or SetActiveWidget failing silently.

## Optimisations

TODO: before/after, with numbers where possible.

## What I'd do differently

TODO: honest self-critique and planned refactors.
