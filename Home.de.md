# HA Panel Wiki

HA Panel zeigt deine Home-Assistant-Dashboards **nativ** auf jedem Android-Gerät – Tablet oder Wandpanel: schnell und ohne Browser.

| ![Dein Dashboard, nativ gezeichnet](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/hero-xl.jpg) | ![Dein Theme, hell oder dunkel](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/themes.jpg) | ![Live-Aktivitäten und Live-Badges](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/live-activities.jpg) | ![Pop-ups und Detaildialoge](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/popups.jpg) | ![Bildschirmschoner: Uhr, Fotos, Wetter hinter Glas](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/screensaver.jpg) | ![M3 Cards und beliebte Custom Cards](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/m3-overview-light.jpg) | ![Alle Einstellungen in Home Assistant](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/sidebar-overview.jpg) | ![Einstellungen am Display, auch ohne HA](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/settings-display.jpg) |
|---|---|---|---|---|---|---|---|

| Ich möchte … | Seite |
|---|---|
| ein Display einrichten | [Installation](Installation) |
| steuern, wann der Bildschirm an, gedimmt oder aus ist | [Bildschirmsteuerung](Screen) |
| im Ruhezustand Uhr, Fotos oder Wetter zeigen | [Bildschirmschoner](Screensaver) |
| Mitteilungen und Live-Aktivitäten an ein Display senden | [Mitteilungen](Notifications) |
| Mitteilungen ohne YAML anlegen | [Mitteilungen › Blueprint](Notifications#blueprint) |
| Dinge nur zeigen, wenn jemand im Raum ist | [Anwesenheit](Presence) |
| mehrere Einstellungen auf einmal umschalten (Nicht stören, Schlafen …) | [Modi](Modes.de) |
| Zoom, Titelleiste, Startseite oder Wischen ändern | [Display-Einstellungen](Display-Settings) |
| Übersicht, Bereiche, simon42 oder Grafit nutzen | [Automatische Dashboards](Automatic-Dashboards) |
| prüfen, ob meine Karten unterstützt werden | [Unterstützte Karten](Cards) · [M3 Cards](M3-Cards) |
| die Heizung vom Display regeln lassen | [Thermostat](Thermostat) |
| Sprache, Bluetooth-Proxy oder Kamera nutzen | [Funktionen](Features) |
| einen Tablet-Akku schonen | [Akkuautomatik](Battery-Automation) |
| ein Sonoff NSPanel Pro nutzen | [NSPanel Pro](NSPanel-Pro) |
| ein ESP32-Touch-Display nutzen (experimentell) | [ESP-Displays](ESP-Displays) |
| neue Versionen zuerst testen | [Beta-Kanal](Beta-Channel) |
| zur Original-App zurück oder deinstallieren | [Original-App und Deinstallation](Stargate-and-Uninstall) |
| ein Problem lösen | [Fehlersuche](Troubleshooting) |
| einen Fehler melden | [Fehler melden](Reporting-Issues) |
| Unterstützung für eine Karte beitragen | [Karten beitragen](Contributing-Cards) |
| verstehen, was wie geschützt ist | [Sicherheit](Security) |

> [!TIP]
> In Home Assistant öffnet das Buch-Symbol in der Kopfzeile der Seite **HA Panel** dieses Wiki in deiner Sprache.

<details>
<summary>Unterstützte Geräte</summary>

- **Shelly Wall Display** X2, X2i, XL (im Alltag im Einsatz), X1i, X1 (Nutzerberichte; das X1 hat keinen Annäherungssensor)
- **Sonoff NSPanel Pro** 86/120 Gen1 und 86 Gen2 (siehe [NSPanel Pro](NSPanel-Pro))
- **Android-Tablets** ab Android 7.0 (z. B. Teclast T65) und andere Android-Wandpanels
  ([bitte melden](https://github.com/chochb/HA-Panel-Integration/issues/new))

</details>

<details>
<summary>Aufbau</summary>

- Die **Android-App** ([chochb/HA-Panel](https://github.com/chochb/HA-Panel)) zeichnet Lovelace nativ.
- Die **Home-Assistant-Integration** ([chochb/HA-Panel-Integration](https://github.com/chochb/HA-Panel-Integration))
  installiert, konfiguriert und verbindet die App.
- README: [English](https://github.com/chochb/HA-Panel-Integration/blob/main/README.md) ·
  [Deutsch](https://github.com/chochb/HA-Panel-Integration/blob/main/README.de.md)
- Changelog: [App](https://github.com/chochb/HA-Panel/blob/main/CHANGELOG.md) ·
  [Integration](https://github.com/chochb/HA-Panel-Integration/blob/main/CHANGELOG.md)

</details>
