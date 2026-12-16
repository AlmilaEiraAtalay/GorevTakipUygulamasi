# Görev ve İş Takip Paneli (Task & Workflow Tracker)

Günlük iş akışlarını, görev önceliklerini ve tamamlanma durumlarını tarayıcı üzerinde hızlı ve sade bir arayüzle yönetmek amacıyla geliştirilmiş web tabanlı görev takip uygulamasıdır.

🔗 **Canlı Demo:** [Uygulamayı Görüntüle](https://AlmilaEiraAtalay.github.io/GorevTakipUygulamasi/) *(Not: Depo adın farklıysa linkin son kısmını kendi depo adınla güncelle)*

---

## 🚀 Özellikler

* **Görev Yönetimi (CRUD):** Yeni görev ekleme, görevleri tamamlandı olarak işaretleme ve listeden silme işlemleri.
* **Öncelik Seviyelendirme:** Görevleri *Yüksek*, *Orta* ve *Düşük* öncelik etiketleriyle sınıflandırma.
* **Dinamik Filtreleme:** Görevleri *Tümü*, *Devam Eden* ve *Tamamlanan* durumlarına göre anlık filtreleme.
* **Veri Kalıcılığı (`localStorage`):** Harici bir sunucu veya veri tabanı gerektirmeden, eklenen verilerin tarayıcı kapansa dahi yerel hafızada korunması.
* **Canlı İstatistik Takibi:** Toplam görev ve tamamlanan görev sayılarının anlık hesaplanması.
* **Duyarlı (Responsive) Tasarım:** Mobil cihazlar ve masaüstü tarayıcılarla uyumlu esnek arayüz.

---

## 🛠️ Kullanılan Teknolojiler

* **HTML5:** Semantik sayfa yapısı
* **CSS3:** Flexbox tabanlı düzen ve duyarlı (responsive) tasarım
* **JavaScript (ES6+):** DOM manipülasyonu, olay yönetimi (Event Listeners) ve durum filtreleme mantığı
* **Web Storage API (`localStorage`):** İstemci taraflı JSON veri depolama

---

## 📂 Proje Yapısı

```text
├── index.html   # Uygulamanın arayüz, stil ve JavaScript mantığını içeren ana dosya
└── README.md    # Proje dokümantasyonu
