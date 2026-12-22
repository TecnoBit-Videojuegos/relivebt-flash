# Notas de la web actualizadora

Archivo único: `index.html`. GitHub Pages publica la rama `main`.

## Hecho (diciembre 2026)
- Los botones de descarga se crean solos con cada `ReLiveBT_<CONSOLA>.bin` de la release `v1.0` de `ReLiveBT-Controller` (API de GitHub). Si no responde, se usa la lista de respaldo `fwIds`.
- PS1: un solo botón con menú desplegable (se pliega al elegir o tocar fuera): "Kit 3.0 o posterior" (`PS1`) y "Kit anterior a 3.0" (`PS1_legacy`).
- PS2 añadido, también en la sección de información.
- N64 y GameCube descargan desde la cuenta TecnoBit (antes `Odlanier-Lopez`; archivos idénticos).

## Para agregar una consola
Subir `ReLiveBT_<CONSOLA>.bin` a la release `v1.0`. Nombre bonito opcional en `FW_NAMES`.
El texto de la sección de información sí se agrega a mano.

## Publicación del firmware
PS1, PS2 y SNES se publican solos al cambiar `master` del firmware; los demás se suben a mano.
SNES (también para SNES Jr) añadido en diciembre 2026.

## Pendiente
- Más cambios de diseño que se quieran hacer.
