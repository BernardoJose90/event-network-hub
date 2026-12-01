FROM node:22.23.3-alpine3.24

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
