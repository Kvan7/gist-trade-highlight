# User style for trade 2

Adds different highlighting to mods on the trade 2 site

![sample](./img/sample.png)

- [User style for trade 2](#user-style-for-trade-2)
  - [Install](#install)
  - [Customizability](#customizability)
  - [Styles](#styles)
    - [Raw Tag Based](#raw-tag-based)
    - [Raw Tag Based, compact only](#raw-tag-based-compact-only)
    - [Opinionated CSS](#opinionated-css)

## Install

This is intended to be used with the [Stylus](https://github.com/openstyles/stylus)([Firefox Extension](https://addons.mozilla.org/en-US/firefox/addon/styl-us/), [Chrome Extension](https://chromewebstore.google.com/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne)). Simply scroll down to the style you like and click the "install with Stylus" button

Or they can be installed manually via:

1. Find which style you want to install
2. Click to go to that file
3. Click "Raw" in the top right
  a. This should open in with your userstyle manager, just hit save there
  b. Or save to file and load where your browser accepts user styles

## Customizability

All styles can be edited via stylus as they all have configurable colors. Many of the "opinion" options in my custom one are also disablable. To edit colors or disable certain things, just click the Stylus extension and click configure for whichever filter

![configure button](./img/configureButton.png)

![configure menu](./img/configureMenu.png)

## Styles

### Raw Tag Based

[![Install directly with Stylus](https://img.shields.io/badge/Install%20directly%20with-Stylus-00adad.svg)](https://github.com/Kvan7/gist-trade-highlight/raw/refs/heads/main/tagOnly.user.css)

Very rudimentary, just strictly takes the tags on the mods and adds different colors to different tags. The only changes
to strictly the in game tags are adding different colors to str, dex, and int, and making
+levels without the "gem" tag display as +levels with the "gem" tag.
![sample](./img/sample.png)

### Raw Tag Based, compact only

[![Install directly with Stylus](https://img.shields.io/badge/Install%20directly%20with-Stylus-00adad.svg)](https://github.com/Kvan7/gist-trade-highlight/raw/refs/heads/main/tagOnlyCompact.user.css)

Same as above, but doesn't change the "default" view, only the compact one(which had a small amount of highlighting before)

![sample](./img/compactSample.png)

### Opinionated CSS

[![Install directly with Stylus](https://img.shields.io/badge/Install%20directly%20with-Stylus-00adad.svg)](https://github.com/Kvan7/gist-trade-highlight/raw/refs/heads/main/kvanRules.user.css)

This one is one that I use so have customized it a bit more, like highlighting fractured mods better, and fully hiding bonded mods.
Also will be most actively updated since I use it.

![sample](./img/kvanSample.png)

NOTE: ***Hides "Bonded: *" rune modifiers***

(I should really make it hide minion mods too. . . . )
