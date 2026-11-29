FROM node:24.22.3-bookworm-slim@sha256:873f586f3794f52281bd039bf02c048a0be08fde619338f9941bad1eb6b34530 AS development
WORKDIR /opt/workspace
COPY --chown=node:node package.json package-lock.json ./
RUN chown node:node /opt/workspace
USER node
RUN test "$(node --version)" = v24.22.3 && test "$(npm --version)" = 11.19.1 && npm ci --ignore-scripts --no-audit --no-fund
COPY --chown=node:node index.html tsconfig.json playwright.config.ts playwright.integration.config.ts vite.config.ts ./
COPY --chown=node:node src ./src
COPY --chown=node:node tests ./tests
COPY --chown=node:node e2e ./e2e
COPY --chown=node:node integration ./integration
EXPOSE 5173
CMD ["npm", "run", "dev"]

FROM development AS browser-tests
USER root
ENV PLAYWRIGHT_BROWSERS_PATH=/opt/chromium
ENV PLAYWRIGHT_OUTPUT_DIR=/tmp/focuspocus-browser-results
RUN ./node_modules/.bin/playwright install --with-deps chromium && rm -rf /var/lib/apt/lists/*
USER node
CMD ["npm", "run", "test:browser"]
