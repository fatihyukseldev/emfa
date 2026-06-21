# EMFA Emlak - İlan Tasarım Paneli

Bu proje, EMFA Emlak için yüksek kaliteli, serbestçe düzenlenebilir ve özelleştirilebilir gayrimenkul ilan posterleri oluşturmanızı sağlayan tek sayfalık (SPA) etkileşimli bir web aracıdır.

Afişin çıktı çözünürlüğü tam olarak **1536px × 1866px** olarak kilitlenmiştir. Tarayıcıda çalışırken ekran boyutunuza göre otomatik ölçeklenir, ancak indirilen PNG dosyası tam çözünürlükte ve pikselleri net bir şekilde kaydedilir.

## 🌟 Özellikler

* **100% Eşleşen Vektörel Logo**: EMFA logosu orijinal çatı eğimlerine (sol yukarı eğimli, orta ve sağ aşağı eğimli) ve tipografisine sadık kalınarak temiz SVG formatında sıfırdan çizildi.
* **Dinamik Görsel Yükleyici**: Kontrol panelinden bilgisayarınızdaki herhangi bir bina resmini anında arka plana yükleyebilirsiniz (DataURL kullanıldığı için CORS güvenlik engellerine takılmaz).
* **Konumlandırma ve Ayarlar**: Arka plan resmini basılı tutup sürükleyerek kaydırabilir; boyutunu (scale) ve parlaklığını (brightness) kontrol panelinden ayarlayabilirsiniz.
* **Yumuşak Gökyüzü Maskesi**: Görselin sol kenarına uygulanan geçişli maske sayesinde, bina fotoğrafının sol sınırı sert bir çizgi oluşturmadan arka plan gökyüzü gradyanıyla yumuşakça birleşir.
* **Elemanları Taşıma Modu**: Kontrol panelindeki *"Elemanları Taşı"* kutucuğunu açarak afiş üzerindeki tüm metin kutularını, şeritleri, kartları ve rozeti sürükle-bırak yöntemiyle bağımsız olarak konumlandırabilirsiniz.
* **Yazı Görünürlük Kontrolleri (Show/Hide)**: Önerme başlığını, kırmızı şeritleri ("ACİL", "SATILIK!") ve lacivert şeridi seçmeli olarak gizleyebilir veya görünür kılabilirsiniz.
* **Canlı Metin Düzenleme**: Afiş üzerindeki tüm yazılara çift tıklayarak içeriğini değiştirebilirsiniz. Yazı alanları taşma ve üst üste binme yapmayacak şekilde dikey korumalıdır.
* **Yüksek Kaliteli İndirme**: `html2canvas` kütüphanesi entegrasyonu sayesinde, yaptığınız tüm düzenlemeler tek tıkla **1536x1866px** çözünürlüğünde PNG dosyası olarak bilgisayarınıza iner.

## 🛠️ Teknolojiler

* HTML5 (Semantik Yapı)
* Vanilla CSS3 (Gelişmiş Gradiyentler, CSS Mask, Skew ve 3D Gölgelendirmeler)
* Modern JavaScript (Pointer Events API, FileReader API)
* [html2canvas](https://github.com/niklasvh/html2canvas) (PNG Çıktı Motoru)
* Google Fonts (Montserrat & Barlow Condensed)

## 🚀 Nasıl Çalıştırılır?

1. Proje klasöründeki `index.html` dosyasına çift tıklayarak herhangi bir modern tarayıcıda (Chrome, Edge, Safari vb.) doğrudan açabilirsiniz. Herhangi bir sunucu kurulumu gerektirmez.
2. Görselinizi seçip, metinlerinizi düzenledikten sonra **"PNG Olarak İndir"** butonuna basarak posterinizi alabilirsiniz.
