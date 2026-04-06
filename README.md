# Meme Kanseri Teşhisi: İstatistiksel Karşılaştırmalı Makine Öğrenmesi Pipeline'ı

Bu proje, meme kanseri teşhisi için çeşitli makine öğrenmesi algoritmalarını sistematik bir şekilde değerlendiren, istatistiksel testlerle karşılaştıran ve model kararlarını açıklanabilir kılan (Explainable AI) kapsamlı bir veri bilimi hattı (pipeline) sunar.

## 📌 Proje Özeti

Meme kanseri, erken teşhisin hayati önem taşıdığı kritik bir sağlık sorunudur. Bu çalışma, halka açık "Breast Cancer Wisconsin" veri setini kullanarak, teşhis performansını maksimize etmeyi ve modeller arasındaki performans farklarının istatistiksel anlamlılığını sorgulamayı hedefler.

## 🚀 Temel Özellikler

- **Veri Ön İşleme:** `StandardScaler` ile özellik ölçeklendirme ve veri sızıntısını önlemek için `Pipeline` yapısı kullanımı.
- **Model Çeşitliliği:** Aşağıdaki algoritmaların karşılaştırmalı analizi:
    - Support Vector Machine (SVM)
    - Random Forest (RF)
    - K-Nearest Neighbors (KNN)
    - XGBoost
- **Hiperparametre Optimizasyonu:** `GridSearchCV` kullanılarak her model için en iyi parametrelerin 10-katlı çapraz doğrulama (10-fold CV) ile belirlenmesi.
- **İstatistiksel Analiz:** Modeller arasındaki başarı farklarının tesadüfi olup olmadığını doğrulamak için **Eşleştirilmiş t-testi (Paired t-test)** uygulaması.
- **Açıklanabilir Yapa Zeka (XAI):** **SHAP (SHapley Additive exPlanations)** analizi ile modelin hangi özelliklere (örn. hücre boyutu, dokusu) dayanarak karar verdiğinin görselleştirilmesi.
- **Kapsamlı Görselleştirme:** Karmaşıklık Matrisi (Confusion Matrix), ROC Eğrileri ve model başarı metriklerinin karşılaştırmalı grafikleri.

## 🛠️ Kullanılan Teknolojiler

- **Dil:** Python 3.x
- **Veri İşleme:** Pandas, Numpy
- **Makine Öğrenmesi:** Scikit-learn, XGBoost
- **Açıklanabilirlik:** SHAP
- **Görselleştirme:** Matplotlib, Seaborn
- **İstatistik:** Scipy

## 📂 Proje Yapısı

- `breast_cancer_analysis.ipynb`: Tüm analiz sürecini, kodları ve yorumları içeren ana Jupyter Notebook.
- `data.csv`: (Opsiyonel) Veri setinin yerel kopyası veya sklearn üzerinden yükleme betiği.

## 🏁 Başlangıç

### Gereksinimler

Gerekli kütüphaneleri yüklemek için aşağıdaki komutu kullanabilirsiniz:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost shap scipy
```

### Çalıştırma

Notebook dosyasını herhangi bir Jupyter ortamında (Jupyter Lab, Notebook veya Google Colab) açarak hücreleri sırasıyla çalıştırabilirsiniz.

```bash
jupyter notebook breast_cancer_analysis.ipynb
```

## 📊 Örnek Sonuçlar

Analiz sonucunda modellerin **Accuracy, Precision, Recall ve F1-Score** değerleri raporlanmaktadır. Ayrıca SHAP özeti grafiği ile hangi biyolojik özelliklerin habis (malignant) veya iyi huylu (benign) tümör ayrımında daha etkili olduğu bilimsel bir yaklaşımla sunulmaktadır.

---
*Bu çalışma akademik ve eğitim amaçlı hazırlanmıştır.*
