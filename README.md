# Shopify Cart Upsell Extension 🛒

Bu proje, müşterilerin sepet sayfasında asenkron olarak ek ürün teklifleri (Cross-sell & Upsell) sunan, otomatik kayan (auto-sliding carousel) bir modül içerir.

## 📌 Çözdüğü Sorun
Standart Shopify mağazalarında sepet sayfası sadece ödemeye geçiş içindir. Bu araç sepeti bir pazarlama alanına çevirerek:
- Ortalama Sipariş Değerini (AOV) artırır.
- Shopify Ajax Cart API kullanarak sayfayı yenilemeden arka planda ürünleri sepete ekler.
- Dinamik ve otomatik kayan UI ile müşterinin dikkatini çeker.

## 🛠 Kullanılan Teknolojiler
- **Frontend:** HTML5, Vanilla JavaScript, CSS3
- **API Entegrasyonu:** Shopify AJAX API (`/cart/add.js`)
- **Mimari:** Theme App Extension standartlarına uygun DOM manipülasyonu.

## ⚙️ Kurulum ve Kullanım
- Kod `Theme App Extension` veya `Custom HTML Block` olarak Shopify şablonuna (Liquid) doğrudan entegre edilebilir.
- Modül tamamen responsive (mobil uyumlu) olarak tasarlanmıştır.