# Can I call Mum?

A tiny one-page tool that answers one question: **is now a good time to call Mum?** Works for any city in the world.

- 10-second first visit: pick her city (any city or time zone in the world) and her kind of day (early bird, regular, night owl)
- Big answer: *Yes, call now* / *Okay, but she might be busy* / *Not now*
- What she's probably doing, from her daily routine
- The next good window: when you're free **and** she's free
- Her routine and your hours are editable and saved only in your browser

## Why
My mum lives in India and I live in the US. A world clock tells me her time, not whether she's free. The gap also moves between 12h 30m and 13h 30m with US daylight saving, which India doesn't observe.

## How it works
- City search covers ~190 common cities plus every IANA time zone the browser knows.
- One static `index.html`, plain JavaScript, no build step, no backend, no AI.
- Time zones use the browser's built-in `Intl` API, so daylight saving is handled automatically.
- Her day is a list of time blocks marked good / might be busy / don't call. The page checks the next 24 hours in 15-minute steps and finds the first stretch where she's in a good block and you're free.

## Run it
Open `index.html` in a browser. That's it.


## Copyright

© 2026 Sayali Sheode. All rights reserved.

This code is not licensed for reuse. You may view it on GitHub, but you may not copy, modify or redistribute it without written permission.
