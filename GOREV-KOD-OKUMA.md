# KOD OKUMA DOSYASI
## Çam Vadisi — Bootstrap 5 kod okuma ve hata avı

Bu dosyayı **kodu düzeltmeden önce** doldurmaya başla. Cevaplarını soruların altına yaz. Amaç, Bootstrap sınıflarının ne işe yaradığını kendi cümlelerinle anlatabilmek.

---

### 1. Dosyaların sayfaya bağlanması

1. `<head>` içinde hangi CSS dosyaları hangi sırayla yükleniyor? Sırasıyla yaz.
2. Bootstrap'in `.btn` sınıfı da, bizim `.btn-accent` sınıfımız da `background-color` belirliyor. İkisinin seçici gücü (specificity) aynıysa hangisi kazanır?
3. `style.css` dosyasının en üstündeki yorum satırında ve `body` kuralında ne yazıyor? Sayfada Nunito yazı tipi görünüyor mu? Neden?
4. Sayfanın en altında, `</body>` etiketinden önce hangi `<script>` dosyaları var?
5. Bootstrap'in hangi bileşenleri JavaScript olmadan çalışmaz? Bu sayfada bunlardan hangileri kullanılıyor?
6. `bootstrap.bundle.min.js` ile `bootstrap.min.js` arasındaki fark ne? (İpucu: Popper)
7. Bootstrap'i CDN'den yüklemenin avantajı ve dezavantajı ne?

### 2. Grid sistemi

8. `container`, `row` ve `col-*` sınıflarının görevini birer cümleyle yaz.
9. Bootstrap grid'i kaç sütundan oluşur?
10. Bootstrap'in kırılma noktalarını (breakpoint) yaz: `sm`, `md`, `lg`, `xl`, `xxl` kaç pikselden başlar?
11. `col-6 col-md-3` sınıfına sahip bir eleman telefonda, tablette ve masaüstünde kaç sütun genişliğinde olur? Bir satıra kaç tane sığar?
12. Özellikler bölümündeki 4 kutunun HTML yapısını incele. `col-*` sınıflı elemanların hemen üstündeki kapsayıcıda hangi sınıflar var?
13. Bungalov kartlarındaki üç sütunun `col-lg-*` değerlerini yaz ve topla. 12'yi geçerse ne olur?
14. `g-4` sınıfı ne işe yarar? `gx-lg-5` ne demek?
15. `justify-content-center` sınıfı SSS ve İletişim bölümlerinde neden kullanılmış?

### 3. Utility sınıfları

16. `py-5`, `mb-4`, `ms-auto`, `me-2` sınıflarını açıkla. Harfler (`p`, `m`, `y`, `b`, `s`, `e`) ne anlama geliyor?
17. Bootstrap spacing ölçeği hangi sayılardan oluşur? Her sayı kaç `rem` boşluk verir?
18. Hakkımızda başlığında kullanılan boşluk sınıfı bu ölçekte var mı?
19. `d-none`, `d-block`, `d-md-block`, `d-md-none` sınıflarını açıkla.
20. Üst bilgi çubuğundaki sınıfları oku. Bu çubuk hangi ekranlarda görünür? Görevde hangi ekranlarda görünmesi isteniyor?
21. `img-fluid` sınıfı hangi CSS özelliklerini uygular? Hakkımızda görselinde bu sınıf var mı?
22. `text-bg-success`, `text-secondary`, `text-white-50` sınıflarını açıkla.

### 4. Navbar

23. `navbar-expand-lg` sınıfının görevi ne? Navbar'da hangi `expand` değeri kullanılmış? Bu değerle menü hangi genişlikte açık görünür?
24. Hamburger butonunun (`navbar-toggler`) özniteliklerini yaz. Bootstrap 5 dokümantasyonundaki örnekle karşılaştır. Fark ne?
25. Toggler butonundaki hedef değer ile açılıp kapanan menünün `id` değeri eşleşiyor mu?
26. `sticky-top` ne işe yarar?

### 5. Carousel

27. Carousel'in en dış elemanındaki `id`, `class` ve `data-bs-ride` özniteliklerini açıkla.
28. `carousel-item` elemanlarından birinde olması gereken ek sınıf hangisi? Kodda var mı?
29. Göstergeler (indicators) ve oklar (controls) hangi carousel'i yönettiğini nereden anlıyor? Oklardaki değer doğru mu?
30. `carousel-caption` neden slaytın üzerinde görünüyor?

### 6. Kartlar, accordion, form ve modal

31. Bir Bootstrap kartının parçalarını yaz (`card-img-top`, `card-body`...). `h-100` sınıfı kartlarda neden kullanılmış?
32. Accordion'da bir sorunun açık başlamasını hangi sınıf sağlar? Kodda kaç soru açık başlıyor?
33. `data-bs-parent` özniteliği ne işe yarar? Kodda var mı?
34. Formdaki her input'ta olması gereken Bootstrap sınıfı hangisi? `select` için hangi sınıf kullanılır? Bütün alanlarda doğru yazılmış mı?
35. Modal'ı açan butonlarda hangi iki `data-bs-*` özniteliği var? Bu değerleri modalın kendi `id` değeriyle karşılaştır. Hepsi eşleşiyor mu?
36. `data-bs-dismiss="modal"` ne işe yarar?
37. Butonlardaki sınıf adlarını tek tek oku (`btn`, `btn-accent`, `btn-outline-success`...). Yanlış yazılmış olan var mı?

### 7. Kendi testlerin

| İşlem | Düzeltmeden önce | Düzelttikten sonra |
|---|---|---|
| Console'a `bootstrap` yaz | | |
| 1366px'de menü nasıl görünüyor? | | |
| 390px'de hamburgere tıkla | | |
| Slayt görünüyor mu? Oklar çalışıyor mu? | | |
| Bungalov kartları kaç satırda? | | |
| SSS'de kaç soru açık? | | |
| Rezervasyon butonuna tıkla | | |

### 8. Kısa değerlendirme

38. Hangi hatayı Elements panelinde Styles bölümüne bakarak buldun?
39. Hangi hatayı dokümantasyondaki örnekle karşılaştırarak buldun?
40. Bootstrap kullanmanın sana ne kazandırdığını ve neleri zorlaştırdığını kendi cümlelerinle yaz.

> Cevaplarını kendi cümlelerinle, bu projedeki koddan örnek vererek yaz.
