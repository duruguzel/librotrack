# LIBROTRACK
Kullanıcıların kişisel kitap koleksiyonları oluşturmaları, okuma alışkanlıklarını takip etmeleri ve bu alışkanlıklar üzerine istatistikler üretmelerini sağlayan CLI tabanlı bir Python uygulaması. Tüm veriler SQLite veritabanında saklanır.


## Özellikler
-Kitap ekleme ve silme
-Kullanıcı ekleme ve silme
-Kitap bilgilerini güncelleme
-Kullanıcı adına kaydedilmiş kitapları listeleme
-Okuma durumu takibi (okunacak, okunuyor, okundu)
-Kullanıcı adına kayıtlı kitapların türlerine göre pasta grafiği oluşturma (.png)
-Kullanıcı adına kayıtlı ve okunuş olan kitapları CSV dosyasına aktarma


## Kurulum

### Gereksinimler
-Python 3.10 veya üzeri

### Adımlar
1. Projeyi indirin
2. Gerekli kütüphaneleri yükleyin:
```bash
pip install -r requirements.txt
```
3. `config.yaml` dosyasını düzenleyin (isteğe bağlı):
```yaml
database:
  path: librotrack.db

logging:
  console_level: INFO
  file_level: DEBUG
  file: librotrack.log
```


## Kullanım
Tüm komutlar `python libro.py <komut> [parametreler]` formatında çalışır.

### Kullanıcı İşlemleri

```bash
# Kullanıcı ekle
python libro.py kullanici-ekle --kullanici ali

# Kullanıcı sil
python libro.py kullanici-sil --kullanici ali
```

### Kitap işlemleri

```bash
# Kitap ekle
python libro.py kitap-ekle --kullanici ali --baslik "Dune" --yazar "Frank Herbert" --isbn "978-0-441-01359-7" --tur "Bilim Kurgu" --sayfa-sayisi 412

# Kitap sil
python libro.py kitap-sil --kullanici ali --isbn "978-0-441-01359-7"

# Kitap bilgilerini güncelle (ISBN hariç tüm alanlar güncellenebilir)
python libro.py kitap-guncelle --kullanici ali --isbn "978-0-441-01359-7" --tur "Klasik" --sayfa-sayisi 450

# Tüm kitapları listele
python libro.py kitap-listele --kullanici ali

# Türe göre filtrele
python libro.py kitap-listele --kullanici ali --tur "Bilim Kurgu"

# Duruma göre filtrele
python libro.py kitap-listele --kullanici ali --durum okundu

# Kitap ara (başlık veya yazar)
python libro.py kitap-ara --kullanici ali --anahtar-kelime "Frank"
```

### Okuma Takibi

```bash
# Okuma durumunu güncelle
python libro.py durum-guncelle --kullanici ali --isbn "978-0-441-01359-7" --durum okunuyor
python libro.py durum-guncelle --kullanici ali --isbn "978-0-441-01359-7" --durum okundu

# Not ekle
python libro.py not-ekle --kullanici ali --isbn "978-0-441-01359-7" --not-metni "Harika bir giriş bölümü" --sayfa 12

# Notları listele
python libro.py notlari-listele --kullanici ali --isbn "978-0-441-01359-7"
```

### İstatistik ve Raporlama

```bash
# Okuma özeti
python libro.py ozet --kullanici ali

# Tür dağılımı grafiği (tur_dagilimi.png olarak kaydedilir)
python libro.py tur-dagilimi --kullanici ali

# Özel dosya adıyla kaydet
python libro.py tur-dagilimi --kullanici ali --dosya grafik.png

# Okunan kitapları CSV'ye aktar
python libro.py csv-aktar --kullanici ali

# Özel dosya adıyla aktar
python libro.py csv-aktar --kullanici ali --dosya kitaplar.csv
```

### Sistem

```bash
# Tüm verileri sıfırla
python libro.py sifirla
```

## Proje Yapısı

librotrack/
├── libro.py              # CLI giriş noktası (argparse)
├── config.yaml           # Konfigürasyon ayarları
├── requirements.txt      # Bağımlılıklar
├── README.md
├── src/
│   ├── init.py
│   ├── models.py         # Kitap, Kullanici sınıfları
│   ├── database.py       # SQLite bağlantısı ve CRUD işlemleri
│   ├── library.py        # Ana iş mantığı (Kutuphane sınıfı)
│   ├── exceptions.py     # Özel hata sınıfları
│   └── logger_config.py  # Loglama yapılandırması
└── tests/
├── init.py
└── test_library.py		   # Birim testleri


## Konfigürasyon

`config.yaml` dosyası proje kök dizininde bulunmalıdır:

| Alan | Açıklama | Varsayılan |
|---|---|---|
| `database.path` | SQLite veritabanı dosya yolu | `librotrack.db` |
| `logging.console_level` | Konsol log seviyesi | `INFO` |
| `logging.file_level` | Dosya log seviyesi | `DEBUG` |
| `logging.file` | Log dosyası adı | `librotrack.log` |


## Testleri Çalıştırma

```bash
python -m pytest tests/test_library.py
```

## Hata Kodları

| Kod | Açıklama |
|---|---|
| `0` | İşlem başarılı |
| `1` | Hata oluştu (hata mesajı ekrana yazdırılır) |


## Bağımlılıklar

| Kütüphane | Versiyon | Kullanım |
|---|---|---|
| matplotlib | 3.7.2 | Tür dağılımı grafiği |
| pytest | 7.4.0 | Birim testleri |
| PyYAML | 6.0 | config.yaml okuma |

