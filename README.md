YSA-Enerji-Tahmin-Quiz
1. Projenin Amacı

Bu projenin amacı, akıllı ev sistemlerinde ortam sıcaklığı, evde bulunan kişi sayısı, aktif elektronik cihaz sayısı ve ortalama cihaz kullanım süresini kullanarak günlük enerji tüketimini (kWh) tahmin eden bir yapay sinir ağı modeli geliştirmektir.

2. Veri Setinin Oluşturulması
1000 satırdan oluşan sentetik veri seti oluşturulmuştur.
Ortam sıcaklığı (°C)
Evde bulunan kişi sayısı
Aktif elektronik cihaz sayısı
Ortalama cihaz kullanım süresi (saat)
Günlük enerji tüketimi (kWh)

Veriler arasında anlamlı ilişkiler kurulmuş ve rastgele küçük sapmalar eklenmiştir.

Veri seti enerji_veri_seti.csv adıyla kaydedilmiştir.

3. Veri Ön İşleme
Eksik veriler kontrol edilmiştir.
Bağımlı değişken: Günlük enerji tüketimi.
Bağımsız değişkenler: Sıcaklık, kişi sayısı, aktif cihaz sayısı ve kullanım süresi.
Veri seti %80 eğitim ve %20 test olarak ayrılmıştır.
StandardScaler ile özellik ölçeklendirme yapılmıştır.
4. Yapay Sinir Ağı Mimarisi
Katman	Nöron	Aktivasyon
Giriş	4	-
Gizli katman 1	64	ReLU
Gizli katman 2	32	ReLU
Gizli katman 3	16	ReLU
Çıkış	1	Linear

Toplam parametre sayısı: 2.977

5. Model Eğitimi

Aynı mimariye sahip iki farklı model eğitilmiştir.

Model 1

Loss Function: Mean Squared Error (MSE)

Model 2

Loss Function: Mean Absolute Error (MAE)

Ortak eğitim ayarları:

Optimizer: Adam
Learning Rate: 0.001
Epoch: 20
Batch Size: 32
Validation Split: 0.20
6. Performans Değerlendirmesi

Modeller aynı test veri seti üzerinde değerlendirilmiştir.

Kullanılan metrikler:

MSE
MAE
RMSE
R² Score

Gerçek ve tahmin edilen enerji tüketimleri grafik üzerinde karşılaştırılmıştır.

İki modelin sonuçları Python notebook dosyasında gösterilmiştir. Daha düşük hata değerleri ve daha yüksek R² skoru elde eden model daha başarılı kabul edilmiştir.

7. Modeli Kaydetme ve Yeniden Kullanma

Başarılı model enerji_tahmin_modeli.keras adıyla kaydedilmiştir.

Özellik ölçeklendirme nesnesi scaler.pkl adıyla kaydedilmiştir.

Kaydedilen model tekrar yüklenmiş ve yeniden eğitim yapılmadan üç farklı ev senaryosu için enerji tüketimi tahmini gerçekleştirilmiştir.

8. Değerlendirme Soruları

1. Bu problem neden bir regresyon problemidir?

Çünkü tahmin edilmek istenen enerji tüketimi sürekli sayısal bir değerdir ve kWh cinsinden ifade edilir.

2. MSE ve MAE kayıp fonksiyonları arasındaki fark nedir?

MSE, tahmin hatalarının karelerinin ortalamasını hesaplar. MAE ise tahmin hatalarının mutlak değerlerinin ortalamasını hesaplar.

3. Hangi kayıp fonksiyonu büyük tahmin hatalarına karşı daha duyarlıdır?

MSE büyük hataları karesini alarak hesapladığı için büyük tahmin hatalarına daha duyarlıdır.

4. Optimizer ve kayıp fonksiyonu arasındaki fark nedir?

Kayıp fonksiyonu modelin tahmin hatasını ölçer. Optimizer ise bu hatayı azaltmak için modelin ağırlıklarını günceller.

5. Modeli kaydetmenin ve yeniden yüklemenin avantajları nelerdir?

Modelin tekrar eğitilmesine gerek kalmaz. Zamandan tasarruf sağlar ve önceden öğrenilen ağırlıkların korunmasına yardımcı olur.

9. Kullanılan Teknolojiler
Python
TensorFlow
Keras
NumPy
Pandas
Scikit-learn
Matplotlib
Google Colab
GitHub
10. Proje Dosyaları
YSA_Enerji_Tahmin_Quiz.ipynb: Python kaynak kodları ve model eğitimi.
enerji_veri_seti.csv: Sentetik veri seti.
enerji_tahmin_modeli.keras: Eğitilmiş yapay sinir ağı modeli.
scaler.pkl: Ölçeklendirme nesnesi.
kayip_grafikleri.png: Eğitim ve doğrulama kayıp grafikleri.
tahmin_grafigi.png: Gerçek ve tahmin edilen değerlerin karşılaştırması.

Proje: YSA Enerji Tüketimi Tahmini
Repository: YSA-Enerji-Tahmin-Quiz
