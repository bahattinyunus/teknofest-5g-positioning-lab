# 📡 Teknofest 5G Konumlandırma

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Status](https://img.shields.io/badge/status-active-success)](https://github.com/bahattinyunus/teknofest_5g_konumlandirma)

**Teknofest 2025 - 5G/6G Haberleşme Teknolojileri Yarışması** için geliştirilmiş, yüksek hassasiyetli konumlandırma algoritmaları ve simülasyon kütüphanesi.

> "Geleceği tahmin etmenin en iyi yolu, onu inşa etmektir."

## 🚀 Nedir?

Bu proje, 5G ve ötesi ağlarda kullanıcı ekipmanlarının (UE) konumlarını yüksek doğrulukla belirlemek için çeşitli algoritmalar sunar. **RSSI** (Received Signal Strength Indicator), **ToA** (Time of Arrival) ve **AoA** (Angle of Arrival) gibi temel teknikleri simüle eder ve görselleştirir.

## ✨ Özellikler

- **Çoklu Algoritma Desteği:**
  - 📶 **RSSI Tabanlı:** Log-Normal Gölgeleme (Shadowing) modeli ile mesafe tahmini.
  - ⏱️ **ToA (Time of Arrival):** Sinyal varış süresi üzerinden hassas konumlandırma.
  - 📐 **AoA (Angle of Arrival):** Sinyal geliş açısı ile üçgenleştirme.
- **Dinamik Simülasyon:** Hareketli kullanıcılar ve baz istasyonları ile senaryo oluşturma.
- **Kanal Modellemesi:** Gürültü, sönümleme (fading) ve yol kaybı (path loss) parametreleri ile gerçekçi test ortamı.
- **Görselleştirme:** Matplotlib tabanlı anlık konum ve hata grafikleri.

## 🛠️ Kurulum

Projeyi yerel ortamınıza klonlayın ve gerekli bağımlılıkları yükleyin:

```bash
git clone https://github.com/bahattinyunus/teknofest_5g_konumlandirma.git
cd teknofest_5g_konumlandirma
pip install -r requirements.txt
```

## 💻 Kullanım

Hızlı bir başlangıç için örnek simülasyonu çalıştırın:

```bash
python examples/demo_simulation.py
```

### Örnek Kod

```python
from teknofest_5g.simulation import BaseStation, UserEquipment, Channel
from teknofest_5g.algorithms import trilateration
from teknofest_5g.visualization import plot_scenario

# 1. Ortam Kurulumu
stations = [BaseStation(1, 0, 0), BaseStation(2, 100, 0), BaseStation(3, 50, 86)]
ue = UserEquipment(id=1, x=50, y=50)

# 2. Kanal ve Ölçüm
channel = Channel(path_loss_exponent=2.5)
measurements = channel.get_measurements(stations, ue)

# 3. Konum Hesaplama
# ... (mesafe hesaplama adımları)
positions = [m['bs_pos'] for m in measurements]
distances = [d for d in estimated_distances]
estimated_pos = trilateration(positions, distances)

# 4. Görselleştirme
plot_scenario(stations, ue.true_position, estimated_pos)
```

## 🧠 Algoritmalar

### RSSI ile Mesafe Tahmini (Log-Normal Shadowing)

Sinyal gücü kaybı üzerinden mesafe şu formülle hesaplanır:

$$ RSSI = P_{tx} - 10 \cdot n \cdot \log_{10}(d) + X_\sigma $$

Burada:
- $P_{tx}$: İletim gücü
- $n$: Yol kaybı üssü (Path Loss Exponent)
- $X_\sigma$: Gölgeleme etkisi (Normal dağılım)

### Trilaterasyon

En az 3 baz istasyonundan alınan mesafe bilgisi ile kullanıcının $(x, y)$ konumu, doğrusal olmayan en küçük kareler (Non-linear Least Squares) yöntemi ile kestirilir.

## 🤝 Katkıda Bulunma

Lütfen `CONTRIBUTING.md` dosyasını inceleyin. Her türlü hata bildirimi ve özellik isteği için "Issues" sekmesini kullanabilirsiniz.

## 📜 Lisans

Bu proje MIT Lisansı ile lisanslanmıştır. Detaylar için `LICENSE` dosyasına bakınız.

## 👨‍💻 Künye

**Bahattin Yunus Çetin**  
*IT Architect | Trabzon, Of*

- 🌐 [GitHub: @bahattinyunus](https://github.com/bahattinyunus)
- 💼 [LinkedIn: Bahattin Yunus Çetin](https://www.linkedin.com/in/bahattinyunus/)
