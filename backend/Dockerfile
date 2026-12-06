FROM node:20-alpine

WORKDIR /app

# Instal dependensi lebih dulu agar layer Docker ter-cache dengan baik
COPY package*.json ./
RUN npm ci --omit=dev

# Salin seluruh kode backend (termasuk src/, server.js, index.js, dan uploads/)
COPY . .

EXPOSE 5000

# Pastikan di backend/package.json ada script "start", atau ganti ke ["node", "server.js"]
# CMD ["npm", "start"]
CMD ["node", "index.js"]