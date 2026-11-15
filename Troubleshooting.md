[Home](Home)

# Troubleshooting

## Voice list is empty or voice does not stick

1. Verify the JSON is valid, belongs to the intended service account, and the Text-to-Speech API and billing are enabled for its project.
2. Save, wait for the list to reload, select a voice other than the first entry and save again. Reopen settings to check.
3. Check Homey notifications and Google's API dashboard for permission, billing or quota errors. Rotate an exposed key instead of sharing it.

## Speech URL does not play

1. Check that the **Url triggered** Flow is enabled and its **Url** token goes to the player's URL argument, or connect the token-returning action directly.
2. For cloud audio, confirm the player can reach Homey's local address on port 47333 and accepts MP3 or the selected WAV encoding. Guest networks and network isolation can block it.
3. Generate a fresh URL: cached audio is lost after app restart or eviction. For Non-Cloud check the player's internet access and the 200-character limit.
4. Test with short plain text. Review Homey notifications and Google's API status if synthesis fails.

## Speech timing or pauses are wrong

The finish wait uses file duration plus device delay, not actual player feedback; adjust the delay for your player. A later speech request on the same device replaces the previous timer. Test SSML and prefix/suffix settings with a short message. The current Finished trigger may not match due to its listener; use a timed Flow or actual player feedback rather than assuming it fires.

## Translation or language suggestions fail

Verify the case-sensitive project ID, JSON, Translation API, billing, permissions and quotas. Wait for language suggestions after saving settings. Check the source and target languages and test with `Hello`. The app uses the device source setting when an action's optional source is omitted; it does not automatically detect the source.

## YouTube search fails

Check the YouTube-specific API key, enabled YouTube Data API v3, key restrictions, quota and internet access. Try a broader search. An empty result fails with “Nothing found.”

## Still stuck?

Check the [community topic](https://community.homey.app/t/43257) or [open an issue](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/issues). Include the device type, card, symptom and sanitized error, but never include JSON keys, API keys, private URLs or personal text.
