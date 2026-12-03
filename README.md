# Bahía Social & Sports Club — Landing

Sitio web de una sola página (estático) para **Bahía Social & Sports Club**,
club de deportes de raqueta y social en Bahía de Banderas, Riviera Nayarit.

## Estructura

- `index.html` — página completa (HTML + CSS + JS en un solo archivo, sin build)
- `assets/` — logos e imágenes del club (`assets/photos/`)

## Desarrollo local

No requiere compilación. Servir la carpeta y abrir en el navegador:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Despliegue

Sitio estático: se despliega tal cual en **Vercel** (framework preset: *Other*,
sin build command). Cada push a `main` genera un nuevo despliegue.
