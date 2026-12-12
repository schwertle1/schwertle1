# 🧩 Telegram Botlarım

Geliştirdiğim Telegram botları ve tanıtım kartları. Kaynak kodlar özel (private);
talep üzerine paylaşılabilir.

---

## 🤖 Zera — Sınav Asistan Botu

YKS, KPSS, MSÜ, DGS, ALES ve MEB-AGS'ye kalan süreyi saniye saniye takip eden
Telegram botu ve Telegram Mini App.

- ⏱️ Sınav geri sayımı, kronometre ve Ders Turu (pomodoro)
- 📝 Soru takibi, net kaydı ve puan hesaplama
- 🏆 Liderlik tablosu ve günlük motivasyon bildirimleri
- 📱 Telegram Mini App arayüzü

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Telegram](https://img.shields.io/badge/Telegram_Bot-26A5E4?logo=telegram&logoColor=white)

**Durum:** Aktif geliştirme
**Bot / Demo:** [@ykssurebot](https://t.me/ykssurebot) · [zerasayac.duckdns.org](https://zerasayac.duckdns.org) · Telegram Mini App
**Kaynak kodu:** Özel (private) · Talep üzerine paylaşılabilir

---

## 🐺 Asena — Telegram Etiketleme Botu

Gruplarda toplu etiketleme, moderasyon ve eğlence komutlarını tek botta toplayan
Telegram botu. 48+ komut, renkli butonlar ve katmanlı yetki sistemi.

- 🏷️ Toplu etiketleme, akıllı filtreler ve kayıt sistemi
- 🛡️ Küfür/bağlantı koruması, uyarı · susturma · ban akışı
- 🔮 Günlük/haftalık/aylık burç, hava durumu, TDK sözlük, çeviri
- 🎲 Eğlence komutları ve günlük mesaj havuzları

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot-26A5E4?logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

**Durum:** Canlı
**Bot / Demo:** [@tagasenabot](https://t.me/tagasenabot)
**Kaynak kodu:** Özel (private) · Talep üzerine paylaşılabilir

---

## 🐥 Milena UNO — Tam Kurallı UNO Botu

Telegram gruplarında tam kurallı UNO oynatan bot. Lobi, el açma, blöf çağırma ve
ceza mekanikleri; takım modu, 1vs1 turnuva, istatistikler, rozetler, tanıtım/duyuru
sistemi, Mini App arayüzü ve bakım modu. Komutların tamamı **5 dilde**: 🇹🇷 Türkçe,
🇬🇧 English, 🇷🇺 Русский, 🇦🇿 Azərbaycan dili, 🇮🇷 فارسی — Telegram diline göre otomatik algılanır.

**Oyun**
- 🎮 **4 mod:** Klasik (süresiz), Hızlı (süreli, ceza kartı) ve Metin (sticker yerine metin kart) + 3/7/9 puanlık **1vs1** turnuva
- 🔵🔴 **Takım modu (2v2–5v5):** takımını lobide kendin seç; takımın tamamı elini bitirince kazan
- ✋ **Tam UNO kuralları:** el açma, **blöf çağırma** (+2/+4 sorgusu), pas, sıra atlama, yön değiştirme, renk seçimi
- ⏳ **+30 sn** tek seferlik süre uzatma ve anti-cheat kontrolleri
- 💾 Açık oyunlar yeniden başlatmada kaldığı yerden devam eder

**İstatistik ve topluluk**
- 📊 `/profil` — oyun, galibiyet, kazanma oranı, kart sayısı, galibiyet serisi, 11 rozet
- 🗓️ `/top [hafta|ay]` — haftalık/aylık grup liderlik tablosu
- 💬 Profilde o gruba özel istatistikler
- 📢 Tanıtım/duyuru sistemi ve yeni oyun bildirimleri
- ⚙️ Grup ayarları: varsayılan mod, tur süresi, otomatik başlatma, 1vs1 hedefi

**Yönetim**
- 🌐 5 dil + her komutun dile özel eş anlamlıları (`/yeni`, `/katil`, `/pas` …)
- 🖼️ **Mini App:** lobi durumu ve kart önizlemesi Telegram içinde
- 🛠️ **Bakım modu:** `/bakim` ile tek komutta tüm komutlar kapanır; kullanıcıya tatlı bir not ve tahmini bitiş saati gösterilir, süre dolunca kendiliğinden kalkar
- 🔐 Katmanlı yetki: sahip · global admin · grup yöneticisi

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot-26A5E4?logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-%2B%20Pony%20ORM-003B57?logo=sqlite&logoColor=white)
![Babel](https://img.shields.io/badge/Babel-i18n-FA7343)

**Durum:** Canlı
**Bot / Demo:** [@unomilenabot](https://t.me/unomilenabot)
**Kaynak kodu:** Özel (private) · Talep üzerine paylaşılabilir

---

## 🤫 Fısıltı — Anonim Fısıltı Botu

Gruplarda yalnızca hedefin açabileceği anonim fısıltılar gönderen Telegram botu.
Gönderen kimliği gizlenir; mesaj inline modda seçilir ve gruba kart olarak düşer.

- 🔒 **Anonim inline gönderim:** `@kullanici`, Telegram ID, `herkes` veya kayıtlı isimle hedefleme
- 🏷️ **Son çare isim hedefi:** kayıtlı olmayan isimde kart oluşur, yalnızca adı eşleşen açabilir
- 🖼️ **Medya fısıltılama:** foto, video, dosya, ses, animasyon ve sticker
- ⏳ **Süreli mesajlar** (`30s`, `5m`, `1h`) + 24 saatlik otomatik veri temizliği
- 💬 **Tek dokunuşla yanıt** ve aynı kişilere tekrar gönder; renkli butonlar
- 🛡️ **Engelleme, spam koruması** ve log kanalına denetim kartları
- 🗂️ **Kalıcı kayıtlar:** kullanıcı ve engel listesi korunur, fısıltı içeriği 24 saatte silinir

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot-26A5E4?logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

**Durum:** Canlı
**Bot / Demo:** [@Whsembot](https://t.me/Whsembot)
**Kaynak kodu:** Özel (private) · Talep üzerine paylaşılabilir
