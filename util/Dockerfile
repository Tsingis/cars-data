FROM mcr.microsoft.com/playwright:v1.66.0-noble

WORKDIR /app

RUN npm install -g corepack --force && corepack enable

COPY app/.npmrc ./
COPY app/package.json ./
COPY app/pnpm-workspace.yaml ./
COPY app/pnpm-lock.yaml ./
COPY app/src ./src
COPY app/tsconfig.json ./
COPY app/vite.config.ts ./
COPY app/playwright.config.ts ./

RUN pnpm ci --ignore-scripts && pnpm run build