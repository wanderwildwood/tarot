<img src="screenshots/icon-512.png" width="96" alt="">

# Tarot

A tarot deck with a card for the day, three spreads, a journal and the Rider-Waite-Smith pictures in gray. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![Today's card](screenshots/1-today.png) | ![What the card means](screenshots/2-meaning.png) | ![A three-card spread](screenshots/3-spread.png) | ![The deck](screenshots/4-cards.png) |

## Features

- **Today:** one card, the same all day.
- **Spreads:** one card, past, present and future, or the Celtic Cross.
- **Journal:** every reading with its date and your notes.
- **The deck:** all 78 cards with both meanings, and zoom on the pictures.
- **Reversed cards:** on or off, as you like.
- **Keep a copy:** export the journal and restore it.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- The meanings describe what a card is about. They do not predict anything.

## Install

Download [tarot.apk](https://github.com/wanderwildwood/tarot/releases/latest/download/tarot.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

No internet permission and no permissions to ask for. No account, no ads and no tracking. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

Pictures by Pamela Colman Smith, from scans on Wikimedia Commons, in the public domain ([about the art](ART.md)). Meanings written for this app, drawing on A. E. Waite's *The Pictorial Key to the Tarot* (public domain). Icons are from [Material Symbols](https://fonts.google.com/icons) (Apache 2.0).

[GPL-3.0-only](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
