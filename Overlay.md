# Overlay

Pick a hero, then either **Capture game screen + overlay** or type the three cards by hand. The capture
(`getDisplayMedia`, 5 fps) hands frames to a Web Worker that runs the [screen reader](Screen-Reader), so the
page never blocks.

## The worker paces the loop

`src/brawl/worker.ts` asks the page for a frame, reads it, waits 250 ms and asks again. The pacing lives in
the worker because page timers are throttled to once a second (Chrome: once a minute after five minutes)
while the game has the foreground and the browser tab is hidden, which used to freeze the advice until an
alt-tab. Worker timers are not throttled.

Reading the three cards takes about 200-300 ms at 2560×1440. The labels and the hero bar are read only when
a new set of cards is accepted, and a read is accepted once two consecutive frames agree. The inventory grid
is accepted the same way.

## The always-on-top window

In Chrome and Edge the same click opens the advice in a Document Picture-in-Picture window, which stays on
top of the game. Run Deadlock in **borderless windowed** mode: exclusive fullscreen hides the overlay, and
only the overlay, since the capture itself keeps working.

Firefox has no always-on-top web window. There the **Advice window** button opens the advice in a plain
popup for a second monitor, and everything else works the same. If the browser blocks it, pop-ups have to be
allowed for the site.

`getDisplayMedia` consumes the click's user activation, so opening the overlay can need a second click after
the capture has started.
