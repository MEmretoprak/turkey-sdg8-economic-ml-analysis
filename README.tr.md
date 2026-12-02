<div align="center">

# Türkiye SKA-8 Ekonomik & Çevresel Makine Öğrenmesi Analizi

### OECD İstihdam, Karbon Emisyonu ve GSYİH Göstergeleri ile Makine Öğrenmesi Analizi (2010–2030)

[🇬🇧 English](README.md) | 🇹🇷 **Türkçe**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Linear_Regression-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](turkey_sdg8_ml_analysis.ipynb)
[![Colab](https://img.shields.io/badge/Colab-Defteri_A%C3%A7-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/MEmretoprak/turkey-sdg8-economic-ml-analysis/blob/main/turkey_sdg8_ml_analysis.ipynb)

</div>

---

## Proje Özeti

Bu veri bilimi ve makine öğrenmesi projesi, **BM Sürdürülebilir Kalkınma Amaçları — SKA 8 (İnsana Yakışır İş ve Ekonomik Büyüme)** odağında resmi **OECD** verilerini kullanarak **Türkiye (2010–2023)** için **Kişi Başı GSYİH**, **İstihdam Oranı** ve **Karbon Emisyonu** arasındaki ilişkiyi analiz eder.

Çalışma; çoklu OECD CSV verilerinin yıllık bazda birleştirilmesi, zaman serisi ve korelasyon görselleştirmeleri, **Çoklu Doğrusal Regresyon (`scikit-learn`)** modellemesi, performans değerlendirmesi ve **2024–2030** dönemine yönelik eğilim tahminlerini içerir.

---

## Analiz Akışı

```mermaid
flowchart LR
    Data["OECD CSV Veri Setleri (GSYİH, İstihdam, CO2)"] --> Merge["Yıllık Birleştirme ve Temizleme (2010–2023)"]
    Merge --> EDA["Zaman Serisi ve Korelasyon Isı Haritası (Matplotlib / Seaborn)"]
    EDA --> Model["Çoklu Doğrusal Regresyon (scikit-learn)"]
    Model --> Eval["Değerlendirme (R2, RMSE, MAE, Gerçek vs Tahmin)"]
    Model --> Forecast["2024–2030 Eğilim Projeksiyonu"]
```

---

## Öne Çıkan Bulgular ve Model Performansı

- **Veri Aralığı:** 14 yıllık veri (`2010–2023`), üç OECD göstergesinden derlenmiştir (çeyreklik istihdam verileri yıllık ortalamaya dönüştürülmüştür).
- **Korelasyonlar:**
  - `GSYİH` ↔ `İstihdam Oranı`: **0.830**
  - `GSYİH` ↔ `Karbon Emisyonu`: **0.891**
  - `İstihdam Oranı` ↔ `Karbon Emisyonu`: **0.807**
- **Çoklu Doğrusal Regresyon Performansı (`GSYİH ~ İstihdam + Karbon`):**
  - **R² Skoru:** `0.8288`
  - **RMSE:** `2.767,96 USD`
  - **MAE:** `2.358,45 USD`
- **2030 Projeksiyonu:** Mevcut doğrusal eğilim varsayımı altında tahmini kişi başı GSYİH **\$44.727** olarak hesaplanmıştır.

---

## Teknoloji Yığını

| Bileşen | Kütüphaneler / Araçlar |
| :--- | :--- |
| **Veri İşleme** | `pandas`, `numpy` |
| **Görselleştirme** | `matplotlib`, `seaborn` |
| **Makine Öğrenmesi** | `scikit-learn` (`LinearRegression`, `r2_score`, `mean_squared_error`, `mean_absolute_error`) |
| **Çalışma Ortamı** | Jupyter Notebook / Google Colab |

---

## Çalıştırma

1. [turkey_sdg8_ml_analysis.ipynb](turkey_sdg8_ml_analysis.ipynb) dosyasını yerel Jupyter ortamında veya yukarıdaki Google Colab rozetiyle açın.
2. OECD'ye ait GSYİH, 15–64 yaş istihdam oranı ve kişi başı sera gazı emisyonu CSV dosyalarını sağlayıp veri yükleme hücresindeki dosya yollarını güncelleyin.
3. Tüm hücreleri çalıştırarak grafikleri, korelasyon matrisini, regresyon metriklerini ve 2024–2030 tahminlerini yeniden üretin.
