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

<figure class="diagram">
  <a href="../../diagrams/ui-widgets.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ui-widgets.svg" alt="Reusable widgets in fourteen numbered steps. The menu button: 1, meta BindWidget links the C++ variables MainButton, ButtonText, ButtonRetainer and RootSizeBox to widgets of the same name in the Blueprint, and a missing or misnamed one is a Blueprint compile error; 2, EditAnywhere gives every placed button its own label, width, height, font, glow material and sounds in the Details panel; 3, SynchronizeProperties runs in the editor too, applying the label, font and SizeBox size so the Designer preview is accurate; 4, NativeOnInitialized binds the click and hover events once per widget, not every time it is shown. One highlight for every device: 5, a mouse hover calls FocusButton(true), so the mouse only moves the focus; 6, the stick or arrow keys move focus through Slate; 7, when a page opens, code calls FocusButton() with no sound, leaving a note to skip the next focus sound; 8, NativeOnAddedToFocusPath plays the hover sound unless the note says skip and turns the glow on, and NativeOnRemovedFromFocusPath turns it off. The click: 9, HandleClicked plays the click sound first, while the button still exists; 10, then broadcasts OnMenuButtonClicked and the label version, which lets every virtual keyboard key share one handler. Settings rows: 11, SetVolume shows the saved value without broadcasting; 12, when the player moves the slider, NudgeVolume or HandleSliderChanged broadcasts OnVolumeChanged and settings saves it; 13, at full volume Right returns Unhandled so focus moves to the quality options; 14, a quality row only broadcasts its level, and the settings widget saves it and sets the tick on all three rows." /></a>
  <figcaption>One C++ menu button is placed everywhere; mouse, keyboard and controller all highlight it through focus; settings rows separate showing a value from changing it.</figcaption>
</figure>

#### What it does

Every button in the menus, the pause menu, pop-ups and the virtual keyboard is the same widget: `UMenuButtonWidget`. I place it in the Designer, type its label, set its size and sounds, and it looks right straight away. It highlights the same way whether you use a mouse, a keyboard or a controller, plays a sound when you point at it and another when you press it, and tells whoever is listening that it was pressed. The settings screen adds two more reusable rows: a volume slider and a quality option that works like a radio button. There's also a back hint ("Backspace or B: TO RETURN"), which is purely visual.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Link to the Blueprint | `meta = (BindWidget)` on `MainButton`, `ButtonText`, `ButtonRetainer`, `RootSizeBox` | Menu button |
| 2 | Own settings per button | `EditAnywhere` label, width, height, font, glow material, hover and click sound tags | Menu button |
| 3 | Live in the Designer | [`SynchronizeProperties`](code:UMenuButtonWidget::SynchronizeProperties): set the text and font, set the SizeBox width and height overrides | Menu button (editor and game) |
| 4 | Wire it once | [`NativeOnInitialized`](code:UMenuButtonWidget::NativeOnInitialized): `OnClicked`, `OnHovered`, `OnUnhovered` → `AddDynamic` | Menu button |
| 5 | Mouse hovers | [`HandleHovered`](code:UMenuButtonWidget::HandleHovered) → `FocusButton(true)` | Menu button |
| 6 | Stick or arrow keys | Slate moves focus to the next button by itself | Engine |
| 7 | Page opens | Page code → [`FocusButton()`](code:UMenuButtonWidget::FocusButton), sound off | Main menu, overlays |
| 8 | Focus arrives | [`NativeOnAddedToFocusPath`](code:UMenuButtonWidget::NativeOnAddedToFocusPath): sound unless skipped, glow on; [`NativeOnRemovedFromFocusPath`](code:UMenuButtonWidget::NativeOnRemovedFromFocusPath): glow off | Menu button |
| 9 | Sound first | [`HandleClicked`](code:UMenuButtonWidget::HandleClicked) → `Play2D(ClickedSoundTag)` | Menu button |
| 10 | Then broadcast | `OnMenuButtonClicked.Broadcast()`, then `OnMenuButtonClickedWithLabel.Broadcast(ButtonLabel)` | Menu button → listeners |
| 11 | Show the saved value | Settings opens → [`SetVolume`](code:UVolumeSliderWidget::SetVolume), no broadcast | Volume slider |
| 12 | The player changes it | [`NudgeVolume`](code:UVolumeSliderWidget::NudgeVolume) (keys) or [`HandleSliderChanged`](code:UVolumeSliderWidget::HandleSliderChanged) (mouse) → `OnVolumeChanged.Broadcast` → settings saves and applies it | Volume slider → settings |
| 13 | Right at full volume | [`NativeOnKeyDown`](code:UVolumeSliderWidget::NativeOnKeyDown) returns `FReply::Unhandled()` | Volume slider |
| 14 | Settings owns the tick | Row → `OnQualityOptionChosen.Broadcast(QualityLevel)` → [`HandleQualityChosen`](code:USettingsWidget::HandleQualityChosen): save, then `SetChosen` on all three rows | Quality option → settings |

#### How it works

**A C++ class with a Blueprint on top** – the logic lives in C++ (`UMenuButtonWidget`) and the look lives in a Widget Blueprint made from it. C++ says "I need a button, a text and a size box"; the Blueprint is where I actually draw them. Every menu button in the game is a copy of that one Blueprint, so fixing or improving the button fixes every button at once.

**BindWidget: the C++ and the Blueprint agree on names** – `UPROPERTY(meta = (BindWidget)) UButton* MainButton;` means "the Blueprint must contain a button called `MainButton`, and this pointer is it". If the Blueprint is missing that widget, or it's named or typed differently, the Blueprint won't compile. That's what I want: the mistake shows up in the editor, not as a crash in the middle of a match.

**Each button has its own settings** – `EditAnywhere` puts the label, width, height, font, glow material and sounds in the Details panel of **each button I place**. So the "SETTINGS" button and the "EXIT" button share all their code but can be different sizes, with different text and sounds.

**Seeing the result in the Designer** – `SynchronizeProperties` is a function Unreal calls in the editor as well as in the game, whenever a property changes. Mine copies the label and font onto the text, and the width and height onto the SizeBox. Without it, every button in the Designer would show the Blueprint's placeholder text and size until I pressed Play.

**Why the size goes on the inner SizeBox** – a SizeBox with a width override **always** uses that width, whatever space its parent gives it. When I first tried to resize buttons by changing their slot on the page, nothing happened, because the SizeBox inside the button kept winning. So instead of fighting the override, the button drives it: `ButtonWidth` and `ButtonHeight` become the SizeBox's overrides. [`SetButtonSize`](code:UMenuButtonWidget::SetButtonSize) does the same at runtime.

**Wire the click once: created is not the same as shown** – a widget is **created once**, but it can be **added to the screen many times**. Settings is the clearest example:

1. First click on Settings: the widget is created, so `NativeOnInitialized` runs (once, ever, for that widget).
2. It's added to the screen, so `NativeConstruct` runs.
3. Close it: it's removed from the screen. It isn't deleted, because the menu keeps a pointer to it for next time.
4. Open it again: it's added again, so `NativeConstruct` runs **again**. `NativeOnInitialized` doesn't.

The buttons inside settings go through the same thing. If the click were bound in `NativeConstruct`, the binding would be added again on every open: by the third open, one click would run the handler three times, with three sounds and the action three times. Binding in `NativeOnInitialized` means exactly one binding for the button's whole life. Each button has its own binding; they don't share one. It's the same lesson as the fade events in Pages & overlays, which are bound once in the menu's construction.

**One highlight for mouse, keyboard and controller** – the glow isn't tied to the mouse at all. Three things can point at a button, and all of them end in the same function:

- **Mouse:** the engine's hover event runs `HandleHovered`, and its only job is to call `FocusButton(true)`. The mouse doesn't light the button up; it moves the focus to it.
- **Stick or arrow keys:** Slate moves focus to the next button by itself.
- **Code:** when a page opens, the page calls `FocusButton()` on its top button.

When focus arrives, by any of those three routes, Slate calls `NativeOnAddedToFocusPath`. That one function plays the hover sound and turns the glow on. When focus leaves, `NativeOnRemovedFromFocusPath` turns it off.

**Why not a separate hover highlight** – a mouse and a controller can point at different buttons at the same moment. With one highlight for hover and another for focus, you could rest the mouse on "Settings" while the controller focus sat on "Multiplayer": two buttons would glow, and pressing A would open Multiplayer, not the one under the mouse. Routing hover through focus means there is only ever **one** highlighted button, it's always the one A or Enter will press, and the highlight code exists in one place.

**Sound when the player points, silence when the code does** – a page opening and focusing its top button isn't the player doing anything, so a "navigate" blip there would sound like a glitch. So `FocusButton` takes `bPlaySound`, which is `false` unless I say otherwise. Hover passes `true`; page code leaves it out.

**How the silence actually works: a note for one event** – the button has a bool, `bSuppressFocusSound`. Think of it as a sticky note that says "skip the sound on the next focus event".

1. Page code calls `FocusButton()`. It writes the note: `bSuppressFocusSound = true`.
2. It calls `MainButton->SetFocus()`. If the button didn't have focus, Slate immediately calls `NativeOnAddedToFocusPath`.
3. `NativeOnAddedToFocusPath` sees the note, skips the sound, and **removes the note**.
4. Back in `FocusButton`, the next line removes the note again: `bSuppressFocusSound = false`.

Step 4 looks pointless, but it covers one case: **the button already had focus**. Then `SetFocus()` changes nothing, Slate sends no focus event, and step 3 never happens. Without step 4 the note would stay stuck on the button. The next time the player **really** hovered it, `NativeOnAddedToFocusPath` would find the old note and skip that sound instead, a silent hover for no reason. Step 4 means that whatever happens inside `SetFocus`, the note is gone by the time `FocusButton` returns, so it can only ever affect the one call that wrote it.

**The click: my own work first, then tell everyone** – `HandleClicked` plays the click sound and **then** broadcasts. `Broadcast` runs every listener straight away, before the next line of `HandleClicked`. A listener might close the overlay this button lives in, or travel to another level, which destroys the button. If the sound came after the broadcast, it would be asking a button that might be gone to play a sound. Playing it first means the button finishes everything it needs to do while it definitely still exists, and handing control to others is the last thing it does.

**Two click events** – `OnMenuButtonClicked` just says "I was pressed". `OnMenuButtonClickedWithLabel` also sends the button's label, so one function can handle many buttons and still know which one was pressed. The virtual keyboard is built on this: every key is a menu button, and they all bind to one [`HandleKeyClicked`](code:UVirtualKeyboardWidget::HandleKeyClicked), which receives the key's label ("A", "B", "7"…) and adds it to the name being typed. Space, delete and done have their own handlers.

**Dynamic or plain delegates** – the button's events are **dynamic** multicast delegates marked `BlueprintAssignable`. Dynamic delegates work with Blueprints (the event shows up in a widget's graph) and bind functions by name, so the function must be a `UFUNCTION` and is bound with `AddDynamic`. That's why every click handler in `MainMenuWidget.h` has `UFUNCTION()` above it. The volume slider uses a **plain** `DECLARE_MULTICAST_DELEGATE`: it's only ever used from the settings widget's C++, plain delegates are a little faster, and they can bind with `AddUObject` or a lambda.

**The slider: showing a value isn't changing it** – the settings widget listens to `OnVolumeChanged` and saves and applies whatever it hears. There are two very different reasons to move the slider:

- **The code is only showing the saved value.** When settings opens, it calls `SetVolume(saved value)` on each row. Nothing has changed, so `SetVolume` doesn't broadcast. If it did, opening settings would re-save and re-apply all three volumes for nothing, and code that reacts to a change by setting the slider again could bounce back and forth forever.
- **The player moved it.** Dragging with the mouse fires the engine slider's `OnValueChanged`, which runs `HandleSliderChanged`; a key or stick press runs `NudgeVolume`. Both broadcast, so the change is saved.

The engine's `USlider::SetValue` is silent itself, so `SetVolume` can use it safely, and `NudgeVolume` has to broadcast by hand after using it.

**Arrow keys change the volume instead of moving focus** – on a controller, the D-pad and stick normally **move focus**. On a slider that would be useless: you could never change the volume. So the slider handles Left and Right itself in `NativeOnKeyDown`, nudges the value by 0.05 and returns `Handled` so Slate doesn't also move focus. The wrapper widget takes focus, not the engine slider inside it, so that these keys arrive in my function. Up and Down aren't claimed, so they still move between the three volume rows.

**Right at full volume passes the key on** – at 100% there's nothing left for Right to do, so it returns `Unhandled`: "I didn't use this, pass it on". Slate then treats it as navigation and moves focus to the right, which is set up to be the Low quality option. Below 100%, Right raises the volume, so the usual way down to the quality options is pressing Down from the SFX slider.

**The quality options: the settings widget owns the tick** – there's only one real graphics setting, so only one row should ever be ticked. Each row only **reports** being chosen by broadcasting its level (0 Low, 1 Medium, 2 High). The settings widget, which owns the real value, saves it and then calls `SetChosen` on **all three** rows from that one value ([`RefreshQualityOptions`](code:USettingsWidget::RefreshQualityOptions)). If each row ticked itself on click, clicking Low then High would leave both ticked, because nothing would tell Low to untick. This is called a single source of truth: one place holds the value, and everything else just displays it.

**Press, then release** – a quality row chooses on mouse **release**, like normal buttons. Mouse down returns `Handled` to claim the press, so it doesn't fall through to anything behind the row, but it doesn't choose anything yet. If you press, change your mind and drag off before letting go, the release happens somewhere else and nothing changes. Only the left mouse button counts.

**The back hint** – [`UBackHintWidget`](code:UBackHintWidget::SynchronizeProperties) is a small strip showing the Backspace icon or the controller's B icon, and a label like "TO RETURN" or "TO CANCEL", set per copy and shown live in the Designer the same way as the button's label. It never takes focus or input; it only tells the player which key goes back.

**Links to other sections**

- **Pages & overlays** (above) – every page and overlay is built from these buttons, and focuses them with `FocusButton()` when it opens.
- **Keyboard & controller navigation** (next) – which button focus moves to when you press a direction.
- **Session search & server browser** – the virtual keyboard: a grid of menu buttons sharing one label handler.
- **Audio** – the hover and click sounds are gameplay tags played through the audio subsystem.

#### Why I designed it this way

- **One button class for the whole game** – a change to how buttons look, sound or behave is made once. The cost is that every button must have the same inner parts, which `BindWidget` enforces.
- **Settings on each copy, preview in the editor** – I build menus by placing and adjusting buttons, and I can see the result without pressing Play.
- **Focus drives the highlight** – one highlight, one sound path and one "what A will press" for all three input devices.
- **Bind in `NativeOnInitialized`** – exactly one binding for the widget's whole life, however often an overlay is opened.
- **Finish my own work, then broadcast** – the safe order whenever listeners might destroy the thing that's broadcasting.
- **Silent "show", loud "change"** – setting a widget from saved data must never look like the player changing it.
- **The parent owns shared state** – rows report, the settings widget decides, so the ticks can never disagree with the real setting.

### Keyboard & controller navigation

<figure class="diagram">
  <a href="../../diagrams/ui-nav.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ui-nav.svg" alt="Keyboard and controller navigation in fourteen numbered steps. Fixed pages: 1, by default Unreal guesses the next widget from positions on screen, which was skipping Multiplayer; 2, explicit rules are set with SetNavigationRuleExplicit on each menu button's inner UButton, the widget that has focus, and the list wraps from Exit down to Story and Story up to Exit; 3, the rules are applied on the next tick, once the Slate widgets exist, with BuildNavigation on each button; 4, the page's top button is focused so a controller has somewhere to start. A page that changes: 5, whenever the name bar appears or hides, a letter is typed, the session list refreshes or the page opens, WireMultiplayerPageNavigation runs again; 6, Right from Create Lobby goes to the bar if it is up, otherwise to the first session, otherwise Stop; 7, while the name is empty Create Lobby is disabled, so the bar's Left rule is Stop and focus stays on the bar; 8, every session entry's Left goes to the bar if it is up, otherwise to Create Lobby, including new entries after each refresh. Settings tabs: 9, on the keyboard and controller tabs the settings panel has keyboard focus, so arrows, LB and RB change tab and B closes it; 10, the next tab is (index + delta + 3) % 3, so LB on tab 0 gives 2 and RB on tab 2 gives 0; 11, on the audio and video tab, the next tick wires the sliders and focuses the master slider; 12, RB pressed on a slider isn't handled by the slider, so it passes up through the AV page to the settings widget, which calls ChangeTab and returns Handled. Grids: 13, the shop's SetNav helper takes the current item then where Up, Down, Left and Right go, and nullptr means set no rule for that direction; 14, the shop's default focus turns the sound flag on, focuses, and turns it off, which is safe because focusing is synchronous, and SetUserFocus moves the controller user's focus too." /></a>
  <figcaption>Fixed pages get explicit rules once; the multiplayer page is rewired on every change; keys the focused widget doesn't want travel up to a parent; grids are wired one line per item.</figcaption>
</figure>

#### What it does

Every menu in the game can be used without a mouse. Press a direction on a keyboard or controller and the highlight moves to the button you'd expect, wraps from the bottom of a list back to the top, never lands on a greyed-out button and never disappears. LB and RB switch settings tabs, B goes back or closes, and screens that change while you're on them, like the server list or the session-name bar, keep their navigation correct as they change.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Spatial guess | Unreal's default: the widget roughly in that direction on screen | Engine |
| 2 | Explicit chain | `SetNavigationRuleExplicit(direction, target)` on each button's `GetMainButton()` | Main menu ([`NativeConstruct`](code:UMainMenuWidget::NativeConstruct)) |
| 3 | Apply next tick | `SetTimerForNextTick` → set the rules → `BuildNavigation()` on each button | Main menu |
| 4 | Focus a button | `FocusButton()` on the current page's top button | Main menu |
| 5 | Something changed | Bar shown or hidden, a letter typed ([`NewSessionNameTextChanged`](code:UMainMenuWidget::NewSessionNameTextChanged)), list refreshed, page opened → [`WireMultiplayerPageNavigation`](code:UMainMenuWidget::WireMultiplayerPageNavigation) | Main menu |
| 6 | Right from Create Lobby | Bar if it's up, otherwise the first session, otherwise `Stop` | Main menu |
| 7 | Never aim at a disabled button | Empty name → Create Lobby disabled → the bar's Left is `Stop` | Main menu |
| 8 | Every session entry | Left → the bar if it's up, otherwise Create Lobby | Main menu |
| 9 | Panel has focus | Keyboard and Controller tabs: `SetKeyboardFocus()` on the settings panel → [`NativeOnKeyDown`](code:USettingsWidget::NativeOnKeyDown) gets arrows, LB, RB and B | Settings |
| 10 | Wrap around | [`ChangeTab`](code:USettingsWidget::ChangeTab): `(CurrentTabIndex + Delta + TabOrder.Num()) % TabOrder.Num()` | Settings |
| 11 | AV tab: slider focus | [`SwitchToTab`](code:USettingsWidget::SwitchToTab) → next tick → [`WireVolumeSliderNavigation`](code:USettingsWidget::WireVolumeSliderNavigation) → `Row_Master->FocusSlider()` | Settings |
| 12 | RB on a slider | Slider's `NativeOnKeyDown` → `Super` → up to the AV page → up to the settings widget → `ChangeTab(1)`, `Handled` | Settings |
| 13 | Grids | [`UShopWidget::SetNav`](code:UShopWidget::SetNav)`(From, Up, Down, Left, Right)` for each item → `BuildNavigation()` | Shop |
| 14 | Silent default focus | [`FocusDefaultItem`](code:UShopWidget::FocusDefaultItem): flag on → `SetKeyboardFocus` and `SetUserFocus(0, …)` → flag off | Shop |

#### How it works

**Spatial and explicit navigation** – out of the box, Unreal uses **spatial** navigation: press Down and it picks whichever focusable widget is roughly below on screen. That's a guess based on positions and sizes, and buttons of different widths, or slightly out of line, can make it pick the wrong one. On my main page it was jumping straight past Multiplayer. **Explicit** navigation removes the guess: `SetNavigationRuleExplicit(EUINavigation::Down, Multi)` says "from here, Down goes to Multiplayer", and `BuildNavigation()` applies it. I use explicit rules on every menu where the layout matters.

**A loop at the ends** – on the main page, Down from Exit goes to Story Mode and Up from Story Mode goes to Exit. The list wraps round, so there's no dead end at the top or bottom, and getting from the last button to the first is one press instead of four.

**The rules go on the widget that holds focus** – the rules are set on `GetMainButton()`, the `UButton` **inside** each `UMenuButtonWidget`, not on the menu button widget itself. The menu button isn't a `UButton`; it's a `UUserWidget` that contains one. There are two reasons this matters:

1. **Slate asks the focused widget where to go.** When you press Down, Slate looks at the widget that currently has focus for its Down rule. `FocusButton()` gives focus to the inner `MainButton` (see Reusable widgets), so that's the widget that must hold the rules.
2. **The target must be able to take focus.** Only the inner button is focusable (`MainButton->IsFocusable = true`). The wrapper isn't. A rule pointing at a wrapper would send focus to something that can't accept it, and the press would do nothing.

**Why the rules wait a tick** – in `NativeConstruct` the buttons already exist as UMG objects, but the **Slate** widgets underneath them, the real on-screen widgets that focus and navigation work on, aren't built until the menu has been laid out. That happens by the next frame. So the wiring runs in `SetTimerForNextTick`, once there's something real for the rules to attach to. The settings AV tab has the same problem for a different reason: its page lives in a widget switcher, and a switcher doesn't build a page's Slate widgets until that page is shown. That's why its slider rules are wired on the tick after switching to the tab, not when settings is created.

**A page that changes gets rewired every time it changes** – the main page never changes, so its rules are set once. The multiplayer page changes constantly:

- the session-name bar appears when you press Create Lobby and disappears when you cancel;
- Create Lobby is disabled while the name is empty and enabled as soon as you type;
- the session list is cleared and rebuilt on every search refresh, as brand-new entry widgets that have no rules yet.

Rules written once would point at a bar that's hidden or a session that no longer exists. So everything that changes the page calls `WireMultiplayerPageNavigation()`, which looks at the page **as it is right now** and writes the rules again: the bar opening, every letter typed, the list refreshing, the create flow being reset and the page opening. It's cheap, because it only touches a handful of buttons.

**Right from Create Lobby depends on what's showing** – if the bar is up, Right goes to the bar, because that's what you're filling in. If it isn't, Right goes to the first session in the list. If the list is empty, there's nothing to the right, so the rule is `Stop`: pressing Right deliberately does nothing.

**Never aim a rule at a disabled button** – while the bar is open with an empty name, Create Lobby is disabled (greyed out). A disabled widget can't take focus, and explicit rules **don't check** whether their target is disabled. If the bar's Left rule still pointed at Create Lobby, pressing Left would try to move focus to a button that can't accept it: either nothing would happen, or focus could be lost entirely, leaving nothing highlighted and the controller player stuck. So while Create Lobby is disabled, the bar's Left rule is `Stop`, and focus stays safely on the bar. The moment you type a letter, the page is rewired and Left points at Create Lobby again. The same check is applied to Up from the Tutorial button, which sits below Create Lobby.

**Entering and leaving the list** – Right into the list always lands on the **first** session, because entering a list at the top is predictable, and Up and Down move between entries from there. Leaving is the other way round: you could be on **any** entry when you press Left, so **every** entry gets the same Left rule, back to the bar if it's up, otherwise to Create Lobby. Because entries are new widgets after every refresh, the loop runs over all of them each time.

**Who gets a key: it travels up until someone wants it** – Slate gives a key press to the focused widget first. If that widget doesn't handle it (it calls `Super` or returns `Unhandled`), the key travels **up through its parents** until one returns `Handled`. Settings is built on this:

- On the Keyboard and Controller tabs there's nothing interactive, so the **settings panel itself** takes keyboard focus. Its `NativeOnKeyDown` turns Left, Right, LB and RB into tab changes, and B or Backspace into closing.
- On the AV tab, focus goes to the **Master volume slider**, so the slider gets keys first. It keeps Left and Right for the volume (see Reusable widgets), so on this tab the arrow keys don't change tabs.
- Press **RB** on a slider: the slider doesn't care about RB, so it calls `Super` and the key travels up, through the AV page (which ignores it), to the settings widget. Settings recognises RB, calls `ChangeTab(1)` and returns `Handled`. B travels the same way, which is why B closes settings even while a slider has focus.

One piece of code in the parent handles the shoulder buttons and B for every control inside it, and each control only handles what's special about it.

**Wrapping the tabs: the maths** – there are three tabs: 0 Keyboard, 1 Controller, 2 Audio & Video, so `TabOrder.Num()` is **3**. `%` (modulo) gives the **remainder** after dividing: 7 % 3 = 1, because 3 goes into 7 twice with 1 left over.

- **RB on tab 2:** (2 + 1 + 3) % 3 = 6 % 3 = **0**, so it wraps to the first tab.
- **LB on tab 0:** (0 − 1 + 3) % 3 = 2 % 3 = **2**, so it wraps to the last tab.
- **LB on tab 1:** (1 − 1 + 3) % 3 = 3 % 3 = **0**, a normal step left.

The `+ 3` is there for LB on the first tab. Without it, the sum is −1, and in C++ `-1 % 3` is **−1**, not 2. That would ask for a tab at index −1, which doesn't exist. Adding the number of tabs first keeps the value positive, and it never changes the answer otherwise: adding 3 to a number doesn't change its remainder when you divide by 3.

**Focus after a tab change** – `ChangeTab` gives the panel keyboard focus again after switching, except on the AV tab, where `SwitchToTab` has already arranged for the slider to take it on the next tick. If `ChangeTab` grabbed focus there too, the two would fight over it.

**Grids: one line per item** – the shop is a grid of items, and each one needs up to four rules. Written out like the main page, that's dozens of nearly identical lines. `UShopWidget::SetNav(From, Up, Down, Left, Right)` turns it into one line per item: the first argument is where you **are**, and the next four are where Up, Down, Left and Right **go**, in that order. So `SetNav(ItemB, ItemAbove, ItemBelow, ItemA, ItemC)` reads like a little map of the grid.

**`nullptr` means "no rule", not "can't go"** – for any direction you pass `nullptr`, the helper's `if` just skips it, so no rule is set and that direction keeps whatever it had, usually Unreal's spatial guess. "You can't go this way" is a different thing: a `Stop` rule, as used on the multiplayer page.

**A silent default focus without a stuck flag** – when the shop opens, it focuses its first item without the hover sound, using the same "sticky note" idea as the menu button: turn `bSuppressFocusSound` on, focus, turn it off. That's only safe because focusing is **synchronous**: `SetKeyboardFocus` finishes all its work, including the focus event that would play the sound, before the next line runs. So any sound happens while the flag is on, and the very next line turns it off whether or not a focus event fired. The flag can never be left on to silence a real hover later. The shop sets both keyboard focus and `SetUserFocus(0, …)`, user 0 being the first local player, so the controller's focus moves as well as the keyboard's.

**Links to other sections**

- **Reusable widgets** (above) – focus lives on the menu button's inner `UButton`, and the volume slider keeps Left and Right for itself.
- **Pages & overlays** (above) – every page change and every overlay closing sets focus, so a controller always has a starting point.
- **Session search & server browser** (next) – builds the session entries that are wired here.
- **[The shop](../gas-and-combat/#the-shop-buying-an-item)** – the shop grid and its categories.

#### Why I designed it this way

- **Explicit rules wherever the layout matters** – spatial navigation is fine for simple, evenly spaced layouts, but mine aren't. Explicit rules make every press predictable, and I can test each direction.
- **Rewire on change instead of one clever set of rules** – one function that looks at the page as it is now is easier to get right than rules trying to cover every combination of bar, name and list in advance.
- **`Stop` instead of pointing at something that might be disabled** – a press that does nothing is far better than losing focus, which can leave a controller player stuck.
- **Parents handle shared keys** – LB, RB and B live in the settings widget once, instead of in every slider and tab.
- **A helper for grids** – the shop's wiring reads like a map, so a wrong arrow is easy to spot.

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
