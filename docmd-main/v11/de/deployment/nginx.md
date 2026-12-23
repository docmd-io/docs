---
title: "Deployment mit NGINX"
description: "Hoste kompilierte statische docmd-Dokumentationen selbst mit NGINX über npx @docmd/core deploy --nginx, inklusive Clean-URL-Routing, Caching-Headern und eigener 404-Seite."
---

NGINX liefert kompilierte docmd-Websites mit hoher Performance als statische Dateien aus.

## Konfiguration erzeugen

Erstelle eine vorkonfigurierte `nginx.conf` passend zu deinen Projekteinstellungen:

```bash
npx @docmd/core deploy --nginx
```

Die erzeugte Konfiguration enthält:

* **`server_name`**: Wird aus der Eigenschaft `url` in `docmd.config.json` abgeleitet (Standard: `localhost`).
* **SPA-Fallback**: Fügt `try_files $uri $uri/ /index.html;` automatisch hinzu, wenn `layout.spa: true` aktiv ist.
* **Sicherheit & Komprimierung**: Konfiguriert GZIP-Komprimierung sowie Sicherheits-Header (`X-Content-Type-Options`, `X-Frame-Options`).

## Aufbau der Konfiguration

```nginx "nginx.conf"
server {
    listen 80;
    server_name docs.example.com;
    root /usr/share/nginx/html;
    index index.html;

    # Sicherheits-Header
    server_tokens off;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;

    # GZIP-Komprimierung
    gzip on;
    gzip_vary on;
    gzip_min_length 256;
    gzip_types text/plain text/css application/json application/javascript
               text/xml application/xml application/xml+rss text/javascript
               image/svg+xml;

    # SPA-Routing-Fallback (abhängig von layout.spa)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Eigene 404-Fehlerseite
    error_page 404 /404.html;

    # Caching statischer Assets (6 Monate, unveränderlich)
    location ~* \.(?:ico|css|js|gif|jpe?g|png|webp|avif|woff2?|eot|ttf|otf|svg)$ {
        expires 6M;
        access_log off;
        add_header Cache-Control "public, immutable";
    }
}
```

## Deployment-Schritte

1. Kompiliere die Website: `npx @docmd/core build`
2. Übertrage die kompilierten Dateien (`site/`) in das Web-Stammverzeichnis deines Servers (z. B. `/var/www/html/` oder `/usr/share/nginx/html/`).
3. Kopiere `nginx.conf` nach `/etc/nginx/conf.d/default.conf`.
4. Lade NGINX neu: `sudo systemctl reload nginx`

::: callout tip "Neu erzeugen" icon:refresh-cw
Wenn du `url` oder `layout.spa` in `docmd.config.json` aktualisierst, führe `npx @docmd/core deploy --nginx --force` erneut aus, um die Konfiguration abzugleichen.
:::
