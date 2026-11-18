[Maps](Device-Maps) / [Flowcards](Device-Maps-Flowcards) / [Conditions](Device-Maps-Flowcards-Conditions)

# Travel time exceeds a limit

Select a Maps device and set **Minutes** to a non-negative number. This condition checks whether the saved travel time (rounded to one decimal) is strictly greater than the limit. Equality goes to the false path in the positive form. You can invert the card. There are no output tokens or new Google requests.

If there is no reading, the card fails instead of returning false. A failed refresh can leave an older value. Use [Saved route results are available](Device-Maps-Flowcards-Conditions-maps-route-available) before checking a stored value, or use the refreshed trigger for a fresh one.

Try `20` in [the saved-trip example](Maps-Examples#check-a-saved-trip). Use [the app condition](Flows-Conditions-maps-trip-takes-longer) if you need a new estimate without updating a device.
