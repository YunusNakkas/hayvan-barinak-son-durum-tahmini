# Hayvan Barınağı – Son Durum Tahmini

Bir hayvan barınağından çıkan hayvanların **son durumunu** (sahiplendirme, transfer, sahibine dönüş, ötanazi) hayvanın özelliklerinden ve barınağa giriş bilgilerinden tahmin eden bir sınıflandırma projesi.

Tüm analiz tek bir notebook'ta: [`veri_inceleme.ipynb`](veri_inceleme.ipynb)

## Veri

İki dosya kullanılıyor; ikisi de notebook ile aynı klasöre konmalı.

### 1. Çıkış kayıtları: `aac_shelter_outcomes.csv`
- Austin Animal Center çıkış kayıtları, 2013–2018; 78.256 satır, 12 sütun
- **Hedef:** `outcome_type` → notebook'ta `son_durum`
- **İndirme:** [Kaggle – Austin Animal Center Shelter Outcomes](https://www.kaggle.com/datasets/aaronschlegel/austin-animal-center-shelter-outcomes-and). Sayfadaki diğer dosya (`aac_shelter_cat_outcome_eng.csv`) bu projede kullanılmıyor.
- **Orijinal kaynak:** [City of Austin Open Data Portal – Austin Animal Center Outcomes](https://data.austintexas.gov/Health-and-Community-Services/Austin-Animal-Center-Outcomes/9t4d-g238) (Public Domain). Portaldaki veri 2025'e kadar uzanır ve sütun isimleri farklıdır; bu projedeki sonuçlar Kaggle'daki 2019 tarihli dosyaya göredir (Kaggle lisansı: Open Database License).

### 2. Giriş kayıtları: `aac_intakes.csv`
- Hayvanın barınağa nasıl ve hangi durumda geldiği (giriş türü, giriş durumu, girişteki cinsiyet/kısırlık, yaş, isim)
- **Kaynak:** [City of Austin Open Data Portal – Austin Animal Center Intakes](https://data.austintexas.gov/Health-and-Community-Services/Austin-Animal-Center-Intakes/wter-evkm) (Public Domain)
- **İndirme:**
  ```bash
  curl -L -o aac_intakes.csv "https://data.austintexas.gov/resource/wter-evkm.csv?\$limit=500000"
  ```
  Portal verisi güncellendikçe satır sayısı değişebilir; bu projede 2013-10-01 – 2025-05-04 arası 173.812 kayıt kullanıldı. Çıkışların %98,4'ü bir girişle eşleşiyor.

## Kurulum ve çalıştırma

```bash
pip install -r requirements.txt
jupyter lab veri_inceleme.ipynb
```

Ardından **Kernel → Restart Kernel and Run All Cells**. Tüm notebook yaklaşık 5–6 dakikada çalışır.

Python 3.12 ile test edilmiştir.

## Yapılanlar

### Veri temizleme
- Tamamen aynı olan 10 satır silindi.
- Son durumu boş olan 12 satır silindi.
- `monthyear` (`datetime` ile birebir aynı), `outcome_subtype` (sonuç belli olduktan sonra yazılan bilgi, hedefi ele verir) ve `date_of_birth` sütunları çıkarıldı.
- Sütun isimleri Türkçeye çevrildi.

### Giriş kayıtlarıyla birleştirme
Her çıkış kaydı, aynı hayvanın **bu çıkıştan önceki en son girişiyle** eşleştirildi (`pandas.merge_asof`). Eşleşmeyen %1,6 kayıt "Bilinmiyor" olarak işaretlendi.

### Özellikler
| Özellik | Açıklama |
|---|---|
| `cikis_yasi` | Metin halindeki yaş ("2 weeks", "1 year") güne çevrildi. Boşlar, eğitim verisindeki türün ortanca yaşıyla dolduruldu. |
| `cinsiyet`, `cinsiyet_bilinmiyor` | Erkek = 1, dişi = 0. Bilinmeyenler ayrı bir bayrakla işaretlendi (bilinmemesi de bir sinyal). |
| `hayvan_turu` | Kedi / Köpek / Diğer (kuş, çiftlik hayvanı ve diğerleri birleştirildi). |
| `irk`, `renk` | En sık 30 değer tutuldu, gerisi "Diger". Ek olarak `irk_karisik`, `renk_karisik`, `ana_renk`. |
| `isim_durumu` | İsimsiz / yıldızlı (`*`, barınağın verdiği isim) / yıldızsız. |
| `cikis_yil`, `cikis_ay` | Çıkış tarihinden. Saat ve haftanın günü sızıntı riski nedeniyle **kullanılmadı**. |
| `giris_turu` | Giriş kaydından: Stray, Owner Surrender, Public Assist, Wildlife, Euthanasia Request. |
| `giris_durumu` | Giriş kaydından: Normal, Injured, Sick, Nursing, Aged vb. |
| `giriste_kisir` | Hayvan barınağa geldiğinde kısırlaştırılmış mıydı. |
| *Denenen, son modelde olmayan* | `onceki_cikis_sayisi` (katkısız), çıkıştaki `kisirlastirilmis` ve `kalis_gunu` (sızıntı). |

### Hedef
Eğitimde %1'den az görülen beş son durum (Died, Disposal, Rto-Adopt, Missing, Relocate; toplam ~%1,5) çıkarıldı. Model dört sınıfı tahmin eder: **Adoption, Transfer, Return to Owner, Euthanasia**.

### Model
scikit-learn `Pipeline`:
1. `OzellikHazirla`: Yukarıdaki dönüşümleri yapan özel ön işleme adımı. Sık ırk/renk listesi, ortanca yaş ve giriş kategorileri gibi değerleri yalnızca eğitim verisinden öğrenir.
2. `HistGradientBoostingClassifier` (varsayılan ayarlar).

Lojistik regresyon ve ayar araması da denendi. Gradient boosting daha iyi çıktı; ayar araması anlamlı bir kazanç sağlamadı (+0,1 puan).

### Değerlendirme
- **%80 eğitim / %20 test, `hayvan_id`'ye göre gruplu bölme** (`StratifiedGroupKFold`). Aynı hayvanın kayıtları hem eğitimde hem testte bulunmaz.
- Özellik seçimi yalnızca eğitim verisinde, **5 katlı gruplu çapraz doğrulama** ile yapıldı.
- Ölçüler: accuracy ve macro F1.

## Sonuçlar

### Özelliklerin etkisi (çapraz doğrulama, 4 sınıf)

| Varyant | Accuracy | Macro F1 |
|---|---|---|
| Temel (çıkıştaki kısırlıkla) | 0,685 | 0,654 |
| Temel + isim durumu − kısırlık | 0,658 | 0,648 |
| … + giriş türü | 0,701 | 0,697 |
| … + giriş durumu | 0,671 | 0,674 |
| … + girişte kısır | 0,661 | 0,651 |
| **… + giriş (üçü) — son model** | **0,717** | **0,721** |
| Giriş anı modeli (yaş, isim, tarih de girişteki haliyle) | 0,697 | 0,705 |
| *… + giriş (üçü) + çıkıştaki kısırlık (sızıntı)* | *0,778* | *0,771* |
| *… + giriş (üçü) + kalış süresi (sızıntı)* | *0,793* | *0,796* |

- **Giriş kayıtları** kısırlıksız modele **+6,0 puan** katıyor; en büyük katkı giriş türünden.
- **İsim durumu** yaklaşık +3 puan katıyor; **önceki çıkış sayısı** katkı vermiyor.

### Son model (test)

Referans: her hayvana en sık sınıfı ("Adoption") söylemek → accuracy 0,43.

| | Accuracy | Macro F1 |
|---|---|---|
| Giriş kayıtları olmadan (önceki model) | 0,658 | 0,648 |
| **Giriş kayıtlarıyla** | **0,719** | **0,723** |

| Son durum | Precision | Recall | F1 |
|---|---|---|---|
| Adoption | 0,69 | 0,82 | 0,75 |
| Euthanasia | 0,86 | 0,70 | 0,77 |
| Return to Owner | 0,67 | 0,79 | 0,72 |
| Transfer | 0,80 | 0,54 | 0,65 |

### Tür bazında (çapraz doğrulama, kısırlıksız)

| Alt küme | Accuracy (girişsiz → girişli) | Ötanazi F1 (girişsiz → girişli) |
|---|---|---|
| Tüm hayvanlar | 0,658 → 0,717 | 0,68 → 0,78 |
| Kedi + köpek | 0,647 → 0,707 | 0,18 → 0,50 |
| Sadece kedi | 0,745 → 0,782 | 0,24 → 0,57 |
| Sadece köpek | 0,582 → 0,656 | 0,16 → 0,41 |

## Önemli notlar ve sınırlamalar

- **Çıkıştaki kısırlık sızıntı.** Girişte kısır olmayan 30 binden fazla hayvan çıkışta kısır: barınak hayvanı genelde sahiplendirmeden önce kısırlaştırıyor. Bu yüzden son modelde yalnızca **girişteki** kısırlık kullanılıyor.
- **Kalış süresi de sızıntı.** Ancak hayvan çıktığında bilinir; yalnızca karşılaştırma için denendi.
- **Yıldızlı isim, çıkış yaşı ve tarihi** çıkış anında kaydediliyor. Hepsini girişteki haliyle kullanan "giriş anı modeli" 0,697 alıyor; hayvan barınağa geldiği anda yapılacak bir tahmin için gerçekçi skor bu.
- **Zayıf kalan alanlar:** köpeklerde transfer (F1 0,35) ve kedi-köpeklerde ötanazi (F1 0,41–0,57).
- **Model az görülen beş durumu tahmin edemez** (ölüm, kayıp vb., çıkışların ~%1,5'i).
- **Test verisi dört kez kullanıldı** (5 sınıf, 4 sınıf, 4 sınıf kısırlıksız, giriş kayıtlarıyla); hedef ya da özellik tanımı her seferinde değişti. Varyant seçimi her zaman yalnızca çapraz doğrulamayla yapıldı.
