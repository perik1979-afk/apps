# Apps de Perik 📱

Web de aplicaciones hechas por mí, con descarga directa en APK.

## Apps publicadas

- **Saldo Consorcio Andalucía** — saldo y viajes de la tarjeta del Consorcio de transporte por NFC, sin anuncios ni internet.
- **Rigoberta Weather** — el tiempo en directo de la estación Rigoberta y de cualquier estación Weathercloud: previsión por horas, mareas, mapas animados, avisos AEMET y widget.

## Despliegue

Cada push a `main` dispara automáticamente:

- GitHub Pages (reconstruye solo): https://perik1979-afk.github.io/apps/
- Cloudflare Workers vía GitHub Actions (~30 s): https://apps.juegos-site.workers.dev