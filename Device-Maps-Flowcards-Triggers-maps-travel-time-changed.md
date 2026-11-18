[Maps](Device-Maps) / [Flowcards](Device-Maps-Flowcards) / [Triggers](Device-Maps-Flowcards-Triggers)

# Travel time changed

Choose a Maps device; there are no other inputs. On a successful refresh, Homey compares the new rounded estimate to the previous numeric reading. If there is no previous reading, or the value is unchanged to one decimal place, the card does not fire. This can report increases or decreases.

- **Travel time (min):** the new estimate.
- **Previous travel time (min):** the previous reading.
- **Travel time change (min):** new minus previous, rounded to one decimal; negative means the trip got shorter.

Connect the new and previous tokens to a message in [the saved-trip example](Maps-Examples#check-a-saved-trip). Two refreshes won't necessarily give different estimates. The trigger does not poll or report changes made between refreshes.
