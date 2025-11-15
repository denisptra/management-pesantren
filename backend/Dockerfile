# Gunakan base image Node.js versi 18 (LTS)
FROM node:18

# Tentukan folder kerja di dalam container
WORKDIR /usr/src/app

# Salin package.json dan package-lock.json
COPY package*.json ./

# Install semua dependencies
RUN npm install

# --- Bagian Penting untuk PRISMA ---
# 1. Salin skema Prisma Anda
COPY prisma ./prisma

# 2. Jalankan 'prisma generate' untuk membuat Prisma Client
# Ini wajib ada SETELAH 'npm install' dan SEBELUM 'COPY . .'
RUN npx prisma generate
# --- Akhir Bagian Prisma ---

# Salin sisa kode aplikasi Anda (src/, dll)
COPY . .

# Beri tahu Docker bahwa aplikasi berjalan di port 3000 (internal)
EXPOSE 3000

# Perintah untuk menjalankan aplikasi (menggunakan nodemon untuk 'dev')
CMD [ "npm", "run", "dev" ]