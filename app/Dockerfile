FROM node:26-alpine AS build

WORKDIR /app

COPY .npmrc ./
COPY package.json ./
COPY pnpm-workspace.yaml ./
COPY pnpm-lock.yaml ./

RUN npm install -g corepack --ignore-scripts && \
    corepack enable && \
    pnpm ci --ignore-scripts

ARG DATA_URL

ENV VITE_DATA_URL=${DATA_URL}

COPY src ./src
COPY tsconfig.json ./tsconfig.json
COPY vite.config.ts ./vite.config.ts

RUN sed -i "s|__DATA_URL__|${DATA_URL}|g" src/public/insert-links.js

RUN pnpm run build

FROM nginxinc/nginx-unprivileged:1.31-alpine-slim

COPY --from=build /app/dist /usr/share/nginx/html
COPY /nginx/nginx.conf /etc/nginx/nginx.conf

ARG PORT

RUN sed -i "s|__PORT__|${PORT}|g" /etc/nginx/nginx.conf

EXPOSE ${PORT}

CMD ["nginx", "-g", "daemon off;"]