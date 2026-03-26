# gotraveling_id — Website

## Cara Menjalankan di Localhost

**Persyaratan:** Node.js v18+ (https://nodejs.org)

```bash
# 1. Masuk folder
cd gotraveling-id

# 2. Install dependencies
npm install

# 3. Jalankan dev server
npm run dev
```

Buka browser: **http://localhost:5173**

## Build untuk Production / Deploy

```bash
npm run build    # Output di folder dist/
npm run preview  # Preview hasil build
```

Folder `dist/` berisi static files yang siap di-upload ke hosting manapun
(Netlify, Vercel, cPanel, VPS, dll).
