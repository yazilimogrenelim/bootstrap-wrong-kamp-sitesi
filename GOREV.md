# HAFTA SONU GÖREVİ — ÇAM VADİSİ
## Bootstrap hatalarını bul, siteyi düzelt, sonra kendi işletmene dönüştür

**Önce birinci aşamayı tamamen bitir**, sonra ikinciye geç.

---

## 1. AŞAMA — Hata avı

Projede **15 hata** var ve hepsi `index.html` içinde. İkisi dosyaların sayfaya bağlanma şekliyle ilgili. `css/style.css` dosyasının içeriği doğru, ama nerede ve hangi sırayla bağlandığına dikkat et.

### Yapman gerekenler

1. Projeyi indir, Live Server ile çalıştır.
2. Hiçbir şeyi değiştirmeden siteyi `onizleme/olmasi-gereken.jpg` ile karşılaştır. Farkları bölüm bölüm not al.
3. `GOREV-KOD-OKUMA.md` dosyasındaki soruları cevapla.
4. **Önce `<head>` bölümüne ve sayfanın en altına bak.** Dosyaların doğru ve doğru sırayla yüklendiğinden emin ol. Bu iki yer düzelmeden diğer hataların bir kısmını göremezsin.
5. Sonra yukarıdan aşağıya bölüm bölüm ilerle: üst bilgi çubuğu → navbar → carousel → özellikler → hakkımızda → bungalovlar → SSS → iletişim → modal.
6. Her bileşeni Bootstrap dokümantasyonundaki örnekle karşılaştır.
7. Siteyi 390px, 768px ve 1366px genişlikte test et.
8. Bulduğun her hatayı `HATALAR.md` dosyasına yaz.

### HATALAR.md şablonu

```markdown
| No | Bölüm | Hata neydi? | Neden hatalıydı? | Nasıl düzelttim? | Dokümantasyon linki |
|---|---|---|---|---|---|
| 1 | Navbar | ... | ... | ... | https://getbootstrap.com/... |
```

---

## Test listesi

Hepsi beklenen sonucu verene kadar devam et.

| # | Test | Genişlik | Beklenen sonuç |
|---|---|---|---|
| 1 | Console'a `bootstrap` yaz | - | Bir nesne döner, hata vermez |
| 2 | Sayfanın yazı tipine bak | Hepsi | Nunito (yuvarlak hatlı) yazı tipi kullanılıyor |
| 3 | Navbar'daki "Rezervasyon" butonu ve slayttaki "Bungalovları Gör" butonu | 1366px | Turuncu zeminli, beyaz yazılı |
| 4 | Üst bilgi çubuğu (adres + telefon) | 1366px | Görünür |
| 5 | Üst bilgi çubuğu | 390px | Gizli |
| 6 | Navbar | 1366px | Linkler yan yana görünür, hamburger butonu yok |
| 7 | Navbar | 390px | Hamburger butonu var, tıklayınca menü açılır, tekrar tıklayınca kapanır |
| 8 | Sayfayı aç | Hepsi | İlk slayt görünür, slaytlar birkaç saniyede bir kendiliğinden değişir |
| 9 | Slayttaki sağ ve sol oklara tıkla | 1366px | Slayt değişir |
| 10 | Özellikler bölümü (4 kutu) | 1366px | 4 kutu yan yana tek satırda |
| 11 | Özellikler bölümü | 390px | 2'li iki satır |
| 12 | Hakkımızda görseli | Hepsi | Görsel kendi sütununa sığıyor, yazının üstüne taşmıyor |
| 13 | Hakkımızda başlığı ile paragraf arası | 1366px | Başlığın altında belirgin bir boşluk var |
| 14 | Bungalov kartları | 1366px | 3 kart yan yana tek satırda, eşit genişlikte |
| 15 | Bungalov kartları | 768px | 2 + 1 düzeninde |
| 16 | Bungalov kartları | 390px | Alt alta tek sütun |
| 17 | SSS bölümünü aç | Hepsi | Yalnızca ilk soru açık |
| 18 | İkinci soruya tıkla | Hepsi | İkinci soru açılır, birinci kendiliğinden kapanır |
| 19 | İletişim formu | 1366px | Bütün kutular aynı görünümde, etiketler kutuların üstünde |
| 20 | Navbar'daki "Rezervasyon" butonuna tıkla | Hepsi | Rezervasyon penceresi açılır |
| 21 | Kartlardaki "Rezervasyon" butonlarına tıkla | Hepsi | Aynı pencere açılır |
| 22 | Penceredeki çarpıya ve "Vazgeç"e tıkla | Hepsi | Pencere kapanır |
| 23 | Sayfayı yatay kaydırmayı dene | 390px | Yatay kaydırma çubuğu yok |

---

## İpuçları

Bir hatada 20 dakikadan fazla takılırsan ilgili ipucuna bak.

- CSS dosyaları yukarıdan aşağıya uygulanır. Aynı güçteki iki kuraldan **sonra gelen** kazanır. Kendi stillerin Bootstrap'i ezmek istiyorsa hangisinden önce, hangisinden sonra yüklenmeli?
- Collapse, carousel, accordion ve modal sadece CSS ile çalışmaz. Bootstrap'in hangi dosyası bunları çalıştırır? Sayfada var mı?
- Bootstrap 4 ile Bootstrap 5 arasında `data-` özniteliklerinin adı değişti. Dokümantasyondaki navbar örneğinin toggler butonunu kendi kodunla karşılaştır.
- `navbar-expand-{boyut}` sınıfı menünün **hangi genişlikten itibaren** açık görüneceğini belirler. `lg` ve `xxl` kaç piksele denk gelir?
- Bir carousel'de sayfa açıldığında hangi slaytın görüneceğini Bootstrap'e ne söyler?
- Carousel oklarındaki `data-bs-target` değeri neyi göstermeli?
- `col-*` sınıfları ancak bir kapsayıcının içinde yan yana dizilir. O kapsayıcı hangisi?
- Bootstrap grid'i 12 sütunludur. `4 + 4 + 5` kaç eder?
- Bootstrap'te görselin sütun genişliğine uymasını sağlayan sınıf hangisi?
- `d-none d-md-block` ile `d-block d-md-none` ne fark eder? Okurken şöyle düşün: "Varsayılanda … , md ve üstünde …"
- Bootstrap'in spacing (boşluk) ölçeği kaça kadar gidiyor? `mb-6` diye bir sınıf var mı?
- Accordion'da bir soru açılınca diğerlerinin kapanmasını sağlayan öznitelik hangisi? Sayfa açıldığında kaç soru açık olmalı?
- Butonun `data-bs-target` değeri ile modalın `id` değeri aynı mı?
- Sınıf adlarındaki tek bir harf hatası Bootstrap stilini tamamen kaldırır. Elements panelinde bir elemanın üzerine gelince hangi kurallar uygulanıyor, bak.

---

## 2. AŞAMA — Kendi işletmene dönüştür

Düzelttiğin siteyi **konaklama ya da deneyim sunan başka bir işletmeye** çevireceksin.

**Örnek fikirler:** butik otel, yoga kampı, at çiftliği, dalış okulu, bağ evi, glamping, kayak evi, tekne turu, köy evi pansiyonu, sörf okulu.

> Sınıfta herkesin farklı bir işletme seçmesi gerekiyor. Seçimini mentorüne yazmadan başlama.

### Zorunlu değişiklikler

- [ ] **Marka:** Logo (ikon + isim), sayfa başlığı, bütün metinler yeni işletmeye ait.
- [ ] **Renkler:** `style.css` içindeki `:root` değişkenlerini kendi paletinle değiştir. Bootstrap'in kendi renk değişkenlerini (`--bs-primary` gibi) araştır ve en az birini kendi rengine çevir.
- [ ] **Yazı tipi:** Google Fonts'tan yeni bir yazı tipi seç.
- [ ] **Carousel:** 3 slaytın görsellerini ve yazılarını değiştir. Bir slayt daha ekleyip **4 slayt** yap (göstergeyi de eklemeyi unutma).
- [ ] **Özellikler:** İkonları Bootstrap Icons'tan işletmene uygun olanlarla değiştir. 6 özelliğe çıkar ve düzeni masaüstünde 6, tablette 3, telefonda 2 sütun olacak şekilde ayarla. (Sadece Bootstrap sınıflarıyla.)
- [ ] **Kartlar:** En az 4 kart. Masaüstünde 4, tablette 2, telefonda 1 sütun. Kendi görsellerini kullan (Unsplash, Pexels).
- [ ] **SSS:** Kendi işletmene uygun en az 5 soru.
- [ ] **Modal:** Rezervasyon formunu kendi işletmene göre uyarla (seçenekler, kişi sayısı sınırı vb.).

### Yeni bileşen (en az ikisini seç)

Her biri için önce dokümantasyonu oku, sonra ekle:

- [ ] **Fiyat tablosu:** 3 paketli fiyat kartları, ortadaki "Önerilen" rozetli ve vurgulu
- [ ] **Galeri:** Grid ile 6 görsellik galeri
- [ ] **Tabs (Nav tabs):** Örneğin "Yaz / Kış" programı
- [ ] **Toast ya da Alert:** Kampanya duyurusu
- [ ] **Tooltip:** İkonların üzerine gelince açıklama (JavaScript ile başlatılması gerekir, dokümantasyonu oku)
- [ ] **Offcanvas:** Mobil menüyü offcanvas'a çevir
- [ ] **Ratio:** Bir YouTube tanıtım videosunu `ratio ratio-16x9` ile ekle

### Dönüşümde uyman gereken kurallar

- Yerleşim için Bootstrap grid ve utility sınıflarını kullan. `style.css`'e sadece marka ve özel tasarım stillerini yaz.
- Her sayfada tek `h1` olsun.
- Görsellerde anlamlı `alt` metni olsun.
- 390px, 768px ve 1366px genişlikte yatay kaydırma olmasın.
- Dönüşümden sonra yukarıdaki test listesini kendi siten için tekrar uygula.

---

## Teslim etmen gerekenler

- [ ] Kendi GitHub hesabında yeni bir repo (işletmene uygun bir adla)
- [ ] Düzeltilmiş ve dönüştürülmüş proje
- [ ] `HATALAR.md`
- [ ] Cevaplanmış `GOREV-KOD-OKUMA.md`
- [ ] README'nde: işletmenin kısa tanıtımı, eklediğin yeni bileşenler, masaüstü + mobil + modal ekran görüntüleri
- [ ] İstersen: GitHub Pages ile yayına al ve linki README'ye ekle

### Commit önerisi

```bash
git commit -m "fix: CSS dosyalarının yüklenme sırası düzeltildi"
git commit -m "fix: Bootstrap JS bundle eklendi"
git commit -m "fix: navbar toggler Bootstrap 5 söz dizimine çevrildi"
git commit -m "feat: site yoga kampına dönüştürüldü"
git commit -m "feat: fiyat tablosu eklendi"
```

---

**Kendini kontrol et:** Mentorün herhangi bir Bootstrap sınıfını gösterip "Bu ne işe yarıyor, neden burada?" diye sorduğunda cevap verebilmelisin.
