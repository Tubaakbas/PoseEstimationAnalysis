# iOS Yazılım Mimarilerinin Dinamik Performans Analizi: MVVM vs. VIPER

Bu depo, yüksek lisans tezi kapsamında geliştirilen yapay zekâ destekli (Apple Vision Framework) iOS fitness uygulamasının **MVVM** ve **VIPER** mimarileri arasındaki dinamik performans karşılaştırmasına ait ham/temizlenmiş deneysel telemetri verilerini ve Python analiz betiklerini içermektedir.

## Deney Kurulumu

* **Platform & Dil:** iOS, Swift / SwiftUI
* **Yapay Zekâ İş Yükü:** Apple Vision Framework (`VNDetectHumanBodyPoseRequest`) ile gerçek zamanlı egzersiz (pose estimation) takibi
* **Test Ortamı:** Fiziksel iOS cihazı
* **Ölçüm Protokolü:** Her iki mimari için aynı ortam ve egzersiz rutininde **5 ayrı 60 saniyelik test oturumu**
* **Ölçülen Metrikler:** İşlemci Kullanımı (`CPU %`), Ham Bellek (`Raw RAM - MB`), Net Bellek Artışı (`Net RAM - MB`), Kare Hızı (`FPS`) ve Termal Durum (`Thermal State`)

## Veri Ön İşleme ve Standardizasyon

Tüm oturumların adil koşullarda kıyaslanabilmesi için:
1. Kayıt başlangıcındaki ısınma/açılış kareleri (`FPS = 0`) ayıklanmıştır.
2. Tüm oturumlar ilk geçerli kareden itibaren tam **60 saniyelik** zaman penceresine standardize edilmiştir.

