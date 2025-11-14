# Duyurusal — Vercel Edition

**SADECE Vercel kullanarak profesyonel duyuru sitesi.**

Hepsi bulutta: PostgreSQL database, Next.js API routes, static frontend.

## 🚀 Özellikler

✅ **Vercel Postgres** — SQL database (no Firebase!)  
✅ **Next.js API Routes** — Backend, localhost'da çalışır  
✅ **Tailwind CSS** — Modern responsive tasarım  
✅ **Admin Paneli** — Duyuru yönetimi (CRUD)  
✅ **Real-Time Polling** — 5 saniyede bir güncelle  
✅ **Kategori & Filtreler** — Duyurular organize et  
✅ **1-Click Deploy** — Vercel'e instant yayınlama  

---

## 📦 Kurulum

### 1. Paketleri Yükle
```powershell
cd c:/Users/User/Desktop/duyurusal-vercel
npm install
```

### 2. Vercel CLI'ı Yükle (Deploy için)
```powershell
npm install -g vercel
```

### 3. Geliştirme Sunucusunu Başlat
```powershell
npm run dev
```

Şu adreslerde çalışacak:
- **Ana Sayfa:** http://localhost:3000
- **Admin Paneli:** http://localhost:3000/admin
- **API:** http://localhost:3000/api/announcements

---

## 🗄️ Database Kurulumu

### Adım 1: Vercel'e Bağlan
```powershell
vercel login
# Tarayıcı açılacak, Vercel hesabında giriş yap
```

### Adım 2: Postgres Storage Ekle
1. Vercel Dashboard'a git: https://vercel.com/dashboard
2. Yeni "Project" oluştur veya bu repo'yu import et
3. **"Storage"** sekmesine git
4. **"Create Database"** → **"Postgres"** seç
5. Bölge seç, "Create" tıkla
6. Environment variables otomatikman eklenir

### Adım 3: Tablo Oluştur
Vercel'e deploy ettikten sonra, şu endpoint'i çağır (bir kez):

```
POST https://your-app.vercel.app/api/db/init
```

Tarayıcıda açabilir yada:
```powershell
# PowerShell
Invoke-WebRequest -Uri "https://your-app.vercel.app/api/db/init" -Method POST
```

---

## 🔧 Vercel'e Deploy

### Seçenek A: GitHub + Vercel (Otomatik)

1. GitHub'a push et
```powershell
git init
git add .
git commit -m "Initial duyurusal-vercel"
git remote add origin https://github.com/KULLANICI_ADIN/duyurusal-vercel.git
git push -u origin main
```

2. Vercel Dashboard'da import et
   - https://vercel.com/new
   - GitHub repo seç
   - "Import" tıkla

3. Environment variables kısma: PostgreSQL otomatikman eklenecek (Postgres Storage'dan)

4. "Deploy" tıkla

### Seçenek B: Vercel CLI (Direct)

```powershell
cd c:/Users/User/Desktop/duyurusal-vercel
vercel
```

Wizard'ı takip et:
- Vercel hesabında bağlan
- Proje adını gir
- Deploy et

---

## 📝 API Endpoints

| Endpoint | Method | Açıklama |
|----------|--------|----------|
| `/api/announcements` | GET | Tüm duyuruları getir |
| `/api/announcements` | POST | Yeni duyuru ekle |
| `/api/announcements/[id]` | GET | Tek duyuru getir |
| `/api/announcements/[id]` | PUT | Duyuru güncelle |
| `/api/announcements/[id]` | DELETE | Duyuru sil |
| `/api/db/init` | POST | Tabloyu oluştur (ilk kez) |

### Örnek: cURL ile test

```bash
# Yeni duyuru ekle
curl -X POST http://localhost:3000/api/announcements \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Test",
    "content": "Test içeriği",
    "category": "teknik",
    "priority": "high"
  }'

# Tüm duyuruları getir
curl http://localhost:3000/api/announcements
```

---

## 🎨 Dosya Yapısı

```
duyurusal-vercel/
├── pages/
│   ├── _app.jsx
│   ├── index.jsx              (Ana sayfa)
│   ├── admin.jsx              (Admin paneli)
│   └── api/
│       ├── announcements.js   (GET/POST)
│       ├── announcements/
│       │   └── [id].js        (GET/PUT/DELETE)
│       └── db/
│           └── init.js        (Tablo oluştur)
├── components/
│   ├── Header.jsx
│   ├── Footer.jsx
│   ├── AnnouncementList.jsx
│   └── AdminPanel.jsx
├── styles/
│   └── globals.css
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── next.config.js
└── .eslintrc.json
```

---

## 🔄 Real-Time Nasıl Çalışır?

1. **Frontend** her 5 saniyede `/api/announcements` endpoint'ini çağırır
2. **API** Vercel Postgres'ten veri çeker
3. **State güncellenir** ve sayfada gösterilir
4. Farklı tarayıcı penceresinde açarsan → 5 saniye içinde sync olur

(Socket.io + WebSocket için bkz. ileri konular)

---

## 💡 Sonraki Adımlar

- **Authentication:** Admin giriş (JWT tokens)
- **Duyuru Resimleri:** Vercel Blob Storage
- **Arama:** Full-text search (PostgreSQL)
- **Pagination:** Binlerce duyuru için sayfalama
- **Export:** CSV/PDF dışa aktarma

---

## 🆘 Sorun Giderme

**"Cannot find module @vercel/postgres"**
→ `npm install` çalıştır

**"Database connection error"**
→ Vercel Dashboard'da Postgres Storage ekledim mi? Env vars doğru mu?

**"API 500 error"**
→ `/api/db/init` endpoint'ini çağırdın mı? Tabloyu oluşturdun mu?

**"Table announcements does not exist"**
→ Vercel'de https://your-app.vercel.app/api/db/init POST endpoint'ini çağır

---

## 🎯 Özet

- ✅ **Localhost'ta test:** `npm run dev`
- ✅ **Database:** Vercel Postgres (otomatik)
- ✅ **Deploy:** Vercel CLI veya GitHub + Vercel
- ✅ **Canlı:** 2 dakika içinde vercel.app domain'inde!

Hepsi bir CLI komutunda! 🚀

---

Sorular? Tüm API'ler `pages/api/` klasöründe.
