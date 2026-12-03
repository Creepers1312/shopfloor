# Stufe 1: Build-Kennung eintragen und Content-Security-Policy aus den Inline-Skripten berechnen.
# Die Kennung (Prüfsumme von index.html) steht in <meta name="sf-build"> und in build-id.txt — offene
# Browser-Tabs vergleichen beides und laden nach einem Update selbst neu (kein Strg+F5 mehr nötig).
FROM node:22-alpine AS csp
WORKDIR /build
COPY csp-hashes.js index.html ./
RUN ID="$(sha256sum index.html | cut -c1-16)" \
 && sed -i "s|<meta name=\"sf-build\" content=\"dev\">|<meta name=\"sf-build\" content=\"$ID\">|" index.html \
 && grep -q "content=\"$ID\"" index.html \
 && printf '%s\n' "$ID" > build-id.txt \
 && node csp-hashes.js index.html shopfloor-csp.conf

# Stufe 2: Nginx ohne Root-Rechte — läuft als Benutzer "nginx" und lauscht deshalb auf Port 8080
FROM nginxinc/nginx-unprivileged:1.31-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY shopfloor-proxy.conf /etc/nginx/shopfloor-proxy.conf
COPY --from=csp /build/shopfloor-csp.conf /etc/nginx/shopfloor-csp.conf
COPY --chmod=755 05-shopfloor-proxy.sh /docker-entrypoint.d/05-shopfloor-proxy.sh
COPY --from=csp /build/index.html /build/build-id.txt /usr/share/nginx/html/
COPY fonts /usr/share/nginx/html/fonts
COPY docs /usr/share/nginx/html/docs
COPY favicon.ico apple-touch-icon.png /usr/share/nginx/html/

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://127.0.0.1:8080/healthz >/dev/null || exit 1
