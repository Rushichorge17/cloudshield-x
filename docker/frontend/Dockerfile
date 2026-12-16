# Stage 1: Build React application
FROM node:22-bookworm-slim AS builder

WORKDIR /app

COPY app/proshop/frontend/package.json app/proshop/frontend/package-lock.json ./

RUN npm ci

COPY app/proshop/frontend/ ./

RUN npm run build

# Stage 2: Nginx web server
FROM nginx:alpine

COPY --from=builder /app/build /usr/share/nginx/html

COPY docker/frontend/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]