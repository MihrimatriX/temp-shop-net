# temp-shop: e-ticaret vitrini (Next.js)

PazarKapısı adlı demo e-ticaret sitesinin ön yüzü. Ürün kataloğu, sepet, ödeme, kullanıcı hesabı ve yönetim paneli içerir.

Tanıtım sayfası: <https://mihrimatrix.github.io/temp-shop-net/>

Kendi backend'i yoktur, [backend-dotnet](https://github.com/MihrimatriX/backend-dotnet) REST API'sine bağlanır. Önce onu ayağa kaldırın.

| | |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack) |
| UI | React 19, Tailwind CSS 4 |
| Dil | TypeScript |

## Hızlı başlangıç

### 1. Backend'i çalıştırın

```bash
git clone https://github.com/MihrimatriX/backend-dotnet.git
cd backend-dotnet
docker compose up --build -d
docker exec dotnet-backend dotnet EcommerceBackend.dll seed-demo   # demo ürünler
```

API `http://localhost:5000` adresinde açılır, Swagger arayüzü `/swagger` altındadır. Admin dahil demo kullanıcı hesapları backend README'sindeki "Demo hesapları" bölümünde.

### 2. Vitrini çalıştırın

Node.js 20.9 veya üstüyle:

```bash
git clone https://github.com/MihrimatriX/temp-shop-net.git
cd temp-shop-net
npm ci
npm run dev
```

Ya da Docker ile:

```bash
docker compose up --build -d
```

İki yolda da vitrin <http://localhost:3000> adresinde açılır. API'ye bağlanıp bağlanmadığını görmek için <http://localhost:3000/dev/status> sayfasına bakın; bu sayfa API'nin `health` ve `hello` uçlarını çağırır.

## Ayarlar

Backend aynı makinede `:5000` portunda çalışıyorsa hiçbir ayar gerekmez. Başka bir yerdeyse `.env.example` dosyasını `.env.local` (Node) veya `.env` (Docker) adıyla kopyalayıp düzenleyin.

| Değişken | Ne için | Varsayılan |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | Tarayıcının API'ye gittiği adres | `http://localhost:5000` |
| `API_INTERNAL_URL` | Sunucu tarafı (SSR) isteklerinin gittiği adres | `NEXT_PUBLIC_API_URL` · Docker'da `http://host.docker.internal:5000` |

İki adres olmasının sebebi şu: ana sayfa, ürün listesi ve kategoriler sunucuda render edilir, sepet, giriş ve hesap sayfaları ise API'yi tarayıcıdan çağırır. Docker'da konteynerin içindeki `localhost` konteynerin kendisi olduğundan sunucu tarafı istekler makinenize `host.docker.internal` üzerinden çıkar.

Docker'da konteyner her başladığında `entrypoint.sh`, `NEXT_PUBLIC_API_URL` değerini `public/runtime-config.js` dosyasına yazar. Tarayıcı bu değeri build sırasındaki değerden önce kullanır. Adresi değiştirdiğinizde yeniden build almanız gerekmez, `docker compose up -d` yeterli.

## Komutlar

| Komut | Açıklama |
|---|---|
| `npm run dev` | Geliştirme sunucusu |
| `npm run build` | Production build (standalone çıktı) |
| `npm run start` | Build edilmiş uygulamayı çalıştırır |
| `npm run lint` | ESLint |

## Sayfalar

| Yol | İçerik |
|---|---|
| `/` | Ana sayfa: kampanyalar, öne çıkan ve indirimli ürünler |
| `/products`, `/products/[id]` | Katalog ve ürün detayı |
| `/categories`, `/subcategories`, `/campaigns` | Kategori ve kampanya sayfaları |
| `/cart`, `/checkout` | Sepet ve ödeme |
| `/login`, `/register` | Giriş ve kayıt |
| `/account/*` | Siparişler, adresler, ödeme yöntemleri, favoriler, bildirimler, ayarlar, güvenlik, destek |
| `/admin/*` | Yönetim paneli (Admin rolü gerekir): katalog, siparişler, kampanyalar, yorum moderasyonu, destek, sistem |
| `/help` | Yardım ve SSS |
| `/dev/status` | API bağlantı testi |

## Proje yapısı

```
src/
  app/           App Router sayfaları
  components/    Ortak UI bileşenleri
  context/       Oturum (JWT) ve bildirim (toast) context'leri
  lib/
    api.ts         Tarayıcı tarafı fetch + hata tipi
    server-api.ts  Sunucu tarafı fetch (SSR)
    config.ts      API adresleri
    types.ts       API DTO tipleri
docs/
  index.html     GitHub Pages tanıtım sayfası
```

## Sorun giderme

### Sayfalar boş, hiç ürün yok

Önce backend'in çalıştığından emin olun ve `/dev/status` sayfasına bakın. Veritabanı boşsa `seed-demo` komutunu çalıştırın.

### Giriş ya da sepet "Bağlantı hatası" veriyor

Tarayıcı API'ye ulaşamıyor ya da CORS isteği engelliyor. Backend'in `Cors:AllowedOrigins` listesinde `http://localhost:3000` bulunmalı; varsayılan ayarda zaten var. Vitrini başka bir port veya adreste açıyorsanız o adresi de listeye ekleyin.

### Docker'da ana sayfa boş ama giriş çalışıyor

SSR istekleri API'ye ulaşamıyor. `API_INTERNAL_URL` değerini kontrol edin.

### 401 hatası alıyorum, oturum düşüyor

Token tarayıcının `localStorage` alanında `temp-shop-token` anahtarıyla tutulur. Çıkış yapıp tekrar giriş yapın.
