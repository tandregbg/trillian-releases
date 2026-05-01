# trillian-releases

Release feed for Trillian — the macOS menu-bar app of the Deep Thought ecosystem.

This repo holds release zips and the Sparkle `appcast.xml` that the in-app
updater polls. Source code lives in [tandregbg/trillian](https://github.com/tandregbg/trillian).

## Latest release

[Trillian 1.6.0-alpha.1](https://github.com/tandregbg/trillian-releases/releases/latest)

## Sparkle feed

The app polls
`https://github.com/tandregbg/trillian-releases/releases/latest/download/appcast.xml`.

When a new release is created with `appcast.xml` as one of the assets, all
running Trillian installs check it within 24 hours and offer the update.
