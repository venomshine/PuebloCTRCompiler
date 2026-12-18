# Cambios

## 0.2.0 — 18 de diciembre de 2026

Para **PuebloCTR v0.2.1**. Hay que volver a crear el `.cia` con este `PuebloCTR.exe`: el pack de texturas de la versión
anterior no vale para el motor nuevo. Tus partidas en la SD no se tocan.

- Lo nuevo de PuebloCTR desde v0.1.0-beta1 va dentro: combates y escenas con mucho movimiento más fluidos (usa la
  memoria extra de la New 3DS), el maletín y el inventario en la pantalla de abajo, cuatro armas en la cruceta, la
  opción de brillo del juego, mapeo de botones, puntería con giroscopio sin deriva, trucos, chino simplificado en la
  pantalla de abajo y muchas correcciones (agua que faltaba, cuelgues y bloqueos).
- **La edición japonesa (G4BJ08)** ya se acepta, como la europea y la americana. Sus partidas `.gci` también.
- **Texturas por adelantado:** PuebloPrep crea ahora `textures.pre` (qué texturas lee la consola antes de entrar en
  cada zona). Va dentro del `.cia` y el motor la lee de su romfs.
- `patches/unico-cia.patch` rehecho para PuebloCTR v0.2.1 (y con la lista de texturas desde el romfs).
- Si eliges discos de dos ediciones distintas, ahora dice cuáles son.

## 0.1.0 — 17 de noviembre de 2026

Primera versión, para PuebloCTR v0.1.0-beta1 (el port de Resident Evil 4 de GameCube a la New 3DS).

- De las imágenes de tus dos discos (ISO, GCM o RVZ de Dolphin; ediciones G4BP08 y G4BE08) a **un solo `PuebloCTR.cia`
  con todo el juego dentro**. No hay que copiar la carpeta `3ds/pueblo` a la SD.
- Para Windows (`PuebloCTR.exe`) y Linux (`PuebloCTR-Linux.tar.gz`; probado en Debian 12 y Fedora 40). No instala nada.
- En español y en inglés, con un selector en la primera pantalla: la primera vez, el idioma del PC; luego, el elegido.
- Comprueba cada imagen antes de empezar: edición, número de disco, discos cambiados o mezclados y formatos que no sirven.
- Pack de texturas, vídeos (busca ffmpeg o lo descarga con un botón) y partidas `.gci` / `.gcs` dentro del `.cia`.
- Progreso con el tiempo que queda, md5 del `.cia` e instalación por Wi-Fi con un QR para FBI.
- En el menú HOME, el icono dice «PuebloCTR · Compiled by VENOMSHiNE» (el nombre y la descripción siguen siendo los de
  PuebloCTR).
- Motor de PuebloCTR con `patches/unico-cia.patch`: lee el juego del `.cia`; las partidas, los ajustes y los informes de
  errores siguen en la SD.
