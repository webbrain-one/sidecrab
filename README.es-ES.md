<div align="center">

# 🦀 Sidecrab

**Una mascota de escritorio para Claude Code.**

Un pequeño cangrejo de píxeles siempre visible que vive en tu pantalla y reacciona a lo que Claude está haciendo. Se sienta en su laptop mientras Claude trabaja, te llama la atención cuando una herramienta necesita permiso, se aleja cuando te vas y se duerme cuando todo se calma.

Inspirado en la mascota Codex en la aplicación de escritorio de ChatGPT y
[claude-status-bar](https://github.com/m1ckc3s/claude-status-bar).

<img src="docs/gifs/hero.gif" width="480" alt="Sidecrab en el escritorio">

</div>

## Qué hace

| | | | |
|:---:|:---:|:---:|:---:|
| ![idle](docs/gifs/idle.gif) | ![working](docs/gifs/working.gif) | ![thinking](docs/gifs/thinking.gif) | ![permission](docs/gifs/permission.gif) |
| **reposo** | **trabajando** | **pensando** | **permiso** |
| descansando en tu escritorio | en su laptop, mostrando cualquier herramienta | pensando en algo | llamando tu atención |

...y un puñado de otros estados y movimientos que te mostrará él mismo.

## Interacciones

| Haz esto | Él hace |
|---|---|
| **Arrastra** a cualquier lugar | se asienta allí y se queda |
| **Haz doble clic** | enfoca la aplicación que ejecuta tu sesión |
| **Haz clic derecho** | abre la configuración |

**Vagar cuando esté inactivo** (desactivado por defecto): después de que te haya estado ausente ~30 segundos, da paseos por la pantalla y regresa a su hogar cuando vuelvas.

## Sombreros

![hats](docs/gifs/hats.png)

Haz clic derecho en **Sombrero** para un sombrero de copa, gorro de cocina, fedora o gorro de helicóptero. Lo que esté puesto viaja con todas sus animaciones.

## Requisitos

Solo Claude Code. Sin node, sin python, nada más. El feed de actividad proviene de un binario pequeño incluido que funciona con los ganchos de Claude Code. Verificado con la **CLI** y la **app de escritorio de Claude**; cualquier otra superficie que active los ganchos en tu `~/.claude/settings.json` también funciona.

## Instalación

```bash
brew install zvoque/tap/sidecrab
sidecrab
```

Aparece en la esquina inferior derecha y tu terminal está libre. Al primer lanzamiento, te pregunta antes de añadir unos pocos ganchos a `~/.claude/settings.json` para poder detectar cuándo Claude está trabajando. Se respalda tu archivo primero, y puedes eliminarlos en cualquier momento desde el menú de clic derecho.

Todo lo demás está en ese menú: tamaño, posición, sombreros, vagar y **Iniciar al iniciar sesión**. Actualiza con `brew upgrade sidecrab`.

## Próximamente

- Un `.dmg` descargable para una instalación sin terminal
- Una versión para Windows

## Marca registrada y propiedad intelectual

Este es un proyecto lateral de código abierto no oficial, no afiliado, respaldado ni patrocinado por Anthropic. "Claude", "Clawd" y el diseño del cangrejo Clawd son marcas registradas y propiedad intelectual de Anthropic, referenciados aquí nombrativamente. Los fotogramas de sprite derivan de la obra artística de Clawd de Anthropic, a través de [claude-status-bar](https://github.com/m1ckc3s/claude-status-bar).

La licencia MIT cubre únicamente el **código fuente** y no otorga derechos sobre las marcas registradas, la marca o la obra artística de Anthropic (ver la nota de alcance en [LICENSE](LICENSE)).

¿Estás violando o obstaculizando tus derechos de autor o marca registrada? Abre un problema o contáctame en X ([@zvoque](https://x.com/zvoque)) y se resolverá rápidamente. Proyecto lateral gratuito, no comercializado.
