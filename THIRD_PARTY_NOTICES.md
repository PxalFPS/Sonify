# Third-party notices

Sonify is an independent project. It is not affiliated with, endorsed or
sponsored by Spotify AB. Spotify is a trademark of Spotify AB.

## Spotifast

Sonify is built on Spotifast 0.19.0, revision
2463f0208de7d80ff35203d95e1f795bebedb42a,
https://github.com/crmne/spotifast. Most of Sonify's source comes from it.

MIT License. Copyright (c) 2026 Carmine Paolino. The full text is in LICENSE.

## Rustify

Rustify, revision baf7bda849a58c1f6532d505a865a6d4c6465f72,
https://github.com/Davidonchik/rustify, was studied for interface ideas.
The colours of twelve built-in themes (Catppuccin Mocha to True Black, in
src/prefs.rs) are taken from its style sheet, and Sonify's style and shape
settings follow its own. The Glass style follows the look and the figures of
its glass, and the backdrop's veil (src/ui/backdrop.rs) is computed as it
does. No other Rustify source is included.

MIT License. Copyright (c) 2026 Rustify contributors. The terms are those in
LICENSE.

## rust-glass

The shader of the Glass style (src/ui/glass.frag) is ported from rust-glass
0.4.0, https://github.com/MasterKPG/rust-glass, as Rustify carries it.

MIT or Apache-2.0. Copyright (c) 2026 Mohammad Amara. The MIT terms are those
in LICENSE.

## Rust crates

The fastframe, egui, winit, cpal, librespot and hyper-proxy2 crates come from
the forks pinned in Cargo.toml, under their own MIT or Apache-2.0 licences.
Every crate's licence text is in THIRD_PARTY_LICENSES.txt, written by
tools/licences.py; versions are in Cargo.lock.

## Fonts and icons

Inter (SIL Open Font License 1.1), Noto Emoji (SIL Open Font License 1.1) and
Lucide icons (ISC). Their licences are in assets/ and in the same file.
