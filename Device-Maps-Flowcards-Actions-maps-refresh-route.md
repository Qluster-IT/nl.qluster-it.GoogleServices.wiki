[Maps](Device-Maps) / [Flowcards](Device-Maps-Flowcards) / [Actions](Device-Maps-Flowcards-Actions)

# Refresh saved Google Maps route

Choose a configured [Maps device](Device-Maps#add-a-saved-route). No other inputs are needed. The action uses the saved endpoints and mode and waits for the readings to update. It returns no output tokens; get the trip details from [Saved route refreshed](Device-Maps-Flowcards-Triggers-maps-route-updated).

Each refresh uses Routes API. Overlapping refreshes on the same device share the request already in progress. The optional image is requested separately when Homey needs to display it. If the route refresh fails, the action fails and the device can keep its previous readings.

Use the action from a manual start in [the saved-trip example](Maps-Examples#check-a-saved-trip). Once verified, replace that start with a single useful time trigger if desired. Don't wire a refresh back to a refresh-result trigger on the same device.
