# 🎨 3D Case Crafter

> Görsel yükle → 3D telefon kılıfı modeli üret → STL olarak indir → 3D yazıcıda bas

Web tabanlı, gerçek 1:1 ölçülere sahip telefon kılıfı üretici. Anime karakteri, fotoğraf veya herhangi bir görseli yüklediğinde, görselin parlaklık değerlerini bir **heightmap**'e çevirerek telefon kılıfının arka yüzünde **kabartmalı bir rölyef** oluşturur. Sonuç, doğrudan Cura veya PrusaSlicer ile 3D yazıcıya gönderilebilen `.stl` dosyasıdır.

## 🚀 Demo

[👉 Canlı Kullan](https://sementerleen.github.io/3d-case-crafter/)

> GitHub Pages aktifleştirilince çalışır: Settings → Pages → Source: `main` branch → `/root`

## 📱 Desteklenen Telefon Modelleri (1:1 Ölçü)

| Model | Boyut (mm) | Kamera Konumu |
|-------|-----------|---------------|
| iPhone 15 Pro Max | 76.7 × 159.9 | Sol üst (3 lens + LiDAR) |
| iPhone 15 | 71.6 × 147.6 | Sol üst (2 lens) |
| iPhone 14 Pro Max | 77.6 × 160.7 | Sol üst (3 lens + LiDAR) |
| iPhone 13 Pro Max | 78.1 × 160.8 | Sol üst (3 lens + LiDAR) |
| Galaxy S24 Ultra | 79.0 × 162.3 | Sol-orta dikey 4 lens |
| Pixel 8 Pro | 76.5 × 162.6 | Yatay kamera barı |

## ✨ Özellikler

- 🎯 **Gerçek 1:1 ölçüler** — Apple/Samsung/Google resmi specs
- 🕳️ **Tüm fonksiyonel delikler** — Kamera, USB-C, hoparlör, mikrofon, butonlar
- 📐 **Smooth heightmap** — Multi-pass Gaussian blur, basamak/faceted görünüm yok
- 🎨 **6 renk seçeneği** — Önizleme için (baskıda filament rengi belirler)
- 🔄 **Renk inversion** — Karanlık/aydınlık temalı görseller için
- 📤 **STL Binary Export** — Cura, PrusaSlicer, Bambu Studio uyumlu
- 📱 **iOS desteği** — Multi-method indirme (yeni sekme, share API, blob URL)
- 🎮 **OrbitControls** — Touch desteği, mouse, pinch-to-zoom

## 🛠️ Teknoloji

- **Three.js r128** — 3D render & geometri
- **Inline OrbitControls + STLExporter** — CDN bağımlılığı yok
- **Vanilla JS** — Framework yok, build step yok
- **Tek HTML dosyası** — `index.html` 60KB, kendi içinde tam çalışır

## 📂 Kullanım

```bash
# Local çalıştırmak için sadece:
git clone https://github.com/sementerleen/3d-case-crafter.git
cd 3d-case-crafter
# index.html'i tarayıcıda aç, bu kadar.
```

### 3D Baskı için Önerilen Ayarlar

| Ayar | Değer |
|------|-------|
| Kabartma derinliği | 2.5–3.5 mm |
| Mesh çözünürlüğü | Yüksek (180) veya Çok Yüksek (240+) |
| Yumuşatma | Orta (3) — hem detay hem pürüzsüz |
| Materyal | TPU 95A (esnek) veya PLA (sert) |
| Layer height | 0.16 mm |
| Infill | %20 |
| Support | Gerek yok |

## 🧠 Nasıl Çalışır

1. **Görsel yüklenir** → canvas'a çizilir
2. **Gri tonlamalı parlaklık** hesaplanır (luminance: 0.299R + 0.587G + 0.114B)
3. **Heightmap üretilir** — her piksel bir Z (yükseklik) değeri
4. **Gaussian blur** — multi-pass separable kernel ile pürüzsüzleştirir
5. **Edge fade** — smoothstep ile kenarlara doğru sıfırlanır (dik uçurum yok)
6. **PlaneGeometry vertex'leri** Z eksenine taşınır
7. **Telefon kılıfı geometrisi** — back plate + walls + camera cutout
8. **STL Binary** dışa aktarılır

## ⚠️ Notlar

- Yan/alt butonlar şu an görsel olarak işaretli (boolean subtraction için CSG kütüphanesi gerekli). Tam delik için STL'i Meshmixer'da düzenlemek veya OpenSCAD'a aktarmak gerekli.
- Kamera modülü arka plakada **gerçek delik** olarak işlenmiş.

## 📄 Lisans

MIT

## 🤝 Katkıda Bulunma

Issue'lar ve PR'lar memnuniyetle karşılanır!
