<p align="center"><img src="og.png" alt="Lemofairs: small, stubborn business problems, taken off your desk and handed back solved." width="720"></p>

# Lemofairs

**Your affairs, chauffeured.** The website of Lemofairs, a studio that takes the small, stubborn problems off a business's desk and hands them back solved.

**Live:** [shaurya-jhawar.github.io/Lemofairs](https://shaurya-jhawar.github.io/Lemofairs/)

## The idea

"Lemo" is a nickname, as in *limousine*. It came from a joke a friend didn't get, and it stuck because the founder is tall. So the whole site is built on one idea: **things stretch**. Long things stretch sideways, tall things stretch up.

- **The wordmark** arrives squeezed and stretches edge to edge, like a limo pulling up. Drag it and it pulls like taffy, then springs back.
- **The car** is a stretch limousine that grows as you scroll. Each window is a kind of problem it handles; the last one, beside the driver, is *your seat*.
- **The route** sets out how a job runs as a transit timetable: Pickup, The ride, Drop-off.
- **The name** puts *Lemo* (tall) beside *Limo* (long).
- **Arrivals** is a chauffeur's name board that shows the visitor's name as they type it, squeezing or stretching the letters to fit.
- The page colour runs from day to dusk to night as you scroll.

## How it's built

- One hand-written `index.html`. No framework, no build step, no dependencies.
- Two variable Google Fonts: [Anybody](https://fonts.google.com/specimen/Anybody) (its width axis does the stretching) and [Newsreader](https://fonts.google.com/specimen/Newsreader).
- Motion is driven by a small scroll loop and a ~10-line spring, used only for things that physically move.
- Respects `prefers-reduced-motion`: the car becomes a plain sideways list with arrow buttons and nothing animates.
- Keyboard friendly: every window in the car can be reached with Tab, and focus is always visible.
- Messages go straight to WhatsApp or email; the site stores nothing.

## Editing

Everything you'd want to change is near the top of the script in `index.html`:

- `WINDOWS`: the problems shown in the car (who, title, description, what they get).
- `CONTACT`: the WhatsApp number and email the form sends to. The same number and email also appear in the Arrivals section's HTML.

## Running it locally

Open `index.html` in a browser. That's it.

## Rights

© 2026 Lemofairs. The code is here to read and learn from. The Lemofairs name, copy and visual identity are not licensed for reuse.
