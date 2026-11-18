[Maps](Device-Maps) / [Flowcards](Device-Maps-Flowcards) / [Triggers](Device-Maps-Flowcards-Triggers)

# Saved route refreshed

Choose the Maps device. There are no additional inputs. The card runs after each successful device-button or Flow refresh, even the first and even if travel time is unchanged. It does not start a refresh by itself.

| Token | Result |
| --- | --- |
| **Travel time (min)** | Minutes, rounded to one decimal. |
| **Distance (km)** | Kilometers, rounded to two decimals. |
| **Estimated arrival (ISO 8601)** | UTC timestamp estimated from request time and duration. |
| **Open in Google Maps** | Directions URL; opening it can recalculate the route. |

A separate image fetch does not fire this trigger, and an unavailable image is not necessarily a route failure. For example, [notify after a saved trip refresh](Maps-Examples#check-a-saved-trip) by connecting **Travel time (min)** to the message. Do not refresh the same device from this trigger, or it can loop.
