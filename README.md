# WMS – Holonik Depo Yönetim Sistemi (v5 Prototip)

Bu depo; **X (Kademeli Mil / HM200)** ve **Y (Flanş-Kulak / HM990)** parçaları için giriş kalite/karantina, iş emri, torna-freze atama, WIP kararları, raf hareketleri ve **MQTT (1883)** olay simülasyonunu içeren web tabanlı prototiptir.

## Yapılan İyileştirmeler (v4 → v5)
- `calc(100vh - 56px)` yerleşim hatası, tekrarlanan fonksiyon ve makine serbest bırakma eksikleri giderildi.
- Tek tıkla yüklenen **Örnek Senaryo** eklendi.
- **MQTT (1883)** olay sekmesi ve **JSON / CSV Log** dışa aktarma eklendi.

## Mimari Bağlam (TÜBİTAK 2209-B)
- ERP stok/iş emri ve WMS durum makinesi arasında olay tabanlı koordinasyon (MQTT port `1883`).
- Hat içi taşıma ve AGV (çizgi izleyen + yönlendirme / telemetri) katmanıyla saha entegrasyonuna hazırlık.

## Hocaya Demo Akışı
1. `index.html` dosyasını tarayıcıda aç.
2. Üstten **Örnek Senaryo Yükle** butonuna bas.
3. **Giriş & Karantina → Üretim → Kalite → Depo** adımlarında bir paleti taşı.
4. **MQTT (1883)** sekmesindeki kayıtları göster ve **JSON / CSV Log** çıktısı al.
