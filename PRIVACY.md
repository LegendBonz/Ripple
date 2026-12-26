# Privacy and permissions

[Back to Ripple](README.md) · Version 1.6.11

You can use the island, timers and File Shelf without signing in. Pick the widgets you want in **Settings**. Pausing the island hides it while enabled services can keep running. Turn a feature off to stop it or quit Ripple. Review system permissions in **System Settings → Privacy & Security**.

## What stays on the Mac

- **Notes, preferences and shortcuts** save locally. The File Shelf can hold file references, links and text. Removing an item from the shelf leaves the original file untouched. AirDrop and Share use the destination you choose.
- **Clipboard history** starts off. Saving clips to disk is optional and unencrypted. Filters can miss sensitive text. Turning history off clears saved clips and pins.
- **Screen Time** can record app usage locally when enabled. System Analytics displays readings such as processor activity and memory use. Optional file alerts can watch a chosen location for new items.
- **Mirror** shows a live camera preview without recording it. Voice follow and dictation use the microphone and on-device speech recognition where supported. If you enable automatic voice follow, a meeting or recording can start listening while a script is ready. You can disable it in Settings.

## Connected features

| Feature | What it uses |
| --- | --- |
| Weather | Searching for a city sends the name to Open-Meteo. A manual selection and its forecast are saved locally. **Use Current Location** is for weather only. Ripple checks a local map where available and sends coordinates rounded to 0.01° to Open-Meteo for the forecast and, when needed, to Apple for a place name. Detected locations and forecasts stay in memory. |
| Calendar and Reminders | Each requests separate access to your Mac’s calendars or lists. Adding events and editing reminders changes those accounts. Meeting links open when you choose them. |
| Media and Slides | Automation lets Ripple request playback details, control supported players or read connected presentation notes. Browser features may need JavaScript from Apple Events. Online artwork can contact Spotify and YouTube image servers. Optional online lyrics can send track title, artist, album and duration to [LRCLIB](https://lrclib.net/). |
| Audio and devices | Bluetooth can show available connections and battery levels. Optional system audio analysis measures the output mix for the visualiser without saving the audio. |
| Window tools | Snap uses Accessibility to position windows. Optional app switching previews use Accessibility and Screen Recording to obtain thumbnails of eligible windows. |

**Keyboard and gesture access** can include Accessibility for window switching, Snap, direct insertion and supported media keys. Input Monitoring may be needed for passive key indicators or Escape detection when another app has focus. Turn off the corresponding feature to stop using it.

**Meeting detection** can use app audio activity. With the Chrome integration, Ripple can check the selected tab for a joined Google Meet. Voice follow uses your Mac’s microphone separately. Muting the meeting can leave voice follow active. Pause the reader or close it to stop listening.

**Local tools** include document conversion, screenshot text recognition and translation on supported macOS versions. Language packs may require a download. Exported settings can identify configured apps and displays. Keep backups private.

## Assistant

**ChatGPT** is optional. Your browser handles sign-in with OpenAI. Ripple saves its credentials in your login Keychain. Account metadata, a per-installation identifier and your selected model are saved locally. Each user signs in separately.

When you send a message, Ripple shares your text and up to six previous exchanges with OpenAI. This uses your account’s allowance. Ripple requests storage off for responses. [OpenAI’s data policies](https://openai.com/policies/privacy-policy/) still apply. Ripple does not automatically attach your notes, files or screenshots.

The current conversation is held in memory and shared across your displays. Closing the island can leave a response running. Use **Stop** to cancel, **New** to clear the conversation or the Assistant menu to sign out. You can forget an account after signing out. **Key lines** processes text locally. **On Mac** uses Apple Intelligence on supported Macs.

## Data credits

Forecasts from [Open-Meteo](https://open-meteo.com/) and places from [GeoNames](https://www.geonames.org/) are displayed with rounded values and summarised conditions under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Local Hồ Chí Minh City weather boundaries are © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The complete derived database and notice are in the app under `Contents/Resources/Weather`. No device location is sent to OpenStreetMap.
