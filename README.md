# Orb

A full-screen voice display for [Home Assistant](https://www.home-assistant.io/). Tap the orb, speak, and it listens, thinks and answers through your own Assist pipeline. It also shows live readings from your home, has pages of controls for lights, climate, media, cameras and more, and draws a 3D map of your network.

![Orb with the Constellation skin, showing sample readings](docs/orb.jpg)

Orb is one HTML file that you copy to Home Assistant and open on a wall tablet, phone or computer. There is nothing to build and no add-on to install.

## What it does

- **Talks to Assist.** It uses the microphone and speaker of the device it is open on, and shows your question and the reply on a card. The card stays away while a page, the settings or a device's details are open. It can also follow the state of a voice satellite in the room.
- **Shows live readings.** Labels sit around the orb and a telemetry panel lists values as they change. Both accept Home Assistant style templates.
- **Controls your home.** Pages hold tiles for lights, switches, climate, media players, locks, covers, cameras, scripts, scenes, graphs, web links and a month calendar.
- **Maps your network.** The orb turns into a 3D map of your router, switches, access points and devices that you can orbit, edit and ask about.
- **Opens pages by voice**, with a text helper and a short automation.
- **Changes its look.** There are ten skins, and each restyles the orb, panels, pages and settings.

## Install

You need Home Assistant with an [Assist pipeline](https://www.home-assistant.io/voice_control/) that has speech-to-text and text-to-speech, and an `https` address for Home Assistant. Browsers only allow the microphone over `https`.

1. Copy these files into the `www` folder inside your Home Assistant configuration folder (`/config/www`). Keep them side by side with their names unchanged.

   ```
   orb.html
   orb-manifest.json
   orb-sw.js
   orb-192.png
   orb-512.png
   ```

   If you had to create the `www` folder, restart Home Assistant.
2. In Home Assistant, open your profile, then Security, and create a long-lived access token.
3. Open `https://your-ha-address/local/orb.html` and paste the token.
4. Tap the orb, allow the microphone, and speak.

To install Orb as an app in Chrome on Android, open the browser menu and choose **Install app**.

To look around before connecting anything, open `orb.html#demo` in a browser. Each tap steps through idle, listening, thinking and speaking.

### About the access token

The token gives the same access to Home Assistant as the user who created it. Orb stores it unencrypted in that browser's local storage, so only use Orb on devices you trust. **Forget token** in Settings, Advanced removes it from the device, and deleting the token in your Home Assistant profile revokes it everywhere. Exported settings never include the token. They do include your network map, if you have one.

Home Assistant serves everything in `www` without a login, so don't put a token or an exported settings file there.

## Set it up

Open the menu at the top right and choose **Settings**. Settings are saved on each device separately. To copy them to another device, use Export and Import on the Advanced tab.

### Labels and telemetry

Write one item per line, as `entity | text`:

```
sensor.solar_power | Solar {{ state | float | round(1) }} kW
sensor.outdoor_temperature | Outside {{ state }}{{ unit }}
- | Lights {{ count('light.', 'on') }} on
```

Use `-` when the text doesn't belong to one entity. Orb shows up to 12 labels and 8 telemetry lines.

### Pages

![The Lights page with sample tiles](docs/page.jpg)

Orb starts with empty Lights, Environment, Power, Security, Music and Calendar pages, which you can fill, rename or remove. Each line is `entity | text | options`, and only the entity is required:

```
light.hall | Hall
sensor.power_use | Power now | graph:12h
camera.front_door | Front door | live
script.movie | Movie time | confirm
https://www.example.com | Example site
```

The [user guide](orb_guide.pdf) lists every option, tile type, template function and filter.

### Network map

![The Network page with sample devices](docs/network.jpg)

Choose **Network** in the menu. You can build the map by hand with **Add device** and **Edit map**, or let Orb build it from a Home Assistant sensor that lists your devices in its attributes, such as one from a network scanner. Enter the sensor's entity ID under Settings, Network (the default is `sensor.network_scanner_devices`) and choose **Auto setup**. Orb doesn't scan the network itself.

Tap a device to see or edit its details, drag to orbit the map, and tap empty space to talk.

While Orb is running, a device that newly appears in the sensor is added to the map, marked **New** until you tap it, and announced by your assistant when the Network page is showing, or the next time you open it. You can turn the announcement off under Settings, Network. A device that drops out of the sensor's list is greyed out, the same as one the sensor reports as offline.

 While the map is open you can say "show the printer" to hear about it and see it on the message card, then tap the device for more. You can also say "rename the printer to Office printer". Anything else goes to your assistant as usual.

The map is saved on each device. **Export settings** includes it, with device names, IP addresses and MAC addresses, so keep exported files private.

### Assistants

By default, each skin uses the Home Assistant assistant with the same name, such as `Jarvis` or `LCARS`, so each can have its own voice. The names for the sphere skins are `Constellation` and `Particle`. If no assistant has that name, Orb uses your preferred one. You can also pick one assistant for every skin in Settings, Voice.

### Open pages by voice

1. Create two text helpers with the entity IDs `input_text.orb_page` and `input_text.orb_page_status`.
2. Add this automation:

   ```yaml
   alias: Open an Orb page
   triggers:
     - trigger: conversation
       command: "(open|show) [the] {page} page"
   actions:
     - action: input_text.set_value
       target:
         entity_id: input_text.orb_page
       data:
         value: "{{ trigger.slots.page }} {{ now().timestamp() | int }}"
   ```

Now "show the lights page" opens the Lights page, and "show the network page" opens the map. The number on the end lets you ask for the same page twice in a row. Setting the helper to `home` and a number closes the page. Orb writes the result, such as "opened the Lights page", to `input_text.orb_page_status`. Every display that uses the same helper opens the page, so give a display its own helper in Settings, Advanced if you want it to act alone.

## Skins

Constellation sphere, Jarvis, Particle sphere, Dust, Liquid, Terminal, Thread, HAL, LCARS and Grid, in that order:

![All ten Orb skins](docs/skins.jpg)

If the animation is slow on an older tablet, choose Balanced or Light under Settings, Look, Performance.

## Updating

Replace the files in `/config/www`, then open `orb.html?v=2` once, using a new number each time, so the browser doesn't show a cached copy. The version is at the bottom of Settings.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| "The microphone only works over https" | Open Orb from your `https` address, not a local `http` one. |
| "Not connected to Home Assistant yet" | Check the address. If it stays, use Forget token and paste a new one. |
| A label is missing | Its entity wasn't found. Check the entity ID. |
| A warning symbol in a label or tile | The template has a mistake, such as a missing bracket or quote. |

The [user guide](orb_guide.pdf) covers more.

## Good to know

- Orb connects to your Home Assistant. It also loads its fonts from Google Fonts, and falls back to the device's own fonts without internet access.
- This repository also contains HAL (`hal.html` and the `hal-` files), a separate display. Orb doesn't need those files.
- Orb is a personal project and isn't affiliated with Home Assistant.

## Licence

[MIT License](LICENSE)

Images and other material belonging to other parties aren't covered by it and stay under their owners' own licences. See the [notice](NOTICE.md).
