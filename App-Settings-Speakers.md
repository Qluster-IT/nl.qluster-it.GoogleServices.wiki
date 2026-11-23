[Home](Home) / [App settings](App-Settings)

# Speaker settings

Open **Apps → Google Services → Settings → Speakers** to set the default Sonos announcement mode and create speaker groups. These choices do not change a speaker's permanent Homey or Sonos grouping.

![Live Homey screenshot of the Google Services Speakers settings](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/speakers-settings-live.png)

*Live HP2023 capture: the Speakers tab contains the app-wide Sonos mode and saved speaker-group controls.*

The **Automatic TV power** controls are further down on the Speakers tab.

![Illustration of creating and reusing a saved speaker group](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/saved-speaker-groups.svg)

*Illustration, not a Homey screenshot: create a named group once, then choose it in a Flow or as a device default.*

## Choose announcement targets

The speaker picker offers individual Google Cast, Sonos and compatible UPnP/DLNA renderers, saved groups and three discovery-based choices:

- **All speakers** includes discovered targets.
- **All speakers (no TVs)** skips recognized TVs and video-capable Cast receivers but includes recognized soundbars.
- **All speakers (no TVs or TV speakers)** also skips recognized soundbars and home theater speakers.

Exclusions depend on the information each device advertises, so an unrecognized device may still be included. Homey cannot tell what a Cast dongle is physically connected to or filter individual members of a Cast group. If an included Sonos room is already grouped with an excluded room, that group may be left alone to avoid playing outside the selection.

## Sonos announcement mode

The app default starts at **Play in Sync**. A speech device's **Advanced Settings** can override the app default, and an announcement Flow card can override both. A non-Sonos speaker ignores this setting.

![Illustration comparing the two Sonos announcement modes](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/sonos-announcement-modes.svg)

*Illustration, not a Homey screenshot: Play Separately leaves groups untouched; Play in Sync plays compatible selected rooms together and restores their original groups where supported.*

- **Play Separately** sends a native announcement directly to each selected Sonos room. It can play over current audio; other rooms in the same group do not hear it. Selected rooms may not start at exactly the same time. If a room cannot play this type of announcement, the Flow reports an error instead of switching modes.
- **Play in Sync** temporarily groups compatible selected rooms so they play together, then restores their original groups and playback where supported. Existing groups that include excluded rooms may be left alone to avoid playing outside your selection.

## Saved groups

1. Select **Add group** and enter a name.
2. Select the speakers to include. Offline members are skipped during announcements.
3. Optionally set a **Volume adjustment** and **Maximum volume** for each member. These apply only when the Flow sets a speaker volume. The adjustment adds or subtracts percentage points, then the result is limited to zero and that speaker's maximum.
4. Select **Save group**. The group is then available in announcement-card pickers and as a device's default speaker.

![Live Homey screenshot of per-speaker volume adjustment and maximum controls in a saved group; speaker names are redacted](images/speakers-group-volume-live.png)

*Live HP2023 capture: each selected speaker has its own adjustment and maximum volume; speaker labels are covered for privacy.*

Use **Refresh speakers** to request a new discovery scan. Pair, Repair and Saved groups can show the last discovered devices while a background scan runs. Flow pickers use a recent scan or wait for discovery before returning results.

Reserve fixed IP addresses for Sonos speakers in your router when possible. This can let **Play Separately** reuse a known address and start faster. It does not change or guarantee network discovery.

## Automatic TV power

For announcements, Google Services can wake a selected compatible Samsung TV and, when safe, switch it off afterwards. This is off by default and does not apply to music or other playback.

![Live Homey screenshot of the Automatic TV power panel and its All speakers option](images/speakers-automatic-tv-power-live.png)

*Live HP2023 capture: the panel shows the announcement-only control and All speakers option; TV names are covered for privacy.*

1. Switch the TV on, open **Apps → Google Services → Settings → Speakers**, and find **Automatic TV power**. If it is not listed, use **Refresh speakers**.
2. Select the TV. If it asks, allow Google Services to connect. The app saves the network information needed to wake it.
3. For an individual TV, selecting it here enables automatic power for announcements directed to it. To include selected TVs in **All speakers**, also enable **Also for "All speakers"**. The two All speakers choices that exclude TVs do not switch TVs on.
4. For a saved group, enable **Turn on and off automatically for announcements** for each linked TV in that group's editor, then select **Save group**. Group membership alone does not enable automatic power.

A TV that was already on stays on. If an unreachable TV wakes directly to on and the app could not first confirm standby, it is left on after the announcement. If a Frame TV's art-mode state is unknown, the app does not press its power button. If another detectable media source is playing afterwards, the app leaves the TV on.

**Important:** live TV and HDMI inputs are not visible to the app. If someone starts watching one of those inputs after an announcement switched the TV on, the app may still switch it off when the announcement ends. Leave automatic power disabled where this would be disruptive.

## Device defaults and Flow triggers

In a speech device's **Pair** or **Repair** screen, choose a default speaker or group if you want its ordinary speech or translation actions to play directly. An explicit speaker on an announcement card overrides that default; leaving the card's speaker input empty uses the device default.

The device setting **Run When cards for speaker announcements** is off by default. Turn it on when successful direct playback should also run the device's URL or translation trigger. It does not make a failed announcement successful. Cloud **Finished** is based on the generated audio duration and device delay, not a signal from the speaker.

**Resume previous playback** is on by default. Previous sources, playback states and volumes are restored where the speaker supports them; changes made during an announcement can prevent restoration so the app does not overwrite them. Cast restoration supports the Default Media Receiver, not every Cast app. Non-seekable streams may reconnect without returning to the exact position. Homey restarting or losing power during an announcement can prevent restoration.

For managed speakers, **wait to finish** waits for playback and restoration where supported; **continue** proceeds after playback starts. If restoration fails, queued announcements can be skipped rather than using an incomplete restoration as their starting state.

Next: configure [App settings](App-Settings), follow a [direct announcement example](Flow-Examples#play-an-announcement), or browse the [Flow-card inventory](Flows).
