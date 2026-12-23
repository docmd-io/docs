---
title: "NGINX 部署"
description: "使用 npx @docmd/core deploy --nginx 在 NGINX 上自托管编译后的 docmd 静态文档，支持整洁 URL 路由、缓存头与自定义 404 页面。"
---

NGINX 可以为 `docmd` 编译生成的静态站点提供高性能的文件分发能力。

## 生成配置文件

一键生成适配当前项目设置的 `nginx.conf`：

```bash
npx @docmd/core deploy --nginx
```

生成的配置包含以下内容：

* **`server_name`**：自动提取自 `docmd.config.json` 中的 `url` 字段（默认为 `localhost`）。
* **SPA 回退路由**：当 `layout.spa: true` 时按需包含 `try_files $uri $uri/ /index.html;`。
* **安全与压缩**：开启 GZIP 压缩并配置安全响应头（`X-Content-Type-Options`、`X-Frame-Options`）。

## 配置文件结构

```nginx "nginx.conf"
server {
    listen 80;
    server_name docs.example.com;
    root /usr/share/nginx/html;
    index index.html;

    # Security Headers
    server_tokens off;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;

    # GZIP Compression
    gzip on;
    gzip_vary on;
    gzip_min_length 256;
    gzip_types text/plain text/css application/json application/javascript
               text/xml application/xml application/xml+rss text/javascript
               image/svg+xml;

    # SPA Routing Fallback (conditional on layout.spa)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Custom 404 Handler
    error_page 404 /404.html;

    # Static Asset Caching (6 months, immutable)
    location ~* \.(?:ico|css|js|gif|jpe?g|png|webp|avif|woff2?|eot|ttf|otf|svg)$ {
        expires 6M;
        access_log off;
        add_header Cache-Control "public, immutable";
    }
}
```

## 部署步骤

1. 编译站点：`npx @docmd/core build`
2. 将编译产物（`site/`）上传至服务器的 Web 根目录（例如 `/var/www/html/` 或 `/usr/share/nginx/html/`）。
3. 将 `nginx.conf` 复制到 `/etc/nginx/conf.d/default.conf`。
4. 重载 NGINX 配置：`sudo systemctl reload nginx`

::: callout tip "重新生成配置" icon:refresh-cw
修改 `docmd.config.json` 中的 `url` 或 `layout.spa` 后，请重新运行 `npx @docmd/core deploy --nginx --force` 以同步最新的配置变更。
:::
