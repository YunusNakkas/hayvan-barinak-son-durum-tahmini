# Hayvan Barınağı – Son Durum Tahmini

Bir hayvan barınağından çıkan hayvanların **son durumunu** (sahiplendirme, transfer, sahibine dönüş, ötanazi) hayvanın özelliklerinden tahmin eden bir sınıflandırma projesi.

Tüm analiz tek bir notebook'ta: [`veri_inceleme.ipynb`](veri_inceleme.ipynb)

## Veri

- **Dosya:** `aac_shelter_outcomes.csv` (Austin Animal Center çıkış kayıtları, 2013–2018)
- **Boyut:** 78.256 satır, 12 sütun
- **Hedef:** `outcome_type` → notebook'ta `son_durum`

**İndirme:** [Kaggle – Austin Animal Center Shelter Outcomes](https://www.kaggle.com/datasets/aaronschlegel/austin-animal-center-shelter-outcomes-and)

Bu sayfadan `aac_shelter_outcomes.csv` dosyasını indirip notebook ile aynı klasöre koyun. Sayfadaki diğer dosya (`aac_shelter_cat_outcome_eng.csv`) bu projede kullanılmıyor.

**Orijinal kaynak:** [City of Austin Open Data Portal – Austin Animal Center Outcomes](https://data.austintexas.gov/Health-and-Community-Services/Austin-Animal-Center-Outcomes/9t4d-g238) (lisans: Public Domain). Portaldaki veri sürekli güncellendiği için 2025'e kadar uzanır ve sütun isimleri farklıdır. Bu projedeki sonuçlar Kaggle'daki 2019 tarihli dosyaya göredir (Kaggle lisansı: Open Database License).

## Kurulum ve çalıştırma

```bash
pip install -r requirements.txt
jupyter lab veri_inceleme.ipynb
```

Ardından **Kernel → Restart Kernel and Run All Cells**. Tüm notebook yaklaşık 3–4 dakikada çalışır.

Python 3.12 ile test edilmiştir.

## Yapılanlar

### Veri temizleme
- Tamamen aynı olan 10 satır silindi.
- Son durumu boş olan 12 satır silindi.
- `monthyear` (`datetime` ile birebir aynı), `outcome_subtype` (sonuç belli olduktan sonra yazılan bilgi, hedefi ele verir) ve `date_of_birth` sütunları çıkarıldı.
- Sütun isimleri Türkçeye çevrildi.

### Özellikler
| Özellik | Açıklama |
|---|---|
| `cikis_yasi` | Metin halindeki yaş ("2 weeks", "1 year") güne çevrildi. Boşlar, eğitim verisindeki türün ortanca yaşıyla dolduruldu. |
| `cinsiyet`, `cinsiyet_bilinmiyor` | Erkek = 1, dişi = 0. Bilinmeyenler ayrı bir bayrakla işaretlendi (bilinmemesi de bir sinyal). |
| `kisirlastirilmis` | Kısırlaştırılmış = 1 (aşağıdaki sızıntı notuna bakın). |
| `hayvan_turu` | Kedi / Köpek / Diğer (kuş, çiftlik hayvanı ve diğerleri birleştirildi). |
| `irk`, `renk` | En sık 30 değer tutuldu, gerisi "Diger". Ek olarak `irk_karisik`, `renk_karisik`, `ana_renk`. |
| `isim_durumu` | İsimsiz / yıldızlı (`*`, barınağın verdiği isim) / yıldızsız. |
| `onceki_cikis_sayisi` | Aynı hayvanın bu kayıttan önceki tarihli çıkış sayısı (yalnızca geçmiş kayıtlar). |
| `cikis_yil`, `cikis_ay` | Çıkış tarihinden. Saat ve haftanın günü sızıntı riski nedeniyle **kullanılmadı**. |

### Hedef
Eğitimde %1'den az görülen beş son durum (Died, Disposal, Rto-Adopt, Missing, Relocate; toplam ~%1,5) çıkarıldı. Model dört sınıfı tahmin eder: **Adoption, Transfer, Return to Owner, Euthanasia**.

### Model
scikit-learn `Pipeline`:
1. `OzellikHazirla`: Yukarıdaki dönüşümleri yapan özel ön işleme adımı. Sık ırk/renk listesi ve ortanca yaş gibi değerleri yalnızca eğitim verisinden öğrenir.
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
| Temel | 0,685 | 0,654 |
| Temel + isim durumu | **0,716** | **0,692** |
| Temel + önceki çıkış | 0,686 | 0,655 |
| Temel − kısırlık | 0,629 | 0,612 |
| Temel + isim durumu − kısırlık | 0,658 | 0,648 |

- **İsim durumu** yaklaşık +3 puan katıyor.
- **Önceki çıkış sayısı** anlamlı katkı vermiyor (+0,1 puan).
- **Kısırlık** çıkarılınca skor yaklaşık 5,6 puan düşüyor.

### Son model (test, kısırlıksız)

Referans: her hayvana en sık sınıfı ("Adoption") söylemek → accuracy 0,43.

| | Accuracy | Macro F1 |
|---|---|---|
| **Test** | **0,658** | **0,648** |

| Son durum | Precision | Recall | F1 |
|---|---|---|---|
| Adoption | 0,65 | 0,77 | 0,71 |
| Euthanasia | 0,89 | 0,55 | 0,68 |
| Transfer | 0,77 | 0,52 | 0,62 |
| Return to Owner | 0,52 | 0,67 | 0,59 |

Kısırlık sütunuyla: accuracy 0,715, macro F1 0,691 (notebook'ta `KISIRLIK_KULLAN = True`).

### Tür bazında (çapraz doğrulama, kısırlıksız)

| Alt küme | Accuracy | Ötanazi F1 |
|---|---|---|
| Tüm hayvanlar | 0,658 | 0,68 |
| Sadece kedi | 0,745 | 0,24 |
| Sadece köpek | 0,582 | 0,16 |

## Önemli notlar ve sınırlamalar

- **Kısırlık büyük ihtimalle sızıntı.** Sütun çıkış anındaki durumu gösteriyor ve barınaklar hayvanı genelde sahiplendirmeden önce kısırlaştırıyor. Kısırlık olmadan kayıp neredeyse tamamen Adoption/Transfer ayrımında. Bu yüzden asıl sonuç olarak kısırlıksız model raporlanıyor.
- **Yıldızlı isim de kısmen sızıntı olabilir.** Barınak hayvana sahiplendirme sürecinde isim veriyor olabilir.
- **Ötanazi tahmini yaban hayvanlarına dayanıyor.** Tüm veride F1 0,68 görünse de bu başarı büyük ölçüde kuduz riskli yaban hayvanlarından (yarasa vb.) geliyor. Kedi ve köpeklerde F1 ~0,2.
- **Model az görülen beş durumu tahmin edemez** (ölüm, kayıp vb., çıkışların ~%1,5'i).
- **Test verisi üç kez kullanıldı** (5 sınıf, 4 sınıf, 4 sınıf kısırlıksız); hedef ya da özellik tanımı her seferinde değişti. Varyant seçimi her zaman yalnızca çapraz doğrulamayla yapıldı.
- **Skorun sınırı veri setinin içeriği.** Sonucu en çok belirleyen bilgiler bu veri setinde yok: hayvanın barınağa nasıl geldiği, sağlık durumu, barınakta kaldığı süre. Barınağın giriş (intake) kayıtlarıyla birleştirmek en büyük iyileştirmeyi sağlayacaktır.
