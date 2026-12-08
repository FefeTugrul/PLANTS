# PLANTS: Botanik Veride Sınıflandırma Algoritmalarının Karşılaştırması

Bu çalışmada bir botanik veri seti üzerinde üç sınıflandırma algoritması (**Lojistik Regresyon**, **J48 karar ağacı** ve **Random Forest**) **WEKA** ile aynı koşullarda çalıştırılıp performansları karşılaştırıldı. En dengeli sonucu **Random Forest** verdi.

📄 **Makalenin tamamı:** [furkan_efe_tugrul_22398136.pdf](furkan_efe_tugrul_22398136.pdf) (IEEE formatında, 7 sayfa, Türkçe)

---

## Özet

| | |
|---|---|
| **Yazar** | Furkan Efe Tuğrul |
| **Kurum** | Başkent Üniversitesi, Yönetim ve Bilişim Sistemleri |
| **Veri seti** | [UCI Machine Learning Repository, Plants](https://archive.ics.uci.edu/dataset/180/plants): 34.781 örnek, 70 öznitelik |
| **Araç** | WEKA (grafik arayüz; elle kod yazılmadı) |
| **Değerlendirme** | Stratified cross-validation |
| **Ölçütler** | Accuracy, Precision, Recall, F1-skor (ayrıca Kappa, MAE, RMSE ve karışıklık matrisi) |

## Veri seti

UCI Plants veri setinde her satır bir bitki türüne karşılık gelir ve o türün bulunduğu eyaletlerin kısaltmalarını içerir. Veri çok değişkenli ve büyük ölçüde kategoriktir. Bu yapı, sınıflandırma algoritmalarını karşılaştırmak için uygun bir zorluk sunuyor.

Analizde kullanılan hedef sınıf iki değerlidir (0 ve 1) ve dengesizdir: **32.681** örnek sınıf 0'da, **2.100** örnek (yaklaşık %6) sınıf 1'de. Bu yüzden çalışma, sonuçları yalnızca doğruluk oranına göre değil, Precision, Recall ve F1-skor ölçütleriyle birlikte değerlendirir.

## Sonuçlar

| Algoritma | Accuracy | Precision | Recall | F1-skor |
|---|---|---|---|---|
| **Random Forest** | **%98,48** | **0,985** | **0,985** | **0,985** |
| J48 (Karar Ağacı) | %98,29 | 0,983 | 0,983 | 0,983 |
| Lojistik Regresyon | %98,26 | – | – | 0,982 |

*Değerler makalenin Özet ve Bulgular bölümlerinden alınmıştır; Precision, Recall ve F1 ağırlıklı ortalamadır. Lojistik Regresyon için ayrı Precision ve Recall değeri verilmemiştir.*

**Azınlık sınıfında fark daha belirgin.** J48'in sınıf bazlı sonuçlarında çoğunluk sınıfı (0) için F1 **0,991** iken azınlık sınıfı (1) için **0,856**'dır. Genel doğruluğun %98'in üzerinde olması, modelin seyrek sınıfı aynı başarıyla tanıdığı anlamına gelmiyor.

### Yorum

- **Random Forest:** Bütün ölçütlerde en tutarlı sonucu verdi. Birden fazla karar ağacını birleştirdiği için tek bir ağacın hatalarını dengeliyor ve yüksek boyutlu, kategorik veride iyi genelleniyor (Breiman, 2001).
- **J48:** Random Forest'a çok yakın bir doğruluk verdi ve en büyük avantajı **yorumlanabilirlik**: hangi özniteliklerin sınıflandırmada etkili olduğu karar kurallarından okunabiliyor. Tek başına kullanıldığında aşırı öğrenmeye daha yatkın (Quinlan, 1993).
- **Lojistik Regresyon:** Yakın sonuçlar üretti. Doğrusal ilişkilerde güçlü, ama yüksek boyutlu ve kategorik veride diğerlerine göre biraz geride kaldı (Hosmer & Lemeshow, 2000).

## Sonuç ve öneriler

- Karmaşık botanik verilerde **topluluk tabanlı yöntemler** (Random Forest gibi) daha güvenilir ve dengeli sonuç veriyor.
- Bir modelin başarısı **tek bir ölçüte, özellikle yalnızca doğruluğa bakılarak değerlendirilmemeli**. Precision, Recall ve F1 birlikte ele alınmalı.
- Bu tür analizler tarım, çevre yönetimi ve doğa koruma alanlarında türlerin daha hızlı tanımlanmasına katkı sağlayabilir.

**Gelecek çalışmalar için:** Daha geniş ve farklı botanik veri setleriyle deneme, öznitelik seçimi (feature selection) ile model performansını artırma ve klasik makine öğrenmesi yöntemlerini derin öğrenme modelleriyle karşılaştırma.

## Sonuçları yeniden üretmek

1. [WEKA](https://ml.cms.waikato.ac.nz/weka)'yı indirip kurun.
2. [UCI Plants](https://archive.ics.uci.edu/dataset/180/plants) veri setini indirin ve `.arff` veya `.csv` biçiminde **Explorer → Preprocess** ekranından yükleyin.
3. **Classify** sekmesinde sırasıyla `functions → Logistic`, `trees → J48` ve `trees → RandomForest` sınıflandırıcılarını seçin.
4. Test seçeneği olarak **Cross-validation**'ı işaretleyin; WEKA katmanları (folds) sınıf oranlarını koruyarak, yani stratified olarak oluşturur.
5. Çıktıdaki *Summary*, *Detailed Accuracy By Class* ve *Confusion Matrix* bölümlerini karşılaştırın.

## Kaynaklar

1. J. R. Quinlan, *C4.5: Programs for Machine Learning*, Morgan Kaufmann, 1993.
2. L. Breiman, "Random forests," *Machine Learning*, vol. 45, no. 1, pp. 5–32, 2001.
3. D. W. Hosmer and S. Lemeshow, *Applied Logistic Regression*, 2nd ed., Wiley, 2000.
4. J. Han, M. Kamber and J. Pei, *Data Mining: Concepts and Techniques*, 3rd ed., Morgan Kaufmann, 2012.
5. W. Hämäläinen and M. Nykänen, "Efficient discovery of statistically significant association rules," *Proc. IEEE ICDM*, 2008, pp. 203–212.

## İletişim

Furkan Efe Tuğrul: furkanefetugrul@gmail.com
