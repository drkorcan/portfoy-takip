# Portföy Takip (Android)

![Platform](https://img.shields.io/badge/Platform-Android%20(arm64)-22c55e?style=flat-square)
![Framework](https://img.shields.io/badge/Flutter-3.x-2563eb?style=flat-square)
![Release](https://img.shields.io/badge/Sürüm-v1.0.0-e11d48?style=flat-square)
![Storage](https://img.shields.io/badge/Veri-Yerel%20SQLite-18181b?style=flat-square)

**Portföy Takip**, Türkiye'deki yatırımcılar için geliştirilmiş, **tamamen telefonda ve sunucusuz** çalışan koyu temalı bir Android portföy takip uygulamasıdır.

**TEFAS yatırım ve katılım fonları**, **BIST hisseleri**, **gram altın & gümüş**, **döviz (USD/EUR)** ve **kripto varlıklar** tek bir arayüzde takip edilir. Tüm işlemleriniz ve portföy geçmişiniz yalnızca cihazınızdaki yerel SQLite veritabanında saklanır; üyelik, bulut hesabı veya API anahtarı gerekmez.

---

## İndirme ve Kurulum

1. [**Releases sayfasına**](https://github.com/drkorcan/portfoy-takip/releases/latest) gidin.
2. En güncel **`portfoy-takip-vX.Y.Z-arm64.apk`** dosyasını telefonunuza indirin.
3. İndirilen `.apk` dosyasına dokunun ve kurulumu onaylayın.
   - *İlk kurulumda Android, **"Bu kaynaktan uygulama yüklemeye izin ver"** onayını ister.*
4. Uygulamayı açtığınızda **5 adımlı görsel tanıtım turu** ve ardından **ekran üstü canlı rehber** sizi karşılar.

> **Uygulama İçi Güncelleme:** Sonraki sürümler çıktığında uygulama her açılışta GitHub Releases'i sessizce kontrol eder ve yeni sürüm varsa bildirim penceresiyle doğrudan uygulama içinde indirip kurmanızı sağlar. İsterseniz **"Şimdi Değil"** deyip daha sonra **Ayarlar** sekmesinden de güncelleyebilirsiniz.

---

## Öne Çıkan Özellikler

### Çoklu Portföy ve Para Birimi Yönetimi
- İstediğiniz kadar sanal portföy oluşturun, yeniden adlandırın veya silin.
- Üst bardaki **TRY / USD / EUR** seçicisiyle tüm bakiye, günlük K/Z, grafik ve varlık dağılımını tek dokunuşla dönüştürün.
- **Gizlilik Modu (Göz ikonu):** Ekran görüntüsü alırken veya başkasına gösterirken tüm bakiye, tutar ve lot bilgilerini `••••••` olarak maskeleyin.

### Zaman Ağırlıklı Getiri (TWR %) Grafiği & Karşılaştırma
- **8 dönem seçeneği:** `1H`, `1A`, `3A`, `6A`, `1Y`, `3Y`, `5Y`, `Tümü`.
- **İki görünüm modu:**
  - **`₺` (Bakiye):** Toplam portföy değeri, nakit girişleri dahil **Bakiye Farkı %** ve nakit akışından arındırılmış **TWR Getiri %**.
  - **`%` (TWR):** Gerçek zaman ağırlıklı getiri eğrisi ve `%0` referans çizgisi.
- **Kıyaslama (Benchmark):** Portföyünüzü **BIST 100 (`XU100`)**, **Dolar (`USDTRY`)**, **Euro (`EURTRY`)**, **Gram Altın** ve **Gram Gümüş** ile aynı grafikte karşılaştırın.
- **Etkileşimli zaman kaydırıcı (`RangeSlider`):** Grafik altındaki kaydırıcıyla tarih aralığını daraltın; `TWR` modunda hem portföy hem kıyaslama eğrisi seçilen başlangıç tarihinde otomatik `%0`'a sabitlenir (`rebase`).
- **Tam ekran grafik modu:** Daha geniş inceleme alanı ve dokunarak gün bazlı değer/tarih okuma.

### Varlık Dağılımı (Pasta & Çubuk Grafik)
- Varsayılan **Pasta (Donut)** grafikte büyük dilimlerin üzerinde doğrudan **`KOD` ve `%`** oranı görünür; dokunarak dilimleri öne çıkarabilirsiniz.
- **Çubuk** grafik görünümüne tek dokunuşla geçilebilir.
- **4 kırılım modu:**
  - **`PPF Grup`:** Para piyasası fonlarını tek `PPF` diliminde toplar.
  - **`Tekil`:** En büyük pozisyonları ayrı ayrı gösterir (`Diğer` gruplamalı).
  - **`İçerik`:** TEFAS fon dağılım raporlarına (`fund_allocations`) göre `PPF`, `BIST`, `NASDAQ`, `Altın`, `Gümüş`, `Döviz`, `Kripto`, `Diğer` kırılımı çıkarır.
  - **`TL/$`:** Portföyün TL vs döviz bazlı gerçek ağırlığını gösterir.

### Pozisyonlar ve Detay Ekranı
- **Gruplanmış görünüm:** `PPF` ve `Kripto` varlıkları ağırlıklı günlük değişim `%`, toplam tutar ve varlık sayısı ile açılır/kapanır gruplarda toplanır.
- **Sütun geçişi:** Tek dokunuşla **`Tutar ⇄ K/Z`** görünümü.
- **Fiyat tarihi:** Her satırda kodun altında ilgili varlığın son fiyat tarihi veya saati (`25 Aralık`, `18:35:04` vb.) yer alır.
- **Gerçek kurum logoları:** Kuveyt Türk, Allbatross, Ak Portföy, Ziraat, QNB, Nurol, Aktif, Inveo, Tera, Hedef, USD, EUR, Altın ve Gümüş simgeleri.
- **Altın token (`XAUT` / `PAXG`) desteği:** Satır içi **`TRY | USDT`** geçişi ile tarihsel **`USDTTRY`** kuru üzerinden gerçek dolar kâr/zarar tutarı ve yüzdesi; detay ekranında **Altın Eşdeğerleri** (XAUT adet, canlı/maliyet USDT, gram karşılığı, gram TL canlı/maliyet).
- **1 Yıl Stopaj Takibi (FIFO — yalnızca `KU3`):** Kalan alış lotlarını FIFO sırasıyla takip eder; 365 günü dolduran (muaf) ve bekleyen lotları, tutarlarını ve bir sonraki muafiyet tarihini/geri sayımını gösterir.
- **Kapanan pozisyonlar:** Satılarak sıfırlanan pozisyonlar alttaki açılır listede dönem ve gerçekleşen K/Z bilgisiyle saklanır.

### Akıllı Alış / Satış İşlem Formu
- **Canlı arama:** `AFT`, `KU3`, `XAUT`, `ETHUSDT`, `THYAO` gibi kod veya isim yazdığınızda sonuçlar canlı fiyatlarıyla listelenir. *(İlk aramada TEFAS kataloğu otomatik indirilir ve 30 dk önbellekte tutulur.)*
- **Bağımsız tarih ve fiyat adımları:**
  - **Tarih (`‹` / takvim / `›`):** Yalnızca işlem tarihini değiştirir.
  - **Fiyat (`‹` / `›`):** İşlem tarihine dokunmadan kendi imleci üzerinden önceki/sonraki işlem gününün kayıtlı fiyatını getirir ve altında `Fiyat tarihi` bilgisini gösterir.
- **İki yönlü hesaplama:** **Adet / Lot** veya **Toplam Tutar** alanlarından hangisini yazarsanız diğeri otomatik hesaplanır.
- **Döviz / USDT parite desteği:**
  - `XAUT` / `PAXG` için form içinde **`TRY | USDT`** dönüşümü (en fazla 2 ondalık basamak hassasiyetiyle).
  - `ETHUSDT`, `BTCUSDT`, `SOLUSDT` gibi `*USDT` pariteleri otomatik **`USDT`** olarak açılır ve kaydedilirken ilgili işlem tarihinin `USDTTRY` kuru üzerinden TL'ye çevrilir.

### Kullanım Kılavuzu, Canlı Tur & Tanılama
- İlk açılışta **5 slaytlık görsel tanıtım turu** ve ardından uygulama ekranı üzerinde 6 noktayı aydınlatarak anlatan **Spotlight Canlı Tur**.
- İstediğiniz zaman **Ayarlar → Kullanım Kılavuzu & Tur** bölümünden yeniden açılabilir.
- **Ayarlar → İşlem & API Logları:** Fiyat yenileme (`[SYNC]`, `[FX]`, `[ALLOC]`, `[QUOTE]`), tarihçe eşitleme (`[HIST]`) ve CSV (`[CSV]`) adımlarının sürelerini (`ms`), gelen veri detaylarını ve varsa hataları kopyalanabilir biçimde gösterir.

---

## Desteklenen Varlık Türleri ve Veri Kaynakları

Uygulama hiçbir ücretli servis veya API anahtarı kullanmaz; istekler doğrudan cihazınızdan herkese açık uç noktalara yapılır:

| Varlık Türü | Kaynak | Kullanılan Veri |
| --- | --- | --- |
| **TEFAS Fonları** (`fon`, `PPF`) | `fonfiyat.com.tr` | Toplu güncel fiyat, fon tam adı, günlük değişim, tarihsel CSV, fon içerik dağılımı |
| **Döviz & Emtia** (`USDTRY`, `EURTRY`, `GRAMALTIN`, `GRAMGUMUS`) | Yahoo Finance Chart API | Canlı fiyat, tarihsel kapanış (`TRY=X`, `EURTRY=X`, `GC=F`, `SI=F`) |
| **BIST 100 / Hisse / ETF** | Yahoo Finance Chart API | Canlı fiyat ve geçmiş (`XU100.IS`, `<SEMBOL>.IS`, `<ETF>`) |
| **Kripto & Altın Token** (`BTC`, `ETH`, `XAUT`, `PAXG`, `USDTTRY`…) | Binance Public API | Spot 24s fiyat & değişim (`ticker/24hr`) ve günlük mumlar (`klines`) |

> **Gram dönüşüm formülü:** `gram_try = (ons_usd × usd_try) / 31.1034768`

---

## Hesaplama Metodolojisi

- **Ağırlıklı Ortalama Maliyet:** Her `BUY` işleminde güncellenir (`(adet × ortMaliyet + alışAdet × alışFiyat) / toplamAdet`). `SELL` işlemlerinde gerçekleşen K/Z hesaplanıp işlem satırına kaydedilir.
- **Zaman Ağırlıklı Getiri (TWR %):** Günlük portföy değişimi nakit giriş/çıkışlarından arındırılarak (`((günSonu - nakitAkışı) / günBaşı) - 1`) bileşiklenir.
- **Altın / USDT Maliyeti:** `XAUT`/`PAXG` alış işlemlerinde o tarihteki `USDTTRY` kuru (bulunamazsa `USDTRY` veya güncel kur) kullanılarak gerçek dolar maliyeti hesaplanır.
- **1 Yıl Stopaj Takibi (FIFO):** Yalnızca **`KU3`** için aktiftir; satışlar en eski alış lotlarından düşülür (`365 gün` eşiği).

---

## CSV Dışa / İçe Aktarma Formatı

**Ayarlar → CSV Yedekleme** kartından tek dokunuşla dışa veya içe aktarabilirsiniz. Dosyalar **UTF-8 (BOM'lu)** ve virgül (`,`) ayraçlıdır (içe aktarmada noktalı virgül `;` desteği de vardır).

**Beklenen başlık sırası:**

```csv
Sembol,İşlem,Tarih,Fiyat,Adet,Tutar,Gerçekleşen K/Z,K/Z %,Bölüm
```

**Örnek satırlar:**

```csv
KU3,Alış,2026-05-12,0.842100,10000,8421.00,,,Aktif
XAUT,Alış,2026-06-03,148250.00,0.5,74125.00,,,Aktif
KKL,Satış,2026-10-15,2.710500,5000,13552.50,820.50,6.44,Aktif
```

> **İpucu:** Yeni bir cihazda CSV içe aktardıktan sonra **Ayarlar → Canlı Fiyatları Güncelle** ve **Tarihçe Verilerini Eşitle** butonlarına bir kez basarak tüm fon tam adlarını, kurum dağılımlarını ve geçmiş grafiği doldurabilirsiniz.

---

## İzinler ve Gizlilik

| İzin | Kullanım Amacı |
| --- | --- |
| `android.permission.INTERNET` | Canlı fiyat, tarihsel veri, fon dağılımı ve GitHub sürüm kontrolü |
| `android.permission.REQUEST_INSTALL_PACKAGES` | Yalnızca yeni sürüm indirildiğinde Android APK yükleyicisini açmak için |

- Uygulama **rehber, konum, kamera, mikrofon, SMS veya depolama tarama** izni istemez.
- Hiçbir analitik, reklam veya takip SDK'sı içermez.
- Portföy verileriniz hiçbir sunucuya gönderilmez; tamamen cihazınızda saklanır.

---

## Geliştiriciler İçin Derleme Notları

```bash
# Bağımlılıkları yükle
flutter pub get

# Analiz ve birim/widget testleri
flutter analyze
flutter test

# Release APK (Android arm64)
flutter build apk --release --target-platform android-arm64
```

### Yeni Sürüm Yayınlama (GitHub Releases)
1. `pubspec.yaml` içindeki sürümü artırın (ör. `version: 1.0.1+2`).
2. `flutter build apk --release --target-platform android-arm64` ile yeni APK üretin.
3. GitHub'da `v1.0.1` etiketiyle yeni bir Release oluşturup `.apk` dosyasını asset olarak ekleyin.
4. Mevcut kullanıcılar uygulamayı açtıklarında otomatik güncelleme uyarısı alır.

---

## Sık Sorulan Sorular

**Uygulama açılışta neden otomatik fiyat yenilemiyor?**
İlk sürümde daha hızlı ve kontrollü açılış için fiyat yenileme manuel (sağ üstteki yenile ikonu veya ekranı aşağı çekme) olarak tasarlanmıştır.

**Yeni bir TEFAS fonu (ör. AFT) aradığımda bulunur mu?**
Evet. Arama yaptığınızda TEFAS kataloğu bellekte henüz yüklü değilse otomatik olarak indirilir (30 dakika önbellekte tutulur) ve tüm fonlar canlı fiyatlarıyla listelenir.

**Güncelleme sırasında Android "Bilinmeyen kaynaklardan izin ver" uyarısı çıkıyor, normal mi?**
Evet. Google Play dışından (GitHub Releases) yüklenen tüm Android uygulamaları için Android'in standart güvenlik adımıdır. İzin tek sefer verilir.

**Verilerimi başka bir telefona nasıl taşırım?**
Eski telefonda **Ayarlar → Dışa Aktar** ile CSV dosyasını paylaşıp yeni telefonda **Ayarlar → İçe Aktar** ile yüklemeniz yeterlidir.

---

## Yasal Uyarı

Bu uygulama yalnızca kişisel portföy takibi ve bilgilendirme amaçlıdır; **yatırım tavsiyesi niteliği taşımaz**. Gösterilen fiyatlar üçüncü taraf herkese açık kaynaklardan sağlanır ve gecikme veya hata içerebilir.
