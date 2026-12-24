# NByte — Kısa Kullanım Kılavuzu

Proje özeti için [README.md](README.md).

## Çalıştırma
- **Ödev / geliştirme:** `baslat.bat` dosyasına çift tıklayın (ilk seferde paketleri kurar, tarayıcıyı açar). Elle: `pip install -r requirements.txt`, ardından `python baslat.py`.
- **Windows kurulum paketi:** `kurulum\derle.bat` ile `NByte_Kurulum.exe` üretilir (Python ve internet gerekir). Kurulum sihirbazını izleyin; masaüstündeki **NByte** simgesi programı açar.
- **Telefondan bağlanmak:** aynı Wi-Fi'daysanız Ayarlar › Telefondan bağlanma bölümündeki adresi veya QR'ı kullanın.

İlk açılışta **Kurulum** ekranı gelir: iş yeri bilgileri ve patron hesabı (şifre en az 8 karakter). Kurulumda bir **kurtarma anahtarı** verilir; saklayın.

## Başlıca bölümler
| Bölüm | Ne yapar |
|---|---|
| **Satış** | Barkod/arama, sepet, indirim, karma ödeme, veresiye, fiş (yazdır / WhatsApp). Bağlantı koparsa satış telefonda bekler, gelince gönderilir. |
| **Stok ve alış** | Ürün kartı, KDV, USD/EUR fiyat, alış girişi, tedarikçi hesabı, sayım, toplu fiyat, barkod etiketi. |
| **Müşteriler** | Borç, tahsilat, geçmiş, WhatsApp. |
| **Servis** | Kabul formu, durum panosu, fotoğraf, kalemler ve ücret, bakım hatırlatma. Müşteri fişteki QR ile durumu izler ve fiyatı onaylar. |
| **Kasa ve raporlar** | Gelir/gider, gün sonu kapanışı, raporlar, **kâr analizi**. |
| **Kamera ve montaj** | Kamera teklifi ve montaj takvimi (Ayarlar'dan açılır). |
| **Ayarlar** | İş yeri, personel ve yetkiler, yedek, döviz kuru, çalışma şekli. |

Kolaylıklar: silme/iptalde 6 saniyelik **Geri al**, her sayfada genel arama (`/` tuşu), kamerayla barkod okuma, açık/koyu görünüm cihaza göre otomatik.

## Roller
- **Patron:** her şey. **Tezgâhtar:** satış, müşteri, servis, teklif. **Teknisyen:** servis ve teklif.
- Yetkiler Ayarlar › Kullanıcılar'dan kişi bazlı değiştirilir; varsayılanlar `nbyte/ayarlar.py` içindedir.

## Veriler ve yedek
- Kayıtlar `veri\nbyte.db`, yedekler `yedek\` klasöründedir (kurulu programda `C:\ProgramData\NByte`).
- Ayarlar › Veri ve yedek: günlük otomatik yedek, ek klasöre kopya (USB/Drive), yedekten geri yükleme.

## Şifre unutulursa
1. Giriş ekranı › **Şifremi unuttum** › kurtarma anahtarını girin.
2. Anahtar da yoksa, programın kurulu olduğu bilgisayarda Başlat menüsü › **NByte şifre sıfırla** (kaynak koddan: `sifre-sifirla.bat`).
3. Sunucuda (konsolsuz): `veri` klasörüne `sifre-sifirla.txt` oluşturun; 1. satıra kullanıcı adı, 2. satıra yeni şifre yazın, giriş sayfasını açın. Şifre yenilenir, dosya silinir.

## Müşteri takip sayfası dışarıdan
Ayarlar › Müşteri takip sayfası: program ücretsiz Cloudflare tüneli açar ve adresi QR'a yazar. İnternetten yalnızca `/t/<kod>` takip sayfası erişilebilir. Kapatırsanız yalnızca aynı Wi-Fi'da çalışır.

## Sunucuda çalıştırma (PythonAnywhere örneği)
1. `NByte.zip` dosyasını **Files** ile yükleyin, Bash konsolunda `unzip NByte.zip`.
2. **Web › Manual configuration**; kaynak ve çalışma klasörü `/home/KULLANICI/NByte`.
3. WSGI dosyası:
```
import os, sys
sys.path.insert(0, "/home/KULLANICI/NByte")
os.environ.update(NBYTE_MOD="uzak", NBYTE_PROXY="1", NBYTE_HTTPS="1", NBYTE_TARAYICI="0", NBYTE_TUNEL="0")
from baslat import app as application
```
4. `pip install --user Flask Pillow reportlab`, sonra **Reload**. Ücretsiz hesapta dışarı çıkış kısıtlıdır; döviz kuru yedek değerle devam eder.

## Yapay zekâ (isteğe bağlı)
Ayarlar'a Gemini anahtarı girilirse teknisyen önerisi ve mesaj yazıcı çalışır. Müşteri adı, telefon ve adres yapay zekâya gönderilmez. Anahtar yoksa program yine tam çalışır.
