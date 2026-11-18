[Maps](Device-Maps) / [Flowcards](Device-Maps-Flowcards) / [Actions](Device-Maps-Flowcards-Actions)

# Calculate a one-off Google Maps route

Get a new estimate for one trip without changing a saved route. Configure your [Maps API key](App-Settings-Maps) and add a [Maps device](Device-Maps#add-a-saved-route). Homey lists this card under that device, but the calculation uses only the inputs on the card.

## Inputs

- **Device:** choose a Maps device; its saved endpoints, mode and image options are not used.
- **From** and **To:** pick an address suggestion or select the typed entry for a full address or `latitude, longitude`. Suggestions require Places API (New).
- **Mode:** **Car (with traffic)**, **Public transit**, **Foot** or **Bicycle**.

## Output tokens

| Token | Result |
| --- | --- |
| **Travel time (min)** | Number, rounded to one decimal. |
| **Distance (km)** | Number, rounded to two decimals. |
| **Estimated arrival (ISO 8601)** | UTC timestamp calculated from request time plus Google's duration. |
| **Open in Google Maps** | Directions URL with the same endpoints and mode. Opening it can give a new estimate or a different route. |

Each run uses Routes API. It does not update a device, fire a saved-route trigger or request an image. A missing route, invalid input or Google request failure fails the action, rather than returning an empty estimate.

In [the one-off example](Maps-Examples#look-up-a-route-once), connect **Travel time (min)** and **Distance (km)** to a notification's message and handle the error path separately.
