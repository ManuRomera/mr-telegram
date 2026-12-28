<p align="center">
  <img src="docs/img/banner.png" alt="MR- Telegram · Mensajería privada para cualquier sistema de Foundry VTT" width="100%">
</p>

# MR- Telegram

<p align="center">
  <a href="https://github.com/ManuRomera"><img alt="Manu Romera · Digital RPG Design" src="https://raw.githubusercontent.com/ManuRomera/ManuRomera/main/badges/mr-firma.svg" height="28"></a>
  <a href="https://github.com/ManuRomera/mr-telegram/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/ManuRomera/mr-telegram?include_prereleases&style=for-the-badge&color=2a9d8f&label=release"></a>
  <a href="https://foundryvtt.com"><img alt="Foundry VTT V13 – V14" src="https://img.shields.io/badge/Foundry%20VTT-V13%20%E2%80%93%20V14-57d8c8?style=for-the-badge"></a>
  <a href="https://github.com/ManuRomera/mr-telegram/releases"><img alt="Downloads" src="https://raw.githubusercontent.com/ManuRomera/ManuRomera/main/badges/descargas/mr-telegram.svg"></a>
  <img alt="System" src="https://img.shields.io/badge/system-agnostic-2b3245?style=for-the-badge">
</p>

**Foundry VTT v13 + v14 · System agnostic · Español / English**

MR- Telegram turns the former “The Rateful Eight · Private Telegraph v7” macro into an always-on Foundry module designed for any game system.

<p align="center">
  <img src="docs/img/hilo.png" alt="Conversación privada entre el GM y un jugador" width="58%">
  <img src="docs/img/tirada-secreta.png" alt="Diálogo de tirada secreta con fórmula, resolución y objetivo" width="40%">
</p>

## English

### What it fixes
- **True concurrent typing:** drafts are stored locally in the browser and never call `User#setFlag` while typing. One user typing cannot force another user's UI to re-render.
- **No composer re-render on incoming messages:** message hooks update only the thread/sidebar. The textarea, caret and draft remain untouched.
- **Much better long-session performance:** module messages are indexed once and maintained incrementally. The UI renders only the latest configurable block of messages and loads older history on demand.
- **Automatic startup:** no macro execution after reload is required.

### Included features
- Private GM ↔ player channels, offline delivery and unread counters.
- Floating receiver, replies, pins, search, GM global search, private bulk send and private GM notes.
- Unlimited saved texts for the GM (stored in the world, with edit, delete and search), sent to one or several players in one click.
- Pop-out window to run the messenger from a second screen.
- Secret system-agnostic rolls with optional Dice So Nice visualization only for the GM and controlled reveal.
- Optional Mausritter adapter: STR/DEX/WIL saves with normal/advantage/disadvantage while keeping the core module system-agnostic.
- Item/document/image/link attachments; Items can be claimed into the player's actor.
- Persistent drafts, read state and Sent/Delivered/Read status.
- Window position and size memory.
- Accessibility: A/A+/A++, high contrast, reading mode and reduced motion.
- Themes: Modern messenger, 1920s telegram, Letter, Green phosphor terminal, Amber terminal, Noir, Clean light and a custom theme editor.
- Seven lightweight CC0 notification sounds, selected automatically by theme or manually per user, played through Foundry's Interface audio channel.
- One module for Foundry v13 and v14.
- Spanish and English localization through `lang/es.json` and `lang/en.json`.
- One-time import of the old `world.r8SecretCommsV3` message flags when a GM first enables the module.

### Install
Copy the `mr-telegram` folder into `Data/modules/`, restart Foundry, enable **MR- Telegram** in Manage Modules, then open it from the floating envelope button or with **Ctrl+Shift+M**.

## Español

### Qué corrige
- **Escritura simultánea real:** los borradores se guardan localmente en el navegador y escribir no ejecuta `User#setFlag`. Un usuario escribiendo ya no provoca re-renderizados en los demás.
- **El compositor no se vuelve a dibujar al recibir mensajes:** los hooks actualizan solamente historial y avisos. El textarea, el cursor y el borrador permanecen intactos.
- **Rendimiento en sesiones largas:** los mensajes se indexan una sola vez y el índice se mantiene de forma incremental. Solo se dibuja el bloque reciente configurado y el historial antiguo se carga bajo demanda.
- **Arranque automático:** ya no hay que ejecutar una macro después de recargar Foundry.

### Funciones
- Canales privados Dirección ↔ jugador, mensajes offline y no leídos.
- Receptor flotante, respuestas, mensajes fijados, búsqueda, búsqueda global del GM, envío múltiple, plantillas y notas privadas.
- Tiradas secretas universales con Dice So Nice opcional y revelado controlado.
- Adaptador Mausritter opcional: salvaciones STR/DEX/WIL normal/ventaja/desventaja sin acoplar el núcleo a ese sistema.
- Adjuntos de Items, documentos, imágenes y enlaces; los Items pueden recogerse en la ficha.
- Borradores persistentes, estado de lectura y Enviado/Recibido/Leído.
- Memoria de posición y tamaño de ventana.
- Accesibilidad: A/A+/A++, alto contraste, lectura máxima y reducción de movimiento.
- Diseños: mensajería moderna, telegrama años 20, carta, fósforo verde, terminal ámbar, noir, claro y editor de tema personalizado.
- Siete avisos sonoros CC0 ligeros, elegidos automáticamente según el diseño o manualmente por cada usuario y reproducidos por el canal Interfaz de Foundry.
- Un solo módulo para Foundry v13 y v14.
- Español e inglés mediante `lang/es.json` y `lang/en.json`.
- Importación única del historial antiguo marcado con `world.r8SecretCommsV3` cuando el GM activa el módulo por primera vez.

### Instalación
Copia la carpeta `mr-telegram` en `Data/modules/`, reinicia Foundry, activa **MR- Telegram** en Administrar módulos y ábrelo con el botón flotante del sobre o **Ctrl+Shift+M**.

## Manifest
`https://raw.githubusercontent.com/ManuRomera/mr-telegram/main/module.json`

## Licencia · License

[MIT](LICENSE) © Manu Romera. El logotipo MR queda fuera. Sonidos de Kenney, [CC0](sounds/LICENSE-KENNEY.txt).

[MIT](LICENSE) © Manu Romera. The MR logo is not covered. Sounds by Kenney, [CC0](sounds/LICENSE-KENNEY.txt).

---

<p align="center">
  <a href="https://github.com/ManuRomera">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ManuRomera/ManuRomera/main/brand/MR_09_Monograma_Marfil_Transparente.png">
      <img src="https://raw.githubusercontent.com/ManuRomera/ManuRomera/main/brand/MR_10_Monograma_Negro_Transparente.png" alt="MR · Manu Romera" height="56">
    </picture>
  </a><br>
  <sub>Hecho por <a href="https://github.com/ManuRomera"><b>Manu Romera</b></a> · Digital RPG Design</sub>
</p>
