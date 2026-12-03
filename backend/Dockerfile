FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/package*.json ./
RUN npm install --omit=dev
COPY --from=builder /app/server.cjs ./
RUN chown -R node:node /app
USER node
EXPOSE 5000
CMD ["node", "server.cjs"]

