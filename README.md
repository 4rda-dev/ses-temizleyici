# SoundLess

*(Eski adı: Ses Temizleyici)*

Windows ve Linux için mikrofon gürültü temizleyici. Mikrofonundaki arka plan gürültüsünü, yankıyı ve ani sesleri (alkış, klavye, ıslık) gerçek zamanlı siler; temiz sesi sanal bir mikrofon üzerinden Discord, Zoom, OBS gibi programlara gönderir (Windows'ta **VB-CABLE**, Linux'ta uygulamanın kendi oluşturduğu sanal mikrofon).

## Özellikler

- **Gürültü temizleme:** üç model — Hafif (Speex), Orta (RNNoise), Güçlü (GTCRN)
- **Yankı engelleme:** bilgisayardan çalan sesin mikrofona sızan kopyasını siler
- **Ani ses ve uğultu kesme:** alkış, klavye tıkırtısı, ıslık, klima/fan uğultusu
- **Sadece benim sesim:** ayarlanabilir ses kapısı
- **Ses değiştirici:** 32 efekt — perde ve tınısı ayrı ayarlanan sesler, autotune (yumuşak ve sert), akor, 8-bit, robot, canavar, telsiz, yayıncı, bozuk bağlantı, stadyum, odalar… Hepsi normal sesinle aynı yükseklikte.
- **Ses paneli:** ses dosyalarını sanal mikrofondan çal (kırpma, ses seviyesi, hız, kategori)
- **Dosya temizleme:** kayıtlı bir ses/video dosyasını temizleyip WAV olarak kaydet
- **Görünüm:** 6 tema (Stüdyo, Hacker, Terminal, Neon, Gündüz, Sade); her temada istediğin renk; 3 dizilim (Stüdyo, Yan panel, Kompakt)
- **Ekran yayınına karışmaz:** Discord'da ekran paylaşırken izleyenler sesini iki kez duymaz (Windows)
- **Zorunlu güncelleme:** yeni sürüm çıkınca eski sürüm kullanılamaz. Uygulama açılışta ve çalışırken denetler; Windows'ta yeni sürümü kendisi indirip kurar (çalışırken 10 dakika önceden haber verir), Linux'ta `.deb` dosyasını indirir
- Sistem tepsisinde çalışma ve bilgisayar açılınca başlatma
- Hafif: tepsideyken bir çekirdeğin ~%2'si, pencere açıkken ~%5–7'si

## İndirme

Kurulum dosyaları [Releases](https://github.com/4rda-dev/ses-temizleyici/releases/latest) sayfasında (her sürümde en altta GitHub'ın kendiliğinden eklediği "Source code" dosyaları yalnızca bu README'yi ve lisansı içerir):

- **Windows:** `SoundLess-Kurulum-<sürüm>.exe` — indir ve çalıştır. Dosya imzasız olduğu için Windows "bilinmeyen yayımcı" uyarısı verebilir: **Ek bilgi → Yine de çalıştır**.
- **Linux (Debian, Ubuntu, Kali):** `ses-temizleyici_<sürüm>_amd64.deb` — `sudo apt install ./ses-temizleyici_<sürüm>_amd64.deb`

## Gereksinimler

### Windows

- Windows 10 / 11 (64 bit)
- [VB-CABLE](https://vb-audio.com/Cable/) sanal ses kablosu — **ayrıca kurulmalı.** Uygulama kabloyu bulamazsa açılışta nasıl kurulacağını anlatır. Temiz ses yalnızca VB-CABLE'a gönderilir.

### VB-CABLE kurulumu

1. [vb-audio.com/Cable](https://vb-audio.com/Cable/) sayfasından `VBCABLE_Driver_Pack` zip dosyasını indir ve bir klasöre çıkar.
2. `VBCABLE_Setup_x64.exe` dosyasına sağ tıkla → **Yönetici olarak çalıştır** → **Install Driver**.
3. Bilgisayarı yeniden başlat.
4. Discord / Zoom / OBS'te giriş cihazı (mikrofon) olarak **CABLE Output**'u seç.

VB-CABLE, VB-Audio'nun (Vincent Burel) ürünüdür ve donationware'dir. Bu depo VB-CABLE'ı içermez.

### Linux

- 64 bit Debian, Ubuntu, Kali veya benzeri
- PipeWire (`pipewire-pulse`) ya da PulseAudio, ve `pactl` komutu (`pulseaudio-utils` paketi)

Ayrıca bir şey kurmak gerekmez, sürücü ya da lisans gerekmez: sanal aygıtları sistemin kendi ses sunucusu yapar. Uygulama şu üç aygıtı kullanır:

- **Ses-Temizleyici-Mikrofon** — Discord / Zoom / OBS'te giriş cihazı olarak bunu seç
- **Ses-Temizleyici** — temiz sesin gittiği çıkış (uygulama kendisi seçer)
- **Ses-Temizleyici-Yanki** — hoparlörden çalan ses, yankı engelleme için

`.deb` paketiyle kurulduğunda, PipeWire kullanan sistemlerde (Kali, Ubuntu 22.10+, Debian 12+) ilk ikisi **kalıcıdır**: bir sonraki oturum açışından itibaren uygulama kapalıyken de mikrofon listesinde durur, Discord seçimini unutmaz. Paket kaldırılınca onlar da gider. PulseAudio kullanan eski sistemlerde aygıtlar uygulama açıkken `pactl` ile oluşturulur, kapanınca kaldırılır.

## Teşekkürler

- [@sapphi-red/web-noise-suppressor](https://github.com/sapphi-red/web-noise-suppressor) (MIT) — Speex, RNNoise ve GTCRN modelleri
- [Electron](https://www.electronjs.org/)
- [Barlow](https://github.com/jpt/barlow) ve [Open Sans](https://github.com/googlefonts/opensans) yazı tipleri (SIL Open Font License 1.1) — Linux'ta Bahnschrift ve Segoe UI yerine
- [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) yazı tipi (SIL Open Font License 1.1) — Terminal teması

## Lisans

© 2026 **@4rda.dev** · Tüm hakları saklıdır.

Bu depo yalnızca kurulum dosyalarını yayınlar; kaynak kod açık değildir. Resmî kurulum dosyalarını indirip kişisel olarak kullanabilirsin. Kopyalamak, değiştirmek, dağıtmak ya da başka bir projede kullanmak yazılı izin gerektirir. Ayrıntılar [LICENSE](LICENSE) dosyasında.
