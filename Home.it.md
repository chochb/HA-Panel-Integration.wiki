# Wiki di HA Panel

HA Panel mostra le tue plance di Home Assistant **in modo nativo** su qualsiasi dispositivo Android, tablet o pannello a parete: veloce e senza browser.

| ![La tua plancia, disegnata in modo nativo](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/hero-xl.jpg) | ![Il tuo tema, chiaro o scuro](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/themes.jpg) | ![Attività live e badge live](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/live-activities.jpg) | ![Pop-up e finestre di dettaglio](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/popups.jpg) | ![Salvaschermo: orologio, foto, meteo dietro il vetro](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/screensaver.jpg) | ![M3 Cards e schede personalizzate popolari](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/m3-overview-light.jpg) | ![Tutte le impostazioni in Home Assistant](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/sidebar-overview.jpg) | ![Impostazioni sul display, anche senza HA](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/settings-display.jpg) |
|---|---|---|---|---|---|---|---|

| Voglio … | Pagina |
|---|---|
| configurare un display | [Installazione](Installation) |
| decidere quando lo schermo è acceso, attenuato o spento | [Controllo dello schermo](Screen) |
| mostrare orologio, foto o meteo a riposo | [Salvaschermo](Screensaver) |
| inviare notifiche e attività live a un display | [Notifiche](Notifications) |
| creare notifiche senza YAML | [Notifiche › Blueprint](Notifications#blueprint) |
| mostrare cose solo se c’è qualcuno nella stanza | [Presenza](Presence) |
| cambiare più impostazioni insieme (Non disturbare, Dormire …) | [Modalità](Modes.it) |
| cambiare zoom, barra del titolo, vista iniziale o scorrimenti | [Impostazioni del display](Display-Settings) |
| usare Panoramica, Aree, simon42 o Grafit | [Plance automatiche](Automatic-Dashboards) |
| controllare se le mie card sono supportate | [Card supportate](Cards) · [M3 Cards](M3-Cards) |
| far regolare il riscaldamento dal display | [Termostato](Thermostat) |
| usare voce, proxy Bluetooth o telecamera | [Funzioni](Features) |
| preservare la batteria di un tablet | [Automazione batteria](Battery-Automation) |
| usare un Sonoff NSPanel Pro | [NSPanel Pro](NSPanel-Pro) |
| usare un display touch ESP32 (sperimentale) | [Display ESP](ESP-Displays) |
| provare per primo le nuove versioni | [Canale beta](Beta-Channel) |
| tornare all’app originale o disinstallare | [App originale e disinstallazione](Stargate-and-Uninstall) |
| risolvere un problema | [Risoluzione dei problemi](Troubleshooting) |
| segnalare un problema | [Segnalare un problema](Reporting-Issues) |
| contribuire al supporto di una card | [Contribuire card](Contributing-Cards) |
| capire cosa è protetto e come | [Sicurezza](Security) |

> [!TIP]
> In Home Assistant, l’icona del libro nell’intestazione della pagina **HA Panel** apre questa wiki nella tua lingua.

<details>
<summary>Dispositivi supportati</summary>

- **Shelly Wall Display** X2, X2i, XL (in uso quotidiano), X1i, X1 (segnalazioni degli utenti; l'X1 non ha il sensore di prossimità)
- **Sonoff NSPanel Pro** 86/120 Gen1 e 86 Gen2 (vedi [NSPanel Pro](NSPanel-Pro))
- **Tablet Android** da Android 7.0 (es. Teclast T65) e altri pannelli a parete Android
  ([segnalaci](https://github.com/chochb/HA-Panel-Integration/issues/new))

</details>

<details>
<summary>Struttura</summary>

- L’**app Android** ([chochb/HA-Panel](https://github.com/chochb/HA-Panel)) disegna Lovelace in modo nativo.
- L’**integrazione Home Assistant** ([chochb/HA-Panel-Integration](https://github.com/chochb/HA-Panel-Integration))
  installa, configura e collega l’app.
- README: [English](https://github.com/chochb/HA-Panel-Integration/blob/main/README.md) ·
  [Deutsch](https://github.com/chochb/HA-Panel-Integration/blob/main/README.de.md)
- Registro modifiche: [app](https://github.com/chochb/HA-Panel/blob/main/CHANGELOG.md) ·
  [integrazione](https://github.com/chochb/HA-Panel-Integration/blob/main/CHANGELOG.md)

</details>
