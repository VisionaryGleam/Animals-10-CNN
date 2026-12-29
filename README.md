# Animals-10 CNN Image Classification

## Proje Hakkında

Bu projede Animals-10 veri seti kullanılarak 10 farklı hayvan sınıfını tanıyabilen evrişimsel sinir ağı (CNN) modelleri geliştirilmiştir.

Projenin amacı, farklı CNN mimarilerini eğitmek, performanslarını değerlendirmek ve sonuçlarını karşılaştırmaktır.

## Kullanılan Teknolojiler

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Veri Seti

Projede 10 hayvan sınıfından oluşan Animals-10 veri seti kullanılmıştır:

- Butterfly
- Cat
- Chicken
- Cow
- Dog
- Elephant
- Horse
- Sheep
- Spider
- Squirrel

Veri seti eğitim, doğrulama ve test olmak üzere üç bölüme ayrılmıştır.

| Veri Kümesi | Görüntü Sayısı |
|---|---:|
| Eğitim | 18.325 |
| Doğrulama | 3.927 |
| Test | 3.927 |
| Toplam | 26.179 |

Görüntüler 128×128 piksel boyutuna getirilmiş ve RGB formatında işlenmiştir.

## Geliştirilen Modeller

**1. Baseline CNN**

Temel CNN mimarisi kullanılarak oluşturulmuştur. Conv2D, MaxPooling2D, Flatten ve Dense katmanlarından oluşmaktadır.

**2. Improved CNN**

Baseline CNN modelini geliştirmek amacıyla Data Augmentation, BatchNormalization, MaxPooling2D, GlobalAveragePooling2D ve Dropout katmanları kullanılmıştır.

Model 10 ve 20 epoch olacak şekilde değerlendirilmiştir.

## Model Karşılaştırma Sonuçları

## Model Karşılaştırma Sonuçları

| Ölçüt | Baseline CNN (10 Epoch) | Improved CNN (10 Epoch) | Improved CNN (20 Epoch) |
|---|---:|---:|---:|
| Training Accuracy | %98,81 | %64,85 | %72,17 |
| Maximum Validation Accuracy | %59,89 | %54,19 | %61,22 |
| Test Accuracy | %58,57 | %54,98 | %48,66 |
| Test Loss | 2,8684 | 1,3362 | 1,9317 |
| Macro F1-Score | %55,3 | %51,9 | %43,3 |
| Weighted F1-Score | %58,4 | %53,5 | %45,2 |

## Genel Sonuç

Deneyler sonucunda Baseline CNN modeli test doğruluğu ve genel sınıflandırma performansı bakımından daha başarılı olmuştur.

Improved CNN modelinde en yüksek doğrulama doğruluğu %61,22'ye yükselmesine rağmen test başarısında beklenen artış elde edilememiştir.

Bu çalışma, CNN mimarisinde yapılan değişikliklerin model performansını farklı şekillerde etkileyebileceğini göstermektedir.

## Proje Dosyaları

- `CNN_Project_sunum.ipynb`: Model geliştirme, eğitim ve değerlendirme işlemleri.
- `Veri_hazirlama.ipynb`: Veri hazırlama işlemleri.
- `baseline_cnn.keras`: Baseline CNN modeli.
- `improved_cnn.keras`: Improved CNN modelinin 10 epoch eğitilmiş sürümü.
- `improved_cnn_20_epochs.keras`: Improved CNN modelinin 20 epoch eğitilmiş sürümü.
- `baseline_history.json`: Baseline CNN eğitim sonuçları.
- `improved_history.json`: Improved CNN eğitim sonuçları.

**Not:** Ham veri seti ve Python sanal ortamı depo boyutunu gereksiz yere artırmamak için GitHub'a eklenmemiştir.
