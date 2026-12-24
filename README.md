# NByte — Teknik Servis ve İş Yeri Otomasyonu

Küçük bir telefon/bilgisayar servisi ve aksesuar dükkânının **satış, stok, müşteri borcu, teknik servis ve kasa** işlerini tek programda toplar. Müşteri, fişteki QR ile kendi telefonundan cihazının durumunu izler ve fiyatı onaylar.

**Teknoloji:** Python 3.10+, Flask, sqlite3, waitress. Arayüz saf HTML / CSS / JavaScript.

## Çalıştırma
```
pip install -r requirements.txt
python baslat.py          # Windows'ta baslat.bat'a çift tıklamak da yeter
```
Açılan tarayıcıda **Kurulum** ekranından iş yeri bilgilerini ve patron hesabını girin. Ayrıntılar: [KULLANIM.md](KULLANIM.md).

## Neyi nerede değiştiririm?
- **Renkler ve yazı tipi:** `nbyte/statik/css/nbyte.css` (en üstteki `:root` listesi; ana renk için `--acc` yeter, düğmeler ve vurgular ondan türer)
- **Menü, program adı, logo:** `nbyte/sablonlar/base.html` ve `nbyte/statik/img/logo.svg`
- **Yetkiler, KDV, port:** `nbyte/ayarlar.py`
- **Bir sayfa:** `nbyte/sablonlar/<sayfa>.html` (görünüm), `nbyte/rotalar/<sayfa>.py` (iş mantığı)

## OOP kullanımı
- **Sınıflar:** `Kullanici` → `Patron`, `Tezgahtar`, `Teknisyen` (kalıtım); `Musteri` → `PerakendeMusteri`; `Urun`, `Sepet`, `Satis`, `Alis`, `ServisKaydi`, `Montaj` vb. `nbyte/modeller/` içinde, her biri `__init__` ve iş mantığı metotlarıyla.
- **Veri saklama:** Kayıtlar `veri/nbyte.db` (SQLite) dosyasına yazılır; dosya yoksa otomatik oluşur.
- **Hata yönetimi:** `try/except` ve özel istisnalar (`NByteHatasi` → `StokYetersiz`, `GecersizVeri`) ile geçersiz girişte program çökmez, anlaşılır mesaj verir.

## Klasör yapısı
```
baslat.py / baslat.bat   başlatıcı
nbyte/ayarlar.py         değiştirilebilir sabitler
nbyte/modeller/          sınıflar (iş mantığı)
nbyte/rotalar/           sayfa adresleri (Flask blueprint)
nbyte/sablonlar/         HTML şablonları
nbyte/statik/            css/ js/ img/ fonts/
nbyte/hizmetler/         yedek, PDF, QR, döviz, yardımcılar
kurulum/                 Windows kurulum paketi (Inno Setup)
```

## Kaynaklar
Flask (flask.palletsprojects.com), Python sqlite3 (docs.python.org), TCMB kurları (tcmb.gov.tr). Kod, yapay zekâ asistanı (Claude) yardımıyla geliştirilmiştir.

## Geliştirenler
Ad Soyad: Nurettin BAYRAM Öğrenci No: 2025761020 
Ad Soyad: İbrahim GÖK Öğrenci No: 2025761036
