# DMR Premium Mini Shop

Sıfırdan vanilla JavaScript, HTML ve biraz da CSS yeteneklerimi (ve Bootstrap grid sistemini) kullanarak geliştirdiğim lüks konseptli ufak bir e-ticaret arayüz prototipi (frontend projemi).

Sadece basit bir sayfa yapmak yerine biraz daha şık bir şeyler denemek istedim. O yüzden tasarıma "glassmorphism" (cam efekti), dark mode tonları ve gold/altın renklerinde ufak lüks dokunuşlar ekledim. 

## Projede Neler Var?

* **Gelişmiş Sepet Animasyonu:** Tıklayınca sağdan kayarak açılan (Drawer mantığıyla çalışan) custom bir sepet paneli var. Sweetalert vs kullanmak yerine arayüzle uyumlu olsun diye kendi toast (bildirim) ekranımı yazdım. Ürün eklendikçe alttan "Başarılı" bildirimi düşüyor.
* **Canlı Filtreleme & Sıralama:** Ürünlerin fiyat aralığına ve kategorisine göre anında filtrelenmesini sağlayan bir JS mantığı oturtuldu. Ayrıca fiyatları artan/azalan şeklinde direkt frontend üzerinden dizebiliyorsun.
* **Scroll Animasyonları:** Sayfa aşağı indikçe kartlar ve yazılar `IntersectionObserver` ile yavaşça, sırayla beliriyor (fade/reveal efekti).
* **Fake (Mock) İşlevler:** En alttaki "Beden Rehberi", "SSS" tarzı linkler boş bir sayfaya gitmek yerine tıklayınca projeye uygun konsept toast bildirimleri veriyor (örn: "şu an bakımda", "bütün kalıplar oversize" gibi esprili ufak detaylar).

## Kullanılan Teknolojiler

Herhangi bir büyük framework (React, Vue vb.) bilerek kullanmadım.
* **HTML5 & Vanilla CSS:** Özel fontlar (Outfit, Playfair Display) ve CSS variable'ları kullanıldı.
* **Vanilla JavaScript:** Sepet yönetimi (array ve DOM manipülasyonu), DOM event'lerinin (IntersectionObserver dahil) dinlenmesi pur JS.
* **Bootstrap 5:** Sadece grid yapısıyla sayfa düzenini oturtmak ve icon'ları çekmek için CDN olarak dahil ettim.

## Nasıl Kurulur ve Çalıştırılır?

Projenin içinde node_modules falan yok. Dümdüz statik sayfa olduğu için indirip direkt açabilirsin.

1. Repoyu bilgisayarına indir:
   ```bash
   git clone https://github.com/Serhatcan4/Mini-Shop.git
   ```
2. Klasöre gir, `Mini Shop` dizinindeki `örnek6..html` (ya da istersen `index.html` olarak dğeiştir) dosyasına çift tıkla. Chrome'da mis gibi açılacaktır. 
*(Localdeki resim yollarının patlamaması için klasör yapısını bozmayın `resimler/` klasörü html'in hemen yanında olmalı)*

---
Eğer bu projeyi inceleyip geliştirmek istersen PR'lara açığım. Şimdiden kod incelemelerin için teşekkürler! ✌️
