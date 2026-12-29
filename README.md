# OneHandPro — one-hand edge pie for Android

> **Your controls, under your thumb.**
> Swipe in from the left or right edge; a semicircular pie of slices fans out under your thumb.
> Slide onto a slice and let go to run it. An optional outer ring adds round buttons and two arc
> sliders (brightness and media volume by default).

Every feature is unlocked. There is no Pro tier, no paywall and no lock icons anywhere in the app.

---

## بالعربية (ملخص سريع)

- ارفع محتوى هذا المجلد كما هو إلى مستودع جديد على GitHub (أو ارفع الـ zip ثم فك الضغط).
- افتح تبويب **Actions**؛ سيعمل سير العمل **Build APK** تلقائياً عند كل push (أو اضغط *Run workflow*).
- بعد انتهائه، حمّل ملف **apks** من أسفل صفحة التشغيل: ستجد `app-debug.apk` و `app-release.apk`.
- لتغيير اسم التطبيق: عدّل سطراً واحداً فقط في `core/ui/src/main/res/values/strings.xml` (المفتاح `app_name`).
- لإصدار نسخة مرفقة بصفحة Releases: أنشئ tag يبدأ بـ `v` مثل `v0.1.3`.

---

## Build

### GitHub Actions (no local setup)
1. Push this folder to a GitHub repository.
2. **Actions › Build APK** runs on every push, on pull requests, and by hand (*Run workflow*).
3. Download the **apks** artifact: `app-debug.apk` (id `com.appname.onehand.debug`) and
   `app-release.apk` (minified, id `com.appname.onehand`).
4. Push a tag such as `v0.1.3` to also attach both APKs to a GitHub Release.

To sign the release APK with your own key, add these repository secrets:
`SIGNING_KEYSTORE_BASE64` (`base64 -w0 my.jks`), `SIGNING_KEYSTORE_PASSWORD`,
`SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`. Without them the release APK is signed with the debug key.

### Locally
Requirements: JDK 17+ and the Android SDK (API 35), or simply Android Studio Ladybug or newer.

```bash
./gradlew assembleDebug              # app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleRelease            # app/build/outputs/apk/release/app-release.apk
./gradlew :core:model:test :core:actions:testDebugUnitTest   # unit tests
./gradlew :feature:home:connectedDebugAndroidTest            # Compose UI tests (device/emulator)
```

### Rename the app
The display name lives in exactly one place: `core/ui/src/main/res/values/strings.xml` →
`app_name` (now `OneHandPro`). Every screen, the launcher label and all "OneHandPro is on/paused"
texts read it. Optionally change `applicationId` in `app/build.gradle.kts`.

---

## First run and permissions

| What | Why | How |
|---|---|---|
| Accessibility service (required) | Draws the handles and pie (`TYPE_ACCESSIBILITY_OVERLAY`), runs Back/Home/Recents/…, sees the foreground app to pause | Onboarding or Home › *Allow* → Settings › Accessibility › Installed apps › OneHandPro |
| Modify system settings | Brightness slider, auto-rotate, rotation, screen timeout | Home › *Allow* |
| Unrestricted battery | Keeps Android from killing the service | Home › *Allow* |
| Notification access | Clear notifications, Now playing module | Home › *Allow* |
| Do Not Disturb access | Do Not Disturb, Sound mode | Home › *Allow* |
| Shizuku (optional) | Actions marked **Needs Shizuku** | Install [Shizuku](https://shizuku.rikka.app/), start it (wireless debugging or adb), then tap any Shizuku action and allow OneHandPro |
| WRITE_SECURE_SETTINGS (optional, "advanced access") | Night Light, Color inversion, Grayscale, full service restart | `adb shell pm grant com.appname.onehand android.permission.WRITE_SECURE_SETTINGS` (add `.debug` for the debug build). With Shizuku running this isn't needed: those actions go through Shizuku |
| ANSWER_PHONE_CALLS (optional) | Makes *Answer or hang up* work on more phones | `adb shell pm grant com.appname.onehand android.permission.ANSWER_PHONE_CALLS`; without it the action sends a headset-hook key |

Starting Shizuku with adb: `adb shell sh /sdcard/Android/data/moe.shizuku.privileged.api/start.sh`
(Shizuku shows the exact command for your version).

---

## Architecture

```
app                 Application (Hilt), MainActivity, adaptive navigation (rail ⇄ bottom bar),
                    Quick Settings tile, boot receiver, launcher icon, ProGuard
core:model          Pure Kotlin: settings model (JSON), action refs, PieGeometry, GestureEngine
core:data           SettingsRepository (DataStore, single source of truth), backup, log, service status
core:actions        Action contract + ActionRegistry (every action), executor, resolver, permissions,
                    Shizuku shell, system controls, media/notification listener, apps, haptics/sound
core:ui             Material 3 theme (6 palettes + custom + dynamic), components, Canvas pie renderer,
                    handle drawing, live preview, action picker sheet, shared ViewModel
core:overlay        EdgeAccessibilityService, overlay windows, handle View, gesture → pie → action,
                    module panels, sub-rings, app drawer, pause logic, watchdog
feature:home        Home, Practice sandbox
feature:slices      Slices list, slice sheet (tap/hold)
feature:rings       Outer ring, ring buttons editor, sub-ring editor
feature:look        Themes and per-theme customization, size, center, sound
feature:handle      Edges, size/position, shape, color, visibility, keyboard
feature:settings    Settings, Reliability, Excluded apps, About
feature:onboarding  First-run flow
```

Both the Compose UI and the accessibility service observe `SettingsRepository.settings`
(a `StateFlow<AppSettings>`), so any change shows up on the real edge immediately.

---

## Feature checklist (spec → implementation)

### Core service and overlay
| Spec item | File |
|---|---|
| AccessibilityService, overlays, global actions | `core/overlay/.../EdgeAccessibilityService.kt`, `OverlayController.kt` |
| `accessibility_service_config.xml` (gestures, window content, interactive windows) | `core/overlay/src/main/res/xml/accessibility_service_config.xml` |
| Edge handles (lightweight View; touch zone wider than shape; gesture-nav exclusion rects) | `core/overlay/.../EdgeHandleView.kt` |
| Single reusable ComposeView for the pie, open animations Fan/Pop/Slide/Fade | `core/overlay/.../OverlayContent.kt` (`PieOverlayContent`) |
| Gesture: activation by inward movement, select, release to run, back to edge cancels | `core/model/.../GestureEngine.kt` |
| Radial hit-testing by angle (+distance unless Flick to select) | `core/model/.../PieGeometry.kt` |
| Haptic tick on every change, 3 strengths; stronger tick for hold | `core/actions/.../Feedback.kt` |
| Hold action after hold delay | `GestureEngine.onTick`, `OverlayController.holdCheck` |
| Outer ring buttons + arc sliders with live value | `PieGeometry.ringHit`, `OverlayController.onSliderChanged`, `PieView.drawArcSlider` |
| Sub-rings (slice opens a ring) | `OverlayController.openRing`, `OverlayContent.SubRingPanel` |
| Pausing: toggle, QS tile, games, full screen, lock screen, landscape, excluded apps; handles removed | `core/overlay/.../PauseEvaluator.kt`, `EdgeAccessibilityService.updateWindows` |
| Stay above keyboard (IME window via accessibility windows) | `EdgeAccessibilityService.updateWindows`, `OverlayController.setImeTop` |
| Rotation, cutouts, foldables (metrics re-read per gesture/config change) | `OverlayController.screenSize`, `onConfigurationChanged` |
| Watchdog, heartbeat, recovery log, restart | `EdgeAccessibilityService` (heartbeat), `OverlayController.verify/rebuild`, `SettingsViewModel.restartService` |
| Boot receiver, battery exemption request | `app/.../BootReceiver.kt`, `PermissionChecker.batteryIntent` |
| Quick Settings tile (pause/resume) + `requestAddTileService` | `app/.../PauseTileService.kt`, `SettingsScreen.requestTile` |
| NotificationListener (clear all, media sessions) | `core/actions/.../NowPlaying.kt` |
| Shizuku (`newProcess` shell, binder for Clear all recents) | `core/actions/.../ShizukuShell.kt` |
| Practice mode (actions disabled, real handles step aside) | `feature/home/.../PracticeScreen.kt` |
| Onboarding | `feature/onboarding/.../OnboardingScreen.kt` |

### Screens
| Spec item | File |
|---|---|
| Responsive nav: rail (wide/landscape) ⇄ bottom bar | `app/.../AppRoot.kt` |
| Home: master switch, attention card (6 checks), live preview + chip, Practice, 2×2 tiles | `feature/home/.../HomeScreen.kt`, `HomeViewModel.kt` |
| Slices: preview, "7 of 7", drag reorder, add (max 7), sheet with Tap/Hold/hint/Remove/Done | `feature/slices/.../SlicesScreen.kt`, `core/ui/.../components/ReorderableList.kt` |
| Action picker: search, chips (Actions/Modules/Rings/Apps/Shortcuts), Suggested grid, "In your pie", red badges, grant on tap, Done | `core/ui/.../picker/ActionPickerSheet.kt`, `components/GrantDialog.kt` |
| Outer ring: toggle, ring style, buttons editor, slider targets (6 choices), sub-rings | `feature/rings/.../RingsScreen.kt`, `RingEditors.kt` |
| Look: 7 themes (Expressive, Glass, Retro, Monolith, Noir, Bloom, Neon), Color/Shape/Surface/Icons/Motion, Reset, pie size, Fill the edge, Center, Sound | `feature/look/.../LookScreen.kt`, `core/ui/.../pie/PieStyle.kt`, `Thumbnails.kt` |
| Handle: edges, length/thickness/height, same both sides, 8 shapes, Theme/Accent/Contrast/custom color, visibility, keyboard | `feature/handle/.../HandleScreen.kt`, `core/ui/.../pie/HandleDrawing.kt` |
| Settings: Reliability, Where it works + excluded apps, tile, Mode, Dynamic, 6 palettes + custom, Feel, Hold delay, Backup, About | `feature/settings/.../SettingsScreen.kt`, `SubScreens.kt`, `SettingsViewModel.kt` |
| Pie drawn with Canvas paths (rounded annular sectors), enlarged highlight, name chip, center clock "3:20 / 2 Wed" | `core/ui/.../pie/PiePaths.kt`, `PieView.kt`, `PieStateFactory.kt` |
| Theme: navy surfaces, light-blue primary, purple tertiary attention, merged card groups, pill segmented buttons, switch with check icon | `core/ui/.../theme/Color.kt`, `Theme.kt`, `components/Components.kt` |

### Actions (all in `core/actions/.../ActionCatalog.kt`, strings in `core/actions/src/main/res/values/strings.xml`)
- **Navigation:** Back, Home, Recents, Previous app, Notifications, Quick Settings, Clear notifications,
  Wi-Fi & internet, NFC panel, Volume panel, All apps (app drawer fallback below Android 12), Menu key,
  Close panel, Forward, Search key, Close app, Clear recent apps.
- **Device:** Screenshot, Lock screen, Power menu, Split screen, Flashlight, Auto-rotate, Rotate left/right,
  Adaptive brightness, Screen timeout, Do Not Disturb, Sound mode, Volume up/down, Mute, Show volume slider,
  Night Light, Extra dim, Color inversion, Grayscale, Answer or hang up, Accessibility shortcut,
  Accessibility button, Wi-Fi, Bluetooth, Mobile data, Airplane mode, Dark theme, Battery Saver, Location,
  Force stop, Restart, Restart to recovery, Restart to bootloader.
- **Media:** Play or pause, Previous track, Next track, Media output.
- **Text:** Page up, Page down, Scroll to top, Scroll to bottom, Switch keyboard.
- **Open:** Wi-Fi, Bluetooth, Battery settings, Data usage, Assistant, Web search, App info, Timer, Alarms,
  Hotspot, Display, Sound, Location, Modes settings, Developer options.
- **Developer:** custom intent/URL, shell command (Shizuku), key event by keycode.
- **Modules** (`Modules.kt`, panels in `OverlayContent.kt`): Now playing (controls + seek bar), Clock, Battery, Brightness, Volumes.
- **Apps / Shortcuts:** installed apps with icons; legacy app shortcuts (`ACTION_CREATE_SHORTCUT`), links, intents.

Every action is a class implementing `Action { id, titleRes, subtitleRes, category, icon, requirements, minSdk, execute() }`
(`GlobalAction`, `IntentAction`, `PanelAction`, `MediaKeyAction`, `ShellAction`, `ShellToggleAction`,
`SecureToggleAction`, `CustomAction` in `ActionTypes.kt`) registered in `ActionRegistry`.

### Added in this revision
| Request | Where |
|---|---|
| Extensions: hover a slice and its ring fans out as a band of tiles (like a "9 dots" apps button); releasing on the slice still opens the ring as a panel; per-ring toggle | `PieGeometry.ext*`, `GestureEngine` (extOwner), `PieView.drawExtension`, `OverlayController.buildExtensions`, `RingConfig.extend` |
| Slice, ring-button and intent icon: pick from 120 icons or type a text (for example `9` or `Apps`) | `IconLibrary.kt`, `IconPickerDialog.kt`, `ActionRef.icon/iconText`, Slices › slice sheet › Icon |
| App renamed to OneHandPro | `core/ui/src/main/res/values/strings.xml` |
| Every picker is full screen (action picker, intent editor, icon picker, tutorial) | `core/ui/.../components/FullScreenDialog.kt`, `ActionPickerSheet.kt` |
| Advanced custom intent: link / intent / raw URI, delivery (activity, broadcast, service, foreground service), action, data, MIME, package, class, categories, typed extras, new-task flag, presets, live preview, Test button, icon | `core/ui/.../picker/IntentEditor.kt`, `core/model/.../ActionRef.kt` (`IntentSpec`), `core/actions/.../IntentRunner.kt` |
| MacroDroid / Tasker tutorial (Settings › Intent tutorial, also behind the Tutorial button in the editor) | `core/ui/.../picker/IntentTutorial.kt`, `feature/settings/.../SubScreens.kt` |
| Faster Previous app: one swipe along the gesture bar (gesture navigation), Recents twice 110 ms apart on 3-button navigation | `ActionCatalog` (`PREVIOUS_APP`), `EdgeAccessibilityService.swipeAlongBottom` |
| Recent apps: hover to fan out your latest apps as an extension, rest on one to close it; release on the slice for the list with icon, name and **X** | `core/actions/.../RecentApps.kt`, `OverlayContent.RecentAppsPanel`, `BuiltinRings.recent` |
| Keep-the-pie-open mode: swipe and release on a slice as usual, the action fires, the pie stays open for the next pick; tap outside to close | `OverlayController` (`afterStickyUp`), Settings › Feel › *Keep the pie open* |
| Home-screen shortcut that opens the pie (kept open until you tap outside); also on long-press of the app icon | `app/.../ShowPieActivity.kt`, `OverlayController.showFromShortcut`, Settings › *Home screen shortcut* |
| Sliders no longer touch the ring buttons or the screen edge (their round caps are accounted for) | `PieGeometry.sliderCapDeg`, `PieGeometryTest` |
| Previous app goes straight to the newest app in Recents order | `ActionCatalog` (`PREVIOUS_APP`), `RecentApps.previous/launch` |
| Recents show the real Recents order (Shizuku reads `dumpsys activity recents`), X removes the task from Recents and force-stops the app | `RecentApps.kt`, `ShizukuShell.removeTask`, `RecentAppsParserTest` |
| Pickers use the window's own insets, so the bottom of the list and the Done button are never cut | `FullScreenDialog.kt` |

Recent apps: with **Shizuku** the list is exactly the system Recents screen (same order) and the X removes the card and stops the app. Without Shizuku it uses **Usage access**, which can only approximate the order, and closing is unavailable.

### Added in the third revision
| Request | Where |
|---|---|
| Pickers (action picker, intent editor, tutorial) are drawn as a full-screen layer inside the app window, so Done and Cancel are never cut off by the navigation bar | `core/ui/.../components/FullScreenDialog.kt` (`OverlayHostState`, `OverlayLayer`), `app/.../AppRoot.kt` |
| Setting *Close after an action* (with *Keep the pie open*): closes the pie once the final action ran; opening a ring, extension or module doesn't count, the pie closes after the last action inside it | `OverlayController.closeIfFinal/isFinal`, Settings › Feel |
| Slider placement: top and bottom, both on top, or both at the bottom | `PieGeometry.slotStart/buttonsStart/buttonsEnd`, `SliderLayout`, Outer ring › Sliders |
| Slider arc length (10-45 %) | `AppSettings.sliderLengthPercent`, `PieGeometry.sliderSpanDeg` |
| + and - buttons on every slider (step size setting; rest your finger on one to repeat) | `PieHit.SliderStep`, `PieView.drawStepButton`, `OverlayController.startStepRepeat`, `SystemControls.stepSlider` |
| Glass theme: transparency slider and background blur slider (blur needs Android 12+ and a phone with window blur) | `ThemeCustomization.glassTransparency/glassBlur`, `PieStyle`, `OverlayController.applyPieBlur`, Look › Glass effect |
| New **List** theme: slices as a list of buttons with icon and text, adjustable width, height and text size; the outer ring becomes a row of round buttons and the sliders two bars; extensions open as a second column | `PieGeometry` (list layout), `PieView.drawListTheme`, `PieThemeId.LIST`, Look › List buttons |
| Button text up to 24 characters (was 6); in the List theme it is the label of the button | `IconPickerDialog.kt`, `ActionRef.iconText`, `PieItemUi.customText` |

### Added in the fourth revision
| Request | Where |
|---|---|
| *Both on top / bottom* now stacks the two sliders one above the other in two lanes over the same stretch of the ring, so they read as one block | `PieGeometry.slidersStacked/sliderRadius/sliderStroke`, `PieView.drawArcSlider`, `PieGeometryTest` |
| Text in ring buttons (and slices, extension tiles) is fitted to its button: largest size that fits, wraps to 3 lines, never below 9 sp; plus a *Text size in buttons* setting | `PieView.drawFittedText`, `ThemeCustomization.textScalePercent`, Look › Icons |
| Recents and Previous app: one serialized, unfiltered snapshot of the system's task list, filtered when read; the app on screen comes from the system (`visible=true`) and from the live accessibility window, not from remembered events; every window change schedules a reload and Previous app reloads first | `core/actions/.../RecentApps.kt`, `EdgeAccessibilityService.activePackage`, `RecentAppsParserTest` |
| List theme rewritten as its own layout and renderer, separate from the pie: dead strip next to the edge (the swipe doesn't land on a button), round-button grid and slider bars with their own on/off switches, extension column that hides them like the pie hides its outer ring | `core/model/.../PieLayout.kt`, `ListGeometry.kt`, `core/ui/.../pie/ListView.kt`, `ListGeometryTest`, Look › List buttons |

### Added in the fifth revision
| Request | Where |
|---|---|
| List theme: round buttons and sliders are always shown, also while a nested list (extension column) is open; moving from a row to a button or slider keeps the column open | `ListView.drawList`, `PieLayout.keepsExtensionOverControls`, `ListGeometryTest` |
| Size unit setting: every length (pie size, handle length and thickness, shape, icon and list sizes of every theme) can be dp or percent of the screen, for foldables; switching converts the current sizes so nothing jumps | `core/model/.../Sizing.kt` (`SizeContext`, `SizeConversion`), `AppSettings.sizeUnit`, `core/ui/.../SizeSupport.kt` (`SizeSlider`), Settings › Sizes, `SizingTest` |

In percent mode a length is a share of the screen's shorter side (a handle's length is a share of its height), stored in tenths of a percent. The overlay re-reads the screen on every configuration change, so folding or unfolding re-sizes the pie, the handles and the list immediately. Text sizes stay in sp.

### Added in the sixth revision
| Request | Where |
|---|---|
| **Mouse pad** action: a touchpad window (drag bar, X to close, scroll strip, Left and Right buttons) that drives a real mouse pointer; apps receive genuine mouse events (mouse source and tool type, hover, button press and release, wheel), not touches. Needs Shizuku | `core/actions/.../MouseInjector.kt`, `ShizukuShell.injectInputEvent`, `core/model/.../Touchpad.kt` (gestures), `core/overlay/.../MousePadView.kt`, `CursorView.kt`, `MouseController.kt`, `ActionIds.MOUSE_PAD`, Settings › Mouse pad |
| Touchpad gestures: one finger moves (small jitter ignored, speed and acceleration), tap = click, tap + touch and move = drag, double tap = double click, two fingers = scroll (natural or classic), two-finger tap = right click | `TouchpadEngine`, `TouchpadTest` |
| **Several handles**, each with its own place, look and its own pie (slices, rings, outer ring, sliders, theme, size); add, duplicate, delete, turn off; two on one edge at different heights; old settings migrate into a Right and a Left handle | `core/model/.../Handles.kt` (`HandleConfig`, `PieProfile`), `AppSettings.view/mergeView/normalized`, `OverlayController` (one window per handle), `HandleScreen`, `HandleSelector`, `HandlesTest` |
| Slider **None** option: hides a slider; the ring buttons (or the list) take its place and a lone slider isn't stacked | `SliderTarget.NONE`, `PieGeometry.topSliderOn/bottomSliderOn`, `ListGeometry.showTopSlider/showBottomSlider` |

How the screens work with several handles: the Slices, Rings and Look screens edit the **selected handle** (chips at the top); settings that are not part of a handle's pie (app theme, haptics, hold delay, mouse pad, size unit …) are shared by all handles.

### Added in the seventh revision
| Request | Where |
|---|---|
| A pie or list can have **one slice or none**; with nothing to show (no slices, ring buttons or sliders) the swipe opens nothing | `PieLayout.isEmpty`, `GestureEngine`, Slices screen |
| Sliders can be an **arc, vertical bars or horizontal bars**, with their own **length** and **thickness**; layouts (split, both top, both bottom) apply to each shape | `SliderStyle`, `PieGeometry` straight sliders, `PieView.drawStraightSliders`, Rings screen |
| **X buttons on recent apps** in the list theme extension column | `ListGeometry.extCloseRect`, `PieHit.ExtClose`, `GestureResult.ExtensionClose` |

The list theme keeps its own horizontal slider bars and ignores the slider shape and thickness.

### Added in the eighth revision (robustness)
| Item | Where |
|---|---|
| Every setting is clamped when loaded, saved or restored from a backup, duplicate handles dropped, slice and button counts capped, so a damaged backup can't produce an unusable pie | `AppSettings.sanitized`, `HandleConfig.sanitized`, `HandlesTest` |
| Settings › Reset everything (with confirmation) | `SettingsViewModel.resetAll` |
| CI cancels superseded runs and uploads unit-test reports | `.github/workflows/android.yml` |

### Batch 1 of the feature roadmap
| Feature | Where |
|---|---|
| **Presets**: built-in Gaming, Reading, Media and Camera pies, plus your own saved ones; apply to the selected handle, save the current pie by name, delete | `Presets.kt`, `AppSettings.presets/allPresets`, Handle screen › Presets |
| **Pie per app**: each handle can open a different preset while a chosen app is in front | `HandleConfig.appProfiles`, `AppSettings.viewFor/appPresetId`, `OverlayController.currentPackage`, Handle screen › Pie per app, `HandlesTest` |

The per-app pie is picked when you touch the handle, from the app the accessibility service sees in front. Editing slices on the Slices screen still edits the handle's own pie, not the preset in use.

### Batch 2 of the feature roadmap
| Feature | Where |
|---|---|
| **Handle gestures**: tap, double tap, long press, swipe up and swipe down on the handle itself, each with its own action (swiping inward still opens the pie) | `HandleGestures.kt` (`HandleGestureClassifier`), `OverlayController.endHandleTouch`, Handle screen › Handle gestures, `HandleGesturesTest` |
| **Macros**: one button runs up to 12 actions in a row with a pause between them (nesting limited to 3 levels) | `ActionKind.MACRO`, `MacroSpec`, `ActionExecutor`, `MacroEditors.kt`, picker › Developer › Macro |
| **If … then …**: run one action or another depending on time of day, charging, Wi-Fi, landscape, headphones or the app in front (optionally negated) | `ActionKind.CONDITIONAL`, `Condition.evaluate`, `ConditionProbe`, `MacrosTest` |
| **Diagnostics** screen: permission checklist with Fix buttons, the exact slices, ring items, gestures and macro steps that can't run and why, and a copyable report | `Diagnostics.kt`, Settings › Diagnostics, `DiagnosticsTest` |

### Batch 3 of the feature roadmap (quick tools)
All of them are modules: add one to a slice, ring or handle gesture from the picker (Modules tab).
| Module | Notes | Where |
|---|---|---|
| **Notifications** | latest notifications; tap opens, X dismisses, Clear all; needs notification access | `NotificationBridge`, `MediaNotificationListener` |
| **Clipboard history** | Android only lets an app read the clipboard while it has focus, so copies are recorded when the panel opens or the app is in front; kept in memory only, never on disk | `ClipboardHistory` |
| **Quick notes** | save, tap to copy, delete (50 max) | `QuickNotes` |
| **Timer** | 1, 5, 10 or 15 minutes; vibrates and rings; runs while the service process lives | `QuickTimer` |
| **Calculator** | + − × ÷ ( ) % with correct precedence | `Calc`, `QuickToolsTest` |

Not done: screenshot of a chosen area. It needs the screen-capture permission dialog (MediaProjection) on every use, which does not fit a one-handed flow; the normal Screenshot action is still there.

### Batch 4 of the feature roadmap (look)
| Feature | Where |
|---|---|
| Two new themes, **Paper** (light card with thin outline) and **Aurora** (gradient-like mix of the accent colors) | `PieThemeId.PAPER/AURORA`, `PieThemeDefaults`, `resolvePieStyle` |
| Two new open animations, **Bounce** (overshoots, then settles) and **Spin** (turns in from the edge) | `OpenAnimation.BOUNCE/SPIN`, `PieView`, `ThemeSchedule.bounce` |
| **Night schedule**: Settings › App theme › Night, dark between two times you set; the pie follows when you next touch a handle | `ThemeMode.SCHEDULE`, `ThemeSchedule`, `OverlayController.refreshStyleIfScheduleFlipped`, `ThemeScheduleTest` |
| Dynamic (wallpaper) colors were already there: Settings › App theme › Dynamic color, and the pie uses them when its colors follow the app theme | `appColorScheme` |

Not done: importing third-party icon packs. Pack formats differ (appfilter.xml per pack) and need the app to query other packages; the built-in icon library and custom text icons still work.

### Batch 5 of the feature roadmap (reach and quality)
| Feature | Where |
|---|---|
| **Full Arabic translation** of every screen, action name, panel and message (RTL was already supported), with proper Arabic plural forms | every module's `values-ar/strings.xml` |
| **Automatic backup**: pick a folder and a file `onehandpro-backup.json` is rewritten a few seconds after each change; point Syncthing or Drive at the folder to move settings between phones, then choose the same folder there and tap Restore | `AutoBackup.kt`, Settings › Backup & restore |
| Translation check in CI: fails when an Arabic string is missing or loses a placeholder | `tools/check_resources.py`, `.github/workflows/android.yml` |
| Android lint runs in CI (report only, never blocks the build) and its report is uploaded | `.github/workflows/android.yml` |
| Settings changes reach the overlay at most once per 40 ms, so dragging a slider in the app no longer rebuilds the handles dozens of times a second | `EdgeAccessibilityService` |

Not done: new Compose UI tests. They can only run on a device or emulator, which this environment doesn't have, so I didn't add tests I couldn't run. The existing ones in `feature/home/src/androidTest` are unchanged.

### Notifications panel, second version
| Feature | Where |
|---|---|
| Every active notification, grouped by app (newest app first; tap an app's header to fold it, X to clear that app) | `NotificationPanel.kt`, `NotificationGrouping` |
| App icon on every group and notification, and the sender's picture for chats | `NotificationBridge` (large icon), `InstalledApps.icon` |
| **Conversations** (WhatsApp, Snapchat, Telegram, SMS …): last message collapsed, the whole chat as bubbles when expanded, sender names in group chats | `NotifMessage`, `NotificationText`, `NotificationModelTest` |
| **Each notification's own buttons**, and a typed **Reply** that goes through the app's reply field | `NotifAction`, `NotificationBridge.reply` |
| **Expand all / Collapse all** and a per-notification chevron; expanded shows the full big text, inbox lines or whole conversation | `NotificationText.expanded/canExpand` |
| Ongoing notifications (music, VPN …) are hidden unless you turn on the Ongoing chip | `NotificationGrouping.byApp(hideOngoing)` |

Replies and buttons use the intents the other app supplied, so they behave as in the notification shade; an app may refuse a reply when it is not allowed to.

### Quality
| Item | File |
|---|---|
| Unit tests: geometry, gesture engine | `core/model/src/test/...` |
| Unit tests: action registry | `core/actions/src/test/.../ActionRegistryTest.kt` |
| Compose UI tests | `feature/home/src/androidTest/.../HomeComponentsTest.kt` |
| TalkBack: headings, switch/radio roles, reorder actions, live region in Practice | components and screens |
| RTL + Arabic resources | `android:supportsRtl`, `core/ui/src/main/res/values-ar/strings.xml` |
| Backup/restore JSON via SAF | `core/data/.../BackupManager.kt` |
| INTERNET is used only by the screen-search browser window; nothing is sent on its own | manifests, MiniBrowser.kt |

---

## Notes
- The *Pro* tier and Play Billing from the original brief are intentionally left out, as requested:
  every feature and theme is free and nothing is gated.
- Android limits apps' gesture-exclusion zones to 200 dp per edge. Handles longer than that still work,
  but on gesture navigation the system back gesture may also react on the part beyond 200 dp.
- Some actions depend on what the phone's Android build exposes (for example Media output and
  Hotspot settings pages); each one falls back to the closest settings screen.

## Revision: "Keep the pie open" is now per handle
`stickyMode` and `closePieAfterAction` live in each handle's profile (Handle screen -> Open behavior, for the selected handle). Existing global values are copied to every handle once (settings schema 1 -> 2).

## Revision: notifications panel tools + its own settings section
- Each notification has **Copy**, **Share** (as text) and **Remind me** (preset minutes or a custom number; an alarm posts the text again, tapping it opens the app). Reminders need notifications allowed for the app (Android 13+ runtime permission) and are lost if the phone reboots.
- Settings -> **Notifications panel**: show/hide each button, reminder presets, text size, collapsed lines, sender pictures, app icons, newest-first, fold apps by default, show ongoing by default, hidden apps.

## Revision: notifications panel, second round
- **Select several** (long-press a card, or long-press an app header for the whole app): copy / share as one text, dismiss, or press a button the selection has in common ("Archive (3/5)", "Mark as read"...) on all of them at once. Typed-reply buttons are skipped.
- **Codes, links, numbers**: OTP codes (needs a word like code/OTP/رمز/كود/التحقق nearby; Arabic-Indic digits are understood), links and phone numbers become copy / open / call chips.
- **Share to**: pick an app that Share always goes to (falls back to the chooser if it isn't installed).
- **Search and filters**: free text over title, body, sender and app; per-app chips; chats only; ongoing.
- **History**: removed notifications stay readable for a time you choose (off, 15 min ... 24 h). In memory only: cleared when the app process restarts.
- **Group by app** on/off, **rules** (app + words -> hide / pin to top / highlight), **density**: compact / normal / expanded / very expanded.
- Bulk buttons fire the notification's own PendingIntent; whether an app (e.g. an email client) archives from there is up to that app. Not run on a device yet.

## Revision: external displays (DeX) and a real notes editor
- **Screens**: every handle has a *Screen* setting (Phone / External / Both). One overlay controller runs per connected external display that has a handle assigned (display listener, window context of type accessibility overlay on that display). A handle on the external screen has its own slices and rings like any other handle, so "a ring just for DeX" = a handle set to External with its own pie. Settings -> Screens -> *Windows open on*: the screen whose handle you used last (default), always the phone, or always the external display. Sub-rings always open on the screen of the handle that opened them. The keyboard-avoidance and the mouse pad stay on the phone screen.
- **Notes**: the Notes module is now a pop-up editor: note list with search, title, auto-save, pin, undo/redo, find and replace (match case, whole word, regex, replace one/all, highlighted matches), word and character count, text size, copy (selection or all), share, delete. Old one-line notes are imported once.
- Not run on a device (nor on a DeX display): the multi-display path in particular depends on the phone's vendor allowing accessibility overlays on the external screen.

## Revision: advanced mouse pad and a floating keyboard (real input events)
Both need Shizuku, because only the shell user may inject input events.
- **Mouse pad**: drag and drop three ways (tap then touch and move; touch and hold still for 0.45 s; the new *Drag lock* pill that keeps the left button pressed), **pinch to zoom** (sent as Ctrl + wheel), **three-finger tap = middle click**, two-finger tap = right click (as before), a Middle button, and a *Keyboard* pill that opens the keyboard. Logic is in `TouchpadEngine` (unit-tested).
- **Floating keyboard** (action "Keyboard", or Settings -> Mouse pad -> Floating keyboard): QWERTY with Esc/F1-F12, Tab, Caps, arrows, Ctrl/Shift/Alt/Win, plus Nav keys (Ins, Del, Home, End, PgUp, PgDn, Menu, PrtSc) and one-tap shortcuts (Copy, Paste, Select all, Undo, Find, New/Close tab, Switch app...). Modifiers are sticky: tap = next key only, tap again = locked, third tap = off. Keys are injected as real `KeyEvent`s (source keyboard) with the held meta state, and mouse presses carry the same meta state, so Ctrl+click and Shift+click work. Draggable, resizable (Settings), never takes focus. Key repeat on backspace, arrows, space, Del, PgUp/PgDn.
- Limits: injected keys come from the system's virtual keyboard device, so letters follow the layout the phone uses for hardware keyboards (Arabic typing needs an Arabic hardware layout), and a site that checks "is a hardware keyboard attached" can't be fooled by this. Not run on a device.

## Revision: input extras, shortcuts and floating windows

- **Arabic and other scripts from the pad**: the floating keyboard has English / العربية / 123 layouts and an "Aa" text field. Text keys are committed through the accessibility service (set text, with a clipboard paste fallback); with Ctrl, Alt or Win held they are sent as physical key codes so shortcuts keep working.
- **Input profiles** (Settings → Advanced input → Input profiles): pointer speed, scroll speed, natural scroll, keyboard size and layout, assigned **per app** (not per website — Android gives no reliable way to read the URL).
- **Pad gestures**: three-finger swipe (left/right switch app, up Recents, down Home), corner taps (Back / Forward), Back and Forward buttons, middle button, hold to drag, pinch zoom, edge scroll strip.
- **Cursor**: arrow, dot, ring or cross, optional fading trail.
- **Per-screen layouts**: a handle can have its own position, length and thickness per display resolution (Handle → Per-screen layout). The keyboard and floating windows remember their position per resolution as well.
- **Floating windows** (Settings → Screens): notes, calculator, notifications etc. open as separate windows, several at once, moved by the title bar and resized from the bottom-right corner. Only the notes window takes focus (so the system keyboard works there).
- **Keyboard shortcuts** (Settings → Advanced input → Keyboard shortcuts): a hardware keyboard combination (needs Ctrl, Alt, Win or an F-key) runs any pie action; the new "Open the pie" action makes e.g. Ctrl+Space open the pie. Uses the accessibility key-event filter.

Honest limits: none of this has been run on a device or on DeX; injected keys follow the phone's hardware layout; sites that check for an attached keyboard are not fooled; profiles cannot be per website.

## Revision: notifications panel, keyboard and tablet polish

- **Notifications**: search is one button; tapping it drops down the search field and every filter (chats, ongoing, and one icon per app, no names). Copy / Share / Remind are small icon buttons in the card's header row next to expand and close. The text and chat bubbles use the card's full width. New look options: card style (filled / outlined / flat), corner radius, title size.
- **Dragging windows** (floating windows and the keyboard) now follows the finger's position on the screen instead of inside the window, which removes the left-right shaking.
- **Keyboard**: modifiers are only pressed around a key (Ctrl down, key down/up, Ctrl up), so an armed Ctrl or Shift can no longer leave the system with a stuck key. Tap arms a modifier for one key, a quick double tap locks it, another tap clears it. Keys are always released even if the touch is cancelled, and a failing injection can no longer block closing the keyboard.
- **Tablets**: Settings → Display. Spacing is automatic (compact from 600 dp wide), comfortable or compact, plus an app-wide text size.

## Revision: notes/clipboard actions, keyboard and pad options, more notification options

- **New actions**: *New note* and *New note from clipboard* (open the notes window on a blank / pre-filled note, also when it is already open), and *Paste last copied item*. The Home screen has a "Quick tools" row (new note, note from clipboard, notifications, mouse pad, keyboard).
- **Keyboard**: width (automatic or 50–100 % of the screen), key height, opacity, corner radius, key-repeat delay, haptics, Fn / arrows rows at start, and a corner grip to resize the keyboard by dragging; each screen remembers its size and position.
- **Mouse pad**: pointer acceleration (0 = linear), opacity, small/medium/large presets, tap-to-click on/off, Back/Forward row on/off, haptics; the pad remembers its position per screen.
- **Notifications**: time format (relative / clock / hidden), what tapping a card does (open / expand / select), pop-up panel width, swipe a card sideways to remove it, show or hide the notification's own buttons.
- `tools/check_resources.py` now also fails on duplicate string names (the cause of an earlier release-build failure).

## Revision: keyboard rework

- **Phone layout** (default on screens under 600 dp, switchable with Phone/PC in the ⋯ menu or in Settings): number row, three letter rows with offset home row, bigger keys, `?123`, language and Enter keys. The **PC layout** keeps Tab, Caps, brackets and the arrows.
- **Pages**: EN, عربي (phone and PC variants), 123 / symbols, and an emoji page. Every page has a key back to ABC.
- **Works without Shizuku**: letters, symbols, Arabic, emoji, Space, Backspace, Delete, Enter and the arrows are done through the accessibility service (set text / selection / IME enter) when real key events are unavailable; the keyboard says so. Ctrl shortcuts and function keys still need Shizuku.
- **Pressed feedback**: keys light up and shrink slightly while pressed; special keys are tinted.
- **Tools menu (⋯)**: Phone/PC, Dock/Float (dock = full width along the bottom edge), Clip (Paste last copied item and recent clips), Fn row, arrows row, Ctrl+… shortcuts, text field.

## Revision: modifier keys (Ctrl / Shift / Alt / Win)

- A modifier now reacts the moment the finger lands (not when it lifts) and ignores small finger drift, so taps are no longer lost.
- **Tap** arms it for the next key, **two quick taps** lock it, another tap clears it. **Holding** it (about 0.3 s) presses the real key until the finger lifts, so Shift held with one finger types several capitals, and Alt held with Tab keeps the app switcher open. Holding with one finger while typing with another works.
- **Fix**: the lit/unlit state of Ctrl, Alt, Win and Shift is now read from a copy of the engine state taken on every change. Before, only Shift refreshed the keys (an unused parameter does not trigger recomposition), so the other modifiers lit up late, together with the next Shift tap.

## Text shortcuts, "Insert text" and button windows

- **Text shortcuts** (Settings → Advanced input → Text shortcuts): type a trigger such as `/ty` or `ي1` in any text field. Each shortcut either fills its text at once or shows a small window with several texts to pick from. Only the trigger is replaced; the rest of the field is untouched. A trigger counts when it starts the text or follows whitespace. Password fields are ignored. Needs the accessibility service (now also listens to `typeViewTextChanged`; re-enable the service once after updating if it does not pick this up).
- **Insert text action** (action picker → Developer section): types a text you wrote at the caret. Works in slices, ring items, macros and shortcuts; use it in a ring to make a "text ring".
- **Button window action**: a floating window of your own buttons, each linked to any action (including Insert text). It does not take keyboard focus, so the field you were typing in keeps its cursor.
- Code: `core/model/Snippets.kt` (matcher + `PanelSpec`), `core/overlay/SnippetEngine.kt`, `CustomWindows.kt`, `FloatingWindows.showCustom`, `core/ui/picker/PanelEditor.kt`, `feature/settings/SnippetSettings.kt`.

## Keyboard and mouse pad round 3

- Keyboard: Esc and Del (forward delete) keys on every layout; Caps now works without Shizuku (it locks Shift, lit when on); every key shows what Shift types as a small hint in its corner; a `◐` button in the ⋯ menu cycles the transparency.
- Shift + tap to select: tap Shift on the keyboard, then tap somewhere else in the same text; everything between the old and new caret is selected (needs the accessibility service; typing cancels it).
- Mouse pad: Left/Middle/Right buttons are drawn as a small mouse with the pressed part filled; new Ctrl and Shift buttons apply to the next click.
- Action picker: Insert text and Button window have their own "Your own" section, and search finds them (and intent, shell, macro, condition, key).
- Settings: a search box filters the groups of settings by keyword (English and Arabic).

## Outer-ring extensions and brightness

- An outer-ring button that opens a ring now fans that ring out as an extension (like a slice does) when the ring's "Open as an extension" switch is on. Hover the button, then slide onto a tile. Releasing on the button itself still opens the ring's panel. Owners: slices 0.., ring buttons `ExtOwner.ring(i)`.
- The brightness slider no longer turns adaptive brightness off: with adaptive on, it moves the automatic level (`screen_auto_brightness_adj`); with it off, it sets the fixed level as before.

## Transparency and resizing inside the windows

- Keyboard: the `◐ 100%` button is now in the keyboard's top bar (always visible); each tap steps 100 → 80 → 60 → 40 %. The level is remembered per screen.
- Mouse pad: a `◐` button next to Keys does the same, and a `◢` grip in the bottom-right corner resizes the pad by dragging. Size, position and transparency are remembered per screen (minimum 200×150 dp).

## Notifications round 4 and tighter spacing

- Codes, links and numbers found in a notification are behind one small button (next to copy/share) that opens a box with the copy buttons.
- Setting "Keep open until closed": the list opens as a floating window that tapping outside does not close.
- Titles are now first, bold, up to two lines; the app and time sit under them.
- The app filter has an "All apps" chip (selected when nothing is filtered).
- With one app on screen, the buttons all its notifications share (for example Mark as read) appear at the top and act on every one of them.
- Compact pill buttons in the panel, and smaller paddings and margins across the app (lists, cards, headers, rows).

## Two levels of outer rings

An outer-ring button that opens a ring (with "Open as an extension" on) now fans its items out in a second band outside the outer ring, while the first ring with its buttons stays visible. Hover the button, then slide outward onto a tile. Slices still use the first band as before. (`PieGeometry.ring2Inner/ring2Outer`, `ext2Reserve`.)

## Notifications round 3
- The list fills a floating window (tall by default, right edge); no clipped bottom, one title (count only in the window).
- Every card has an expand arrow; tapping the text folds/unfolds it. Single-line titles, time on the right.
- Copy/Share/Remind/Options behind one "⋯" button (switchable). Thin app-colour stripe (thicker when < 2 min old).
- Today / Yesterday / Earlier headings in the flat list; folded apps are remembered; fold-all and select-all-of-app buttons.
- Swipe right = mark as read (if the notification has such a button) else remove; swipe left = remove.
- Quick-reply chips, "Ongoing (N)" chip, "Last hour" summary tab, search inside history, one-line mode, toolbar at the bottom, first-use tip.

## Batch 1
- Rules can now act on arrival: copy the code / remove. Quick replies per app ("whatsapp|text"). Long swipe left snoozes. Dock-to-right-edge option for the floating list.

## Batch 2
- Keyboard: an extra row of your own symbols (Settings > Input). Shortcuts (Ctrl+…), clipboard, per-app layout, global opacity and per-app pie profiles already existed.

## Batch 3
- Quick setups (One hand / DeX / Minimal notifications) in Settings, applied with `SetupTemplates` (unit-tested). Auto backup, onboarding/practice, and pie presets already existed.

## Batch 4
- Remove system notices ("… is displaying over other apps") through Shizuku (`ShizukuShell.setChannelImportance`) plus a listener-side cancel; works best with root-started Shizuku.
- Repeat-last action, Caps/Ctrl swap, rule hour windows (quiet hours).

## Third extension level
- A tile of an extension that is itself a ring (with "Extend" on) fans out its own ring one band further: slice -> ring -> ring, or outer-ring button -> ring -> ring (three bands). `ExtOwner.sub(parent, tile, parentCount)`; the list theme shows a second column.

## Grid rings
- A ring can open as a rounded translucent card with a grid of icons (like an app folder): Ring editor > "Grid". 3-6 columns, optional names. Items are any actions; a grid never fans out around the pie.
- Grid rings: opacity, icon size and roundness sliders; pages with dots (5 rows per page, swipe); search field when there are more than 20 items.

## Slider handle and list style
- Straight sliders: "Distance from the screen edge" (auto or your own) and a "Safe slider" mode where the value follows finger movement, never jumping on touch. A handle with only sliders no longer reserves a whole pie radius.
- List theme: more options (row gap, opacity, border, text weight, centered text, icons on/off, icon circle, accent bar, growth under the finger).
- List theme round 2: presets (Compact, Cards, Pills, Minimal, Outlined), position on screen (follows finger / center / top / bottom), round buttons per row, slider bar height, icons on the right.

## List theme round 3: touch behaviour (rows with no gap)
- **Hold-on-row (sticky)**: the selected row stays selected until the finger is clearly past its edge (default 20% of row height; 0–60%). Stops jumping to the next row at the boundary.
- **Dead strip**: optional neutral band (0–14 dp) at each row edge that selects nothing.
- **Pause-before-pick**: ignore lifting within N ms (0–400) of reaching a row; the action is cancelled instead of firing the wrong row.
- Settings: Look → List rows → Touch behaviour. Not tested on a device.

## Button colors
- Per slice: Slices → open a slice → "Button color" (palette or custom). Saved in `SliceConfig.color`.
- Automatic: Look → "Automatic color per button" gives each action a stable color (`ActionTint`); strength slider 20–100%. Works in pie, ring buttons, extensions and list rows; text/icon switch to black/white for contrast. Not tested on a device.
- Ring buttons and ring items now take their own color too (circle button in the ring editor lists); stored in `ActionRef.color`.

## List: section titles, subtitles, dividers
- Slice → "Section title (list)" (`SliceConfig.header`): a divider and a small title pill on the edge above that row. No geometry change, so touch behaviour is unchanged.
- Look → List rows: "Second line under the name" (shows the action category when the row is tall enough) and "Lines between rows" (`listSubtitles`, `listDividers`).
- Grid option moved to the top of the ring editor under "How this ring opens" (it used to sit at the bottom).

## Opening the pie without an inward swipe
- Handle → Gestures: every row (tap, double tap, long press, swipe up/down along the handle) has an "Open pie" button. The pie opens next to the finger on that handle and stays open (sticky) until an action or a tap outside. Implemented in `OverlayController.runHandleGesture/openPieAt`. Not tested on a device.

## Notification message count
- A chat notification shows a red number next to its title when it stands for 2+ messages: the most of MessagingStyle message count, the app's own `Notification.number`, inbox lines, and how many notifications share the same sender in the same app (`NotificationText.messageCount`). Switch: Settings → Notifications → "Message count". Not tested on a device.

## Swipe preview on notification cards
- While a card is dragged sideways, a colored layer behind it shows what lifting the finger will do: Remove (red), Mark as read (right swipe, only when the notification has a "read" button), or Snooze N min (long left swipe). It is dimmed until the swipe is far enough to trigger (40%), and a hint says to keep going to snooze.

## Custom swipe actions for notification cards
- Settings → Notifications → "What each swipe does": short/long swipe right and left, each = Nothing/Same as short, Remove, Mark as read, Snooze, Copy text or Open app (`NotifSwipeAction`, `NotifSwipe.pick/effective`). Defaults keep the old behaviour. Mark as read without a read button falls back to Remove; Remove/Snooze on non-removable notifications do nothing. The preview behind the card follows the choice.

## Recent apps: red when it will close
- On a recent-apps extension (pie tile or list row), the tile turns red with a white icon while holding it would close that app (hold armed, or the close button hit). The list "section titles" and "lines between rows" controls were removed from the UI (the unused model fields remain so saved settings still load).

## Touch delay after opening (per handle)
- Handle → "After opening" → "Touch delay after opening" (0–3000 ms, step 50; `HandleConfig.openLockMs`). While it runs, `GestureEngine` reports no hit (nothing highlighted, no slider change, no hold) and lifting the finger cancels. When it ends, `OverlayController.lockEnd` calls `engine.refresh` so what the resting finger is on lights up. Not applied to the tap/long-press "Open pie" gestures (sticky mode).

## List: no hold-to-close for recent apps
- In the List layout a recent app is closed with its X only; holding a tile no longer arms a close (`GestureEngine.onTick` skips layouts with `hasExtClose`). The pie layout, which has no X, still closes a recent app by holding it.

## Where the grid appears
- Ring editor (Grid look) → "Where the grid appears": At the ring (default; the card sits on the handle's side, centred on the height where the pie opened), Side/middle, Center, Top, Bottom (`RingConfig.gridPlace`, `GridPlace`). Not tested on a device.

## Read screen text (OCR)
- New action "Read screen text (OCR)" (`ActionIds.OCR_SCREEN`, Device category; also listed as the module "Screen text"). Flow: the pie closes → `AccessibilityService.takeScreenshot` (Android 11+, `canTakeScreenshot` in the service config; re-enable the accessibility service once after updating) → a frozen picture where you drag a box or press "Whole screen" → Tesseract reads it on the device (`OcrEngine`, Arabic + English, `tessdata_fast` files bundled in `core/actions/src/main/assets/tessdata`) → a floating window with the text: free selection or line picking, copy, and paste into the focused field of the app below (`OcrBridge.inserter` → `insertText`).
- Dependency: Tesseract4Android 4.8.0 through JitPack (4.9.0 needs AGP 8.10, the project uses 8.7.3) (`settings.gradle.kts` repository, `libs.versions.toml` entry `tesseract4android`). Dark screens are inverted before reading. Not run on a device; the dependency coordinates could not be resolved from the build container, so the first CI build is the real test.
- OCR fixes: language files are copied with a plain stream (compressed assets have no file descriptor) and stored uncompressed (`noCompress`); the OCR window is focusable so text selection works, and `insertText` looks for the focused field in the app window behind it.
- OCR box: drag to draw, then drag its corners or edges to resize (handles drawn), or drag inside to move (`SelectionBox`). Buttons stack at the bottom: "Read the box" full width, then Cancel / Whole screen; taps on the picture no longer cancel.
- OCR finds: below the text, a row of chips for links, e-mail addresses, phone numbers, codes and other numbers (`OcrFind`, built on `NotificationExtract`; Arabic-Indic digits are read as plain digits). Tap a chip to copy it; the small arrow opens a link, writes a mail or dials.
