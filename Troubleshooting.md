[Home](Home)

# Troubleshooting

- [Voice settings](#voice-list-is-empty-or-voice-does-not-stick)
- [Speech playback](#speech-url-does-not-play)
- [Direct speaker announcements](#direct-speaker-announcement-fails-or-stays-in-transitioning)
- [Automatic TV power](#automatic-tv-power-does-not-work)
- [Speech timing](#speech-timing-or-pauses-are-wrong)
- [Translation](#translation-or-language-suggestions-fail)
- [YouTube](#youtube-search-fails)
- [Maps calculation](#maps-cannot-calculate-a-route)
- [Maps suggestions](#maps-address-suggestions-are-empty)
- [Maps image or traffic](#maps-image-or-traffic-is-missing)

## Voice list is empty or voice does not stick

1. Verify the JSON is valid, belongs to the intended service account, and the Text-to-Speech API and billing are enabled for its project.
2. Select **Save settings**, wait for the list to load, choose an actual voice rather than **No default voice**, then save again. Reopen settings to check.
3. Check Homey notifications and Google's API dashboard for permission, billing or quota errors. Rotate an exposed key instead of sharing it.

## Speech URL does not play

1. Check that the **Url triggered** Flow is enabled and its **Url** token goes to the player's URL argument, or connect the token-returning action directly.
2. For cloud audio, confirm the player can reach Homey's local address on port 47333 and accepts MP3 or the selected WAV encoding. Guest networks and network isolation can block it.
3. Generate a fresh URL: cached cloud audio is lost after app restart or eviction. For Non-Cloud check the player's internet access and the 200-character limit. If **Get URL** conditions succeed but you hear nothing, connect the device URL to a player action yourself; these cards do not fire **Url triggered**.
4. Test with short plain text. Review Homey notifications and Google's API status if synthesis fails.

## Direct speaker announcement fails or stays in TRANSITIONING

1. Confirm the speaker is reachable on Homey's local network and can fetch audio from Homey. If the Flow uses a default speaker, check that it is selected in Pair or Repair; otherwise choose a speaker in the announcement card.
2. For a managed UPnP/DLNA speaker, wait while playback is changing. If it remains **TRANSITIONING**, check or restart the renderer before trying again. Google Services fails without replacing the current source; pending queued announcements are skipped.
3. A Windows Digital Media Renderer may report the end of a clip as paused at zero. Google Services only treats that as completion after it has seen recent near-end playback progress for the same announcement. An ordinary pause, stale progress or a different track is not proof that the announcement finished.
4. If Sonos playback or group restoration fails, check the room's own topology and playback state before retrying. Do not assume a timed-out detach or a **Play** response proves that the original group and source have been restored. See [speaker settings](App-Settings-Speakers) for mode choices.

## Automatic TV power does not work

1. Switch the Samsung TV on before selecting it under **Speakers → Automatic TV power**. If it is missing, use **Refresh speakers**, then allow Google Services on the TV if asked.
2. Check the right opt-in: **Also for "All speakers"** is separate from the individual TV selection, and a saved group has its own per-TV option. Choices that exclude TVs do not switch them on.
3. If an unreachable TV wakes without first reporting standby, the app leaves it on afterwards. It also avoids pressing power when a Frame TV's art-mode state is unknown, or when another detectable media source is playing.
4. Review the [automatic TV power limitations](App-Settings-Speakers#automatic-tv-power), especially the warning about live TV and HDMI inputs. Automatic power is for announcements only.

## Speech timing or pauses are wrong

The **Finished** trigger and **Start saying ... and finish** conditions use file duration plus device delay, not actual player feedback. Adjust the device delay for your player. A newer speech request on the same device replaces its pending timer, which can let the earlier condition continue before its original wait would have ended. Test SSML and prefix/suffix settings with a short message. Prefer actual player feedback when sequencing must reflect playback.

## Translation or language suggestions fail

Verify the case-sensitive project ID, JSON, Translation API, billing, permissions and quotas. Wait for language suggestions after saving settings. Check the source and target languages and test with `Hello`. The app uses the device source setting when an action's optional source is omitted; it does not automatically detect the source.

## YouTube search fails

Check the YouTube-specific API key, enabled YouTube Data API v3, key restrictions, quota and internet access. Try a broader search. An empty result fails with “Nothing found.”

## Maps cannot calculate a route

1. Make sure **Maps API key** is saved and its project has active billing, **Routes API** enabled and a restriction that permits Homey's request. Do not use a website restriction.
2. Check both endpoints and the mode. Try the [public walking example](Maps-Examples#look-up-a-route-once) to rule out private endpoints or an unsupported route. If using Homey's location, check the location set on Homey. Coordinates are latitude first.
3. If Google reports quota exhaustion or a connection error, check the project's usage/quotas and internet connection. Do not loop requests; retry once after resolving the cause.
4. For a saved device, press **Refresh route** and confirm **Last refreshed** advances. Old numbers or a true **Saved route results are available** condition do not prove the latest request succeeded. A missing reading makes **Travel time exceeds a limit** fail, not return false.

## Maps address suggestions are empty

1. Verify **Places API (New)** is enabled and allowed for the Maps key. A short query or coordinates may offer only the typed entry.
2. Enter a full address or `latitude, longitude` and use the typed entry instead. This still needs Routes API when calculating. If Repair cannot recover a saved location, enter or select it again.
3. Save and refresh (for devices), or rerun the one-off Flow. Confirm the endpoints in the directions link before relying on the estimate.

## Maps image or traffic is missing

1. First confirm the numeric route refresh worked. Check both **Enable route images** in app settings and **Show route image** on the device; enable **Maps Static API** and allow it for the key.
2. Refresh, then open the **Google Maps route** camera image. Refresh again only after fixing the reported image error; failed image fetches are not retried until the next refresh.
3. For traffic colors choose driving and check both app and device traffic-color toggles before refreshing. A route can still be blue when Google provides no color data or the detailed colored image is too large. A route too detailed even for the plain image may show no image. A missing **Estimated traffic delay** means a usable comparison was not supplied; it is not proof of no delay.

## Still stuck?

Check the [community topic](https://community.homey.app/t/43257) or [open an issue](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/issues). Include the device type, card, symptom and sanitized error, but never include JSON keys, API keys, private URLs or personal text.
