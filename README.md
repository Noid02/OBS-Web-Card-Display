# OBS Card Display Assist
Image search with OCR running in a browser tab that can control OBS image input source through WebSockets, primarly made with boardgame streaming in mind

**OBS Card Display** - pulls OBS WS and Tesseract from CDN

**OBS Card Display AIO** - single file, All In One, embedded WS and Tesseract so no internet is required

## OBS Setup

### WebSocket Server

In OBS:
1. In top bar, go to `Tools > WebSocket Server Settings`
2. Enable WebSocket server (checkbox)
3. Enable Authentication
4. Set your password
5. Save (OK)

### Image Source

In OBS Sources panel for any Scene:
1. Click `+` or right click and `Add Source`
2. Select `Image`
3. Give it a name and click `OK`
4. Click `Browse` and select one of your images, then `OK`

#### Bounding Box

This will keep your images at constant size

1. Right click your image source and go to `Transform > Edit Transfrom`
2. Set `Bounding Box Type` to `Scale to inner bounds`

Feel free to resize the source as you see fit, the selected image fill scale to fit it

You can also reuse the same image source in other scenes

#### Show/Hide Transitions (optional)

Don't want your images to appear from thin air? Here's how:
1. Right click on your image source
2. Go to either `Show Transition` or `Hide Transition`

Here you can set `Transition duration` (preferably same duration for both show and hide) and pick `Transition type`

Clicking on `properties` will give you some additional settings like choosing the direction "swipe" comes in from

## Card Display Setup

### Download

Download either the `OBS Card Display` or `OBS Card Display AIO` file, the only difference is `AIO` runs offline

File will open in your default browser

### OBS Connection Info

If the app can't connect to OBS it will open OBS Connection Info box, a warning will be displayed if it tried to connect but was unsuccessfull

Input fields:
| Field&nbsp;name | Description | Default value |
|---|---|---|
| IP | IP address of a computer running OBS. You don't need to change if running on the same machine | `127.0.0.1` or `localhost` |
| Port | Port that the OBS is using, this setting is found in the OBS WebSocket Settings | `4455` |
| Password | Password for authenticating with the WebSocket server, set in the WebSocket Server Settings | none |

### Settings

If connection to OBS is established but image source isn't reacting then check these settings for misspellings

| Field&nbsp;name | Description | Default value |
|---|---|---|
Image element name in OBS | Name you used for the image source created in the setup | none |
| Transition duration in ms | Length of the show/hide transition, if you set it up | `0` |
| Path to root folder | Consult the explanation below | none |

App assumes the following folder structure (example):
```
Images (this is the root folder)
├─ Nemesis
├─ Nemesis Retaliation
├─ Stalker
└─ BELOW
```
`Path to root folder` should lead to the Images folder (in the example), copy it from your file explorers address bar

It should look something like `C:\Users\SomeonesUsername\Documents\BG_Cards\`

> Note: Don't accidentaly select a specific folder, like `Nemesis` in the example above

## Usage

There are several elements in the UI:

| Button / Element | Description |
|---|---|
| `OBS Connection Info` and `Settings` | Show/Hide relevant information |
| `Retry` | Tries to reconnect to OBS |
| `Reconnect to OBS` | Reconnects to OBS and saves all settings if the connection is sucessfull |
| `Load from folder` | Asks you to select a folder inside of the `root folder`, it will then scan all images inside and prepare them for searching. This would be `Stalker` folder in the example above |
| `Hide Current` and `Show Last Selected`| Manage the visibility of the last card shown |
| Searchbar | Type to filter images either by file name or text on the image. Press `s` to focus the searchbar |
| Images | Click on an image to display it in OBS |