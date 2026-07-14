# deuZebra 🧟‍♂️📻

A game I built at **12 years old** in a Super Geeks game development course — and, more than a decade later, rescued from Adobe Flash obsolescence.

## The story

This game lived for years on itch.io, running via Flash Player. When browsers dropped Flash support, it stopped working, and the original source code was no longer available either.

I managed to recover the compiled `.swf` file straight from the browser (via DevTools) and rebuilt a way to run it today using [Ruffle](https://ruffle.rs), a Flash emulator built with WebAssembly that runs directly in the browser, no plugins required.

On top of that, I built a new interface: a sidebar styled like a military/post-apocalyptic radio panel, with the game's story, controls, and support for both Portuguese and English.

## About the game

You're an astronaut returning from a two-year space mission. While you were away, a nuclear crisis devastated Earth and turned survivors into zombies. Your mission: eliminate all the zombies before your health, which drops continuously due to radiation, reaches zero. Green items heal you, and weapons scattered across the map provide ammo.

Built at age 12, so it's simple and has its fair share of vintage bugs — part of the charm.

## Tech stack

- Original game built with **Stencyl** (ActionScript / Flash)
- Pixel art and sprites designed in **Aseprite**
- Emulation via **[Ruffle](https://ruffle.rs)** (Rust/WebAssembly)
- Interface (`index.html`) in plain HTML/CSS/JS, no frameworks

## Credits

Made by [Nicolas Messias](https://www.linkedin.com/in/nicolas-messias/) at Super Geeks Alphaville's game development course.
