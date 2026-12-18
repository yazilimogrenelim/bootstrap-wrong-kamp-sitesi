# Çam Vadisi — Bootstrap 5 Hata Avı Projesi

Bu proje bir **bungalov ve kamp işletmesinin** tanıtım sitesidir. Tek sayfadan oluşur ve **Bootstrap 5** ile hazırlanmıştır: navbar, carousel (slayt), grid sistemi, kartlar, accordion (SSS), form ve modal (rezervasyon penceresi) kullanılır.

Siteye **bilerek hatalar** yerleştirildi. Açtığında slaytların hiç görünmediğini, menünün masaüstünde bile hamburger olarak kaldığını, kartların yan yana dizilmediğini ve turuncu butonların renksiz olduğunu göreceksin.

Bu hafta sonu ödevinin iki aşaması var:

1. **Hata avı:** Bootstrap hatalarını bul, nedenlerini anla ve düzelt.
2. **Dönüşüm:** Düzelttiğin siteyi kendi seçtiğin **başka bir işletmeye** çevir. (Örneğin butik otel, yoga kampı, at çiftliği, dalış okulu, bağ evi, glamping, kayak evi, tekne turu.)

---

## Önizleme — Sitenin hatasız hâli nasıl olmalı?

Hataları düzelttiğinde siten **birebir bu görüntülere** benzemeli.

### Masaüstü (olması gereken)

![Olması gereken hâli](onizleme/olmasi-gereken.jpg)

### Rezervasyon penceresi — modal (olması gereken)

![Olması gereken modal](onizleme/olmasi-gereken-modal.jpg)

### Mobil, 390px (olması gereken)

<img src="onizleme/olmasi-gereken-mobil.jpg" alt="Olması gereken mobil görünüm" width="300"> &nbsp; <img src="onizleme/olmasi-gereken-mobil-menu.jpg" alt="Mobilde açılmış hamburger menü" width="300">

Soldaki görsel: sayfanın tamamı. Sağdaki görsel: hamburger butona basınca açılan mobil menü.

### Şu anki hatalı hâli

![Hatalı hâli](onizleme/hatali.jpg)

---

## Kullanılan Bootstrap bileşenleri

| Bileşen | Sitede nerede? | Dokümantasyon |
|---|---|---|
| Navbar + Collapse | Üst menü, mobilde hamburger | https://getbootstrap.com/docs/5.3/components/navbar/ |
| Carousel | Üstteki 3 slayt | https://getbootstrap.com/docs/5.3/components/carousel/ |
| Grid (container, row, col) | Bütün bölümlerin yerleşimi | https://getbootstrap.com/docs/5.3/layout/grid/ |
| Card | Bungalov kartları | https://getbootstrap.com/docs/5.3/components/card/ |
| Badge | "En Popüler" gibi etiketler | https://getbootstrap.com/docs/5.3/components/badge/ |
| Accordion | Sıkça Sorulan Sorular | https://getbootstrap.com/docs/5.3/components/accordion/ |
| Forms | İletişim ve rezervasyon formları | https://getbootstrap.com/docs/5.3/forms/overview/ |
| Modal | Rezervasyon penceresi | https://getbootstrap.com/docs/5.3/components/modal/ |
| Utilities | `d-none`, `d-md-block`, `mb-4`, `py-5`, `text-center`... | https://getbootstrap.com/docs/5.3/utilities/spacing/ |
| Bootstrap Icons | Menü, özellik ve footer ikonları | https://icons.getbootstrap.com/ |

> Bu projede en önemli becerin **dokümantasyon okumak** olacak. Bir bileşen çalışmıyorsa, kendi kodunu dokümantasyondaki örnekle satır satır karşılaştır.

---

## Klasör yapısı

```text
bootstrap-wrong-kamp-sitesi/
├── index.html              → Bütün sayfa (Bootstrap sınıfları burada)
├── css/
│   └── style.css           → Bootstrap'in üstüne eklenen marka renkleri ve özel stiller
├── img/                    → Slayt, bungalov ve hakkımızda görselleri (SVG)
├── onizleme/               → Hatalı ve olması gereken ekran görüntüleri
├── README.md               → Bu dosya
├── GOREV.md                → Görevler, test listesi ve dönüşüm görevi
├── GOREV-KOD-OKUMA.md      → Kod okuma ve hata avı soruları
└── KAZANIMLAR.md           → Bu projede öğrenmen ve bilmen gerekenler
```

Bootstrap dosyaları projeye indirilmedi, **CDN** üzerinden (`cdn.jsdelivr.net`) bağlanıyor. Bu yüzden siteyi çalıştırırken internete bağlı olmalısın.

---

## Projeyi çalıştırma

1. Projeyi indir:

   ```bash
   git clone https://github.com/yazilimogrenelim/bootstrap-wrong-kamp-sitesi.git
   ```

2. Klasörü **VS Code** ile aç ve `index.html` dosyasını **Live Server** ile çalıştır.
3. `F12` ile Geliştirici Araçları'nı aç:
   - **Elements:** Bir elemanı seç, sağdaki *Styles* panelinde hangi Bootstrap kuralının uygulandığını, hangisinin üstünün çizildiğini gör.
   - **Console:** Bootstrap'in JavaScript'i yüklendi mi? Console'a `bootstrap` yazıp Enter'a bas. Hata alırsan yüklenmemiş demektir.
   - **Network:** Hangi dosyaların (CSS, JS, ikon fontu) yüklendiğini ve hangi sırayla yüklendiğini gör.
   - **Toggle device toolbar** (`Ctrl + Shift + M`): 390px (telefon), 768px (tablet) ve 1366px (masaüstü) genişlikte test et.

---

## Kurallar

- Siteyi baştan yazma. Var olan kodu oku, Bootstrap dokümantasyonuyla karşılaştır ve düzelt.
- Bootstrap'in yaptığı bir işi kendi CSS'inle "yamalama". Örneğin kartlar yan yana gelmiyorsa `style.css`'e `display: flex` yazmak yerine grid sınıflarındaki hatayı bul.
- Çözümü internetten ya da bir yapay zekâdan kopyalama.
- Her düzeltmeden sonra sor: **Bu kod neden hatalıydı, ben neden böyle düzelttim?**

---

## Teslim

- Kendi GitHub hesabında yeni bir repo (ör. `yoga-kampi`)
- Düzeltilmiş ve **senin işletmene dönüştürülmüş** site
- `HATALAR.md` → bulduğun hatalar ve çözümlerin
- Cevaplanmış `GOREV-KOD-OKUMA.md`
- README'nde masaüstü ve mobil ekran görüntüleri

Ayrıntılar için `GOREV.md` dosyasını oku.

---

**Konu:** Bootstrap 5 hata ayıklama ve proje dönüştürme
**Seviye:** Başlangıç - Orta
**Teknolojiler:** HTML5, CSS3, Bootstrap 5.3, Bootstrap Icons
