# SADECE Vercel ile Deploy Rehberi

**TLDR (Hızlı Özet):**
1. GitHub'a push et
2. Vercel'e import et
3. Postgres Storage ekle
4. Deploy et
5. `/api/db/init` çağır (tablo oluştur)
6. ✅ Canlı!

---

## 🎯 Adım-Adım Rehber

### **1. GitHub Hesabı (5 dakika)**

Hesabın yoksa: https://github.com/signup

### **2. Lokal Git Kurulumu**

Proje klasöründe terminal aç:

```powershell
cd c:/Users/User/Desktop/duyurusal-vercel

git init
git add .
git commit -m "Initial Vercel-only announcement site"
```

### **3. GitHub'a Repo Oluştur**

1. https://github.com/new adresine git
2. Repository name: `duyurusal-vercel`
3. Public seç (Vercel'in görebilmesi için)
4. **Create repository** tıkla

### **4. GitHub'a Push Et**

Terminal'de:

```powershell
git remote add origin https://github.com/YOUR_USERNAME/duyurusal-vercel.git
git branch -M main
git push -u origin main
```

(YOUR_USERNAME'i değiştir)

### **5. Vercel'e Giriş**

1. https://vercel.com/new adresine git
2. **"Continue with GitHub"** tıkla
3. GitHub hesabında yetkilendir

### **6. Repo'yu Import Et**

1. **"Import Project"** sayfasında
2. GitHub repo'ları arasında `duyurusal-vercel` bul
3. **"Import"** tıkla

### **7. Postgres Storage Ekle**

1. Proje yapılandırması sayfasında **"Storage"** sekmesine git
2. **"Create Database"** → **"Postgres"** seç
3. Bölge seç: `iad-c1` (Virginia, ABD) veya `fra-1` (Frankfurt, Avrupa)
4. **"Create"** tıkla

**Vercel otomatikman environment variables ekleyecek!**

### **8. Deploy Et**

1. **"Deploy"** butonuna tıkla
2. **2-3 dakika bekle** (build + deploy)
3. "Deployment successful!" mesajı gördüğünde URL'e tıkla

### **9. Database Tablosunu Oluştur**

Deployment başarılı olduktan sonra, **bir kez** bu endpoint'i çağır:

**Browser'da açmak en kolay:**
```
https://your-app.vercel.app/api/db/init
```

Veya PowerShell'de:
```powershell
$url = "https://your-app.vercel.app/api/db/init"
Invoke-WebRequest -Uri $url -Method POST
```

Yanıt:
```json
{
  "message": "Database tablo oluşturuldu (veya zaten var)",
  "table": "announcements"
}
```

### **10. Test Et**

1. Ana sayfaya git: `https://your-app.vercel.app/`
   - Şu anda duyuru yok (normal)
   
2. Admin paneline git: `https://your-app.vercel.app/admin`
   - Duyuru formu görünmeli
   
3. **Yeni duyuru ekle:**
   - Title: `Test Duyuru`
   - Content: `Bu vercel'de çalışıyor!`
   - Category: `teknik`
   - Priority: `high`
   - **"Ekle"** tıkla

4. Ana sayfaya dön → duyuru görünmeli!

---

## 🔧 Environment Variables (Otomatik)

Vercel, Postgres Storage eklenince bu env var'ları **otomatikman** oluşturur:

```
POSTGRES_URLPGSQL_HOST
POSTGRES_PORT
POSTGRES_DATABASE
POSTGRES_USER
POSTGRES_PASSWORD
```

**Senin yapman gereken: HIÇBIR ŞEY!** 🎉

---

## 🚀 Sonrası: GitHub'dan Push → Otomatik Deploy

Bundan sonra her GitHub push'unda Vercel otomatikman rebuild + deploy eder:

```powershell
# Kod değiştir, commit et, push et
git add .
git commit -m "Yeni özellik eklendi"
git push origin main

# Vercel otomatikman deploy eder!
# 1-2 dakika içinde canlı olur
```

---

## 📊 Monitoring & Logs

**Vercel Dashboard:**
- https://vercel.com/dashboard
- Proje seç → **"Deployments"** sekmesi
- Son deployment'ı tıkla → build logs görür

**Database Query'ler:**
- Dashboard → **"Storage"** sekmesi
- Postgres DB'yi seç → query editor veya logs

---

## 🐛 Sorun Giderme

### ❌ "Cannot find module '@vercel/postgres'"
→ `npm install` tekrar çalıştır, sonra deploy

### ❌ "Table announcements does not exist"
→ `/api/db/init` endpoint'ini çağırdın mı? Browser'da aç veya POST yap

### ❌ "API 500 Error"
→ Vercel Dashboard → Deployments → logs'ı aç, hata mesajı bak

### ❌ "Database connection refused"
→ Postgres Storage Environment Vars'ın eklenmemiş mi? Settings > Environment Variables kontrol et

---

## 📈 Benchmark

| Aşama | Süre |
|-------|------|
| GitHub'a push | 10 secs |
| Vercel build | 60-90 secs |
| Deploy | 10 secs |
| **Toplam** | **~2 dakika** |

---

## 💰 Pricing

**Ücretsiz (Hobby Plan):**
- Vercel: ✅ Unlimited projects, 100 GB bandwidth
- Postgres: ✅ 256 MB database (announcement sitesi için yeterli!)

**Ne zaman upgrade et:** Veritabanı büyüdüğünde ($15/month Pro)

---

## 🎊 Tebrikler!

Artık **fully serverless duyuru sistemi** var:
- ✅ Backend: Vercel API Routes (Next.js)
- ✅ Database: Vercel Postgres
- ✅ Frontend: Vercel Edge Network
- ✅ Deploy: 1-Click GitHub → Vercel

**Firebase yok, server yok, DevOps yok!** 🚀

---

## Ekstra: Özel Domain

Kendi domain'in var mı? (example.com)

1. Domain sağlayıcısında DNS ayarlarını aç
2. Vercel Dashboard → **"Settings"** → **"Domains"**
3. Domain ekle
4. Vercel DNS records'ı DNS sağlayıcısına kopyala
5. ✅ Bitti! `https://example.com` üzerinden erişilebilir

---

**Sorular?** `pages/api/` klasöründe API'ler ve doc açıklamalar var.
