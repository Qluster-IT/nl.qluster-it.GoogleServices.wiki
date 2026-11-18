[Home](Home) / [Flows](Flows) / [App conditions](Flows-Conditions)

# A new route estimate takes longer than a limit

Ask Google for a fresh travel estimate, then compare it with a limit. This card needs [a Maps API key](App-Settings-Maps) but no Maps device.

## Inputs

- **From** and **To:** choose a Google suggestion or the typed entry for a full address or `latitude, longitude`. Suggestions need Places API (New).
- **Mode:** **Car (with traffic)**, **Public transit**, **Foot** or **Bicycle**.
- **Minutes:** a non-negative number. The comparison uses the unrounded estimate and is strictly greater than the limit. Equal counts as not longer; you can invert the condition.

## Result and limits

There are no output tokens. This is a new Routes API request on each run; it does not change device readings or request an image. Invalid input, no route or a provider failure is an error, not a result of “does not take longer.” In Advanced Flow handle the error separately from the true and false paths.

Try [compare a fresh estimate](Maps-Examples#compare-a-fresh-estimate) with a 20-minute limit. To check a stored estimate without using Google, use [Travel time exceeds a limit](Device-Maps-Flowcards-Conditions-maps-travel-time-above).
