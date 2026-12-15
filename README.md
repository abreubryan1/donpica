# Don Pica — Web

Sitio web de **Don Pica**, pica pollo dominicano (República Dominicana).

- `index.html` — página única (HTML/CSS, sin dependencias ni build).
- `assets/` — imágenes del sitio (`hero.jpg`, `combo-familiar.jpg`).
- `CNAME` — dominio personalizado para GitHub Pages: `donpica.com`.

## Pedidos

Don Pica aún no tiene número de pedidos asignado; el canal de pedidos
queda por definir. La página no enlaza a ningún número de WhatsApp.

## Publicación (GitHub Pages)

1. Repo público (GitHub Pages gratuito no sirve sitios desde repos privados en el plan free).
2. Settings → Pages → Source: rama `main`, carpeta raíz.
3. El dominio `donpica.com` (comprado en Lovable) se apunta al sitio desde el
   panel DNS del dominio: registros A a GitHub Pages
   (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153)
   y CNAME `www` → `<usuario>.github.io`.
4. Activar «Enforce HTTPS» cuando el certificado esté emitido.
