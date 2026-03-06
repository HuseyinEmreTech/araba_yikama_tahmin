# Araba Yıkama Tahmin

İskenderun'daki **20 yıllık hava durumu** verisiyle **regresyon** kullanarak yarınki yağış miktarını tahmin eden proje.  
Karar: *Bugün arabamı yıkamalı mıyım?* Yarın yağmur varsa yıkama.

## Önizleme

`index.html` dosyasını tarayıcıda açın veya bir static sunucu ile çalıştırın. GitHub Pages ile de yayınlanabilir.

## Proje Yapısı

```
araba-yikama-tahmin/
├── index.html       # Ana web arayüzü
├── map.js           # Harita ve tahmin mantığı
├── predictions.json # Takvim istatistikleri (ML çıktısı)
├── styles.css       # Stiller
├── src/
│   ├── data_fetch.py
│   ├── preprocess.py
│   ├── train.py
│   └── generate_calendar_stats.py
├── requirements.txt
└── run_all.py       # Tüm pipeline'ı çalıştırır
```

## Kurulum

```bash
pip install -r requirements.txt
```

## Veri ve Model Yenileme

```bash
python run_all.py
```

veya adım adım:

```bash
python src/data_fetch.py
python src/preprocess.py
python src/train.py
python src/generate_calendar_stats.py
```

## Veri Kaynağı

- **Open-Meteo Archive API** (ücretsiz)
- İskenderun: 36.59°K, 36.17°D
- 2004–2024 (20 yıl)
