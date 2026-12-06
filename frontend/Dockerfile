FROM node:24.23.0-bookworm-slim@sha256:f3690d9da7fcdea20facb2f14f08cbd0f6e442164d8b4bae44f11e850597b48f AS development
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
