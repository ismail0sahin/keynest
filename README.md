# KeyNest — şifreli kişisel kasa

Giriş bilgileri, kodlar, notlar, kart bilgileri, listeler (alışveriş, yapılacaklar) ve bağlantı listeleri için şifreli kasa.
Kasa **her zaman cihazda** şifreli durur ve internetsiz çalışır. İsterseniz GitHub'daki private bir repo ile eşitlenir.

- Şifreleme: AES-256-GCM, anahtar: PBKDF2-SHA256 (600.000 iterasyon)
- Sunucu yok, dış kütüphane yok
- Mobil uyumlu, ana ekrana eklenebilir, açık/koyu tema
- Hızlı açılış: desen, PIN veya parmak izi / yüz tanıma
- Otomatik kilit, güçlü parola üretici

## Dosyalar
| Dosya | Görevi |
|---|---|
| `index.html` | Uygulamanın tamamı |
| `sw.js` | İnternetsiz açılış için önbellek (service worker) |
| `manifest.webmanifest`, `icon.svg` | Ana ekrana ekleme |

## Depolama modları
| Mod | Davranış |
|---|---|
| **Yalnızca bu cihaz** | Kasa cihazda durur, hiçbir şey dışarı gitmez |
| **Bu cihaz + GitHub** | Değişiklik önce cihaza kaydedilir, internet varsa GitHub'a gönderilir; yoksa sıraya alınır |

Geçişler **Ayarlar → Depolama / Dosya** bölümünden yapılır:
- **GitHub'a yükle:** Cihazdaki kasa repoya gönderilir, eşitleme açılır.
- **GitHub'dan al:** Repodaki kasa cihaza alınır, eşitleme açılır.
- **Eşitlemeyi kes:** Kasa cihazda kalır; istenirse GitHub'daki dosya da silinir.
- **Dosyaya aktar / dosyadan içe aktar:** `.enc` dosyası USB, e-posta vb. ile taşınır.

İki tarafta da kayıt varsa **Birleştir**, **Bu cihazdakini kullan** veya **Diğerini kullan** seçilir.
Farklı ana parolayla şifrelenmiş bir kasa alınırken onun parolası sorulur; sonuç bu cihazın parolasıyla şifrelenir.
Başka cihazda ana parola değiştirilirse bu cihaz bir sonraki eşitlemede yeni parolayı sorar.

## Yayına alma (GitHub Pages)

### 1. Repolar
| Repo | Görünürlük | İçerik |
|---|---|---|
| `keynest` | **Public** | `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg` |
| `keynest-vault` | **Private** | Boş (README ile); kasa dosyasını uygulama oluşturur |

### 2. Pages
`keynest` → **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
Adres: `https://<kullanıcı-adınız>.github.io/keynest/`

### 3. Token
[github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new)
- **Repository access:** *Only select repositories* → yalnızca `keynest-vault`
- **Permissions → Repository → Contents:** *Read and write*
- Süresi dolunca yeni token üretip **Eşitlemeyi kes → GitHub'a yükle/al** ile tekrar bağlanırsınız.

### 4. Telefona ekleme
- **Android (Chrome):** menü → *Ana ekrana ekle / Uygulamayı yükle*
- **iPhone (Safari):** Paylaş → *Ana Ekrana Ekle*

## Hızlı açılış (desen / PIN / parmak izi)
Ana parolayla girdikten sonra **Ayarlar → Hızlı açılış**'tan o cihaz için bir yöntem seçilir. Aynı anda tek yöntem etkindir; ana parola her zaman geçerlidir.

- Kasa anahtarı, desen/PIN'den (ya da biyometrik doğrulamadan) türeyen anahtar **ve** tarayıcıdan dışarı aktarılamayan bir cihaz anahtarıyla iki kat şifrelenir.
- 5 hatalı denemede hızlı açılış kapanır; 7 günde bir ana parola istenir.
- Ana parola değişirse hızlı açılış kapanır, yeniden kurulmalıdır.
- **Parmak izi / yüz tanıma** yalnızca HTTPS'te ve WebAuthn PRF destekleyen cihazlarda görünür: güncel Android Chrome, iOS 18+ Safari, Windows Hello.
- Desen ve PIN, ana paroladan **zayıftır**: cihazın tarayıcı verisine erişen biri bunları çevrimdışı deneyebilir.

## Klasörler
Yalnızca düzen içindir: kayıtları gruplar, güvenliğe etkisi yoktur.
- **Yeni klasör:** ana ekranda **+** → **Klasör**. Klasörler listenin üstünde durur.
- **Kaydı taşı:** kayıt detayında (listelerde ⋮ menüsünde) **Klasöre taşı** → klasör seç / **Yeni klasör** / **Klasörden çıkar**.
- Klasörün içindeyken **+** ile eklenen kayıt o klasöre girer. Telefonun geri tuşu klasörden çıkar.
- Klasör başlığındaki **⋮** ile yeniden adlandırılır ya da silinir; silinen klasördeki kayıtlar ana listeye döner.
- Arama ve tür filtreleri (Kod, Liste…) tüm klasörlerin içinde de çalışır.
- Tek seviyedir: klasör içinde klasör olmaz.

## Listeler (alışveriş / yapılacaklar)
- **Dokun:** işaretle; işaretlenen öğe *Tamamlananlar* bölümüne iner.
- **Sola kaydır:** sil (birkaç saniye *Geri al* görünür).
- **Basılı tut / sağ tık:** öğeyi düzenle.
- **⋮⋮ tutamacı:** sürükleyerek sırala.
- Çok satırlı metin yapıştırılırsa her satır ayrı öğe olur.
- **⋮ menüsü:** tümünü işaretsiz yap, metin olarak kopyala, kopyasını oluştur, yeniden adlandır, sil.
- Sık kullanılan listeyi ★ ile favorilere alınca en üstte durur.
- Listeler **öğe bazında** birleşir: iki cihazda aynı anda yapılan ekleme/işaretleme kaybolmaz.

## Bağlantı listesi
- Adres ve isteğe bağlı başlık girilir. "Başlık - https://…" biçiminde çok satırlı metin yapıştırılırsa her satır ayrı bağlantı olur.
- **Dokun:** adres kopyalanır · yanındaki düğmeler: kopyala, aç.
- Kaydırarak silme, basılı tutarak düzenleme, tutamaçla sıralama listelerdeki gibidir.

## Gizli alan
- Ekranda düğmesi yoktur: üstteki **KeyNest** yazısına **uzun basın** (bilgisayarda sağ tık).
- İlk seferde ikinci bir parola (gizli parola) belirlenir; ana paroladan farklı olmalıdır.
- Gizli alan açıkken kayıt detayında / liste menüsünde **Gizli alana taşı** görünür.
- Gizli kayıtlar ikinci parolayla ayrıca şifrelenir; diske ve GitHub'a hep şifreli yazılır.
- Tekrar gizlemek için üstteki göz düğmesi ya da yine uzun basış. Kasa kilitlenince ve sayfa yenilenince kendiliğinden gizlenir.
- **Desen:** gizli alan açıkken Ayarlar → Gizli alan → *Gizli alan için desen ayarla*. Kasa kilidi deseninden farklı olmalı; 5 hatalı denemede kapanır, 7 günde bir gizli parola istenir, gizli parola değişince silinir.
- **Gizli parola unutulursa gizli kayıtlar kurtarılamaz.** Değiştirmek için gizli alan açıkken Ayarlar → Gizli alan.
- Gizli listeler öğe bazında değil kayıt bazında birleşir (iki cihazda aynı anda değiştirilirse en yeni sürüm kalır).

## Güvenlik notları
- **Ana parola unutulursa kayıtlar kurtarılamaz.** En az 10 karakter; uzun bir cümle önerilir.
- **Yalnızca bu cihaz** modunda tarayıcı verisini silmek kasayı da siler. Düzenli olarak **Dosyaya aktar** ile yedek alın.
- GitHub hesabınızda **2FA açık** olmalı: uygulama kodu Pages'ten yüklendiği için hesabın güvenliği uygulamanın güvenliğidir.
- Token, ana parolanızla şifrelenerek yalnızca o cihazda saklanır.
- Silinen kayıtlar git geçmişindeki eski (şifreli) sürümlerde kalır.
- `keynest-vault` reposunu **asla public yapmayın**.
