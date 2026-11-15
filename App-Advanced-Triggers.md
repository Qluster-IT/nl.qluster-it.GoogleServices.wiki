# Advanced Triggers integration

[Home](Home) · [Flow examples](Flow-Examples)

Advanced Triggers can optionally route announcement requests to a shared
receiving Flow. Its Sequential mode queues Flow work, not verified speaker
playback.

## Set up and test

1. Make [one Google announcement](Flow-Examples#play-an-announcement) work.
2. Follow [Advanced Triggers' first receiver setup](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/wiki/Getting-Started).
3. Connect the receiver's **Text 1** to the speech card's **Text** field.
4. Send one harmless message and check the URL/player route.
5. Before trying several requests, run its
   [Sequential test](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/wiki/Examples#run-requests-one-after-another).

A waiting Google condition provides an estimated duration-based wait.
Read [the timing discussion](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/wiki/Execution-and-Debounce#sequential-is-not-a-speaker-playback-detector)
and [sound-before-speech example](Flow-Examples#play-a-sound-before-speech).
Firmware and the player's completion behavior affect ordering; do not assume
the queue proves every spoken message finished.
