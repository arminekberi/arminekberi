<h1 align="center">Merhaba, ben Armin 👋</h1>

<p align="center">
  <b>İstanbul Teknik Üniversitesi · Yapay Zekâ ve Veri Mühendisliği 3. sınıf öğrencisi</b><br/>
  Bilgisayarlı görü, LLM tabanlı ürünler ve gerçek bir sorunu çözen web platformları üzerinde çalışıyorum.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
</p>

---

## 🔭 Neler yapıyorum

- 🏙️ **KentselOrtak** — kentsel dönüşüm için malik–müteahhit pazaryeri kuruyorum (web + mobil).
- 🤖 LLM'leri gerçek iş akışlarına bağlıyorum: RAG, araç kullanan asistanlar, sinyal botları.
- 🚤 Model teknelerde nesne tespiti, takip ve mesafe tahmini üzerine bilgisayarlı görü çalışıyorum.

## 🚀 Öne çıkan projeler

### 🏙️ KentselOrtak · *geliştirme aşamasında (özel repo)*
Ev sahipleri ile müteahhitleri aynı şartname üzerinde buluşturan kentsel dönüşüm platformu.
Malikler bina dosyasını, bağımsız bölümleri, arsa paylarını ve teknik şartnameyi sisteme girer;
müteahhitler aynı şartname üzerinden yapılandırılmış teklif verir. Teklifler normalize edilip yan yana
karşılaştırılır, **arsa payı ağırlıklı oylama** ile müteahhit seçilir ve karar tutanağa bağlanır.
Sisteme gömülü bir yapay zekâ asistanı süreci adım adım anlatır.

`Django` `GeoDjango / PostGIS` `Celery` `Tailwind` `WeasyPrint` `Docker` `Claude API` `React Native / Expo (mobil)`

### 📈 [borsaDetectorAi](https://github.com/arminekberi/borsaDetectorAi)
Borsa İstanbul hisselerini izleyen Telegram sinyal botu. 4 saatlik mumlardan strateji kurulumu üretir,
15 dakikalık aralıklarla giriş / stop / kâr al seviyelerini bir **durum makinesi** ile takip eder
(`WATCH → BUY → TP1 → TP2`, `STOPPED`, `EXPIRED`). BIST tatil ve yarım gün takvimini bilir,
yalnızca anlamlı durum geçişlerinde mesaj atar. Emir göndermez; yatırım tavsiyesi değildir.

`Python` `pandas` `yfinance` `python-telegram-bot` `OpenAI / Anthropic API`

### 🚤 [shipDetection-distancePrediction](https://github.com/arminekberi/shipDetection-distancePrediction)
Test havuzundaki iki enstrümanlı model tekne için uçtan uca görü hattı:
ince ayarlı **YOLO** ile tekne tespiti, ByteTrack / Kalman ile kimlik korumalı takip,
**Depth Anything V2** ya da su hattı açısıyla mesafe tahmini, kerterizlerden hedef hareket analizi (TMA),
MQTT üzerinden UWB/IMU telemetrisiyle kamera kalibrasyonu ve pipeline'ı bilinen doğruya karşı ölçen
bir **dijital ikiz** simülasyonu. Kayıtlar için yerel web görüntüleyici ve veri etiketleme arayüzü içerir.

`Python` `PyTorch` `Ultralytics YOLO` `Hugging Face Transformers` `OpenCV` `MQTT`

### 💬 [autChat](https://github.com/arminekberi/autChat)
Müşteri sitelerine tek satırlık `<script>` ile gömülen, çok kiracılı (multi-tenant) **RAG chatbot SaaS**'ı.
Her kiracı kendi teması (renk, font, logo, ton) ve bilgi tabanıyla (site içeriği + ürün kataloğu) çalışır;
çekirdek kod değişmez. Yönetim paneli, embed kodu üretici, konuşma kayıtları, hız sınırlama ve
kiracı izolasyon testleri içerir.

`Next.js 15` `React 19` `Claude API` `Vercel AI SDK` `assistant-ui` `Prisma` `PostgreSQL` `Voyage AI` `Upstash`

---

## 🧰 Araç kutusu

| Alan | Kullandıklarım |
|---|---|
| Diller | Python, TypeScript, JavaScript, SQL |
| Backend | Django, GeoDjango, Celery, Next.js API, Prisma |
| Frontend / Mobil | React, Next.js, Tailwind, React Native |
| Yapay zekâ | PyTorch, YOLO, Transformers, OpenCV, RAG, LLM API'leri |
| Altyapı | Docker, PostgreSQL / PostGIS, Redis, GitHub Actions, Railway |

## 📊 GitHub

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=arminekberi&show_icons=true&hide_border=true&count_private=true&theme=transparent" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=arminekberi&layout=compact&hide_border=true&theme=transparent" />
</p>

---

<p align="center"><i>Bir proje fikrin ya da iş birliği önerin varsa issue açman ya da yazman yeterli.</i></p>
