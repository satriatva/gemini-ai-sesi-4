# Gemini Flash API (Express) — Hacktiv8 Maju Bareng AI (Sesi 4)

Project ini adalah contoh **REST API sederhana** menggunakan **Express.js** + **Gemini API (Google GenAI SDK)** untuk:
- Generate text dari prompt
- Generate text dari gambar (image + prompt)
- Generate ringkasan dari dokumen (document)
- Generate transkrip dari audio (audio)

Repo ini dikumpulkan untuk **Hacktiv8 Kelas Maju Bareng AI — Sesi 4**.

---

## Tech Stack
- Node.js (ESM / `type: module`)
- Express.js
- Multer (upload file multipart/form-data)
- dotenv
- `@google/genai`

---

## Fitur & Endpoint
Base URL: `http://localhost:3000`

| Method | Endpoint | Body | Deskripsi |
|---|---|---|---|
| POST | `/generate-text` | JSON | Generate text dari prompt |
| POST | `/generate-from-image` | multipart/form-data | Generate text dari prompt + gambar |
| POST | `/generate-from-document` | multipart/form-data | Ringkas/olah dokumen |
| POST | `/generate-from-audio` | multipart/form-data | Transkrip/olah audio |

Model default yang dipakai:
- `gemini-2.5-flash` (bisa kamu ubah di `index.js`)

---

## Instalasi

### 1) Clone repo
```bash
git clone https://github.com/satriatva/gemini-ai-sesi-4.git
cd gemini-ai-sesi-4
```

### 2) Install dependencies
```bash
npm install
```

### 3) Konfigurasi Environment
Buat file .env di root project:

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
PORT=YOUR_PORT
```

### 4) Menjalankan Server
```bash
node index.js
```

