# Stage 1: Install production dependencies
FROM node:22-alpine AS deps
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

# Stage 2: Final production runtime
FROM node:22-alpine
WORKDIR /app

ENV NODE_ENV=production

# Copy installed dependencies and package metadata
COPY --from=deps /app/node_modules ./node_modules
COPY package*.json ./

# Copy application code and static assets
COPY server.js ./
COPY public ./public

USER node
EXPOSE 3000

CMD ["node", "server.js"]

