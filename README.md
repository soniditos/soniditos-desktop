<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

<a href="https://soniditos.com/desktop">
  <img src="docs/hero.webp" width="100%" alt="Soniditos Desktop: la app de escritorio de open.soniditos.com con su barra de controles propia">
</a>

<h1 align="center">Soniditos Desktop</h1>

<p align="center"><b>Cliente de escritorio oficial para <a href="https://open.soniditos.com">open.soniditos.com</a>.</b></p>

<p align="center">
  <a href="https://soniditos.com/desktop"><img src="https://img.shields.io/badge/web-soniditos.com%2Fdesktop-b7bdf8?style=flat-square" alt="Web"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-green?style=flat-square" alt="Licencia MIT"></a>
  <img src="https://img.shields.io/badge/Electron-42-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron 42">
  <a href="https://github.com/soniditos/soniditos-desktop/releases/latest"><img src="https://img.shields.io/github/v/release/soniditos/soniditos-desktop?style=flat-square&label=descargar" alt="Última versión"></a>
</p>

## Qué es

Una aplicación de escritorio, hecha con Electron, que abre [open.soniditos.com](https://open.soniditos.com) en su propia ventana, con una barra de controles a medida, el tema de la web sincronizado y la canción en curso en tu perfil de Discord.

## Características

- **Barra de controles personalizada** con botones de ventana y navegación (atrás, adelante, recargar) integrados.
- **Tema automático**: detecta el tema claro u oscuro de la web y adapta la ventana al instante.
- **Canción en curso** visible en la barra de título, con su portada.
- **Discord Rich Presence**: muestra lo que estás escuchando en tu perfil de Discord, con portada y enlace directo a la canción.
- **Instancia única**: si la app ya está abierta, la trae al frente en lugar de abrir otra ventana.
- **Icono en la bandeja del sistema** para mostrar o cerrar la app.
- **Actualizaciones automáticas** desde GitHub Releases.

## Empezar

### Instalación

Descarga el instalador para Windows (`Soniditos-Setup-<versión>.exe`) desde [**Releases**](https://github.com/soniditos/soniditos-desktop/releases/latest), ejecútalo y listo.

La app se **actualiza automáticamente** cuando hay una nueva versión disponible.

### Desarrollo

Requisitos: Node.js 18+ y npm 9+.

```bash
git clone https://github.com/soniditos/soniditos-desktop.git
cd soniditos-desktop
npm install
npm start
```

| Comando | Descripción |
|---|---|
| `npm start` | Arranca en modo desarrollo |
| `npm run build` | Compila el instalador localmente sin publicar (en `dist/`) |
| `npm run release` | Compila y publica en GitHub Releases (lee el token de un `.env`) |
| `npm run icon` | Regenera todos los iconos desde `src/assets/tray-icon.png` |

## Cómo funciona

```
soniditos-desktop/
├── src/
│   ├── main.js             # Proceso principal: ventana, vistas, IPC, tema, RPC, actualizaciones
│   ├── controls.html       # Barra de título personalizada (BrowserView de 40 px)
│   ├── preload.js          # Puente IPC entre main.js y controls.html (contextBridge)
│   ├── splash-dark.html    # Pantalla de carga, tema oscuro
│   ├── splash-light.html   # Pantalla de carga, tema claro
│   ├── config.json         # Configuración de Discord RPC (Client ID y textos)
│   └── assets/             # Iconos de la app y de la bandeja del sistema
├── build/
│   └── installer.nsh       # Personalización del instalador NSIS (Windows)
└── package.json
```

**Ventana y vistas.** La ventana principal no tiene borde nativo (`frame: false`). Sobre ella se montan dos `BrowserView`:

| Vista | Posición | Contenido |
|---|---|---|
| `controlsView` | 40 px fijos arriba | `controls.html`: controles de ventana, navegación y canción en curso |
| `contentView` | El resto | `https://open.soniditos.com` |

**Sincronización de tema.** La web expone `data-theme-id` en el elemento `<html>`: `"1"` para oscuro, `"2"` para claro. Al cargar la página se inyecta un `MutationObserver` que guarda el valor en `window.__sntThemeId`. Un intervalo de 300 ms lee ese valor y, si ha cambiado, ajusta el `backgroundColor` de la ventana y la clase CSS de `controls.html`.

**Discord Rich Presence.** Lee `navigator.mediaSession` (título, artista, álbum, portada) y el tiempo de reproducción directamente del DOM cada segundo. La presencia incluye la portada como imagen y un botón que enlaza a la canción en open.soniditos.com.

**Actualizaciones automáticas.** `electron-updater` comprueba GitHub Releases 3 segundos después del arranque. La descarga es silenciosa y la instalación se ejecuta automáticamente al salir. Cuando la actualización está lista, el menú de la bandeja muestra la opción de reiniciar para instalarla.

## Licencia

[MIT](LICENSE) © 2026

---

<p align="center">Hecho por <a href="https://github.com/virtuanista">Pepe Alvar</a> · <a href="https://virtuanista.github.io/">Portafolio</a> · <a href="https://virtuanista.github.io/p/sondesk/">Ficha del proyecto</a></p>
