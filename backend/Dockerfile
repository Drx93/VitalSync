# Multi-stage build : Taille réduite et sécurité accrue via l'exclusion des outils de dev.
# node:alpine : Base minimaliste (~100Mo vs >1Go), réduit l'empreinte et la surface d'attaque.
# Build, Tests
FROM node:18-alpine AS builder

WORKDIR /usr/src/app

# Dépendances
COPY package*.json ./
RUN npm install

# Source
COPY . .

# Tests
RUN npm run test

# Production
FROM node:18-alpine AS production

WORKDIR /usr/src/app

# Environnement
ENV NODE_ENV=production

# Dépendances Prod
COPY package*.json ./
RUN npm install --omit=dev

# Copie Fichiers
COPY --from=builder /usr/src/app/server.js ./
COPY --from=builder /usr/src/app/.env.example ./

# Sécurité
USER node

# Port
EXPOSE 3000

# Lancement
CMD ["node", "server.js"]
