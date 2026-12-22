# Wiki HA Panel

HA Panel wyświetla pulpity Home Assistant **natywnie** na dowolnym urządzeniu z Androidem – tablecie lub panelu ściennym: szybko i bez przeglądarki.

| ![Twój pulpit, rysowany natywnie](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/hero-xl.jpg) | ![Twój motyw, jasny lub ciemny](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/themes.jpg) | ![Aktywności i plakietki na żywo](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/live-activities.jpg) | ![Pop-upy i okna szczegółów](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/popups.jpg) | ![Wygaszacz: zegar, zdjęcia, pogoda za szybą](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/screensaver.jpg) | ![M3 Cards i popularne karty niestandardowe](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/m3-overview-light.jpg) | ![Wszystkie ustawienia w Home Assistant](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/sidebar-overview.jpg) | ![Ustawienia na wyświetlaczu, także bez HA](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/settings-display.jpg) |
|---|---|---|---|---|---|---|---|

| Chcę … | Strona |
|---|---|
| skonfigurować wyświetlacz | [Instalacja](Installation) |
| sterować, kiedy ekran jest włączony, przyciemniony lub wyłączony | [Sterowanie ekranem](Screen) |
| pokazywać zegar, zdjęcia lub pogodę w spoczynku | [Wygaszacz ekranu](Screensaver) |
| wysyłać powiadomienia i aktywności na żywo | [Powiadomienia](Notifications) |
| tworzyć powiadomienia bez YAML | [Powiadomienia › Blueprint](Notifications#blueprint) |
| pokazywać rzeczy tylko, gdy ktoś jest w pokoju | [Obecność](Presence) |
| przełączać kilka ustawień naraz (Nie przeszkadzać, Sen …) | [Tryby](Modes.pl) |
| zmienić zoom, pasek tytułu, widok startowy lub przesunięcia | [Ustawienia wyświetlacza](Display-Settings) |
| używać Przeglądu, Obszarów, simon42 lub Grafit | [Pulpity automatyczne](Automatic-Dashboards) |
| sprawdzić, czy moje karty są obsługiwane | [Obsługiwane karty](Cards) · [M3 Cards](M3-Cards) |
| pozwolić wyświetlaczowi sterować ogrzewaniem | [Termostat](Thermostat) |
| używać głosu, proxy Bluetooth lub kamery | [Funkcje](Features) |
| dbać o baterię tabletu | [Automatyka baterii](Battery-Automation) |
| używać Sonoff NSPanel Pro | [NSPanel Pro](NSPanel-Pro) |
| użyć dotykowego wyświetlacza ESP32 (eksperymentalne) | [Wyświetlacze ESP](ESP-Displays) |
| testować nowe wersje jako pierwszy | [Kanał beta](Beta-Channel) |
| wrócić do oryginalnej aplikacji lub odinstalować | [Oryginalna aplikacja i odinstalowanie](Stargate-and-Uninstall) |
| rozwiązać problem | [Rozwiązywanie problemów](Troubleshooting) |
| zgłosić problem | [Zgłaszanie problemów](Reporting-Issues) |
| dodać obsługę karty | [Dodawanie kart](Contributing-Cards) |
| zrozumieć, co i jak jest chronione | [Bezpieczeństwo](Security) |

> [!TIP]
> W Home Assistant ikona książki w nagłówku strony **HA Panel** otwiera tę wiki w Twoim języku.

<details>
<summary>Obsługiwane urządzenia</summary>

- **Shelly Wall Display** X2, X2i, XL (w codziennym użyciu), X1i, X1 (raporty użytkowników; X1 nie ma czujnika zbliżenia)
- **Sonoff NSPanel Pro** 86/120 Gen1 i 86 Gen2 (zob. [NSPanel Pro](NSPanel-Pro))
- **Tablety z Androidem** od Androida 7.0 (np. Teclast T65) i inne panele ścienne z Androidem
  ([daj nam znać](https://github.com/chochb/HA-Panel-Integration/issues/new))

</details>

<details>
<summary>Architektura</summary>

- **Aplikacja Android** ([chochb/HA-Panel](https://github.com/chochb/HA-Panel)) rysuje Lovelace natywnie.
- **Integracja Home Assistant** ([chochb/HA-Panel-Integration](https://github.com/chochb/HA-Panel-Integration))
  instaluje, konfiguruje i łączy aplikację.
- README: [English](https://github.com/chochb/HA-Panel-Integration/blob/main/README.md) ·
  [Deutsch](https://github.com/chochb/HA-Panel-Integration/blob/main/README.de.md)
- Lista zmian: [aplikacja](https://github.com/chochb/HA-Panel/blob/main/CHANGELOG.md) ·
  [integracja](https://github.com/chochb/HA-Panel-Integration/blob/main/CHANGELOG.md)

</details>
