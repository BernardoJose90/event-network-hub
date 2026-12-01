# --- dev: Vite dev server with hot reload (docker compose) -------------------
FROM node:22.23.5-alpine3.24 AS dev

# Node 22 ships npm 10, which bundles cross-spawn 7.0.6 (CVE-2026-137199,
# CRITICAL, fails CI's Trivy gate). npm 11.21.3 no longer bundles
# cross-spawn at all and supports Node >=22.9. Pinned, not @latest, so
# builds are reproducible: bump it deliberately.
RUN npm install -g npm@11.21.3 \
    && npm cache clean --force

WORKDIR /app
RUN chown node:node /app
USER node

COPY --chown=node:node package.json package-lock.json .npmrc ./
RUN npm ci --no-audit --no-fund

COPY --chown=node:node . .

EXPOSE 5173
CMD ["npm", "run", "dev"]

# --- build: static files into /app/dist ---------------------------------------
FROM dev AS build
RUN npm run build

# --- runtime: nginx serving the build, proxying /api (the cluster image) -----
# No Node or npm in the image at all: smaller, and nothing to run but nginx.
# nginx-unprivileged runs as a non-root user (uid 101) and listens on 8080.
#
# 1.31.x is nginx's mainline line (nginx's own recommendation for
# production): 2026-12, stable 1.30.6 had 4 CRITICAL CVEs fixed only in
# 1.30.7, which had no nginx-unprivileged image yet.
FROM nginxinc/nginx-unprivileged:1.31.7-alpine3.24 AS runtime

# Pull Alpine's security fixes for the base image's system libraries
# (brotli, openssl, musl, zlib, ...), which CI's Trivy gate fails on, then
# drop back to the image's non-root user.
USER root
RUN apk upgrade --no-cache
USER 101

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 8080
