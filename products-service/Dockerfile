# Stage 1: Install dependencies & generate Prisma Client
FROM node:22-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY prisma ./prisma/
RUN npx prisma generate

# Stage 2: Final production runtime
FROM node:22-alpine
WORKDIR /app

ENV NODE_ENV=production

# Copy production dependencies (including the generated Prisma Client)
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./

# Copy your application code and prisma schema
COPY . .

USER node
EXPOSE 3002

CMD ["npm", "start"]


