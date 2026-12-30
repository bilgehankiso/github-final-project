# Basit Faiz Hesaplayıcı Uygulaması

## Proje Özeti

Bu proje, ana para, yıllık faiz oranı ve vade süresi verildiğinde basit faiz ile vade sonu tutarını hesaplayan
eğitsel bir uygulamadır. Python/Tkinter arayüzü ve Bash betiği içerir.

## Temel Özellikler ve Akış

- Python arayüzü ana para, yıllık faiz oranı (%) ve yıl cinsinden vade alır; faiz ve toplamı gösterir.
- Bash betiği aynı değerleri terminalden alır ve `bc` ile sonucu hesaplar.
- Formül: `basit faiz = ana para × oran × vade / 100`; `toplam = ana para + basit faiz`.

## Teknoloji Yığını

- Python 3 ve standart `tkinter` GUI modülü.
- Bash; basit faiz betiği için `bc` komutu gerekir.
- Proje genelinde harici API veya veritabanı yoktur; sürüm bağımlılık dosyası bulunmaz.

## Klasör ve Modül Yapısı

- `src/faiz_hesaplayici.py`: Tkinter uygulaması.
- `simple-interest.sh`: etkileşimli terminal betiği.
- `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`: lisans ve katkı belgeleri.

## Kurulum ve Çalıştırma

Python/Tkinter arayüzü:
```bash
python3 src/faiz_hesaplayici.py
```

Bash arayüzü (`bc` kurulu olmalıdır):
```bash
bash simple-interest.sh
```

## Mimari ve Entegrasyon Notları

Her uygulama girdileri yerel kullanıcı arayüzünden alıp sonucu ekrana yazar; veriler kalıcı olarak saklanmaz.
Python tarafı geçersiz sayısal girdiler için hata penceresi gösterir.

## Yol Haritası / Bilinen Kısıtlar

- Otomatik test dosyası yoktur; hesaplamayı iki arayüzde aynı girdilerle elle karşılaştırın.
- Bash betiği `bc` sistem aracına bağlıdır.
- Proje kaynaklarında TODO/FIXME işaretçisi bulunmadı.

## Doğrulanması Gereken Alanlar

Desteklenen Python sürümü belirtilmemiştir. Proje [Apache 2.0](LICENSE) lisansı altındadır.

## Katkı ve Davranış Kuralları

Katkı için [CONTRIBUTING.md](CONTRIBUTING.md), topluluk kuralları için
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) dosyasına bakın.
