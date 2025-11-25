# Vercel ile Yayına Alma (frontend - güvenli, non-invaziv)

Bu rehber, mevcut proje yapısını bozmadan yalnızca ön yüz (client) kısmını Vercel'e nasıl yayınlayacağınızı açıklar. Proje kökünde `vercel.json` dosyası eklendi; bu dosya Vercel'e derleme komutunu çalıştırmasını ve `dist/public` klasörünü sunmasını söyler.

Özet / karar:
- Mevcut proje `vite` ile client (client/) klasörünü derliyor ve `dist/public` içine koyuyor.
- Sunucu kodu (`server/`) tek bir Node süreci olarak hedeflenmiş (dist/index.js). Vercel kalıcı Node sunucusu çalıştırmaz. Bu yüzden en güvenli yol: frontend'i Vercel'e deploy etmek ve backend'i ayrı bir platformda (Render, Railway, Heroku vb.) çalıştırmaktır.

Not: Client fetch çağrılarını external backend'e yönlendirmek için `VITE_API_URL` ortam değişkenini destekleyecek şekilde `client/src/lib/queryClient.ts` dosyasını güncelledim. Eğer backend'i farklı bir host'a taşırsanız Vercel üzerinde `VITE_API_URL` olarak tam backend kök URL'sini (örn. `https://api.sizin-domaniniz.com`) ekleyin. Boş bırakılırsa client mevcut davranışıyla aynı-origin olarak çalışmaya devam eder.

Adımlar
1. Kod depolarınızı (ör. GitHub) Vercel'e bağlayın.
2. Vercel projesi oluştururken bu repo'yu seçin.
3. Build command: `npm run build` (zaten package.json içinde tanımlı)
4. Output Directory: boş bırakmayın — `vercel.json` dosyası build sırasında `dist/public` olarak ayarlıyor. Eğer Vercel GUI istiyorsa `dist/public` girin.
5. Ortam değişkenleri: Eğer ön yüzünüz backend'e (API) istek yapıyorsa, Vercel'e eklemeniz gereken env var'ları frontend veya backend için ayarlayın (ör. `VITE_API_URL`).

Local test
- Yerel olarak production build oluşturmak için:

```powershell
npm install
npm run build
```

- Bu komut `dist/public` (statik site) ve `dist/index.js` (bundle edilmiş server) oluşturur. Eğer sadece frontend'i test etmek isterseniz şu basit statik sunucu ile test edebilirsiniz:

```powershell
npx serve dist/public
# veya
python -m http.server --directory dist/public 3000
```

Backend (opsiyonel yollar)
- Hızlı ve güvenli: Backend'i Render veya Railway gibi bir platforma deploy edin. `npm run build` sonrası oluşan `dist/index.js` veya `server` kaynaklarınızı o platforma deploy edin.
- İleri seviye (daha fazla iş, riskli): Express tabanlı sunucuyu Vercel serverless fonksiyonlarına çevirin (her route ayrı `api/` dosyası). Bu işlem dikkatli dönüşüm gerektirir ve test edilmeli.

Ortak çevresel değişkenler (proje içinde arayın): DB bağlantısı, JWT secret, üçüncü taraf API anahtarları. Bunları Vercel Dashboard -> Settings -> Environment Variables bölümüne ekleyin.

Geri alma ve sorun giderme
- Eğer deploy sonrası frontend çalışmazsa, Vercel deploy log'larını kontrol edin (build hataları veya eksik env vars).
- Eğer API hataları görürseniz, API URL'sini Vercel üzerinde `VITE_API_URL` gibi bir ortam değişkeni ile backend adresinize yönlendirdiğinizden emin olun.

İsterseniz ben:
- Bu `vercel.json` dosyasını ekledim (frontend deploy hazır).
- İsterseniz backend için Render veya Railway üzerine deploy adımlarını ben hazırlayıp, gerekli env var'ları `.env.example` dosyasıyla birlikte ekleyebilirim.

-- Son
