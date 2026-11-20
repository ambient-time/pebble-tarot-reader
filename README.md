# Tarot Reader

A pocket reading table for Pebble watches. Draw a card, turn it over, and spend a moment
with its meaning. The complete 78-card Rider–Waite–Smith deck lives on the watch,
along with A. E. Waite's upright and reversed meanings. Everything works offline.

[![Get Tarot Reader](https://img.shields.io/badge/Pebble-Get_Tarot_Reader-2563eb?style=flat-square)](https://apps.repebble.com/cadd533080f245c4b7bd8b4a) [![MIT code license](https://img.shields.io/badge/Code-MIT-181717?style=flat-square)](LICENSE) [![Ambient Time collection](https://img.shields.io/badge/Ambient_Time-Collection-181717?style=flat-square)](https://ambient-time.com/watch/pebble/)

<img src="evidence/readability-v0.2/emery-card.png" alt="A revealed, reversed Sun card on a Pebble Time 2" width="200"> <img src="evidence/readability-v0.2/emery-celtic-cross.png" alt="The Celtic Cross overview on a Pebble Time 2" width="200">

Choose a single card, a past/present/emerging three-card spread, the ten-card
Celtic Cross, or an open table with five, six, or seven cards. The Celtic Cross
keeps the arrangement from my web reader. Open Table scatters the cards and
reads their positions as past, present, or emerging influences, with visible
influences above and quieter ones below.

Up and Down move between cards. Select opens a card, reveals it, then opens its
meaning. A single-card draw goes straight to the card. Hold Select on revealed
artwork to enlarge it; Up and Down pan the image, and Back restores the full
card. Select also opens the meaning from the enlarged view. Up and Down scroll
the text; Back returns one step. A filled dot marks
a revealed card in the overview. The current selection has a light background.
Menus use larger, bold type. Meanings appear as black text on a white page;
color is limited to the brass card borders on color watches.
Hold Back to leave the app.

The last reading stays on the watch, including its revealed cards and their
orientations. Choose **Continue** to return. A new draw replaces that
reading. Turn reversals off in the menu to make future draws upright only.

Meanings quote Waite's historical text, including its dated language. The spread
notes use shorter, gender-neutral wording. Readings offer prompts for reflection.

## Credits

I wrote the app and adapted the deck and text. Illustrations: Pamela Colman Smith.
Meanings: A. E. Waite, *The Pictorial Key to the Tarot* (1910). The original illustrations
and text are public domain.

The artwork comes from the [Wikimedia Commons Pictorial Key collection](https://commons.wikimedia.org/wiki/Category:The_Pictorial_Key_to_the_Tarot),
through the local deck at [datapoems.io](https://datapoems.io/clocks/shared/tarot/rws/).
The text packet uses [ekelen/tarot-api](https://github.com/ekelen/tarot-api).
The app bundles the packet and never calls that service.

## Build and validation

Requires Pebble SDK 4.33.1, Python with Pillow, and a C compiler for the draw tests.

```sh
python3 tools/assets.py
pebble build
cc -std=c99 -Wall -Wextra -fsanitize=address,undefined \
  test/reading.c src/c/reading.c -o build/test-reading
build/test-reading
python3 test/assets.py
# Run with the Python interpreter that has pebble-tool installed:
python test/emulator.py diorite --fresh
```

Tarot Reader is a watchapp, with button input and no background clock loop. It runs on
Basalt (Pebble Time and Time Steel), Chalk (Time Round), Diorite (Pebble 2),
Emery (Pebble Time 2), Flint (Pebble 2 Duo) and Gabbro (Pebble Round 2). It does not
target the original Aplite watches. [Version 0.2.0 is on the Pebble Appstore](https://apps.repebble.com/cadd533080f245c4b7bd8b4a).

`reference/cards.json` pins the complete supplied text. `reference/art/` holds
the 78 original snapshots. `reference/sources.json` records their hashes and
the three supplied HTML examples. `tools/assets.py` creates monochrome artwork
at each display size without cropping the original card. Card names also appear
as native text; the reading screen always shows the full name.

Only the current card and its text enter memory. There is no network permission,
phone component, account, analytics, or collection of questions. The watch stores
one reading and the reversals preference locally.

The draw uses a seeded Fisher–Yates shuffle without replacement. Celtic Cross
preserves the web example's 28% reversal chance; other spreads use 50%. Draws are
pseudorandom. The same seed reproduces a reading for testing.

The original 0.1.0 menu was installed and captured on a Time 2.
The 0.2.0 readability changes are covered in [the review](reference/readability-review.md).

See [evidence/readability-v0.2/validation.json](evidence/readability-v0.2/validation.json) for the tested binary,
native targets, and screenshots. Build logs in earlier commits contain absolute
paths from the original build machine.

## License

My application and adaptation code uses the [MIT License](LICENSE), copyright 2026 Luke Steuber.
The historical artwork and text retain their original attribution; the source
packet has separate upstream terms. See [Third-party notices](THIRD_PARTY_NOTICES.md).

## Around here

[Luke Steuber](https://github.com/lukeslp) · [Data Poems](https://github.com/data-poems) · [Ambient Time](https://github.com/ambient-time) · [Actually Useful AI](https://github.com/actually-useful-ai) · [One Impossible Thing](https://github.com/one-impossible-thing)

Questions or collaboration: [luke@lukesteuber.com](mailto:luke@lukesteuber.com).
