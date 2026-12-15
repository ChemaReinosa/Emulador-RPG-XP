# Emulador RPG Maker XP (web)

Emulador en HTML/JavaScript para jugar en el navegador a proyectos de
**RPG Maker XP**, con soporte específico para fangames hechos con
**Pokémon Essentials**. Todo se ejecuta en local, en tu navegador:
ningún archivo del juego se sube a ningún servidor.

## Jugar directamente: Pokémon Cantabria

La página de GitHub Pages incluye el fangame **Pokémon Cantabria 1.9.1**
alojado en la carpeta [`roms/pokemon-cantabria/`](roms/pokemon-cantabria/):
al abrir el emulador aparece un botón **«▶ Jugar a Pokémon Cantabria»** y el
juego se descarga solo (con barra de progreso) y arranca sin cargar ningún
archivo. El paquete va recortado para la web —sin `Game.exe` ni herramientas,
con el audio en OGG y los gráficos grandes en WebP sin pérdida— y partido en
trozos base64 (`.b64`) que el emulador recompone en el navegador; el
`manifest.json` de la carpeta lista los trozos con su tamaño y SHA-256.

> ⚖️ **Aviso:** Pokémon Cantabria es un **fangame gratuito y sin ánimo de
> lucro**, hecho por un aficionado. No está afiliado a Nintendo ni a
> The Pokémon Company; Pokémon y sus personajes son marcas de Nintendo,
> Game Freak y Creatures Inc. Si eres titular de derechos y quieres que se
> retire, abre un *issue* y se elimina.

## Cómo usarlo con tu propio proyecto

1. Abre la página del emulador (GitHub Pages o el `index.html` en tu navegador).
2. Pulsa **«Cargar juego (ZIP / Game.rgssad)»** y elige el archivo de tu proyecto:
   - Un **ZIP** con la carpeta completa del juego (la opción recomendada en móvil).
   - Un **`Game.rgssad`** suelto, si el juego viene empaquetado.
   - También puedes añadir archivos sueltos por tandas, o elegir el `Game.exe`
     si lleva el juego incrustado.
3. El emulador detecta si es un proyecto Essentials, muestra su pantalla de
   título y a jugar. La partida se puede guardar y exportar/importar en JSON.

En ordenador con Chrome/Edge también se puede cargar la carpeta entera del
proyecto directamente.

## Controles

- **Táctil:** cruceta en pantalla y botones **Z** (confirmar), **B** (cancelar),
  **START** (menú) y **SELECT**.
- **Teclado:** flechas para moverse, `Z`/`Intro` para confirmar, `X`/`Esc`
  para cancelar, `Intro` para START según el contexto.

## Qué funciona

- Lector propio de datos `.rxdata` (Ruby Marshal) y de archivos `Game.rgssad`.
- Mapas con tilesets y autotiles, colisiones, conexiones de mapa de Essentials
  y eventos estándar de RPG Maker XP (diálogos con códigos de texto, rutas de
  movimiento, interruptores, variables, teletransportes…).
- Recreación desde los datos PBS de Essentials de: equipo, mochila por
  bolsillos, menú START, Pokédex, tiendas, PC, seguidor, encuentros,
  visión de entrenadores y batallas salvajes y de entrenador con captura,
  experiencia, niveles y blackout.
- Música y sonidos del proyecto: MP3/OGG/WAV directos y **MIDI** mediante un
  reproductor propio con sintetizador WebAudio integrado.
- Probado de principio a fin con un fangame Essentials completo (ocho
  medallas verificadas jugando en el navegador).

## Límites conocidos

- **No ejecuta Ruby/RGSS en general:** los scripts personalizados de cada
  proyecto se recrean caso a caso; algo muy específico puede no funcionar.
- La música **MIDI suena con timbres sintetizados**, no idéntica al
  sintetizador MIDI de Windows.
- Las animaciones de batalla originales y las reglas Nuzlocke aún no están
  recreadas.
- El RTP gráfico de RPG Maker XP no viene incluido: si un proyecto lo usa,
  esos gráficos deben venir dentro de su ZIP.

## Estado

Prototipo en desarrollo activo. Si pruebas un proyecto y algo falla,
abre un *issue* contando en qué mapa/pantalla pasa y qué debería ocurrir.
