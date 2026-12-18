# KAZANIMLAR — Çam Vadisi (HTML, CSS & Bootstrap 5)

Bu dosya, bu projeyi bitirdiğinde neleri **yapabiliyor**, neleri **öğrenmiş** ve neleri **biliyor** olman gerektiğini gösterir. Başlamadan önce bir kez, bitirdikten sonra bir kez daha oku.

---

## Kazanımlar
Bu projeyi tamamladığında şunları **yapabiliyor** olacaksın:

- [ ] Bootstrap'i CDN ile bir projeye doğru sırayla (CSS, kendi CSS'in, JS) bağlayabilirsin.
- [ ] Bozuk çalışan bir Bootstrap bileşenini resmi dokümantasyondaki örnekle karşılaştırarak düzeltebilirsin.
- [ ] Grid sistemiyle telefon, tablet ve masaüstünde farklı sütun düzenleri kurabilirsin.
- [ ] Utility sınıflarıyla (boşluk, görünürlük, hizalama, renk) CSS yazmadan düzen ayarlayabilirsin.
- [ ] Navbar, carousel, card, accordion, form ve modal bileşenlerini doğru yapıda kullanabilirsin.
- [ ] Bootstrap'in üzerine kendi marka renklerini ve stillerini, Bootstrap'i bozmadan ekleyebilirsin.
- [ ] Geliştirici Araçları'nda hangi CSS kuralının neden kazandığını okuyabilirsin.
- [ ] Bir siteyi farklı bir işletmeye uyarlayıp yeni Bootstrap bileşenleri ekleyebilirsin.
- [ ] Responsive bir siteyi farklı ekran genişliklerinde sistematik olarak test edebilirsin.

---

## Öğrenilmesi gerekenler
Bu projede **pratik yaparak** öğreneceğin konular:

### Bootstrap kurulumu
- CDN nedir, `link` ve `script` ile Bootstrap'i bağlamak
- `bootstrap.min.css`, `bootstrap.bundle.min.js` ve Bootstrap Icons
- CSS yükleme sırası ve cascade (sonra gelen kazanır)
- Bootstrap 4 ve Bootstrap 5 farkları (`data-toggle` → `data-bs-toggle`)

### Grid ve yerleşim
- `container`, `row`, `col`, `col-{breakpoint}-{sayı}`
- 12 sütun mantığı
- Breakpoint'ler: `sm` (576px), `md` (768px), `lg` (992px), `xl` (1200px), `xxl` (1400px)
- Mobile-first yaklaşım: sınıfsız değer telefon içindir, `md`/`lg` yukarı doğru geçerlidir
- Gutter: `g-*`, `gx-*`, `gy-*`
- Flex utility'leri: `d-flex`, `justify-content-*`, `align-items-*`, `gap-*`, `flex-column`, `flex-md-row`

### Utility sınıfları
- Boşluk: `m-*`, `p-*`, `mt`, `mb`, `ms`, `me`, `mx`, `my`, `px`, `py` ve 0-5 ölçeği
- Görünürlük: `d-none`, `d-block`, `d-{breakpoint}-*`
- Metin: `text-center`, `text-end`, `fw-bold`, `small`, `lead`, `display-4`
- Renk: `text-secondary`, `text-bg-success`, `bg-*`
- Görsel: `img-fluid`, `rounded-4`, `shadow`, `w-100`
- `visually-hidden`, `sticky-top`, `h-100`

### Bileşenler
- Navbar: `navbar-expand-*`, `navbar-toggler`, `collapse navbar-collapse`, `ms-auto`
- Carousel: `carousel slide`, `carousel-inner`, `carousel-item active`, indicators, controls, caption, `data-bs-ride`
- Card: `card`, `card-img-top`, `card-body`, `card-title`, `card-text`, `card-footer`
- Badge, list-unstyled, list-inline
- Accordion: `accordion-item`, `accordion-button`, `collapse show`, `data-bs-parent`
- Forms: `form-label`, `form-control`, `form-select`, `form-check`
- Modal: `modal fade`, `modal-dialog`, `modal-content`, `data-bs-toggle="modal"`, `data-bs-target`, `data-bs-dismiss`
- Bootstrap Icons: `<i class="bi bi-...">`

### Araçlar
- getbootstrap.com dokümantasyonu ve icons.getbootstrap.com
- Geliştirici Araçları: Elements → Styles, Console, Network, cihaz görünümü

---

## Bilinmesi gerekenler
Bu projeyi bitirdiğinde **kendi cümlelerinle açıklayabilmen** gereken bilgiler:

1. Bootstrap'in iki parçası vardır: **CSS** görünümü, **JavaScript** davranışı sağlar. Collapse, carousel, accordion, modal, dropdown gibi bileşenler JavaScript dosyası olmadan açılıp kapanmaz.
2. Kendi CSS dosyan **Bootstrap'ten sonra** yüklenmelidir. Aynı güçteki iki kuraldan sonra gelen kazanır; önce yüklersen Bootstrap senin stillerini ezer.
3. Bootstrap'te özellikler `data-bs-*` öznitelikleriyle bağlanır. Bootstrap 4'teki `data-toggle`, `data-target` gibi eski adlar Bootstrap 5'te çalışmaz. İnternette bulduğun bir örneğin hangi sürüme ait olduğuna her zaman bak.
4. `data-bs-target` değeri, hedef elemanın `id` değeriyle (başında `#` ile) birebir aynı olmalıdır. Tek karakter farkı bağlantıyı koparır ve hiçbir hata mesajı vermez.
5. `col-*` sınıfları ancak `row` içinde yan yana dizilir, `row` da `container` içinde olmalıdır.
6. Bir satırdaki sütun değerlerinin toplamı 12'yi geçerse fazla olan sütun alt satıra kayar.
7. Bootstrap mobile-first çalışır: `col-6` telefonda, `col-md-3` 768px ve üstünde geçerlidir. `d-none d-md-block` "telefonda gizli, tablet ve üstünde görünür" demektir.
8. `navbar-expand-lg`, menünün 992px ve üstünde açık, altında hamburger olarak görünmesini sağlar. Değer büyüdükçe hamburger daha geniş ekranlarda da kalır.
9. Carousel'de bir `carousel-item`'ın `active` sınıfı olmazsa hiçbir slayt görünmez.
10. Accordion'da `data-bs-parent` öznitelikleri sayesinde bir soru açılınca diğerleri kapanır. Başlangıçta açık olacak soru `show` sınıfıyla belirlenir.
11. Bootstrap'in spacing ölçeği 0-5 arasıdır. `mb-6` gibi var olmayan bir sınıf hata vermez, sadece hiçbir şey yapmaz.
12. Görseller varsayılan olarak kendi doğal boyutlarında gösterilir. `img-fluid` (`max-width: 100%; height: auto;`) görselin kapsayıcısına sığmasını sağlar.
13. Yanlış yazılmış bir Bootstrap sınıfı (ör. `form-contol`) hata vermez, sadece stil uygulanmaz. Elements panelinde sınıfın hiçbir kural getirmediğini görerek bulunur.
14. Yerleşim sorunlarını önce Bootstrap sınıflarıyla çözmek gerekir. Bootstrap'in işini kendi CSS'inle "yamalamak" ileride bakımı zorlaştırır.
15. Dokümantasyon okumak bir yazılımcının temel becerisidir. Bir bileşen çalışmıyorsa ilk iş, kendi kodunu resmi örnekle satır satır karşılaştırmaktır.

---

## Kendini değerlendir

Projeyi bitirince her konuya 1-5 arası puan ver:

| Konu | Puanım (1-5) |
|---|---|
| Bootstrap'i projeye doğru bağlamak | |
| Grid sistemi ve breakpoint'ler | |
| Utility sınıfları | |
| JavaScript gerektiren bileşenler (navbar, carousel, accordion, modal) | |
| Kendi stillerini Bootstrap'le birlikte kullanmak | |
| Dokümantasyon okuyup uygulamak | |
| Siteyi yeni bir işletmeye uyarlamak | |

3 ve altı verdiğin konuları mentorünle bir sonraki görüşmede konuşalım.
