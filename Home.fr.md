# Wiki HA Panel

HA Panel affiche vos tableaux de bord Home Assistant **en natif** sur n'importe quel appareil Android, tablette ou panneau mural : rapide et sans navigateur.

| ![Votre tableau de bord, dessiné en natif](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/hero-xl.jpg) | ![Votre thème, clair ou sombre](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/themes.jpg) | ![Activités en direct et badges en direct](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/live-activities.jpg) | ![Pop-ups et dialogues de détails](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/popups.jpg) | ![Économiseur : horloge, photos, météo derrière la vitre](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/screensaver.jpg) | ![M3 Cards et cartes personnalisées populaires](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/m3-overview-light.jpg) | ![Tous les réglages dans Home Assistant](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/sidebar-overview.jpg) | ![Réglages sur l'écran, même sans HA](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/settings-display.jpg) |
|---|---|---|---|---|---|---|---|

| Je veux … | Page |
|---|---|
| installer un panneau | [Installation](Installation) |
| régler quand l’écran est allumé, en veille ou éteint | [Contrôle de l’écran](Screen) |
| afficher une horloge, des photos ou la météo au repos | [Écran de veille](Screensaver) |
| envoyer des notifications et activités en direct | [Notifications](Notifications) |
| créer des notifications sans YAML | [Notifications › Blueprint](Notifications#blueprint) |
| n’afficher certaines choses que si quelqu’un est là | [Présence](Presence) |
| changer plusieurs réglages d’un coup (Ne pas déranger, Dormir …) | [Modes](Modes.fr) |
| changer le zoom, la barre de titre, la vue d’accueil ou les balayages | [Réglages du panneau](Display-Settings) |
| utiliser Vue d’ensemble, Pièces, simon42 ou Grafit | [Tableaux de bord automatiques](Automatic-Dashboards) |
| vérifier si mes cartes sont prises en charge | [Cartes prises en charge](Cards) · [M3 Cards](M3-Cards) |
| faire réguler le chauffage par l'écran | [Thermostat](Thermostat) |
| utiliser la voix, le proxy Bluetooth ou la caméra | [Fonctions](Features) |
| ménager la batterie d’une tablette | [Automatisme batterie](Battery-Automation) |
| utiliser un Sonoff NSPanel Pro | [NSPanel Pro](NSPanel-Pro) |
| utiliser un écran tactile ESP32 (expérimental) | [Écrans ESP](ESP-Displays) |
| tester les nouvelles versions en premier | [Canal bêta](Beta-Channel) |
| revenir à l’app d’origine ou désinstaller | [App d’origine et désinstallation](Stargate-and-Uninstall) |
| résoudre un problème | [Dépannage](Troubleshooting) |
| signaler un problème | [Signaler un problème](Reporting-Issues) |
| ajouter la prise en charge d’une carte | [Contribuer des cartes](Contributing-Cards) |
| comprendre ce qui est protégé et comment | [Sécurité](Security) |

> [!TIP]
> Dans Home Assistant, l’icône de livre dans l’en-tête de la page **HA Panel** ouvre ce wiki dans votre langue.

<details>
<summary>Appareils pris en charge</summary>

- **Shelly Wall Display** X2, X2i, XL (en usage quotidien), X1i, X1 (retours d'utilisateurs ; le X1 n'a pas de capteur de proximité)
- **Sonoff NSPanel Pro** 86/120 Gen1 et 86 Gen2 (voir [NSPanel Pro](NSPanel-Pro))
- **Tablettes Android** à partir d’Android 7.0 (p. ex. Teclast T65) et autres panneaux muraux Android
  ([signalez-le](https://github.com/chochb/HA-Panel-Integration/issues/new))

</details>

<details>
<summary>Architecture</summary>

- L’**app Android** ([chochb/HA-Panel](https://github.com/chochb/HA-Panel)) dessine Lovelace en natif.
- L’**intégration Home Assistant** ([chochb/HA-Panel-Integration](https://github.com/chochb/HA-Panel-Integration))
  installe, configure et connecte l’app.
- README : [English](https://github.com/chochb/HA-Panel-Integration/blob/main/README.md) ·
  [Deutsch](https://github.com/chochb/HA-Panel-Integration/blob/main/README.de.md)
- Journal des modifications : [app](https://github.com/chochb/HA-Panel/blob/main/CHANGELOG.md) ·
  [intégration](https://github.com/chochb/HA-Panel-Integration/blob/main/CHANGELOG.md)

</details>
