Arcane Emporium - Fantastik Tema Demo
=====================================

Hangi layout yöntemlerini nerede kullandım
---------------------------------------------
- Header (logo + menü) ve filtre satırı (arama + chip'ler) → Flexbox  
  (justify-content: space-between / center, gap, flex-wrap)
- Ürün kartları listesi → CSS Grid  
  (grid-template-columns ile sütun sayısı kontrolü)
- Kart iç yapısı (görsel + metin) → Normal flow + padding/margin
- Genel kapsayıcılar → .container ile merkezleme ve maksimum genişlik

Breakpoint’lerim neler
-------------------------
≥ 1024px  : varsayılan grid (4 sütun)

@media (max-width: 1023px)
600px – 1023px : grid 2 sütuna düşer

@media (max-width: 599px)
< 600px : grid 1 sütun olur
          header menü alta iner
          filtre satırı dikey olur


------------------------------------------
1. CSS değişkenleri ile tema rengini (mor-altın) tek yerden yönetmek çok hızlı ve tutarlı değişiklik imkanı sağladı.
2. Gradient text (-webkit-background-clip) ve text-shadow ile mistik logo/başlık efekti oluşturmak görsel olarak çok etkiliydi.
3. :focus-visible kullanarak klavye kullanıcıları için daha temiz odak göstergesi yapmak erişilebilirliği artırdı.
4. Hover’da birden fazla efekt (scale + translateY + shadow + glow) birleştirince performans düşmeden güçlü his yaratılabiliyor.
5. JS olmadan sadece CSS ile glow ve yarı saydam efektler (backdrop-filter) kullanarak fantastik atmosfer yakalamak zorlayıcı ama eğlenceliydi.

Proje sadece HTML + CSS ile yapılmıştır.  
Herhangi bir framework veya JavaScript kullanılmamıştır.

Dosya Yapısı
------------
index.html  → sayfa yapısı
style.css   → tüm stil ve responsive kurallar
README.txt  → proje açıklaması