# Wiki de HA Panel

HA Panel muestra tus paneles de Home Assistant **de forma nativa** en cualquier dispositivo Android, tableta o panel de pared: rápido y sin navegador.

| ![Tu panel, dibujado de forma nativa](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/hero-xl.jpg) | ![Tu tema, claro u oscuro](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/themes.jpg) | ![Actividades en directo e insignias en vivo](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/live-activities.jpg) | ![Pop-ups y diálogos de más información](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/popups.jpg) | ![Salvapantallas: reloj, fotos, el tiempo tras el cristal](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/screensaver.jpg) | ![M3 Cards y tarjetas personalizadas populares](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/m3-overview-light.jpg) | ![Todos los ajustes en Home Assistant](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/sidebar-overview.jpg) | ![Ajustes en la pantalla, incluso sin HA](https://raw.githubusercontent.com/chochb/HA-Panel-Integration/main/docs/images/screens/settings-display.jpg) |
|---|---|---|---|---|---|---|---|

| Quiero … | Página |
|---|---|
| configurar una pantalla | [Instalación](Installation) |
| controlar cuándo la pantalla está encendida, atenuada o apagada | [Control de pantalla](Screen) |
| mostrar reloj, fotos o el tiempo en reposo | [Salvapantallas](Screensaver) |
| enviar notificaciones y actividades en directo | [Notificaciones](Notifications) |
| crear notificaciones sin YAML | [Notificaciones › Blueprint](Notifications#blueprint) |
| mostrar cosas solo si hay alguien en la habitación | [Presencia](Presence) |
| cambiar varios ajustes a la vez (No molestar, Dormir …) | [Modos](Modes.es) |
| cambiar zoom, barra de título, vista de inicio o deslizamientos | [Ajustes de la pantalla](Display-Settings) |
| usar Resumen, Áreas, simon42 o Grafit | [Paneles automáticos](Automatic-Dashboards) |
| comprobar si mis tarjetas son compatibles | [Tarjetas compatibles](Cards) · [M3 Cards](M3-Cards) |
| que la pantalla regule la calefacción | [Termostato](Thermostat) |
| usar voz, proxy Bluetooth o cámara | [Funciones](Features) |
| cuidar la batería de una tableta | [Automatización de batería](Battery-Automation) |
| usar un Sonoff NSPanel Pro | [NSPanel Pro](NSPanel-Pro) |
| usar una pantalla táctil ESP32 (experimental) | [Pantallas ESP](ESP-Displays) |
| probar primero las versiones nuevas | [Canal beta](Beta-Channel) |
| volver a la app original o desinstalar | [App original y desinstalación](Stargate-and-Uninstall) |
| resolver un problema | [Solución de problemas](Troubleshooting) |
| informar de un problema | [Informar de un problema](Reporting-Issues) |
| aportar soporte para una tarjeta | [Contribuir tarjetas](Contributing-Cards) |
| entender qué se protege y cómo | [Seguridad](Security) |

> [!TIP]
> En Home Assistant, el icono de libro en la cabecera de la página **HA Panel** abre esta wiki en tu idioma.

<details>
<summary>Dispositivos compatibles</summary>

- **Shelly Wall Display** X2, X2i, XL (en uso diario), X1i, X1 (informes de usuarios; la X1 no tiene sensor de proximidad)
- **Sonoff NSPanel Pro** 86/120 Gen1 y 86 Gen2 (ver [NSPanel Pro](NSPanel-Pro))
- **Tabletas Android** desde Android 7.0 (p. ej. Teclast T65) y otros paneles de pared Android
  ([infórmanos](https://github.com/chochb/HA-Panel-Integration/issues/new))

</details>

<details>
<summary>Arquitectura</summary>

- La **app Android** ([chochb/HA-Panel](https://github.com/chochb/HA-Panel)) dibuja Lovelace de forma nativa.
- La **integración de Home Assistant** ([chochb/HA-Panel-Integration](https://github.com/chochb/HA-Panel-Integration))
  instala, configura y conecta la app.
- README: [English](https://github.com/chochb/HA-Panel-Integration/blob/main/README.md) ·
  [Deutsch](https://github.com/chochb/HA-Panel-Integration/blob/main/README.de.md)
- Registro de cambios: [app](https://github.com/chochb/HA-Panel/blob/main/CHANGELOG.md) ·
  [integración](https://github.com/chochb/HA-Panel-Integration/blob/main/CHANGELOG.md)

</details>
