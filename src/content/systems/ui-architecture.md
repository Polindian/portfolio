---
title: "UI Architecture"
summary: "Menus, a live server browser and an in-match HUD in C++ UMG: one page-and-overlay system, reusable widgets, full keyboard and controller support, and a HUD that listens to GAS instead of polling."
order: 5
tags: ["UMG", "C++ widgets", "Focus navigation", "Controller support", "GAS-driven HUD"]
glance:
  - "One page-and-overlay system runs every menu, and every screen works with a mouse, a keyboard or a controller"
  - "The server browser rebuilds every 8 seconds without losing the player's place"
  - "The HUD reads each value once, then listens to the ability system instead of checking every frame"
keyFiles:
  - { path: "Widgets/MainMenuWidget.cpp", note: "Pages, overlays, server browser" }
  - { path: "Widgets/MenuButtonWidget.cpp", note: "Reusable button" }
  - { path: "Widgets/SettingsWidget.cpp", note: "Tabs, sliders, quality options" }
  - { path: "Widgets/SessionSearchBarWidget.cpp", note: "Name bar, keyboard vs controller" }
  - { path: "Widgets/LeaderboardWidget.cpp", note: "Leaderboard overlay" }
  - { path: "Widgets/AbilityGauge.cpp", note: "Ability icons and cooldowns" }
  - { path: "Widgets/ValueGauge.cpp", note: "Health and mana bars" }
status: draft
---

## Features

### Page & overlay system

<figure class="diagram">
  <a href="../../diagrams/ui-pages.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ui-pages.svg" alt="The page and overlay system in fourteen numbered steps. Changing page: 1, a click calls GoToPage, which is ignored if a fade is already running, makes the full-screen fade image visible and plays FadeOut; 2, when the screen is black, OnFadeOutFinished switches the widget switcher to the new page, focuses its top button, updates the page ambience and starts a hold timer; 3, after 0.35 seconds OnFadeHoldFinished plays FadeIn; 4, HideFadeImage hides the image so clicks reach the page again. Overlays on top: 5, SettingsClicked creates the settings widget only the first time and binds its closed event once; 6, AddToViewport with ZOrder 10 draws it on top, and pop-ups use 20; 7, the menu behind is set to HitTestInvisible so the mouse can't reach it; 8, closing sets the menu back to SelfHitTestInvisible and focuses the button that opened the overlay, using LeaderboardOpener. One reusable pop-up: 9, OpenGeneralMenu creates it once, puts it on layer 20 and freezes the menu; 10, OpenMenu sets the message and buttons, focuses No or Continue on the next tick, clears its closed event and returns it; 11, the caller adds a lambda, and CloseMenu removes the pop-up and broadcasts the result so only that lambda runs. Back button and in-match layers: 12, NativeOnKeyDown sends B or Backspace to the waiting overlay's cancel first, otherwise goes back a page, and returns Handled; 13, in a match the HUD sits under banners at 150, match stats at 160, the pause menu at 200 and the loading screen at 1000; 14, ToggleGameplayMenu disables the hero's input and switches to Game and UI input mode, while the world keeps running. Links: reusable widgets, keyboard and controller navigation, session search and the leaderboard overlay." /></a>
  <figcaption>Pages swap inside one widget switcher while the screen is black; overlays are separate widgets drawn on top, and the menu behind them is frozen until they close.</figcaption>
</figure>

<div class="media-grid">
<figure class="media">
  <video controls playsinline preload="none" poster="../../media/clips/UI1_menu-tour.jpg" aria-label="The menus: intro credit, main menu and the settings overlay."><source src="../../media/clips/UI1_menu-tour.mp4" type="video/mp4"></video>
  <figcaption><span class="sound">With sound</span>The menus: intro credit, main menu and the settings overlay.</figcaption>
</figure>
<figure class="media">
  <video data-loop muted loop playsinline preload="none" poster="../../media/clips/UI2_settings-overlay.jpg" aria-label="Settings opens as an overlay over the page and closes back to it."><source src="../../media/clips/UI2_settings-overlay.mp4" type="video/mp4"></video>
  <figcaption>Settings opens as an overlay over the page and closes back to it.</figcaption>
</figure>
</div>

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

<div class="media-grid">
<figure class="media">
  <a href="../../media/shots/UI3_menubutton-designer.jpg" target="_blank" rel="noopener"><img src="../../media/shots/UI3_menubutton-designer.jpg" alt="The MenuButton_WBP widget in the UMG Designer: a button with the text Button, and its hierarchy RootSizeBox, MainButton, ButtonRetainer, ButtonText." loading="lazy" /></a>
  <figcaption>MenuButton_WBP in the UMG Designer.</figcaption>
</figure>
<figure class="media">
  <a href="../../media/shots/UI3_menubutton-audio.jpg" target="_blank" rel="noopener"><img src="../../media/shots/UI3_menubutton-audio.jpg" alt="Details panel for Menu Button: Button Label, Hover Gradient Material M_HoverTexture, width 300, height 80, text colours, and Audio with Hovered Sound Tag audio.ui.navigate.main." loading="lazy" /></a>
  <figcaption>Its exposed settings: label, hover material, size, colours and the hover and click sound tags.</figcaption>
</figure>
</div>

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

<div class="media-grid">
<figure class="media">
  <a href="../../media/shots/UI_settings-keyboard.jpg" target="_blank" rel="noopener"><img src="../../media/shots/UI_settings-keyboard.jpg" alt="The settings overlay on the keyboard tab, listing movement, light attacks, heavy attacks, consumables and upgrading bindings." loading="lazy" /></a>
  <figcaption>Rebindable keyboard and controller inputs in settings.</figcaption>
</figure>
<figure class="media">
  <video data-loop muted loop playsinline preload="none" poster="../../media/clips/UI9_tutorial-book.jpg" aria-label="Paging through the tutorial book."><source src="../../media/clips/UI9_tutorial-book.mp4" type="video/mp4"></video>
  <figcaption>Paging through the tutorial book.</figcaption>
</figure>
</div>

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

<figure class="diagram">
  <a href="../../diagrams/ui-sessions.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ui-sessions.svg" alt="Session search and the server browser in fifteen numbered steps. Create a lobby: 1, the first press of Create Lobby shows the name bar and focuses it, disables and dims Create Lobby, and rewires the page's navigation; 2, the bar's NativeOnPreviewKeyDown sees Enter or A before the bar button can turn them into a click, so Enter starts typing in the text box and A opens the on-screen keyboard; 3, when the name changes, OnSearchTextChanged calls NewSessionNameTextChanged, which enables Create Lobby when the name isn't empty and rewires navigation; 4, the second press checks the name is at most 12 characters and contains no blocked words, asks the game instance to create and join the session, and shows the waiting overlay with CREATING LOBBY and CancelSessionCreation bound to Cancel. On-screen keyboard: 5, OpenVirtualKeyboard creates it once, adds it at layer 10, freezes the menu, starts from the bar's text and focuses the home key next tick; 6, every key calls HandleKeyClicked with its label, X deletes, B cancels, it stops at its own limit of 20, and spaces can't start the name; 7, Done broadcasts the trimmed text, SetTextFromKeyboard sets the bar and broadcasts the change itself, and the menu checks the length and words again. The lobby list: 8, every 8 seconds the game instance searches and calls UpdateLobbyList; 9, it saves the session ID of the row with focus, then ClearChildren throws the old rows away; 10, it sorts the results by session ID so the order never shuffles, builds a new row per lobby, tints the selected one and remembers the focused one; 11, if the selected lobby has gone it clears the selection and disables Join, rewires navigation and refocuses the remembered row silently. Select, join, cancel: 12, SessionEntrySelected stores the ID, enables Join and tints exactly one row; 13, JoinSessionWithId starts the join and shows JOINING SESSION with CancelSessionJoin bound to Cancel; 14, B calls TriggerCancel, which presses the Cancel button, so whichever cancel is bound runs; 15, JoinSessionFailed shows a pop-up, returns to the list and restarts the search. Focus is where the controller highlight is; selected is the lobby Join will join; both are found again by session ID after every rebuild." /></a>
  <figcaption>Create a lobby with one two-stage button, type with a keyboard or an on-screen keyboard, and pick from a list that is rebuilt every 8 seconds without losing your place.</figcaption>
</figure>

<figure class="media">
  <video data-loop muted loop playsinline preload="none" poster="../../media/clips/OB3-UI5_browser-join.jpg" aria-label="The selected lobby keeps its place through a refresh, then the player joins."><source src="../../media/clips/OB3-UI5_browser-join.mp4" type="video/mp4"></video>
  <figcaption>The selected lobby keeps its place through a refresh, then the player joins.</figcaption>
</figure>

#### What it does

The multiplayer page is where you create or find a match. Pressing Create Lobby opens a name bar; keyboard players type straight into it, controller players get an on-screen keyboard. Names over 12 characters or containing blocked words are refused with a pop-up. While the lobby is being made, a waiting screen shows "CREATING LOBBY" with a Cancel button. Next to it, a list of open lobbies refreshes every 8 seconds: you can move through it with a controller, select one (it's tinted) and press Join, and the refresh never moves the highlight or changes your selection, unless that lobby has closed. It's the most complex screen in the game, because the page changes under the player while they're using it.

#### The short version

Three ideas explain the whole page:

1. **Focus and selected are different.** Focus is where the controller highlight is: pressing A acts on it. Selected is the lobby you clicked, the one Join will join. You can select a lobby and then move focus to the Join button.
2. **The list is thrown away and rebuilt on every refresh**, so anything attached to the old rows, the highlight and the tint, is put back afterwards by matching **session IDs**, which stay the same between searches.
3. **One function owns the page's navigation** and is called after every change: the bar appearing, a letter typed, the list rebuilt.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | First press | [`CreateSessionButtonClicked`](code:UMainMenuWidget::CreateSessionButtonClicked), stage 1: show `SessionNameContainer`, `FocusBar()`, disable and dim Create Lobby, `WireMultiplayerPageNavigation()` | Main menu |
| 2 | Choose how to type | [`USessionSearchBarWidget::NativeOnPreviewKeyDown`](code:USessionSearchBarWidget::NativeOnPreviewKeyDown): Enter → `InputText->SetKeyboardFocus()`; A → `OnVirtualKeyboardRequested` | Name bar |
| 3 | A name arrives | Typing → [`HandleTextChanged`](code:USessionSearchBarWidget::HandleTextChanged) → `OnSearchTextChanged` → [`NewSessionNameTextChanged`](code:UMainMenuWidget::NewSessionNameTextChanged): enable Create Lobby if not empty, rewire | Name bar → main menu |
| 4 | Second press | Stage 2: length check → [`ContainsProfanity`](code:UMainMenuWidget::ContainsProfanity) → `RequestCreateAndJoinSession` → [`SwitchToWaitingWidget`](code:UMainMenuWidget::SwitchToWaitingWidget)`("CREATING LOBBY")` → bind `CancelSessionCreation` | Main menu → game instance |
| 5 | Open the keyboard | [`OpenVirtualKeyboard`](code:UMainMenuWidget::OpenVirtualKeyboard): create once, layer 10, freeze the menu, [`OpenKeyboard`](code:UVirtualKeyboardWidget::OpenKeyboard) with the bar's text | Main menu → keyboard |
| 6 | Type | Every key → [`HandleKeyClicked`](code:UVirtualKeyboardWidget::HandleKeyClicked)`(Label)`; X → delete; B → cancel | Keyboard |
| 7 | Done | [`HandleDone`](code:UVirtualKeyboardWidget::HandleDone) → `OnCommitted` → [`VirtualKeyboardCommitted`](code:UMainMenuWidget::VirtualKeyboardCommitted) → [`SetTextFromKeyboard`](code:USessionSearchBarWidget::SetTextFromKeyboard) → check length and words | Keyboard → main menu |
| 8 | Search | Game instance timer (8 s) → [`FindGlobalSessions`](code:UChrisGameInstance::FindGlobalSessions) → `OnGlobalSessionSearchCompleted` → [`UpdateLobbyList`](code:UMainMenuWidget::UpdateLobbyList) | Game instance → main menu |
| 9 | Note, then clear | Find the row with user focus, save its session ID → `ClearChildren()` | Main menu |
| 10 | Build sorted rows | `Sort` by session ID → a new [`USessionEntryWidget`](code:USessionEntryWidget::InitializeEntry) per lobby → tint the selected ID, remember the focused ID | Main menu |
| 11 | Put your place back | Selection gone → clear it, Join off → `WireMultiplayerPageNavigation()` → [`FocusEntry(false)`](code:USessionEntryWidget::FocusEntry) | Main menu → row |
| 12 | Select a lobby | Row click → [`SessionEntrySelected`](code:UMainMenuWidget::SessionEntrySelected): store the ID, Join on, `SetSelectedVisual` on every row | Row → main menu |
| 13 | Join | [`JoinSessionButtonClicked`](code:UMainMenuWidget::JoinSessionButtonClicked) → `JoinSessionWithId` → `SwitchToWaitingWidget("JOINING SESSION")` → bind `CancelSessionJoin` | Main menu → game instance |
| 14 | B or Cancel | `NativeOnKeyDown` → [`TriggerCancel`](code:UWaitingWidget::TriggerCancel) → the Cancel button's `OnMenuButtonClicked` → whichever cancel is bound | Waiting overlay |
| 15 | Join failed | [`JoinSessionFailed`](code:UMainMenuWidget::JoinSessionFailed) → pop-up → back to the list → `StartGlobalSessionSearch()` | Main menu |

#### How it works

**One button, two stages** – Create Lobby has two jobs depending on whether the name bar is showing. The first press only **reveals** the bar: it focuses it, greys out Create Lobby (disabled and 50% opacity) and rewires the page so the stick can reach the bar. The second press, once there's a name, actually creates the lobby. One button instead of "Create" and "Confirm" keeps the layout simple, and because the button is disabled while the name is empty, the second stage can't happen without a name.

**Checks before anything is sent** – on the second press the name is checked first, in order: at most 12 characters, then no blocked words. If either fails, a pop-up explains why and focus goes back to the bar to fix it; nothing reaches the online services. Only a valid name calls `RequestCreateAndJoinSession` on the game instance (see Networking for what that does).

**The blocked-word check** – `ContainsProfanity` first strips everything that isn't a letter and lowercases the rest, so "B-a-D", "b a d" and "BAD" all become "bad". Then it checks whether any word from a list of about 400 (in `DefaultGame.ini`) appears **anywhere inside** it. That catches disguised words, but it also blocks innocent names that happen to contain a short blocked word: "Assassin" (one of my own heroes), "Classic", "Pass", "Title". This is known as the Scunthorpe problem, and it's on my list to fix.

**Keyboard or controller: catching the key first** – the bar is two widgets in one: an invisible `BarButton`, so the bar can be highlighted like any other button, and the text box, `InputText`. A `UButton` treats Enter and A as "click me": it uses the key up and returns `Handled`, so the key never travels any further. A click also wouldn't say **which** key was pressed, and the bar needs to know: Enter should start typing in the text box, but A, from a controller, should open the on-screen keyboard. So the bar uses `NativeOnPreviewKeyDown`. Normal key events travel **up** from the focused widget to its parents; **preview** events travel **down** from the parents to the focused widget, so the bar, the parent, sees Enter or A **before** its button does, handles it itself and returns `Handled`. No "is this player on a controller?" check is needed: Enter only exists on a keyboard and A only on a controller, so the key itself says which device it came from.

**Telling the page a name has arrived** – the main menu listens to the bar's `OnSearchTextChanged`. Its handler, `NewSessionNameTextChanged`, turns Create Lobby on when there's a name, off when it's empty, and rewires the navigation (the bar's Left rule may only point at Create Lobby while it's enabled; see Keyboard & controller navigation). Typing in the text box fires it through `HandleTextChanged`. The on-screen keyboard sets the text with `SetText`, which doesn't reliably fire the change event, so `SetTextFromKeyboard` broadcasts it **itself**. Without that broadcast, a controller player could type a name and press Done, and Create Lobby would stay greyed out, with no way to create the lobby.

**The on-screen keyboard** – it's an overlay like settings: created once, added at layer 10, with the menu behind frozen (`HitTestInvisible`). It starts from whatever is already in the bar, so reopening it to fix a name keeps what you typed. Every key is a reusable menu button, and they all bind to **one** `HandleKeyClicked`, which receives the key's label ("A", "B", "7"…) through the button's label click event (see Reusable widgets). X deletes, B cancels, space can't start a name, and Done trims trailing spaces, broadcasts the name and closes. The main menu then checks the length and words again, because the keyboard allows up to 20 characters but the bar allows 12. That mismatch means a controller player can type a name that will be refused; giving the keyboard the bar's limit is on my list.

**The waiting overlay: one Cancel button, two jobs** – the same waiting overlay is used for "CREATING LOBBY" and "JOINING SESSION". `SwitchToWaitingWidget` shows it and returns the Cancel button's click event after **clearing** it (the same clear-and-return pattern as the pop-up in Pages & overlays). Creating binds `CancelSessionCreation`; joining binds `CancelSessionJoin`. So the Cancel button always knows the right thing to do **right now**.

**B "presses" the Cancel button** – when B is pressed with the waiting overlay up, `TriggerCancel` broadcasts the Cancel button's own click event instead of calling a cancel function directly. Whatever is bound at that moment runs, so clicking Cancel and pressing B can never behave differently. If B called `CancelSessionCreation` directly, pressing B while **joining** would try to cancel a creation that isn't happening: the overlay would hide, the join would carry on, and a moment later you'd be taken into the lobby you thought you'd cancelled. Every new kind of wait would also need its own branch in B's code. This way, each wait decides its cancel behaviour in one place: the line that opens it.

**Where the list comes from** – the game instance runs a repeating 8-second timer that searches for open sessions and broadcasts the results. The main menu listens, and every broadcast calls `UpdateLobbyList` with the latest results. Searching is the game instance's job because it survives level changes and owns all the online calls; the menu only displays what it's given.

**Rebuild instead of update** – working out which lobbies were added, removed or renamed since the last search would be fiddly and easy to get wrong. `UpdateLobbyList` does something simpler: it throws every row away (`ClearChildren()`) and builds a fresh row for each result. The cost is that anything attached to the old rows is lost, the focus highlight and the selected tint, so the function puts both back:

1. **Write down where you were.** Before clearing, it loops through the old rows, finds the one with focus and saves its **session ID**. Not a pointer: after `ClearChildren()` the old row is gone and soon deleted, and even if it weren't, it's the wrong row, because the new list will have a **new** row for the same lobby. The ID is the same in both lists, so it's the only reliable way to find "the same lobby" again. The selected lobby's ID is already stored in `CurrentSelectedSessionId`, which belongs to the menu rather than to a row, so it survives the clear.
2. **Clear the list.**
3. **Build new rows, sorted.** The results are sorted by session ID first. IDs are long random-looking strings, so this isn't by age; it just makes the order **the same every time**. EOS returns results in any order, so without sorting the lobbies would shuffle every 8 seconds and the one you were about to press would jump somewhere else. For each new row, two questions: is this the **selected** ID? Then tint it and note that the selection still exists. Is it the **focused** ID? Then remember this new row.
4. **Put your place back.** If the selected lobby wasn't in the results, it has closed: the selection is cleared and **Join is disabled**, so you can't try to join a lobby that no longer exists. The navigation is rewired, because the new rows have no rules yet. Then the remembered row gets focus back with `FocusEntry(false)`, silently, because nothing was navigated; a sound every 8 seconds would sound like a fault.

**Why this matters most for controller players** – a mouse player's highlight follows the mouse: move it slightly and hovering focuses whatever is underneath. A controller player has **only** focus. Without the refocus, every refresh would remove the row they were on, leave nothing highlighted and lose their place in the list. One gap remains: if the lobby you're **focused** on closes, there's no row to give focus back to. Falling back to the row in the same position, or to Create Lobby when the list is empty, is on my list.

**Selecting a lobby** – clicking a row sends its session ID to `SessionEntrySelected`, which stores it, enables Join, and calls `SetSelectedVisual` on **every** row, true only for the matching ID, so exactly one row is ever tinted. It's the same idea as the quality options in Reusable widgets: the menu owns the value, and the rows only display it.

**When a join fails** – `JoinSessionFailed` hides the waiting overlay and shows a "COULD NOT JOIN THIS SESSION" pop-up. Closing it returns to the multiplayer page and restarts the search, so the list is fresh.

**Testing without servers** – `PopulateDebugSessionEntries` fills the list with ten fake lobbies, so I can test scrolling and controller navigation through a long list without running ten servers. A flag stops the real search from clearing the fake list.

**Links to other sections**

- **Pages & overlays** (above) – the waiting overlay, pop-ups and the clear-and-return event.
- **Reusable widgets** (above) – the label click event that the on-screen keyboard is built on, and the sticky-note focus sound used by `FocusEntry`.
- **Keyboard & controller navigation** (above) – `WireMultiplayerPageNavigation` and why it never points at a disabled Create Lobby.
- **[Networking](../networking-and-replication/)** – what searching, creating and joining do on EOS and the coordinator, and the bugs that came with them.

#### Why I designed it this way

- **One two-stage Create button** – a simpler layout, and the disabled state makes "create with no name" impossible rather than something to check for.
- **Validate in the UI, before the network** – a bad name costs a pop-up, not a round trip to the online services.
- **Preview key events for the bar** – it's the only point where I can tell Enter from A before the button turns them into a plain click.
- **Rebuild the list, then restore focus and selection by ID** – far simpler than diffing old and new results, and IDs are the one thing that stays the same between searches.
- **Sort the results** – a list that never reorders itself under the player.
- **Cancel through the button** – B and Cancel can never disagree, and each wait sets its own cancel in one line.
- **The game instance searches, the menu displays** – the online logic lives in one place that survives level changes; the menu can be rebuilt freely.

### Leaderboard overlay

<figure class="diagram">
  <a href="../../diagrams/ui-leaderboard.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ui-leaderboard.svg" alt="The leaderboard overlay in thirteen numbered steps. Open: 1, LeaderboardsClicked creates the overlay once, adds it at layer 10, freezes the main menu and remembers which button opened it; 2, FetchLeaderboard sends an HTTP GET to the coordinator's /Leaderboard and returns straight away, because the answer comes later; 3, RebuildFromScratch shows whatever AllEntries already holds, the last answer or nothing on the first open, and the open animation plays; 4, on the next tick the top row is focused. The answer arrives: 5, the coordinator reads its SQLite players table, sorts by wins, then win rate, then K/D, and sends the top 100 as JSON; 6, LeaderboardFetched parses the reply and broadcasts OnLeaderboardFetched with success and the entries; 7, a failed fetch keeps the old board, otherwise SetLeaderboardData copies the entries, sorts them again and rebuilds the rows; 8, focus is put back only if the board is still open and not closing. Rows twenty at a time: 9, AppendPage sets End to the smaller of Next plus 20 and the number of entries, makes rows Next to End minus 1 with rank i plus 1, then sets Next to End; 10, for the mouse, scrolling within 200 pixels of the bottom loads the next page; 11, for a controller, focusing a row within three of the last loaded one loads the next page, because moving down by focus fires no scroll event. One row and closing: 12, InitializeEntry fills the rank, name, wins, win percentage and K/D, uses gold, silver and bronze backgrounds for ranks one to three, and mouse enter moves focus; 13, B calls CloseLeaderboard, which is ignored if already closing, plays the close animation, removes itself and broadcasts OnLeaderboardClosed, and the main menu focuses the button that opened it." /></a>
  <figcaption>The board shows what it already has, asks the coordinator for fresh data, and swaps it in when the answer arrives; rows are made 20 at a time as the player scrolls or moves down.</figcaption>
</figure>

#### What it does

The leaderboard opens from the main page or the multiplayer page. It drops in with a bounce and shows the top 100 players, with each player's rank, name, wins, win percentage and K/D, and gold, silver and bronze rows for the top three. The numbers come from my coordinator server, which records every match result. It can be scrolled with the mouse or moved through row by row with a controller, and B or Backspace sends it back up off the screen, returning the highlight to the button that opened it.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Open the overlay | [`LeaderboardsClicked`](code:UMainMenuWidget::LeaderboardsClicked): create once, `AddToViewport(10)`, freeze the menu → `OpenLeaderboard` | Main menu |
| 2 | Ask the server | [`OpenLeaderboard`](code:ULeaderboardWidget::OpenLeaderboard) → [`FetchLeaderboard`](code:UChrisGameInstance::FetchLeaderboard): HTTP GET to `/Leaderboard`, returns straight away | Leaderboard → game instance |
| 3 | Show last known rows | [`RebuildFromScratch`](code:ULeaderboardWidget::RebuildFromScratch) from `AllEntries` → `PlayAnimation(Anim_Open)` | Leaderboard |
| 4 | Focus the top row | Next tick → [`FocusFirstEntry`](code:ULeaderboardWidget::FocusFirstEntry) | Leaderboard |
| 5 | Server picks the top 100 | Coordinator: read the SQLite `players` table, sort by wins → win rate → K/D, keep 100, send JSON | Coordinator |
| 6 | Read the reply | [`LeaderboardFetched`](code:UChrisGameInstance::LeaderboardFetched): check the response, parse the JSON → `OnLeaderboardFetched(bSuccess, Entries)` | Game instance |
| 7 | Keep or replace | [`HandleLeaderboardFetched`](code:ULeaderboardWidget::HandleLeaderboardFetched): failed → return; otherwise [`SetLeaderboardData`](code:ULeaderboardWidget::SetLeaderboardData): copy, `Sort(FLeaderboardEntry::SortLeaderboard)`, rebuild | Leaderboard |
| 8 | Refocus, if still open | `if (IsInViewport() && !bClosing)` → next tick → `FocusFirstEntry` | Leaderboard |
| 9 | Make the next page | [`AppendPage`](code:ULeaderboardWidget::AppendPage): `End = FMath::Min(NextIndexToLoad + PageSize, AllEntries.Num())`, a row per index, rank `i + 1` | Leaderboard |
| 10 | Mouse: near the end | `OnUserScrolled` → [`HandleScrolled`](code:ULeaderboardWidget::HandleScrolled): within 200 px of the bottom → `AppendPage` | Leaderboard |
| 11 | Controller: near the last row | Row focus → `OnRowFocused` → [`HandleRowFocused`](code:ULeaderboardWidget::HandleRowFocused): within 3 of the last loaded row → `AppendPage` | Row → leaderboard |
| 12 | Fill a row | [`InitializeEntry`](code:ULeaderboardEntryWidget::InitializeEntry): rank, name, wins, win %, K/D, row texture; [`NativeOnMouseEnter`](code:ULeaderboardEntryWidget::NativeOnMouseEnter) → focus | Row |
| 13 | Close | [`NativeOnKeyDown`](code:ULeaderboardWidget::NativeOnKeyDown) → [`CloseLeaderboard`](code:ULeaderboardWidget::CloseLeaderboard) → `Anim_Close` → [`HandleCloseAnimFinished`](code:ULeaderboardWidget::HandleCloseAnimFinished): `RemoveFromParent`, `OnLeaderboardClosed` → `LeaderboardsClosed` focuses the opener | Leaderboard → main menu |

#### How it works

**An overlay like the others** – the leaderboard is opened the same way as settings (see Pages & overlays): created the first time and kept, added at layer 10, with the menu behind it frozen, and the button that opened it remembered so focus can go back to it. The main menu binds `OnLeaderboardClosed` once, when it creates the widget.

**Data that arrives later** – the numbers live on my coordinator server, not in the game, so they're fetched over the internet with an HTTP request. `ProcessRequest()` **sends** the request and returns immediately; it doesn't wait. The answer arrives later, usually within a fraction of a second, and Unreal then calls `LeaderboardFetched`. Waiting for it would freeze the whole game until the server replied, so the board doesn't wait either:

1. `OpenLeaderboard` asks for fresh data, then **straight away** builds rows from whatever `AllEntries` already holds. Because the widget is created once and kept, that's the answer from the last time the board was opened.
2. When the answer arrives, `HandleLeaderboardFetched` swaps the new data in and rebuilds the rows.

The board appears instantly, and the numbers update a moment later if anything changed. On the **first** open, `AllEntries` is still empty, so the board is blank until the first answer arrives. The leaderboard belongs to the main menu, so this also happens on the first open after every return from a match. Keeping the last answer in the game instance, which survives level changes, or showing "LOADING" while the board is empty, is on my list.

**A failed fetch keeps the old board** – if the server doesn't answer, or answers with something unexpected, `LeaderboardFetched` broadcasts `false` and the leaderboard simply returns. A brief internet blip shouldn't wipe out perfectly good data: old but real numbers are more useful than an empty box.

**Refocusing only if the board is still open** – rebuilding replaces every row, so the row that had focus is gone and focus has to be put back. But the answer can arrive **after** the player has closed the board:

1. The player opens the board and presses B straight away. The close animation plays, the board removes itself, and the main menu puts focus back on the Leaderboards button.
2. **Then** the answer arrives.
3. Without the check, `FocusFirstEntry` would take focus away from the main menu's button and give it to a row on a board that's sliding away or already gone, leaving a controller player with nothing highlighted.

`if (IsInViewport() && !bClosing)` means "only put focus back if the board is open and not on its way out".

**Making rows 20 at a time** – the coordinator sends up to 100 players. Creating 100 row widgets at once would be wasted work, because most players only look at the top of the board, so rows are made 20 at a time and more are added just before you reach the bottom. `NextIndexToLoad` is where the next page **starts**; `End` is **one past** the last row of that page. The loop is `i < End`, so it stops **before** `End`. With 45 players:

| Call | `NextIndexToLoad` | `End = Min(Next + 20, 45)` | Rows made |
|---|---|---|---|
| 1 | 0 | 20 | 0 to 19 (20 rows) |
| 2 | 20 | 40 | 20 to 39 (20 rows) |
| 3 | 40 | 45 | 40 to 44 (5 rows) |
| 4 | 45 | 45 | none: `45 < 45` is false |

`FMath::Min` stops the last page at the real end: without it, call 3 would have `End = 60` and try to read players 45 to 59, which don't exist. After every call, `NextIndexToLoad` becomes `End`, ready for the next page.

**Two ways to ask for more** – the mouse and the controller move through the list differently, so there are two triggers:

- **Mouse:** the scroll box's `OnUserScrolled` event fires when the wheel turns or the scroll bar is dragged. When the list is within 200 px of the bottom, the next page is added, early enough that the player never sees the list end.
- **Controller:** moving down row by row moves **focus**, and the list scrolls to keep the focused row visible, but that kind of scrolling doesn't fire `OnUserScrolled`. So each row broadcasts its index when it gets focus, and when you're within 3 rows of the last loaded one, the next page is added.

**The data keeps raw counts** – `FLeaderboardEntry` stores wins, losses, kills and deaths, not the win percentage and K/D shown on screen. Those are worked out when needed, and rounded only for display. Sorting needs the true values: two players at 67.2% and 67.7% would both show "67%", but they shouldn't be ranked as equal.

**Decimals and dividing by zero** – `GetWinRate` turns the wins into a decimal (`(float)Wins`) before dividing. With whole numbers, C++ doesn't round, it **chops off** everything after the decimal point: 26 kills / 10 deaths would be 2, not 2.6. For win rate it's worse: wins can never be more than games played, so the answer is always below 1 and would be chopped to 0. Everyone who had lost even once would show 0%. Both functions also check for zero first. Dividing a whole number by zero crashes the game, and dividing a decimal by zero gives "infinity" or "not a number" (NaN), which would show on screen as "inf" or "nan%" and break the sort, because NaN isn't bigger or smaller than anything. So a player with no games has a 0% win rate, and a player with no deaths has a K/D equal to their kills.

**How players are ranked** – `SortLeaderboard` is a comparison function: it returns true when A should be placed above B. It works like a referee with three rules, in order:

1. More wins is higher.
2. If wins are equal, a higher win percentage is higher.
3. If that's equal too, a higher K/D is higher.

If all three are equal, it says neither is higher, and the sort doesn't promise which comes first, so two identical players could swap places between opens. A final tie-breaker that's never equal, such as the name, is on my list.

**Why the list is sorted twice** – the coordinator sorts the players with the same three rules before sending them, and the game sorts them again in `SetLeaderboardData`. They're sorted for different reasons:

- **The server has to sort** to know **which** 100 players to send. You can't pick the top 100 without putting everyone in order first.
- **The widget sorts so it never depends on where its data came from.** I built and tested the leaderboard with fake data first, using `PopulateDebugEntries` to fill it with 20 fake players, before real match results were plugged in. `SetLeaderboardData` was written as the one way to give the board its data ("hand it the full dataset and it pages through it"), so the debug fill, the server and anything I add later all go through it, and the widget makes sure the order is right itself. Sorting 100 rows costs nothing.

The cost is that the ranking rules exist in two places, in C++ and in Python, so changing them means changing both.

**The rank comes from the row's position** – the data has no rank in it. `AppendPage` gives each row `i + 1`, its position in the sorted list: index 0 is rank 1. That's why the sort matters so much. Without it, whoever happened to be first in the data would get rank 1 and the gold row, not the best player. `InitializeEntry` then formats the row: `%02d` prints the rank as two digits (01, 02…), the win rate is rounded to a whole percent, and K/D is shown to two decimal places. Ranks 1, 2 and 3 get the gold, silver and bronze backgrounds.

**One highlight for every device** – like the menu button, a row doesn't light up on mouse hover by itself. `NativeOnMouseEnter` gives the row **focus**, and the glow is turned on in `NativeOnAddedToFocusPath`, so the mouse and the controller always highlight the same row (see Reusable widgets). That same focus event is what reports the row's index for the controller paging trigger.

**Closing, once** – B and Backspace are handled by the leaderboard itself: the focused row doesn't use them, so they travel up to the leaderboard's `NativeOnKeyDown` (see Keyboard & controller navigation). `CloseLeaderboard` sets `bClosing` and ignores any further presses, so mashing B can't restart the close animation. When the animation finishes, the board removes itself and broadcasts `OnLeaderboardClosed`; the main menu unfreezes and focuses the button that opened it.

**Your own row, not finished yet** – each row has a `LocalPlayerHighlight` image to make your own entry stand out, but `AppendPage` always passes `false`, so it never shows. To finish it, the game has to know which entry is **you**. Names won't do it, because two players can share a name and names can change. Each player's EOS product user ID can: the coordinator already stores it as the key for every player, so it only needs to send it with each entry, and the row compares it with the logged-in player's ID. If you're outside the top 100, the server could also send your own rank to pin at the bottom.

**Links to other sections**

- **Pages & overlays** (above) – create once, freeze the menu, return focus to the opener.
- **Reusable widgets** (above) – the focus-driven highlight the rows share.
- **Session search & server browser** (above) – the same rebuild-and-refocus idea on a list that refreshes every 8 seconds.
- **Online backend** – the coordinator, the SQLite database and how match results are recorded.

#### Why I designed it this way

- **Show what I have, then update** – the board opens instantly instead of waiting on the network, and a failed request leaves good data on screen.
- **Check the board is still open before refocusing** – an answer that arrives late must never steal focus from the menu.
- **Page the rows** – the board only pays for what the player looks at, and it keeps working if the 100-player limit ever goes up.
- **Two paging triggers** – the mouse scrolls; a controller moves focus. Each needs its own signal.
- **Raw counts, rounding only for display** – the sort always works with the true values.
- **One way in for data, sorted on arrival** – I could build and test the board with fake data first, and it never depends on its source being sorted.

### HUD bound to GAS

<figure class="diagram">
  <a href="../../diagrams/ui-hud.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ui-hud.svg" alt="The HUD bound to GAS in sixteen numbered steps. Built once per match: 1, SpawnGameplayWidget creates the HUD for the local player only, adds it to the screen and configures the abilities; 2, the HUD's NativeConstruct finds the hero's ability system component; 3, each bar and stat reads its value now and then subscribes to that attribute's change event; 4, the ability list adds one gauge per ability, using the ability's class default object, with its icon from a data table, and each gauge subscribes to four ability system events. Numbers change: 5, the server changes Health, which replicates to the client, where OnRep_Health calls GAMEPLAYATTRIBUTE_REPNOTIFY; 6, the attribute's change event fires with the new value, not the damage; 7, ValueChanged uses the cached max and MaxValueChanged the cached value, and SetValue redraws the percentage and the text; 8, overhead bars show a yellow trail that waits half a second then drains, and the level gauge eases towards a target set by events. A cooldown: 9, pressing the key predicts the ability on your PC, CommitAbility spends mana and starts the cooldown, and AbilityCommittedCallbacks tells every gauge; 10, each gauge checks whether the committed ability instance's class default object is its own; 11, it asks the ability for the remaining time and duration, and on a client, where the cooldown effect hasn't arrived yet, falls back to the configured duration; 12, StartCooldown refuses zero, starts a one-shot finish timer for the end and a repeating 0.1 second update timer for the number and sweep. Everything else: 13, mana changes grey out an icon that can't be afforded, levelling up updates the pips, cost and cooldown, and upgrade points show a glow; 14, at round start the server removes cooldowns and applies the heavy ability cooldowns, and the HUD calls ResetAllCooldowns and StartRoundCooldown; 15, the crosshair shows while its gameplay tag count is above zero and centres itself using the viewport scale; 16, the same value gauge is used over every other hero's head, with the trail on and team colours, and hidden on your own. The one idea: widgets read once and then listen for events; abilities never know the HUD exists." /></a>
  <figcaption>Every part of the HUD reads its starting value once, then listens to the ability system and only redraws when told; a cooldown runs from the commit event to two timers.</figcaption>
</figure>

<figure class="media">
  <video data-loop muted loop playsinline preload="none" poster="../../media/clips/UI7_hud-live.jpg" aria-label="The HUD reacting live: health, mana and cooldowns."><source src="../../media/clips/UI7_hud-live.mp4" type="video/mp4"></video>
  <figcaption>The HUD reacting live: health, mana and cooldowns.</figcaption>
</figure>

#### What it does

During a match, the HUD shows your health and mana bars with their numbers, your stats (attack damage, armour, move speed, intelligence, strength), your level and experience, and one icon per ability. Each icon shows its mana cost, a sweep and countdown while it's on cooldown, how many times it has been levelled, a greyed-out look when you can't afford it, and a glow when you have an upgrade point to spend. A crosshair appears while you're aiming, and every other hero has a small health and mana bar over their head, green for teammates and red for enemies, with a yellow "damage trail" that shows how much they just lost.

#### The short version

Nothing on the HUD checks a value every frame. Each part reads its starting value **once**, then **subscribes to an event** on the hero's Ability System Component (ASC) and only redraws when that event fires: an attribute changing, an ability being committed, a tag being added. The abilities never know the HUD exists; they change attributes, commit and add tags, and the widgets listen.

#### Step by step

The numbers match the diagram.

| # | Step | Calls, in order | Where |
|---|---|---|---|
| 1 | Create the HUD | [`SpawnGameplayWidget`](code:AChrisPlayerController::SpawnGameplayWidget): local player only → `CreateWidget` → `AddToViewport` → `ConfigureAbilities` | Player controller |
| 2 | Find the hero's ASC | [`UGameplayWidget::NativeConstruct`](code:UGameplayWidget::NativeConstruct) → `GetAbilitySystemComponent(GetOwningPlayerPawn())` | HUD |
| 3 | Bars and stats | [`SetAndBoundGameplayAttribute`](code:UValueGauge::SetAndBoundGameplayAttribute) / [`BindToAttribute`](code:UStatsGauge::BindToAttribute): read the value → subscribe to its change event | Bars, stats |
| 4 | One gauge per ability | [`UAbilityListView::ConfigureAbilities`](code:UAbilityListView::ConfigureAbilities): `AddItem(ability CDO)` → [`AbilityGaugeGenerated`](code:UAbilityListView::AbilityGaugeGenerated): icon from a data table → [`UAbilityGauge::NativeConstruct`](code:UAbilityGauge::NativeConstruct): subscribe to four ASC events | Ability list |
| 5 | Server changes Health | Damage on the server → Health replicates → `OnRep_Health` → `GAMEPLAYATTRIBUTE_REPNOTIFY` | Server → client |
| 6 | Change event fires | `GetGameplayAttributeValueChangeDelegate(Health)` broadcasts the new value | ASC |
| 7 | Redraw the bar | [`ValueChanged`](code:UValueGauge::ValueChanged) or [`MaxValueChanged`](code:UValueGauge::MaxValueChanged) → [`SetValue`](code:UValueGauge::SetValue): percentage and "75/100" | Bar |
| 8 | Trail and smoothing | [`UValueGauge::NativeTick`](code:UValueGauge::NativeTick) drains the yellow trail; [`ULevelGaugeWidget::NativeTick`](code:ULevelGaugeWidget::NativeTick) eases towards the target set by [`UpdateGauge`](code:ULevelGaugeWidget::UpdateGauge) | Bars, level |
| 9 | Commit on your PC | Key press → the ability predicts → `CommitAbility` (mana, cooldown) → `AbilityCommittedCallbacks` | Ability system |
| 10 | Is it mine? | [`AbilityCommitted`](code:UAbilityGauge::AbilityCommitted): `Ability->GetClass()->GetDefaultObject() == AbilityCDO` | Every ability gauge |
| 11 | How long? | `GetCooldownTimeRemainingAndDuration` → 0 on a client → `GetCooldownDurationFor(AbilityCDO, ASC, Level)` | Ability gauge |
| 12 | Two timers | [`StartCooldown`](code:UAbilityGauge::StartCooldown): refuse ≤ 0 → finish timer once ([`CooldownFinished`](code:UAbilityGauge::CooldownFinished)) + update timer every 0.1 s ([`UpdateCooldown`](code:UAbilityGauge::UpdateCooldown)) | Ability gauge |
| 13 | Icon state | Mana → [`UpdateCanCast`](code:UAbilityGauge::UpdateCanCast); level up → [`AbilitySpecUpdated`](code:UAbilityGauge::AbilitySpecUpdated); points → [`UpgradePointUpdated`](code:UAbilityGauge::UpgradePointUpdated) | Ability gauge |
| 14 | Round start | Server: `ResetAllCooldowns`, `ApplyHeavyAbilityCooldowns` → HUD: [`ResetAllCooldowns`](code:UGameplayWidget::ResetAllCooldowns) → [`StartRoundCooldown`](code:UAbilityGauge::StartRoundCooldown) on each gauge | Server, HUD |
| 15 | Crosshair | [`UCrosshairWidget::NativeConstruct`](code:UCrosshairWidget::NativeConstruct): `RegisterGameplayTagEvent(crosshair tag)` → [`CrosshairTagUpdated`](code:UCrosshairWidget::CrosshairTagUpdated); tick → [`UpdateCrosshairPosition`](code:UCrosshairWidget::UpdateCrosshairPosition) | Crosshair |
| 16 | Overhead bars | [`ConfigureOverheadStatusWidget`](code:AChrisCharacter::ConfigureOverheadStatusWidget) → [`ConfigureWithASC`](code:UOverheadStatsGauge::ConfigureWithASC) (trail on) → [`ConfigureTeamColor`](code:UOverheadStatsGauge::ConfigureTeamColor) | Every other hero |

#### How it works

**Only on your screen** – the HUD is created by your player controller, and only if it's the local one (`IsLocalPlayerController()`). The dedicated server and other players' machines never build your HUD (see [Authority model](../networking-and-replication/#authority-model)).

**Read once, then listen** – every gauge does two things when it's set up, in this order:

1. **Read the value now**, with `GetGameplayAttributeValue`, and draw it.
2. **Subscribe** to that attribute's change event, so it's told about every change from then on.

The order matters. The change event only fires when the value **changes**; if a gauge only subscribed, it would show the Blueprint's placeholder until the first change, and something like max health might not change for a whole match.

**Why events instead of checking every frame** – a **tick** is one update of the game loop, normally once per frame, so about 60 times a second. A player can go a long time without taking damage or spending mana, and checking every bar 60 times a second would be wasted work. With events, a bar costs nothing until its number changes. It's also always right: the event sends the **new value**, and the bar simply draws `value ÷ max`. It never subtracts damage itself, so it can't drift out of step with the real number.

**How a client hears about a change** – health is changed on the server, which is the authority. The new value replicates down to your machine, where your attribute set's `OnRep_Health` runs `GAMEPLAYATTRIBUTE_REPNOTIFY`. That macro tells the ASC, and the ASC fires the change event the HUD subscribed to. So the same HUD code works on a listen server, a client or in single player: it only ever listens to the ASC.

**Why the gauge caches both numbers** – "cached" means a saved copy of the latest value, so it doesn't have to be fetched again. Each change event only carries **one** number: the health event carries the new health, the max-health event carries the new max. Drawing the bar needs both, so the gauge keeps the latest of each. When Iron Clad raises max health from 100 to 200, `MaxValueChanged` arrives with 200, combines it with the cached health (say 70) and draws 70/200: the bar gets shorter, because only an effect that changes Health itself can raise your health.

**The damage trail** – the overhead bars have two bars stacked: a yellow one behind and the real red one in front, with the red bar's background made transparent so the yellow shows through. When health drops, the red bar snaps down straight away and the yellow stays where it was, so the gap shows exactly how much was lost. The yellow waits 0.5 s, then drains at 40% of the bar per second until it meets the red. Another hit before it starts draining restarts the 0.5 s wait. Heals are handled differently depending on where they land:

- **A heal below the yellow bar:** the red creeps up and the yellow keeps draining down until they meet.
- **A heal above the yellow bar:** the yellow snaps up to it, so there's never a yellow trail for healing.

Draining needs a little movement every frame, so this is one of the few places the HUD ticks on purpose. The first line of `NativeTick` returns straight away when there's nothing to drain. Your own HUD bar has the trail turned off; it's switched on for the overhead bars.

**The level gauge eases** – experience changes arrive as events, which set a **target** percentage; the gauge's tick then eases the displayed value towards it with `FInterpTo`, which slows down as it gets close, so the ring fills smoothly instead of jumping.

#### Cooldowns, step by step

This is the most involved part of the HUD, because it crosses the ability system, prediction and two timers.

**1. Each ability gets a gauge, built from its CDO.** Unreal keeps one **Class Default Object** for every class: a template holding its default values, and there's only ever one per class. When the match starts, the player controller hands the HUD the hero's list of ability **classes**, and the ability list view adds each class's CDO as a list item. A list view needs one object per row, the CDO is always available, and it holds everything the icon needs before you've ever cast the ability: its cost, its cooldown effect and its class. Each row becomes a `UAbilityGauge`, which looks up its icon in a data table and stores the CDO as `AbilityCDO`.

**2. Each gauge subscribes to four events on the ASC:**

- **an ability was committed** (`AbilityCommittedCallbacks`), which starts its cooldown;
- **an ability's spec changed** (`AbilitySpecDirtiedCallbacks`), for example it was levelled up;
- **mana changed**, so it can grey itself out when you can't afford it;
- **upgrade points changed**, so it can glow when you can level it.

**3. You press the key, and the ability commits on your machine.** Abilities are predicted (see [GAS over the network](../networking-and-replication/#gas-over-the-network)): your PC runs the ability straight away without waiting for the server. Part of that is `CommitAbility`, the moment the ability pays its mana and starts its cooldown. The ASC then fires `AbilityCommittedCallbacks`.

**4. Every gauge hears about it, and each checks whether it's theirs.** The commit event goes to all of the gauges, and it passes the ability **instance**: the actual object running the ability for your hero. Your abilities are instanced, so that's a separate object from the CDO, and comparing the two directly would never match. So each gauge asks the instance for its class, then for that class's CDO, and compares that with its own: `Ability->GetClass()->GetDefaultObject() == AbilityCDO`. Only the gauge for that ability carries on.

**5. It asks how long the cooldown is, and on a client gets 0.** The gauge asks the ability for the cooldown time remaining and its full duration. Against the dedicated server, both came back as 0 at that moment: the commit had happened on your machine, but the cooldown effect it reads was still on its way from the server. Your PC runs ahead of the server; that's the point of prediction. So when the answer is 0, the gauge works out the duration itself from the ability's cooldown effect at its current level (`GetCooldownDurationFor`) and uses that.

**6. The bug this fixed** – before that fallback, the 0 went straight into the timers. A timer set to fire after 0 seconds never fires at all, so the "cooldown finished" timer never ran, and nothing ever stopped the countdown. Meanwhile the update timer kept subtracting 0.1 every 0.1 s, so the counter went 0, −0.1, −0.2, … forever, but only when playing against the dedicated server. There are now two fixes: the fallback above gives the gauge a real duration, and `StartCooldown` refuses to start at all if either number is 0 or less, and just shows the ability as ready.

**7. Two timers run the cooldown.**

- **The finish timer** fires **once**, after the full time remaining, and runs `CooldownFinished`: the counter is hidden and the icon goes back to ready.
- **The update timer** repeats every 0.1 s and runs `UpdateCooldown`: it takes 0.1 off the time remaining, updates the number (whole seconds above 1, two decimals below 1) and moves the sweep on the icon's material.

The finish timer is what decides when the ability is **ready**; the update timer is only the display. So even if the countdown's own arithmetic were slightly off, the icon would still become ready at exactly the right moment.

**8. The downside of counting its own copy** – `UpdateCooldown` subtracts 0.1 from its **own copy** of the time instead of asking the ability system how long is really left. That's cheap, but if the real cooldown changes after it starts, the icon doesn't know. If the server rejected the cast and removed the predicted cooldown, or a cooldown-reduction effect landed, the icon would keep counting the old time. Listening for the cooldown tag being removed would fix that; it's on my list.

**The rest of the icon** – the icon's material takes a few numbers and draws everything from them:

- **Can I cast it?** Whenever mana changes, `UpdateCanCast` checks the cost and whether the ability has been learned, and greys the icon out if not.
- **Level up** – when an ability's spec changes, the gauge updates its level pips and recalculates the cost and cooldown shown for the new level.
- **Upgrade glow** – when your upgrade points change, the icon glows if you have a point to spend.
- **Round start** – the server removes every cooldown and puts the heavy abilities back on cooldown, so nobody starts a round with their strongest move ready. When the countdown ends, the HUD calls `StartRoundCooldown` on every gauge to show the same thing.

**The crosshair listens for a tag** – the crosshair appears while the hero has a crosshair **gameplay tag**, and the aiming ability adds that tag to its own character. The ability never touches the HUD: it doesn't need to find the player controller, the HUD or the crosshair widget, and on the dedicated server, which has no HUD, and on skeletons, which have no screen, nothing needs special-casing. Any future aiming ability gets a crosshair just by adding the tag. The widget listens with `RegisterGameplayTagEvent`, which reports the tag's **count**, because the same tag can be added by more than one thing. It shows the crosshair while the count is above 0, so if two things want it and one stops, it stays.

**Centring the crosshair** – the player controller reports the screen size in real pixels (3840 × 2160 on a 4K monitor), but UMG positions widgets in **scaled** units, because it scales the whole interface up on bigger screens so it isn't tiny. So the centre is divided by the viewport scale: on 4K, with a scale of 2, the real centre (1920, 1080) becomes (960, 540) in UMG units. Without the division, the crosshair would land in the bottom-right corner. It only repositions while it's visible.

**Bars over every hero's head** – each character has a widget component that draws a small `UOverheadStatsGauge` above it, using the same value gauge as the HUD, with the damage trail switched on and the text hidden. It's coloured by comparing the character's team with yours: green for teammates, red for enemies. Your own overhead bar is hidden, because you have the HUD.

**Links to other sections**

- **[GAS & combat](../gas-and-combat/)** – the attributes, abilities and cooldown effects the HUD listens to.
- **[GAS over the network](../networking-and-replication/#gas-over-the-network)** – prediction, which is why a client's commit arrives before the cooldown effect.
- **[Challenges & bugs (networking)](../networking-and-replication/#cooldown-counters-ran-into-negative-numbers-on-the-dedicated-server)** – the negative cooldown counter.
- **Pages & overlays** (above) – the layers the HUD sits under: banners, match stats, the pause menu and loading screen.

#### Why I designed it this way

- **Read once, then listen** – the HUD costs nothing while nothing changes, and it can't drift from the real values.
- **The ability system doesn't know about the HUD** – abilities change attributes and add tags; the HUD decides how to show them. The same abilities work on the server, on skeletons and on any machine.
- **Gauges built from CDOs** – one object per ability class, available before the ability has ever run.
- **A fallback duration, and a refusal to start at 0** – prediction means the client can be ahead of the server, so the HUD can't assume the server's data has arrived.
- **A separate finish timer** – the moment an ability becomes ready doesn't depend on the countdown display.
- **Tick only where something animates** – the damage trail, the level ring and the crosshair position tick; everything else waits for events.

## How it connects

<figure class="diagram">
  <a href="../../diagrams/ui-connects.svg" target="_blank" rel="noopener" title="Open full size"><img src="../../diagrams/ui-connects.svg" alt="How the UI connects to the rest of the game. One rule runs across the whole UI: widgets listen and display, and other systems own the data. The gameplay framework's player controllers create the menus, HUD, shop and match stats for each phase, and the game instance survives level travel. The HUD listens to attribute, commit and tag events on the hero's ability system component, and the shop buys through server RPCs. The match stats screen redraws when the replicated stats array arrives, and the HUD exists only on its own player's PC. The game instance logs in, searches for sessions every 8 seconds and fetches the leaderboard, and the menus only show the results. Buttons play sounds by gameplay tag through the audio subsystem, and pages start their own ambience and video. Skeletons wear the same overhead health bar as heroes, coloured by team against the local player. The UI hears about changes through delegates and events, through Client RPCs for phase changes, and ticks only to animate the damage trail, level ring and crosshair." /></a>
  <figcaption>The UI owns almost no game data: it listens to the systems that do, and displays what they tell it.</figcaption>
</figure>

The UI's job is to show what other systems already know and pass the player's choices back to them. It owns almost no game data of its own.

- **[Gameplay framework](../gameplay-framework/)** – the menu and in-match player controllers create the right widgets for each phase: menus, HUD, shop, match stats, banners and the pause menu. The game instance survives level travel, so it owns everything that must outlive a menu: login, session search, the leaderboard fetch and the black cover shown while the arena loads.
- **[GAS & combat](../gas-and-combat/)** – the HUD listens to attribute changes, ability commits and gameplay tags on the hero's Ability System Component. The shop buys through server RPCs and waits for the server's answer.
- **[Networking](../networking-and-replication/)** – the match stats screen redraws when the replicated stats array arrives, and the HUD exists only on its own player's PC.
- **[Online backend](../online-backend/)** – the game instance searches for sessions every 8 seconds and fetches the leaderboard from the coordinator; the menus display the results and never talk to the network themselves.
- **Audio** – every button and page plays its sounds by gameplay tag through the audio subsystem, so volume settings and sound choices live in one place; the main and multiplayer pages start their own ambience and background video.
- **AI** – skeletons wear the same overhead health bar as heroes, coloured by team against the local player.

## Built to extend

#### Easy to add today

- **A new menu page** – add it to the widget switcher and send it through `GoToPage`: the fade, input blocking, page sound and default focus come with it.
- **A new overlay or pop-up** – create it once, add it at layer 10, freeze the page behind and remember the opener; a yes/no or notice is one call to `OpenGeneralMenu` with a lambda for the answer.
- **A new button** – place another `UMenuButtonWidget`, set its label, size and sounds in the Details panel, and bind its click. Highlight, sounds and controller support are already built in.
- **A new HUD stat** – one more stats gauge and one `BindToAttribute` call; it updates itself from then on.
- **A new aiming ability** – add the crosshair tag and the crosshair appears; the HUD doesn't change.
- **A new screen with controller support** – explicit navigation rules, `Stop` where a target can be disabled, and focus set when the screen opens; the shop's `SetNav` helper makes grids one line per item.

#### Would need work first

- **More menu features in the main menu widget** – `UMainMenuWidget` is about 1,200 lines and runs pages, the intro, login, ambience, the multiplayer page and the on-screen keyboard. The multiplayer page should become its own class before more is added to it.
- **A focus safety net** – several fixes in this tab are about controller players losing focus. A general backstop, putting focus back on the screen's default button when a controller key reaches the player controller unhandled, would cover cases nobody has found yet.
- **Localisation** – most text is `FText`, but some on-screen messages are made with `FText::FromString` (like "CREATING LOBBY") and the leaderboard formats its numbers with `Printf`, so they can't be translated. Translating the game would need those moved to `LOCTEXT` or string tables and `FText::Format`.
- **Many more leaderboard players** – the board pages 20 rows at a time, but the coordinator sends only the top 100 and there's no "your rank" row yet.

## Challenges & bugs

### The selected graphics option never showed a tick

<figure class="media">
  <video data-loop muted loop playsinline preload="none" poster="../../media/clips/UI11_graphics-tick.jpg" aria-label="Fixed: picking a graphics option moves the tick."><source src="../../media/clips/UI11_graphics-tick.mp4" type="video/mp4"></video>
  <figcaption>Fixed: picking a graphics option moves the tick.</figcaption>
</figure>

- **Symptom** – in settings, none of Low, Medium or High was ever ticked, even after choosing one.
- **Cause** – the settings read the current quality with Unreal's `GetOverallScalabilityLevel`, which returns −1 whenever the individual scalability settings don't exactly match a preset. Almost no real setup matches exactly, so no option ever matched.
- **Fix** – the game stores the chosen quality itself in `UChrisGameUserSettings` and ticks from that value ([`RefreshQualityOptions`](code:USettingsWidget::RefreshQualityOptions)); new players start on Medium with it ticked.
- **Lesson** – show the value you saved, not one worked out backwards from engine state. One stored value is the source of truth for the ticks.

### The server list reshuffled and lost the player's place every refresh

- **Symptom** – lobbies changed position in the list every few seconds, the highlight vanished from under controller players, and a selected lobby lost its tint.
- **Cause** – the list was cleared and rebuilt on every search, EOS returns results in no fixed order, and the rebuilt rows were new widgets that knew nothing about the old focus or selection.
- **Fix** – [`UpdateLobbyList`](code:UMainMenuWidget::UpdateLobbyList) sorts results by session ID, remembers the focused lobby's ID before clearing, then reapplies the tint and refocuses the matching new row silently. The search interval also went from 3 to 8 seconds.
- **Lesson** – if you rebuild widgets, anything attached to them has to be saved by a stable ID and put back.

### Clicks on the quality options were sometimes ignored

- **Symptom** – clicking Low, Medium or High occasionally did nothing.
- **Cause** – the rows moved focus to themselves when the mouse entered them. When the mouse arrived and clicked in the same frame, the focus change swallowed the click.
- **Fix** – the rows handle the mouse themselves: mouse down is claimed, and the choice happens on mouse up with the left button ([`NativeOnMouseButtonUp`](code:UQualityOptionWidget::NativeOnMouseButtonUp)).
- **Lesson** – a focus change and a click in the same frame can fight; decide which one owns the input.

### Controller players were stranded after menus closed

- **Symptom** – after closing the pause menu, controller players had nothing highlighted in the shop or match stats screen; after voting to continue from the shop, players couldn't move in the next round.
- **Cause** – closing a menu didn't give focus back to anything, and the vote left keyboard focus on the shop widget with UI input still active, so movement input never reached the hero.
- **Fix** – closing the pause menu now restores focus to the shop's default item or the match stats Leave button ([`ToggleGameplayMenu`](code:AChrisPlayerController::ToggleGameplayMenu)), and the vote clears keyboard focus and restores game-only input ([`OnContinueClicked`](code:UShopWidget::OnContinueClicked)).
- **Lesson** – every time a screen closes, decide where focus and input go next. "Nowhere" is a bug for controller players.

### The arena appeared for two seconds before the loading screen

<figure class="media">
  <a href="../../media/shots/UI10_loading-screen-hint.jpg" target="_blank" rel="noopener"><img src="../../media/shots/UI10_loading-screen-hint.jpg" alt="The loading screen over the arena with a hint at the bottom." loading="lazy" /></a>
  <figcaption>The loading screen now covers the arena until every player has loaded.</figcaption>
</figure>

- **Symptom** – after hero selection, the arena flashed on screen for about two seconds before the loading screen covered it.
- **Cause** – the loading screen was added by the player controller, but after seamless travel the new controller's `BeginPlay` runs about two seconds after the world is ready, so nothing could cover the arena in between.
- **Fix** – the game instance, which survives travel, adds a black cover widget on `PostLoadMapWithWorld`, the moment the new world exists ([`HandlePostLoadMap`](code:UChrisGameInstance::HandlePostLoadMap)). It sits above the loading screen and removes itself after four seconds. A follow-up limited it to arena loads, because the event fires on every map load, including menus and lobbies.
- **Lesson** – during level travel, only the game instance is guaranteed to exist. Anything that must be on screen from the first frame belongs there.

## Optimisations

- **Events instead of polling** – health, mana, stats, level, ability icons and the crosshair all redraw only when the ability system tells them something changed, instead of reading values 60 times a second.
- **Fewer searches** – the session search interval went from 3 to 8 seconds: about 60% fewer searches against EOS, while a new lobby still appears within a few seconds.
- **Leaderboard rows on demand** – 20 rows are made when the board opens and more as the player nears the bottom, instead of all 100.
- **Shop assets preloaded** – shop item icons and data are loaded when the match starts, so the shop no longer waited seconds on its first open.
- **Widgets created once** – settings, the leaderboard, pop-ups, the on-screen keyboard and the pause menu are created the first time and reused, and the intro video's first frame is decoded early so the main page appears without a black gap.
- **Next to measure** – the health and mana bars still tick every frame even when idle. Unreal Insights would show whether that's worth replacing with a timer that only runs while the damage trail drains.

## What I'd do differently

- **Split `UMainMenuWidget`** – one class per job: the page system, the multiplayer page, login and the intro.
- **Follow the cooldown tag** – the ability icons rebuild each cooldown from the commit event and run their own clock, which caused the negative-counter bug and still has two smaller ones. Watching the cooldown tag that GAS itself checks would remove most of that code, and one shared cooldown display could serve both abilities and potions.
- **Use CommonUI** – its activatable widget stacks, back action and focus restoring cover much of what I wrote by hand. I'd still have learned the same lessons, but with less code to maintain.
- **Name the magic numbers** – layers (10, 20, 150, 200, 1000) and tab indexes are written inline; named constants would stop them drifting apart.
- **Remove repetition with small helpers** – a `TGuardValue` for the four "silent focus" flags, and a template for the five "create once" overlays.
- **Finish the half-built pieces** – the "your row" leaderboard highlight, a final leaderboard tie-breaker, the on-screen keyboard's 12-character limit and a profanity check that doesn't block names like "Assassin".
