<p align="center">
  <img src="assets/ripple.png" width="96" alt="Ripple app icon">
</p>
<h1 align="center">Ripple</h1>
<p align="center"><strong>Music, files and your next meeting, one hover away.</strong></p>
<p align="center">
  <a href="https://github.com/LegendBonz/Ripple/releases/latest/download/Ripple.dmg"><strong>Download Ripple for Mac</strong></a>
  &nbsp; · &nbsp; <a href="#installation">Install</a>
  &nbsp; · &nbsp; <a href="#appearance">Customise</a>
  &nbsp; · &nbsp; <a href="#feature-tour">Explore 26 tools</a>
  &nbsp; · &nbsp; <a href="PRIVACY.md">Privacy</a>
</p>
<p align="center"><strong>Free for macOS</strong> &nbsp; · &nbsp; Version 1.6.11 &nbsp; · &nbsp; macOS 14 or later &nbsp; · &nbsp; Apple silicon and Intel</p>

<p align="center"><a href="assets/ripple-closed-notch.png"><img src="assets/ripple-closed-notch.png" width="364" alt="Ripple in the closed notch with a compact time and analogue clock"></a></p>

<p align="center">
  <a href="assets/overview.png"><img src="assets/overview.png" width="632" alt="Overview showing two upcoming events, a Melbourne forecast, a mini player and a narrow battery and audio row"></a>
</p>

Hover over the notch to check your calendar, change tracks or pick up a file you dropped there earlier. Move away and Ripple folds back into a clock. On a display without a notch, a virtual island gives you the same tools.

> [!IMPORTANT]
> **Before installing** · This build is ad hoc signed. Apple has not notarised it, so macOS may warn you or block it from opening. Review [Apple’s guidance](https://support.apple.com/en-us/102445) and leave your Mac’s security protections enabled.

## Appearance

Open the gear, choose **Appearance** and click the preview to see how the island opens and closes. The example below uses Liquid Glass with a custom mint accent, a 540 pt expanded width and a 26 pt corner radius.

<p align="center">
  <a href="assets/appearance.png"><img src="assets/appearance.png" width="748" alt="Appearance settings showing the live preview, all four finishes, separate outline switches, nine colour presets, a custom hex field and four shape sliders"></a>
</p>

<table>
<tr><th width="50%">Liquid Glass</th><th width="50%">Clear Glass</th></tr>
<tr><td align="center"><a href="assets/liquid-glass.png"><img src="assets/liquid-glass.png" width="410" alt="Prompter over a softly blurred purple desktop"></a></td><td align="center"><a href="assets/clear-glass.png"><img src="assets/clear-glass.png" width="410" alt="The same Prompter script with more of the desktop showing through"></a></td></tr>
<tr><td valign="top">The dark area around the camera fades into a softly blurred background.</td><td valign="top">More of the desktop shows through the lower panel. The text sits on a dark surface.</td></tr>
</table>

Prefer a solid background? Choose **Pure black** or **Smoked graphite**. You can give the open panel a fine glass edge and leave the resting clock plain. Both glass finishes use the live desktop backdrop. The camera band and resting island stay black. macOS 26 adds native glass highlights. Reduce Transparency or Increase Contrast can make these finishes solid.

<details>
<summary><strong>Recreate this look or make your own</strong></summary>

1. Under **Appearance → Accent colour**, pick a swatch or open the colour picker. Enter <code>#55DCC0</code> and press Return to match the screenshot. Three-digit hex codes work too. Ripple brightens very dark accents against black.
2. Set **Extra width** and **Extra height** to zero for a compact resting island. Adjust **Expanded width** from 464 to 604 pt and **Corner radius** from 16 to 40 pt. The camera and controls determine the minimum size.
3. Keep **Glass outline at rest** off and **Glass outline when expanded** on. **Soft shadow** has its own switch.
4. Under **General**, choose a 12 or 24-hour clock and a smooth or ticking second hand. To hide the idle time and dial together, turn off **Appearance → Show time and clock on the notch**. Overview keeps its own clock.

<p align="center">
  <a href="assets/resting-clock.png"><img src="assets/resting-clock.png" width="300" alt="The resting island showing the time on the left and a small analogue dial on the right"></a>
</p>

</details>

<details>
<summary><strong>Adjust hover, gestures and animation</strong></summary>

<table>
<tr><th width="50%">Motion</th><th width="50%">Pointer and trackpad</th></tr>
<tr><td align="center"><a href="assets/animations.png"><img src="assets/animations.png" width="410" alt="Animation preview, speed, responsive timing, spring bounce and Reduce movement controls"></a></td><td align="center"><a href="assets/gestures.png"><img src="assets/gestures.png" width="410" alt="Hover margin, opening and closing delays, clicks and swipes"></a></td></tr>
<tr><td valign="top">Choose Automatic, Unfold or Subtle. Adjust speed and spring bounce. Adaptive speed responds to how quickly the pointer approaches.</td><td valign="top">Use hover, click or both. Intelligent hover waits during a fast sideways pass. Set separate opening and closing delays.</td></tr>
</table>

In **Animations**, **Automatic** respects macOS Reduce Motion. **Unfold** explicitly enables the full opening and closing animation for the notch. **Reduce movement** keeps the transition subtle and stops the playback bars. The second hand has a separate Automatic setting.

Double-click to pin or unpin by default. Scroll over the compact island for volume, swipe sideways to change tracks or hold Shift and swipe down to expand and up to close. Scrollable tools keep their own gestures.

</details>

## Feature tour

<p align="center">
  <a href="assets/features.png"><img src="assets/features.png" width="606" alt="Ripple’s grid of 26 tools with every optional feature enabled"></a>
</p>

The four squares open the grid. Turn individual tools on or off in **Settings → Widgets**. Select a picture for a closer look. Screenshots of Ripple use sample data, including simulated calls, playback, forecasts and Assistant replies. The layout and accent vary between examples. The available controls depend on your Mac, permissions and connected apps. Some examples show earlier dock layouts.

[Layout](#layout-and-navigation) · [Calendar and weather](#calendar-and-weather) · [Music](#music-and-audio) · [Files](#files-and-screenshots) · [Windows](#windows-and-displays) · [Meetings](#meetings-and-presentations) · [Assistant](#assistant-and-language) · [Timers](#timers-and-quick-controls) · [Devices](#devices-and-alerts) · [Usage](#usage-and-shortcuts)

### Layout and navigation

<table>
<tr><th width="50%">Overview</th><th width="50%">Mini Dashboard</th></tr>
<tr><td align="center"><a href="assets/edit-overview.png"><img src="assets/edit-overview.png" width="410" alt="Unlocked Overview with dashed borders around the widgets"></a></td><td align="center"><a href="assets/dashboard.png"><img src="assets/dashboard.png" width="410" alt="Five compact tiles for playback, files, calendar, timer and controls"></a></td></tr>
<tr><td valign="top">Unlock the padlock, drag cards to rearrange them and choose which widgets to show. Lock the layout when you finish.</td><td valign="top">Click a tile to open its full tool. Hide or reorder tiles without changing the individual tools.</td></tr>
</table>

Use **Settings → Widgets** to save different Dashboard profiles. For example, keep the timer first while studying and put files first when editing. A profile can follow the foreground app or a time of day. App rules take priority over schedules.

<details>
<summary><strong>Customise the icon row and choose what opens first</strong></summary>

<p align="center">
  <a href="assets/dock.png"><img src="assets/dock.png" width="545" alt="The dock editor with favourites in the top row and hidden tools under More"></a>
</p>

- Unlock the padlock to drag an icon along the row or across the grid. Choose **… → Arrange dock…** for tools hidden under **More**. Drag one onto another or click two to swap them. **Undo** is available until the editor closes.
- Star up to 13 favourites under **Widgets → Navigation → Arrange icons**. With no stars selected, **Spacious icon dock** leaves more space between the default icons.
- Under **Live Activities**, you can prefer Prompter during supported meetings and Now Playing during playback. When both apply, the meeting wins. Next comes your saved choice, followed by the enabled automatic timer or dashboard and finally Overview.
- Brief alerts leave your selection alone. **Clear selection** resets the remembered page. Turn off **Remember last feature** if you share your screen often.

</details>

### Calendar and weather

<table>
<tr><th width="50%">Calendar</th><th width="50%">Weather</th></tr>
<tr><td align="center"><a href="assets/calendar.png"><img src="assets/calendar.png" width="410" alt="A month grid and an upcoming meeting with a Join button beside a reminder"></a></td><td align="center"><a href="assets/weather.png"><img src="assets/weather.png" width="410" alt="A forecast showing temperature, humidity, wind, UV, pressure, sunrise, sunset and hourly precipitation"></a></td></tr>
<tr><td valign="top">Pick a date to see its events. Switch to Up Next for a meeting link and a due reminder. Click <strong>Join</strong> when you are ready.</td><td valign="top">Read the hourly chance of precipitation or switch to the seven-day forecast. Overview shows the next few hours beside your schedule.</td></tr>
</table>

<table>
<tr><th width="50%">Calendar events</th><th width="50%">Reminders</th></tr>
<tr><td align="center"><a href="assets/agenda.png"><img src="assets/agenda.png" width="410" alt="Agenda listing a studio check-in, location review and editing session"></a></td><td align="center"><a href="assets/reminders.png"><img src="assets/reminders.png" width="410" alt="A list of tasks with completion controls"></a></td></tr>
<tr><td valign="top">Connect Apple Calendar to see the next seven days. Add an event to a writable default calendar. Overview can look ahead when today is clear.</td><td valign="top">Connect Apple Reminders separately to add and complete tasks. Changes are reflected in the connected list on your Mac.</td></tr>
</table>

<details>
<summary><strong>Meeting reminders, hidden event titles and location accuracy</strong></summary>

The month grid works without account access. Enable the event or reminder glance under **Widgets** when you want your own schedule. Hiding details replaces titles with generic labels and hides meeting links.

With meeting links and visible event details enabled, **Live Activities → Meeting in two minutes** uses the start time of a calendar event with a recognised link. Ripple waits for you to click Join.

<p align="center">
  <a href="assets/meeting-alert.png"><img src="assets/meeting-alert.png" width="330" alt="A two-minute Google Meet reminder with a Join button"></a>
</p>

Choose a city under **Widgets → Weather** or enable **Use Current Location**. Ripple uses location only for weather. Open-Meteo receives coordinates rounded to 0.01°. Ripple checks a bundled map around Hồ Chí Minh City and asks Apple for a place name when needed. **≈** marks uncertainty near a boundary. A neighbourhood label can be more precise than the forecast grid. [Data sources and location handling](PRIVACY.md#data-credits).

</details>

### Music and audio

<table>
<tr><th width="50%">Now Playing</th><th width="50%">Synced lyrics</th></tr>
<tr><td align="center"><a href="assets/now-playing.png"><img src="assets/now-playing.png" width="410" alt="Album artwork, track progress and playback controls for YouTube Music"></a></td><td align="center"><a href="assets/lyrics.png"><img src="assets/lyrics.png" width="410" alt="A timed local lyric file with the current line highlighted"></a></td></tr>
<tr><td valign="top">Click the cover for a larger view. Seek, skip 15 seconds or change tracks where the player supports it. Artwork colours carry through to the mini player.</td><td valign="top">Choose the quotation bubble and load a timed LRC file. With online lookup enabled, Ripple can request lyrics from LRCLIB. Click a timed line to seek on compatible players.</td></tr>
</table>

Connect Music, Spotify, Safari or Google Chrome in **Settings → Media**. YouTube Music works in Chrome without a standalone app. The player can stay visible in Overview while idle, with a music symbol, a still visualiser and a counter at **0:00**.

<details>
<summary><strong>Set up YouTube Music, per-app volume and boost</strong></summary>

1. For Chrome playback, enable the Google Chrome integration and allow Automation if prompted. Browser controls require Chrome’s **View → Developer → Allow JavaScript from Apple Events**. This permits scripting by authorised apps. Only enable it if you want that integration.
2. Play a track at <code>music.youtube.com</code>. Enable **Find YouTube Music in background tabs** to follow the site after switching tabs. Where available, use the queue, like, speed, repeat and shuffle controls.
3. In **App Mixer**, select the YouTube Music tab and choose **Connect**. If the tab is missing, bring it forward and reconnect. Choose **Boost** to extend the percentage slider on compatible streams.

<p align="center">
  <a href="assets/app-mixer.png"><img src="assets/app-mixer.png" width="518" alt="Chrome’s mixer row with the optional boost slider at 150 percent"></a>
</p>

Music, Apple TV and Spotify expose individual player volume. Safari targets the active tab. Chrome and VLC 3 can reach 200% where supported. Begin at 100% and raise it gradually. Higher levels can distort. Protected media, adverts, player changes and app limits can prevent boosting. **Normal** restores the ordinary range. Master volume stays independent.

**Include other apps playing audio** can detect sustained output on macOS 14.2 or later. That alone cannot identify a track or provide its controls. **Analyse system audio** is a separate opt-in for a visualiser that responds to measured output. Without it, bars follow playback state. Choose **Still** to stop them.

</details>

### Files and screenshots

<table>
<tr><th width="50%">File Shelf</th><th width="50%">AirDrop</th></tr>
<tr><td align="center"><a href="assets/shelf.png"><img src="assets/shelf.png" width="410" alt="A text document, folder, website and text snippet on the shelf"></a></td><td align="center"><a href="assets/file-shelf.png"><img src="assets/file-shelf.png" width="410" alt="A highlighted AirDrop drop target next to File Shelf"></a></td></tr>
<tr><td valign="top">Drop files, folders, screenshots, links or text onto Ripple. Preview supported items, then drag them into another app. Removing an item leaves the original in place.</td><td valign="top">Drop directly on AirDrop to open the macOS recipient picker. Use <strong>AirDrop all</strong> for a stack, or right-click a single item for sharing options.</td></tr>
</table>

File references can be remembered between launches. If a file moves, relink it to its new location or remove its reference. Pasted text, links and dropped image data are temporary.

<table>
<tr><th width="50%">File Converter</th><th width="50%">Screenshot editor</th></tr>
<tr><td align="center"><a href="assets/converter.png"><img src="assets/converter.png" width="410" alt="A selectable-text PDF ready to export as a Word document, EPUB or text"></a></td><td align="center"><a href="assets/screenshot-editor.png"><img src="assets/screenshot-editor.png" width="410" alt="A sample screenshot open in Ripple’s crop and markup editor"></a></td></tr>
<tr><td valign="top">Open Convert from the grid or a shelf item. Choose a format and save a separate copy locally.</td><td valign="top">Right-click an image on the shelf and choose <strong>Edit screenshot…</strong> to crop, highlight, add arrows or labels, recognise text locally and save a PNG copy.</td></tr>
</table>

<details>
<summary><strong>Supported conversions and optional file alerts</strong></summary>

| Start with | Save as |
| --- | --- |
| PDF with selectable text | Word DOCX, EPUB or TXT |
| Word DOCX | PDF, EPUB or TXT |
| Plain text | PDF, DOCX or EPUB |
| Supported images | JPEG, PNG or TIFF |
| Files and folders | ZIP, with extraction for supported archives |

Document conversion reflows text. Check page breaks and reading order. Images, tables, equations and complex formatting may be lost. Keep the original for layout-sensitive work. Scanned or protected PDFs need a readable text source.

Choose **Live Activities → File activity** to opt into screenshots or downloads for a specific local folder. Incomplete files and items missing the expected metadata may be skipped. You can also send new screenshots straight to the shelf.

</details>

### Windows and displays

<p align="center">
  <a href="assets/window-snap.png"><img src="assets/window-snap.png" width="562" alt="Window Snap with Fill, Left, Right, Top, Bottom and two-window layouts"></a>
</p>

**Window Snap** fills the available desktop while keeping the window in its current Space. Use **Left**, **Right**, **Top** or **Bottom** for a single window. Pick another under **Pair with** to place them side by side or stack one above the other. Adjust the split from 20% to 80%, swap the windows or undo the layout.

<p align="center">
  <a href="assets/switcher.png"><img src="assets/switcher.png" width="780" alt="The optional window switcher cycling through three sample Preview documents"></a>
</p>

Enable **Keyboard Shortcuts → Window previews on ⌘Tab** to switch between windows on this desktop. Hold ⌘ and tap Tab to move forward, or ⇧Tab to go back. Release ⌘ to switch or press Esc to cancel. The example uses three sample documents to demonstrate the window picker.

<details>
<summary><strong>Window access, external monitors and menu bar space</strong></summary>

- **Snap** needs Accessibility. Choose visible, resizable windows on the same desktop. You can save presets or drag a title bar to the island and drop on a layout. Hold Option to cancel. Some apps enforce minimum window sizes.
- **Window previews** additionally need Screen Recording for thumbnails. Hidden apps, minimised windows and other Spaces are excluded. When fewer than two windows qualify, macOS handles the shortcut. Turn the feature off to restore normal switching.
- **General → Displays** lets you choose the built-in screen, main screen or all displays. Under **Per-display settings**, hide the island or customise its size for a particular screen. Move a virtual island horizontally on an external screen. A physical notch stays aligned with the camera.
- Ripple estimates menu space and can compact the resting island. macOS does not expose every menu item reliably. Very dense menus, full-screen transitions and expanded panels can still overlap. A dock or monitor change may require updating its display profile.

</details>

### Meetings and presentations

<table>
<tr><th width="50%">Notes</th><th width="50%">Mirror</th></tr>
<tr><td align="center"><a href="assets/notes.png"><img src="assets/notes.png" width="410" alt="A local notebook open to Studio review, with Points and Read buttons"></a></td><td align="center"><a href="assets/mirror.png"><img src="assets/mirror.png" width="410" alt="Mirror with the camera off and a Start Camera button"></a></td></tr>
<tr><td valign="top">Capture a thought, switch between saved notes or send a copy to Prompter with <strong>Read</strong>. Use Points for one talking point at a time.</td><td valign="top">Check your framing before joining. Opening Mirror leaves the camera off. Choose <strong>Start Camera</strong> for a live mirrored preview. Closing it stops capture.</td></tr>
</table>

<table>
<tr><th width="50%">Prepare your script</th><th width="50%">Follow your voice</th></tr>
<tr><td align="center"><a href="assets/prompter.png"><img src="assets/prompter.png" width="410" alt="Prompter with a script and controls to import a file, open notes or choose automatic reading"></a></td><td align="center"><a href="assets/voice-follow.png"><img src="assets/voice-follow.png" width="410" alt="Prompter showing a simulated match with spoken words dimmed and the current word underlined"></a></td></tr>
<tr><td valign="top">Type, paste, choose a note or import TXT, Markdown or a PDF with selectable text. Adjust text size and speed, or scroll by hand.</td><td valign="top">Spoken words fade, the current word lights up and the next line stays bright. Pause at any time or switch to timed scrolling.</td></tr>
</table>

<details>
<summary><strong>Get Prompter ready for a call or recording</strong></summary>

1. To open the right tool when you hover during a meeting, enable **Live Activities → Prefer Prompter in Google Meet and Zoom**. This preference alone leaves the microphone off.
2. For automatic reading, open **Prompter → Auto** and choose the apps you want to follow. Supported triggers include Google Meet in Chrome, Zoom, Teams, QuickTime Player and Voice Memos. Enable Microphone and Speech Recognition for on-device voice matching.
3. Prepare your script before the call. For a recurring meeting, right-click a saved note and choose **Use for meetings**. Keep important scripts in Notes because the Prompter draft is temporary.
4. Bring the chosen app to the front. For Meet, keep the joined call selected in a normal Chrome window with the browser integration enabled. A microphone check can also trigger detection. If the session goes undetected, choose **Read** manually.

**Muting a call does not mute Prompter.** Pause or close the reader to stop listening. Closing it prevents an automatic restart for that same session.

</details>

<table>
<tr><th width="50%">Slides</th><th width="50%">Call activity</th></tr>
<tr><td align="center"><a href="assets/slides.png"><img src="assets/slides.png" width="410" alt="An example speaker note from slide two in Google Slides"></a></td><td align="center"><a href="assets/calls.png"><img src="assets/calls.png" width="410" alt="A sample Zoom audio input session with its elapsed time"></a></td></tr>
<tr><td valign="top">Connect to the selected Google Slides Presenter view in Chrome. For an offline deck, import PPTX or a text or Markdown outline with <code>---</code> between slides.</td><td valign="top">See which apps report audio input and how long Ripple has observed it. This cannot establish who can hear you, whether you are muted or which browser tab is active.</td></tr>
</table>

**Quiet during presentations** suppresses incidental Ripple alerts and accidental hover during detected presentations. It can recognise full-screen Keynote, PowerPoint and LibreOffice windows or connected Google Slides. Click to open the island. Close private panels before sharing your screen.

### Assistant and language

<table>
<tr><th width="50%">Choose how to answer</th><th width="50%">Ask a follow-up</th></tr>
<tr><td align="center"><a href="assets/assistant.png"><img src="assets/assistant.png" width="410" alt="Assistant showing ChatGPT, On Mac and Key lines"></a></td><td align="center"><a href="assets/assistant-reply.png"><img src="assets/assistant-reply.png" width="410" alt="Illustrative Assistant conversation about preparing for a presentation"></a></td></tr>
<tr><td valign="top">Select ChatGPT and sign in with your own account through the browser. On supported Macs, On Mac uses Apple Intelligence on macOS 26 or later. Key lines extracts sentences locally.</td><td valign="top">Press <strong>⌘ Return</strong> to send. Responses stream into the island. Use Stop to cancel a response and New to clear the conversation.</td></tr>
</table>

ChatGPT is optional. Model access and usage limits depend on your account. When you send a message, Ripple includes up to six previous exchanges for context. Closing the panel can leave a request running. [How Assistant handles your data](PRIVACY.md#assistant).

<table>
<tr><th width="50%">Dictation</th><th width="50%">Translation</th></tr>
<tr><td align="center"><a href="assets/dictation.png"><img src="assets/dictation.png" width="410" alt="A short editable draft ready to copy or insert"></a></td><td align="center"><a href="assets/translate.png"><img src="assets/translate.png" width="410" alt="Source text and an English destination with a language swap control"></a></td></tr>
<tr><td valign="top">Dictate on this Mac, check the text, then copy it. Direct insertion needs Accessibility and a supported text field. Dictation and voice follow take turns using the microphone.</td><td valign="top">Choose two languages or detect the source, then translate on device with macOS 15 or later. Some languages require a download. macOS 14 offers guidance for the system Translate command.</td></tr>
</table>

### Timers and quick controls

<table>
<tr><th width="50%">Timer and stopwatch</th><th width="50%">Pomodoro</th></tr>
<tr><td align="center"><a href="assets/timer.png"><img src="assets/timer.png" width="410" alt="Countdown controls with quick durations and separate stopwatch and Pomodoro tabs"></a></td><td align="center"><a href="assets/pomodoro.png"><img src="assets/pomodoro.png" width="410" alt="A 25-minute focus interval followed by a five-minute break"></a></td></tr>
<tr><td valign="top">Choose a preset or edit the duration. Click the ring to start or pause. Record laps in Stopwatch while a countdown runs.</td><td valign="top">Start a focus session with the default 25-minute interval. Every fourth break lasts 15 minutes. A running timer can stay visible when the island folds away.</td></tr>
</table>

<p align="center">
  <a href="assets/quick-controls.png"><img src="assets/quick-controls.png" width="534" alt="Output volume, the Displays shortcut, timed Keep Awake and timer buttons in Quick Controls"></a>
</p>

**Quick Controls** puts volume, supported display brightness and **Keep Awake** in one panel. Choose a duration from 5 to 120 minutes, then stop early whenever you like. If a built-in brightness level is unavailable, the panel offers **Displays**. Timers can use a system sound, a short custom sound or a silent alert. Quitting Ripple ends its timers and releases Keep Awake.

<details>
<summary><strong>Use compact volume and brightness feedback</strong></summary>

<p align="center">
  <a href="assets/volume.png"><img src="assets/volume.png" width="290" alt="Compact volume strip showing a speaker and 56 percent"></a>
</p>

Open **Settings → System HUD**. You can enable volume and mute keys separately from brightness keys, show the percentage and set a duration between 0.6 and 3 seconds. The default is 1.2 seconds. If the island is open, feedback appears in the header.

Key handling needs Accessibility. Hold Option while scrolling over the island to adjust brightness on a supported display with brightness keys enabled. The optional **Use DisplayServices** fallback uses an undocumented macOS interface for some built-in displays and may stop working after a macOS update.

Unsupported controls generally pass through to macOS. Control Centre sliders and some headsets can still show system feedback. Turn either key option off to return it to macOS.

</details>

### Devices and alerts

<table>
<tr><th width="50%">Devices</th><th width="50%">Battery</th></tr>
<tr><td align="center"><a href="assets/devices.png"><img src="assets/devices.png" width="410" alt="A Bluetooth list with AirPods, a mouse and a paired headset"></a></td><td align="center"><a href="assets/battery.png"><img src="assets/battery.png" width="410" alt="Mac battery percentage, charge estimate, power, battery health and Low Power Mode"></a></td></tr>
<tr><td valign="top">Check paired devices or switch between available sound outputs. Connect and disconnect supported headphones and speakers. Analogue earphones may appear as a generic output.</td><td valign="top">Check charging progress, an estimated time to full and available health information. The adapter rating and power reaching the battery can differ.</td></tr>
</table>

<table>
<tr><th width="50%">AirPods connected</th><th width="50%">External drive connected</th></tr>
<tr><td align="center"><a href="assets/airpods.png"><img src="assets/airpods.png" width="410" alt="An AirPods connection notice with left, right and case charge levels"></a></td><td align="center"><a href="assets/drive-alert.png"><img src="assets/drive-alert.png" width="410" alt="A new drive named Backup SSD with an Eject button"></a></td></tr>
<tr><td valign="top">Turn on <strong>System HUD → Bluetooth connections</strong> to see left, right and case percentages on connection. Late readings fill in as they arrive. A dash means macOS hasn’t reported a value. Optional low-battery notices trigger at 15%.</td><td valign="top">Keep working in your current tool or choose <strong>Eject</strong> to ask macOS to unmount a supported drive. Ripple never forces the drive to eject.</td></tr>
</table>

Enable **Widgets → Show connected battery levels in Overview** with Battery and Devices on to see accessory percentages beside the Mac’s charge. Audio profiles can remember a level for each output. Automatic restoration can lower a supported level on reconnect. Boosts need a manual choice.

Turn on **Live Activities → Pause music on disconnect** to pause supported players when the active AirPods disconnect. Adjusting the volume or reconnecting the earbuds does not tell Ripple to resume playback. Use Play when you are ready.

<details>
<summary><strong>Choose what can interrupt you</strong></summary>

<p align="center">
  <a href="assets/live-activities.png"><img src="assets/live-activities.png" width="596" alt="Live Activities settings for AirPods, presentations, meetings, external devices, Wi-Fi and folder activity"></a>
</p>

- Choose alerts for a connected drive or display, Wi-Fi interruption and recovery, screenshots and downloads.
- Use **Notifications** to control activity notices, timing and power alerts. **System HUD** covers feedback such as audio output changes, Caps Lock and available camera or microphone activity indicators.
- The compact island prioritises brief alerts, then a running timer, then music. When the island is expanded, header shortcuts can return you to active tools without changing the rest of your layout.
- On macOS 26 or later, **Show Focus changes from Shortcuts** can display signals from automations you create. Use <code>ripple://focus/on</code> and <code>ripple://focus/off</code> with the matching triggers. Ripple cannot read or change your Focus directly.

</details>

### Usage and shortcuts

<table>
<tr><th width="50%">System Analytics</th><th width="50%">Screen Time</th></tr>
<tr><td align="center"><a href="assets/system-analytics.png"><img src="assets/system-analytics.png" width="410" alt="CPU history, memory and storage figures with separate network activity graphs"></a></td><td align="center"><a href="assets/screen-time.png"><img src="assets/screen-time.png" width="410" alt="The local activity dashboard with a daily goal, hourly chart and app totals"></a></td></tr>
<tr><td valign="top">Check processor activity, estimated memory use, startup storage and transfer rates. The graphs update while this tool is open. Network totals include local traffic.</td><td valign="top">Choose Start tracking for a seven-day estimate of foreground app use. Set a daily goal or break reminder. This starts from zero, independently of Apple’s Screen Time history.</td></tr>
</table>

<table>
<tr><th width="50%">Clipboard</th><th width="50%">Shortcuts</th></tr>
<tr><td align="center"><a href="assets/clipboard.png"><img src="assets/clipboard.png" width="410" alt="A searchable list of temporary text clips with a pinned item"></a></td><td align="center"><a href="assets/shortcuts.png"><img src="assets/shortcuts.png" width="410" alt="A favourites row with Notes, Calendar, Preview and an Apple Shortcut"></a></td></tr>
<tr><td valign="top">Search, pin or remove recent clips. History starts off. Image collection and saving to disk are separate choices. Saved history is unencrypted.</td><td valign="top">Keep favourite apps, folders and existing Apple Shortcuts one click away. Use the exact shortcut name when adding it, then arrange the row in your preferred order.</td></tr>
</table>

**Settings → Performance → Energy saver** lowers the update frequency for the visualiser, playback and system graphs. The island keeps the system animation clock. Turn off clipboard history before copying secrets. Filtering cannot detect every sensitive item.

## Installation

1. Download **[Ripple.dmg](https://github.com/LegendBonz/Ripple/releases/latest/download/Ripple.dmg)**. The automatically generated source archives contain the public guide and images.
2. Quit any earlier copy. Open the disk image, drag Ripple into **Applications**, then eject the disk image.
3. Open **Ripple** from Applications and look at the top of the screen. Ripple runs as a menu bar app without a Dock icon. Hover or click, then choose the gear. You can use the island without signing into Assistant.

<p align="center">
  <a href="assets/installer.png"><img src="assets/installer.png" width="480" alt="The Ripple disk image with the app on the left and Applications on the right"></a>
</p>

<details>
<summary><strong>Verify the download or update an existing installation</strong></summary>

Download **SHA256SUMS.txt** from the [same release](https://github.com/LegendBonz/Ripple/releases/latest) as the disk image. In Terminal, from the directory containing both files, run the following command.

```sh
shasum -a 256 -c SHA256SUMS.txt
```

A matching checksum confirms the downloaded bytes match the release. It cannot verify the publisher’s identity. The app and disk image have ad hoc signatures. Apple has not notarised this build.

Before updating, save any temporary script or Assistant draft and quit Ripple. Replace the app in Applications. macOS may ask for privacy permissions again. Check that you are opening the intended copy before approving any request.

</details>

### Everyday shortcuts

| Action | How |
| --- | --- |
| Keep the island open | Click the pin or double-click with the default gesture. |
| Fold it away | Press **Esc**. A menu, sheet or active edit may take the first press. With another app in focus, Escape detection depends on macOS access. |
| Find a hidden control | In Settings, press **⌘F** and search for a term such as *rain*, *hover*, *dock* or *voice follow*. |
| Open a favourite tool | Use **Keyboard Shortcuts** to assign a global key for Ripple, File Shelf, Timer, Settings or play and pause. |
| Recover a missing island | Reopen Ripple from Applications. Check **General** for Pause island and display settings, then try **Advanced → Reposition Island**. |
| Back up a layout | Use **Advanced → Export Settings…** and keep the JSON private. Choose **Restore Settings…** to review and apply it. Permissions, accounts and personal content stay separate. |

<details>
<summary><strong>See the keyboard settings</strong></summary>

<p align="center">
  <a href="assets/keyboard.png"><img src="assets/keyboard.png" width="600" alt="Window preview switch and the five global keyboard shortcut recording controls"></a>
</p>

</details>

### Privacy and support

[Review permissions and data use](PRIVACY.md) before connecting a service. You can disable tools individually. **Pause island** hides the interface while some enabled services continue running. Choose **Quit App** in Settings to stop Ripple.

If something goes wrong, include the Ripple version, macOS version, Mac model, display setup and the steps that reproduce it in a [bug report](https://github.com/LegendBonz/Ripple/issues). Remove private details from screenshots and logs first.

<p align="center">
  <a href="https://github.com/LegendBonz/Ripple/releases/latest"><strong>Latest release</strong></a>
  &nbsp; · &nbsp; <a href="#appearance">Appearance</a>
  &nbsp; · &nbsp; <a href="#feature-tour">Feature tour</a>
  &nbsp; · &nbsp; <a href="PRIVACY.md">Privacy</a>
</p>

Ripple is distributed as a compiled Mac app. The Swift project remains private.
