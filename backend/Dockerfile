# ==========================================
# ÉTAPE 1 : Le Builder (L'atelier de construction)
# ==========================================
FROM node:20-alpine AS builder
WORKDIR /app

# On copie les fichiers de dépendances
COPY package*.json ./

# On installe TOUTES les dépendances (même celles de dev)
RUN npm install

# On copie tout le code source
COPY . .

# ==========================================
# ÉTAPE 2 : L'Image Finale (Prête pour la production)
# ==========================================
FROM node:20-alpine
WORKDIR /app

# On récupère seulement le nécessaire depuis le Builder
COPY --from=builder /app/package*.json ./

# On installe SEULEMENT les dépendances de production (pas les outils de test)
RUN npm install --omit=dev

# On copie le code source depuis le Builder
COPY --from=builder /app/server.cjs ./

# SÉCURITÉ : On passe sur l'utilisateur "node" (pas l'administrateur root)
USER node

EXPOSE 5000
CMD ["node", "server.cjs"]