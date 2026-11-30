Control Center 4.0, uyumlu Clevo tabanlı laptoplar için OEM Control Center gerektirmeyen bağımsız bir kontrol merkezidir. Donanım erişimi, OEM arayüzü veya ikinci Control Center geri getirmeden gömülü/headless FnKey.exe + AcpiBridge1 ve InsydeDCHU.dll üzerinden yapılır.

UAC’sız otomatik başlatma için Task Scheduler kullanır; reboot sonrası uygulama sistem tepsisinde başlar ve tepsi ikonundan öne getirilebilir.

Temel donanım kontrolü
Güç modları: Sessiz / Dengeli / Performans
CPU, GPU, fan, bellek, pil, klavye ve güç durumu için gerçek donanım geri okuma
Soğutma kontrolü: otomatik, maksimum ve özel fan eğrileri
Fan hızı ve EC fan tablosu görünümü
Parlaklık kontrolü
Ekran yenileme hızı ve ekran modu yönetimi
Klavye arka ışık seviyesi
RGB renk kontrolü
Klavye efektleri: cycle, breathe, uyku zamanlayıcı, hassas seviye
Tercihler: Fn kilidi, Win kilidi, tuş değişimi, touchpad, kamera, uçak modu
Pil ve şarj bilgisi
Overclock / VBIOS / firmware ile ilgili sayfalar
Gaming mode ve oyun başlatıcı entegrasyonu
Donanım izleme ve PresentMon tabanlı metrikler
OSD / uygulama içi bildirimler
Gerçek uygulama içi Fluent OSD flyout
Konum, stil, saydamlık, ölçek, süre, animasyon, easing, köşe yarıçapı, gölge ve üst highlight ayarları
OSD olayları: lock keys, güç modu, pil, fan, klavye, parlaklık, touchpad, uçak modu, mute, ses, track, playback, medya detayları, ekran yenileme hızı, ekran görüntüsü, mikrofon ve çıkış cihazı
Tümünü göster / tümünü gizle olay anahtarları
Ayrı OSD Menüsü sayfası
Önizleme, sürükle-yerleştir ve konumu sıfırlama
Uygulama davranışları
Sistem tepsisinde çalışma
Tray’e gizleme / kapatınca tray’e alma
Tray menüsü: aç, ayarlar, OSD menüsü, OSD ayarları, güç modları, uçak modu, fan max, OSD aç/kapat, ekran görüntüsü, Steam profili, çıkış
Global kısayollar
Ayarların kalıcı saklanması
Türkçe / İngilizce dil desteği
Özel uygulama ikonu, kimlik ve Liquid Glass / Fluent arayüz
Gerçek medya oturumu detayları
Göster/gizle/navigasyon/durum okuma için IPC komutları
Yeni bakım ve kurtarma özellikleri
Sistem Bakımı sekmesi: DISM, SFC, Windows Update tarama, winget güncelleme, winget kaynak yenileme, chkdsk, Windows Update önbelleği sıfırlama, DNS temizleme, ağ sıfırlama, bileşen temizliği, geçici dosya temizliği, Windows Defender imza güncelleme
Komut çıktısının yakalanması ve Başarılı / Hata / Yeniden başlatma gerekiyor durumu
Program Kurulumu sekmesi: resmi kaynaklardan winget veya doğrudan üretici installer ile yaygın uygulamaları kur/güncelle
Kendi ikonlarıyla Chrome web uygulamaları: Instagram, Netflix, YouTube, YouTube Music, Apple TV+, Gmail
Chrome web uygulamaları normal Chrome profili kullanır; mevcut oturum/giriş bilgileri görünür
Başlatma / UAC yönetimi
InsydeDCHU donanım erişimi için requireAdministrator korunur
Elevated başlatma için HKCU Run kullanılmaz
İki scheduled task oluşturulur:
ControlCenter4Startup: oturum açmada highest yetkiyle tepside gizli başlatır
ControlCenter4Open: mevcut pencereyi öne getirir veya görünür başlatır
Masaüstü ve Başlat menüsü kısayolları UAC penceresi olmadan elevated görevi tetikler
“Dosya konumunu aç” hedefi C:\Program Files\ControlCenter4 klasörüdür
Notlar
Sahte başarı yok: değerler ve aksiyonlar gerçek Windows, WMI, registry, donanım ve API kaynaklarından gelir.
IPC write komutları yazma sonrası geri okuma yapar.
U+FFFD mojibake düzeltildi.
L.cs içinde case-sensitive duplicate key yok.
Final paketler Setup, Portable ve Project ZIP olarak sunulur.
kbdclass.sys
Control Center 4.0, OEM Control Center’ın çakışan klavye/fonksiyon tuşu sürücü yığınına dayanmaz. Donanım kontrolünü InsydeDCHU.dll + AcpiBridge1 + headless FnKey.exe ile yapar; bu sayede kbdclass.sys kaynaklı klavye/fonksiyon tuşu çakışmalarına OEM Control Center kurmadan çözüm sunar.
