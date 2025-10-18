# 🦁 Animal Classification with MobileNetV2

90 farklı hayvan türünü %89+ doğrulukla sınıflandıran gelişmiş deep learning projesi. Transfer learning ve fine-tuning teknikleri kullanılarak optimize edilmiştir.

## 🎯 Özellikler

- **90 hayvan türü** sınıflandırması
- **MobileNetV2** ile Transfer Learning
- **Data Augmentation** (RandomFlip, RandomRotation, RandomZoom)
- **Fine-tuning** optimizasyonu
- **Real-time inference** sistemi
- **URL'den direkt tahmin** yapabilme
- **Top-5 prediction** görselleştirmesi
- **Early Stopping** ile overfitting önleme

## 🚀 Performans

- **Validation Accuracy:** %89+
- **Training Accuracy:** %97+
- **Model Size:** ~2.26M parameters
- **Image Size:** 224x224 pixels
- **Batch Size:** 16

## �️ Teknolojiler

- **TensorFlow/Keras** - Deep Learning Framework
- **MobileNetV2** - Pre-trained Base Model
- **PIL (Pillow)** - Image Processing
- **Matplotlib** - Visualization
- **NumPy** - Numerical Computing
- **Requests** - HTTP Requests

## 📁 Proje Yapısı

```
AnimalClassifier-MobileNet/
├── README.md
├── Untitled-1.ipynb          # Ana notebook dosyası
├── requirements.txt
├── data/
│   └── animals/              # Dataset klasörü (90 hayvan türü)
└── saved_models/
    └── animal_model/         # Kaydedilen model
```

## 🔧 Kurulum

1. **Repository'yi clone edin:**
```bash
git clone https://github.com/yourusername/AnimalClassifier-MobileNet.git
cd AnimalClassifier-MobileNet
```

2. **Gerekli kütüphaneleri yükleyin:**
```bash
pip install -r requirements.txt
```

3. **Dataset'i hazırlayın:**
   - `C:\animals` klasörüne 90 farklı hayvan türünün resimlerini yerleştirin
   - Her hayvan türü için ayrı klasör oluşturun

## 📋 Kullanım

### Model Eğitimi
```python
# Notebook'u çalıştırarak modeli eğitin
# Model otomatik olarak kaydedilecektir
```

### Tahmin Yapma
```python
# URL ile tahmin
url = "https://example.com/animal_image.jpg"
predicted_class, confidence = predict_clean(url)
print(f"Tahmin: {predicted_class}, Güven: {confidence:.2%}")
```

### Örnek Çıktı
Model, girdi olarak verilen hayvan resmini analiz ederek:
- En olası 5 tahmin ve olasılıklarını gösterir
- Resmi ve tahmin grafiğini görselleştirir
- En yüksek güven skoruna sahip tahmini döndürür

## 📊 Model Mimarisi

1. **Input Layer:** 224x224x3 RGB images
2. **Data Augmentation:** RandomFlip, RandomRotation, RandomZoom
3. **Base Model:** MobileNetV2 (ImageNet weights, frozen)
4. **Global Average Pooling:** Feature extraction
5. **Dropout:** 0.3 (overfitting prevention)
6. **Dense Layer:** num_classes neurons, softmax activation

## 🎓 Eğitim Süreci

1. **İlk Eğitim:** 15 epoch, lr=1e-3 (base model frozen)
2. **Fine-tuning:** 10 epoch, lr=1e-5 (son 20 layer unfrozen)
3. **Early Stopping:** validation loss improvement patience=5
4. **Optimization:** Adam optimizer

## 📈 Sonuçlar

- Model, 90 farklı hayvan türünü başarıyla sınıflandırabilir
- Yüksek doğruluk oranı (%89+) ile güvenilir tahminler yapar
- Real-time inference için optimize edilmiştir
- Web URL'lerinden direkt resim analizi yapabilir

## 🔮 Gelecek Geliştirmeler

- [ ] Daha fazla hayvan türü ekleme
- [ ] Web arayüzü geliştirme
- [ ] Mobile app entegrasyonu
- [ ] Model quantization ile boyut optimizasyonu
- [ ] Batch prediction özelliği

## 🤝 Katkıda Bulunma

1. Fork yapın
2. Feature branch oluşturun (`git checkout -b feature/amazing-feature`)
3. Commit yapın (`git commit -m 'Add amazing feature'`)
4. Push edin (`git push origin feature/amazing-feature`)
5. Pull Request oluşturun

## 📄 Lisans

Bu proje MIT lisansı altında lisanslanmıştır. Detaylar için `LICENSE` dosyasına bakın.

## 📞 İletişim

Proje ile ilgili sorularınız için issue açabilir veya benimle iletişime geçebilirsiniz.

---

## 📦 Requirements

```txt
tensorflow>=2.10.0
matplotlib>=3.5.0
pillow>=9.0.0
numpy>=1.21.0
requests>=2.28.0
```