# HA Panel Wiki

HA Panel is a native Home Assistant dashboard, built for Shelly Wall Displays (tested: X2, X2i, XL; compatible but
not tested yet: X1, X1i – [please report](https://github.com/chochb/HA-Panel-Integration/issues/new)). It also
runs on Android tablets (reported working: Teclast T65, with battery sensor) and, experimentally, on the Sonoff
NSPanel Pro. It consists of

- the **Android app** ([chochb/HA-Panel](https://github.com/chochb/HA-Panel)) that renders Lovelace natively, and
- the **Home Assistant integration** ([chochb/HA-Panel-Integration](https://github.com/chochb/HA-Panel-Integration))
  that installs, configures and connects the app.

Start with the README ([English](https://github.com/chochb/HA-Panel-Integration/blob/main/README.md) ·
[Deutsch](https://github.com/chochb/HA-Panel-Integration/blob/main/README.de.md)).

## Pages

- [Installation](https://github.com/chochb/HA-Panel-Integration/wiki/Installation) – Marketplace/HACS, app source, adb, setting up a display
- [Security](https://github.com/chochb/HA-Panel-Integration/wiki/Security) – HA user, display key, adb
- [Beta channel](https://github.com/chochb/HA-Panel-Integration/wiki/Beta-Channel) – test new versions on chosen displays first
- [Display settings, zoom, gestures](https://github.com/chochb/HA-Panel-Integration/wiki/Display-Settings) – settings page on the display, zoom, title bar, start page, swipes and gestures
- [Automatic dashboards](https://github.com/chochb/HA-Panel-Integration/wiki/Automatic-Dashboards) – Overview, Areas, simon42, Grafit and other strategy dashboards; compatibility list
- [Supported cards](https://github.com/chochb/HA-Panel-Integration/wiki/Cards) – every card type the app draws, with supported, partly supported and ignored options (generated from the app)
- [M3 Cards](https://github.com/chochb/HA-Panel-Integration/wiki/M3-Cards) – all 65 Material 3 cards of j0sp0r/m3-cards, drawn natively; setup and known gaps
- [Notifications](https://github.com/chochb/HA-Panel-Integration/wiki/Notifications) – notify service, live activities, dynamic badges (as badge, in the screensaver), mute, actions
- [Screen control](https://github.com/chochb/HA-Panel-Integration/wiki/Screen) – on/screensaver/off, waking, entities for automations
- [Screensaver](https://github.com/chochb/HA-Panel-Integration/wiki/Screensaver) – clock, photos, weather images, photo change, dashboard page
- [Presence](https://github.com/chochb/HA-Panel-Integration/wiki/Presence) – live activities and badges only when someone is there; optional screen actions
- [Battery automation](https://github.com/chochb/HA-Panel-Integration/wiki/Battery-Automation) – Android tablets: keep the battery between 20 and 80 % (device or outlet)
- [Stargate and uninstall](https://github.com/chochb/HA-Panel-Integration/wiki/Stargate-and-Uninstall) – switch back to the Shelly app, uninstall, factory reset
- [Troubleshooting](https://github.com/chochb/HA-Panel-Integration/wiki/Troubleshooting)
- [Contributing cards](https://github.com/chochb/HA-Panel-Integration/wiki/Contributing-Cards) – card packages (JSON, no app update), AI prompt and pull request path for new cards
- Changelog: [app](https://github.com/chochb/HA-Panel/blob/main/CHANGELOG.md) · [integration](https://github.com/chochb/HA-Panel-Integration/blob/main/CHANGELOG.md)
