[Maps](Device-Maps) / [Flowcards](Device-Maps-Flowcards) / [Triggers](Device-Maps-Flowcards-Triggers)

# Saved route refresh failed

Choose a Maps device; there are no other inputs. Runs when a saved-route calculation or reading update fails. **Error** is text explaining the failure. Past readings can remain available, so use **Last refreshed** before trusting them.

This trigger does not report standalone image errors or one-off calculations. Connect **Error** to a private notification in [the saved-trip example](Maps-Examples#check-a-saved-trip). If you also notify from the refresh action's error path you can get two messages. Avoid retrying directly from this trigger.
