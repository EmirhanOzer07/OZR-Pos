# Yedek ve Veri Kurtarma Rehberi
# Backup & Data Recovery Guide

---

## TR — Türkçe

### Neden Yedek Kritiktir?

OZR POS, tüm verilerinizi (ürünler, satışlar, personel) şifreli olarak **kendi bilgisayarınızda** saklar. Hiçbir veri buluta gönderilmez. Bu güvenliği artırır, ancak bilgisayar arızasında yedeğiniz yoksa verileri kurtarmak mümkün olmaz.

---

### Otomatik Yedekleme — Uygulama Ne Yapıyor?

Uygulama otomatik olarak şunları yapar:

| Zaman | İçerik |
|-------|--------|
| Her gün (gece 02:00) | Tam veritabanı yedeği — bilgisayar o saatte kapalı veya uykudaysa, açıldığında telafi edilir |
| Her gün (akşam 22:00) | Tüm ürünlerin Excel listesi — kaçırılırsa telafi edilir |
| Ürün ekleme, düzenleme, silme | İşlem yedeği — arka planda, yaklaşık 15 saniye sonra; art arda yapılan değişiklikler tek yedekte birleşir |
| CSV ile toplu yükleme | İşlem yedeği — arka planda, yaklaşık 15 saniye sonra |
| Veresiye satış ve ödemeleri | Anlık işlem yedeği |
| Yedekten geri dönmeden hemen önce | Mevcut verinin yedeği (listede "geri yukleme oncesi") |

Son 30 günlük yedek ve son 20 işlem yedeği saklanır.

> Normal satışlardan sonra ayrıca yedek alınmaz; satışlar bir sonraki yedeğe girer. Bilgisayarın diski tamamen bozulursa son yedekten sonraki satışlar geri getirilemeyebilir.

Yedekler şu konumda saklanır:
```
C:\Users\[KullanıcıAdınız]\AppData\Local\MarketPOS\yedek\
```

> `AppData` klasörü gizlidir. Görmek için: Dosya Gezgini → Görünüm → Gizli öğeleri göster.

---

### ⚠️ Önemli: Yedek Dosyaları Windows'ta Açılmaz — Bu Normaldir

`gunluk\` ve `islem\` klasörlerindeki `.zip` dosyalarına çift tıklarsanız Windows
**"Sıkıştırılmış klasör geçersiz"** der. Bu bir hata DEĞİLDİR:

- Yedekleriniz market verinizi (satışlar, ürünler, personel) içerdiği için **AES-256 ile şifrelenir**. Windows şifreli dosyayı açamaz — açabilseydi, dosyayı ele geçiren herkes de açabilirdi.
- Yedekler **yalnızca uygulama içinden** geri yüklenir: Yönetim Paneli → 💾 Yedek sekmesi. Uygulama şifreyi otomatik çözer.
- Yedeklerin sağlıklı olduğunu dosyayı açarak değil, **tarihine ve boyutuna** bakarak doğrulayın (güncel tarihli ve 0 KB'tan büyük olmalı).

> `yedek` klasörünün kökünde `veri_...zip` adında eski dosyalar görebilirsiniz — bunlar eski sürümlerden kalan şifresiz yedeklerdir, Windows açabilir ama uygulama artık bunları geri yüklemez. Güncel yedekleriniz `gunluk\` ve `islem\` klasörlerindekilerdir.

---

### Google Drive ile Otomatik Yedek (Önerilen)

**Neden Google Drive?** Bilgisayar tamamen bozulsa bile verileriniz bulutta güvende olur.

**Kurulum:**

1. [Google Drive for Desktop](https://www.google.com/drive/download/) indirin ve kurun
2. Google hesabınızla giriş yapın
3. Sağ alttaki Drive simgesine tıklayın → Ayarlar → **"Bilgisayardan yedekle"** seçin
4. `C:\Users\[KullanıcıAdınız]\AppData\Local\MarketPOS\yedek\` klasörünü ekleyin
5. **Bitti.** Yedekler artık her gün otomatik olarak Drive'a yüklenir.

> ⚠️ `yedek` klasörünün **tamamını** ekleyin: yedekleri açan anahtar (`dbkey.bak`) da bu klasördedir. Aynı sebeple bu klasörü kimseyle paylaşmayın ve Google hesabınızın şifresini kimseye vermeyin.

**Ne kadar yer kaplar?** Uygulama maksimum 500 MB ile sınırlar, eski yedekler otomatik temizlenir.

---

### Ayrıca Saklamanız Gerekenler

Google Drive yedeğine ek olarak şunları **kağıda veya telefonda** not edin:

- **Yönetici hesabının kullanıcı adı ve şifresi**
- **Yedeklerin durduğu Google hesabının adresi**

Bu bilgiler bilgisayar değiştirmeniz gerektiğinde hayat kurtarır. Davetiye kodunu saklamanız gerekmez: kod tek kullanımlıktır, lisansınız yedeklerinizle birlikte taşınır.

---

### Veri Kurtarma Senaryoları

---

#### Senaryo A: Uygulama bozuldu — Aynı bilgisayar ✅ Kolay

Bu en basit durumdur. Verileriniz program klasöründe değil, `AppData\Local\MarketPOS` klasöründe durur; program klasörünü silmek verilere dokunmaz.

1. Programı kapatın, eski `OZRPos` klasörünü silin
2. [Son sürümü](https://github.com/EmirhanOzer07/OZR-Pos/releases/latest) indirip ZIP'i aynı yere ayıklayın
3. `OZRPos.exe` ile açıp eski kullanıcı adı ve şifrenizle giriş yapın
4. Verileriniz yerli yerinde

Google Drive'a gerek yoktur.

---

#### Senaryo B: Disk formatlandı veya Windows yeniden kuruldu ⚠️ Orta

Bu senaryoda veritabanı sıfırdan başlar. Bu yüzden önceki yedeği **uygulamayı açmadan önce** geri yüklemek gerekir. Adımları sırayla ve eksiksiz takip edin.

**Bu adımları kendiniz yapamıyorsanız adımların sonundaki [iletişim bölümüne](#senaryo-b-iletisim) geçin — uzaktan bağlanıp sizin yerinize yapabiliriz.**

---

**Adım 1 — Gerekli klasörü oluşturun**

Şu klasörü oluşturun (yoksa):
```
C:\Users\[KullanıcıAdınız]\AppData\Local\MarketPOS\
```

---

**Adım 2 — Yapılandırma dosyalarını Drive'dan kopyalayın**

Google Drive'daki `yedek` klasörünün içindeki şu dosyaları `MarketPOS` klasörüne kopyalayın.
Dosya adlarına **dikkat edin** — nokta ile başlayanlar dahil:

| Drive'daki ad | MarketPOS klasöründe olacak ad |
|---------------|-------------------------------|
| `dbkey.bak` | `.dbkey` *(nokta ile başlıyor)* |
| `config.bak` | `config.properties` |
| `market-key.bak` | `market-key.dat` |

> ⚠️ **Kritik:** `.dbkey` dosyası olmadan yedekler açılamaz. Bu dosyanın Drive'da olduğundan emin olun.

---

**Adım 3 — Yedek ZIP dosyalarını kopyalayın**

Drive'da `yedek` klasörünün içindeki **`gunluk` ve `islem`** klasörlerine bakın. İkisindekiler de tam yedektir (ürünler, satışlar, veresiye, personel). Dosya adındaki tarih ve saate göre **en yeni olanı** seçin; en yeni yedek çoğu zaman `islem` klasöründedir.

> Adında `geri_yukleme_oncesi` geçen dosyayı seçmeyin; o, daha önceki bir geri yüklemeden hemen önceki veridir.

Şu klasörü oluşturun ve seçtiğiniz ZIP dosyasını buraya kopyalayın (`islem` klasöründen gelse bile):
```
C:\Users\[KullanıcıAdınız]\AppData\Local\MarketPOS\yedek\gunluk\
```
Dosyanın adını değiştirmeyin.

---

**Adım 4 — Geri yükleme tetikleyicisini oluşturun**

> Bu adım çok önemlidir ve uygulamayı açmadan önce tamamlanmalıdır.

1. **Not Defteri (Notepad)** uygulamasını açın (Başlat menüsünde arayın)
2. Geri yüklemek istediğiniz ZIP dosyasının **tam yolunu** yazın. Örnek:
   ```
   C:\Users\[KullanıcıAdınız]\AppData\Local\MarketPOS\yedek\gunluk\gunluk_2026-05-31_02-00-00.zip
   ```
   *(Köşeli parantezli kısmı kendi Windows kullanıcı adınızla, dosya adını Adım 3'te seçtiğiniz dosyanın adıyla değiştirin)*
3. **Dosya → Farklı Kaydet** menüsüne tıklayın
4. Şu ayarları yapın:
   - **Konum:** `C:\Users\[KullanıcıAdınız]\AppData\Local\MarketPOS\`
   - **Dosya adı:** `pending_restore.flag`
   - **Kayıt türü:** Tüm Dosyalar (\*.\*) — bu seçimi değiştirmeyi unutmayın
   - **Kodlama:** UTF-8 — kullanıcı adınızda Türkçe harf varsa başka kodlamayla dosya okunamaz
5. **Kaydet'e** tıklayın

> **Not:** Dosyanın uzantısı `.flag` olmalı, `.flag.txt` olmamalıdır. Klasör görünümünde dosya adını kontrol edin.

---

**Adım 5 — Uygulamayı çalıştırın**

Bilgisayarın **internete bağlı** olduğundan emin olun (ilk açılışta lisans doğrulanır), sonra uygulamayı açın. Uygulama `pending_restore.flag` dosyasını açılış sırasında otomatik algılar ve yedeği geri yükler. Bu süreçte herhangi bir şey yapmanıza gerek yoktur; açılış birkaç dakika sürebilir, programı kapatmayın. Sonuç ekranda bir mesajla gösterilir.

---

**Adım 6 — Giriş yapın**

Eski yönetici hesabınızla giriş yapın. Yedeğin alındığı ana kadarki tüm verileriniz (ürünler, satışlar, veresiye, personel) geri yüklenmiş olacaktır. Yazıcı ayarı ve hızlı ürün tuşları yedekte yer almaz; bunları yeniden ayarlayın.

---

<a name="senaryo-b-iletisim"></a>

> 📞 **Bu adımları kendiniz yapamıyorsanız — iletişime geçin:**
>
> **emirhann0077@gmail.com** adresine yazın veya arayın.
> Uzaktan bağlantı (TeamViewer / AnyDesk) ile tüm adımlar sizin yerinize gerçekleştirilebilir.

---

#### Senaryo C: Yeni bilgisayar aldınız ⚠️ Orta

Lisansınız verilerinizle birlikte taşınır; **yeni kod almanız gerekmez.** Yeni bilgisayara programı kurun ama taşıma bitmeden **açmayın**.

**Eski bilgisayar çalışıyorsa (hiçbir veri kaybolmaz):**

1. Eski bilgisayarda programı kapatın
2. `C:\Users\[KullanıcıAdınız]\AppData\Local\MarketPOS` klasörünün **tamamını** USB belleğe kopyalayın
3. Yeni bilgisayarda bu klasörü `C:\Users\[KullanıcıAdınız]\AppData\Local\` içine koyun
4. İnternete bağlı olarak programı açın, eski kullanıcı adı ve şifrenizle giriş yapın
5. Ürünlerinizi, satışlarınızı ve veresiye defterinizi kontrol edin
6. Bundan sonra **yalnızca yeni bilgisayarda** satış yapın; iki bilgisayardaki kayıtlar sonradan birleştirilemez. Eski bilgisayardaki klasörü en az bir ay saklayın

**Eski bilgisayar açılmıyorsa:** Diski sağlamsa `MarketPOS` klasörü diskten kurtarılabilir; tamirciye format attırmadan önce bize yazın. Disk de bozulduysa **Senaryo B'deki adımları** aynen izleyin.

**Bilgisayar çalındıysa:** Önce bizimle iletişime geçin; eski lisansı kapatıp size yeni kod verelim.

> 📞 Taşımayı kendiniz yapmak istemezseniz **emirhann0077@gmail.com** adresine veya WhatsApp'tan yazın, uzaktan bağlanıp birlikte yapalım. Lisans aktarımı **ücretsizdir.**

---

#### Senaryo D: Yanlışlıkla ürünler silindi veya veri bozuldu ✅ Kolay

Uygulama çalışıyor ve giriş yapabiliyorsunuz.

1. **Yönetim Paneli → 💾 Yedek sekmesi**
2. Listeden geri dönmek istediğiniz tarihe ait yedeği seçin
3. **↩ Geri Yükle** butonuna tıklayın
4. Çift onay ekranını geçin — uygulama kendini kapatır
5. **Uygulamayı yeniden açın** — açılışta yedek otomatik yüklenir ve sonucu ekranda bir mesajla gösterilir

> **Dikkat:** Geri yükleme, programı yedeğin alındığı ana döndürür. O andan sonra yapılan satışlar, veresiye kayıtları ve ürün değişiklikleri de geri alınır.

> Geri yüklemeden hemen önce mevcut verinizin yedeği otomatik alınır ve listede **"geri yukleme oncesi"** adıyla görünür. Yanlış tarihi seçtiyseniz bu yedeği geri yükleyerek eski halinize dönebilirsiniz.

> Yedekler listesi boşsa `yedek\gunluk\` klasörünü kontrol edin; ZIP dosyaları orada olmalı.

---

### Yedek Sağlık Kontrolü

Ayda bir şu kontrolleri yapın:

- [ ] Google Drive'da `yedek` klasörü güncel mi? (Son 7 günde en az 1 ZIP görünmeli)
- [ ] `yedek\gunluk\` klasöründe güncel tarihli, 0 KB'tan büyük ZIP dosyaları var mı?
- [ ] `yedek\dbkey.bak` dosyası mevcut mu?
- [ ] Yönetici hesabı şifrenizi hatırlıyor musunuz?

> ZIP dosyalarını çift tıklayıp açmayı **denemeyin** — şifreli oldukları için Windows "geçersiz" der, bu normaldir (yukarıdaki bölüme bakın).

---

## EN — English

### Why Backups Matter

OZR POS stores all your data (products, sales, staff) encrypted **on your own computer**. Nothing is sent to the cloud. This is more secure, but if your computer fails without a backup, data recovery is not possible.

---

### Automatic Backups — What the App Does

| When | What |
|------|------|
| Daily (02:00) | Full database backup — if the computer is off or asleep at that time, it is taken when it wakes up |
| Daily (22:00) | Full product list as Excel — caught up if missed |
| Product added, edited, deleted | Per-operation backup — in the background, after about 15 seconds; consecutive changes are combined into one backup |
| Bulk CSV import | Per-operation backup — in the background, after about 15 seconds |
| Credit (veresiye) sales and payments | Immediate per-operation backup |
| Right before a restore | Backup of the current data (shown as "geri yukleme oncesi") |

The last 30 daily backups and the last 20 per-operation backups are kept.

> Regular sales do not trigger a backup of their own; they are included in the next backup. If the disk fails completely, sales made after the last backup may not be recoverable.

Backups are stored at:
```
C:\Users\[YourUsername]\AppData\Local\MarketPOS\yedek\
```

> `AppData` is a hidden folder. To view it: File Explorer → View → Show hidden items.

---

### ⚠️ Important: Backup Files Won't Open in Windows — This Is Normal

If you double-click the `.zip` files in `gunluk\` or `islem\`, Windows says **"The compressed folder is invalid"**. This is NOT an error:

- Backups contain your business data, so they are **encrypted with AES-256**. Windows cannot open an encrypted file — if it could, so could anyone who copied it.
- Backups can only be restored **from inside the app**: Management Panel → 💾 Backup (Yedek) tab. The app decrypts them automatically.
- To verify a backup is healthy, check its **date and size** (recent date, larger than 0 KB) — do not try to open it.

> You may see older `veri_...zip` files in the root of the `yedek` folder — these are unencrypted backups from older versions; Windows can open them but the app no longer restores them. Your current backups are the ones in `gunluk\` and `islem\`.

---

### Google Drive Auto-Sync (Recommended)

1. Download and install [Google Drive for Desktop](https://www.google.com/drive/download/)
2. Sign in with your Google account
3. Click the Drive icon in the system tray → Settings → **"Back up from computer"**
4. Add: `C:\Users\[YourUsername]\AppData\Local\MarketPOS\yedek\`
5. Done — backups sync to Drive automatically.

> ⚠️ Add the **whole** `yedek` folder: the key that opens the backups (`dbkey.bak`) is in it too. For the same reason, do not share this folder with anyone and keep your Google password private.

**Storage:** The app caps backups at 500 MB and auto-cleans old files.

---

### Recovery Scenarios

#### Scenario A: App broke, same computer ✅ Easy

Your data lives in `AppData\Local\MarketPOS`, not in the program folder. Close the app, delete the old `OZRPos` folder, extract the [latest release](https://github.com/EmirhanOzer07/OZR-Pos/releases/latest) ZIP in its place and log in with your old credentials. Data is preserved. No Drive needed.

---

#### Scenario B: Disk wiped or Windows reinstalled ⚠️ Intermediate

The database starts empty after a wipe, so you must restore the backup **before launching the app**. Follow these steps in order.

**Step 1 — Create the folder**

Create this folder if it doesn't exist:
```
C:\Users\[YourUsername]\AppData\Local\MarketPOS\
```

**Step 2 — Copy configuration files from Drive**

Copy these files from your Google Drive `yedek` folder into `MarketPOS`. Pay attention to the exact names:

| Drive file | Name in MarketPOS folder |
|------------|--------------------------|
| `dbkey.bak` | `.dbkey` *(starts with a dot)* |
| `config.bak` | `config.properties` |
| `market-key.bak` | `market-key.dat` |

> ⚠️ Without `.dbkey`, backup files cannot be decrypted and data cannot be recovered.

**Step 3 — Copy backup ZIP files**

Look in both the **`gunluk` and `islem`** folders inside `yedek` on Drive. Both contain full backups (products, sales, credit accounts, staff). Pick the **newest one** by the date and time in the file name; it is often in `islem`.

> Do not pick a file with `geri_yukleme_oncesi` in its name; it holds the data from just before an earlier restore.

Create this folder and copy the chosen ZIP into it (even if it came from `islem`):
```
C:\Users\[YourUsername]\AppData\Local\MarketPOS\yedek\gunluk\
```

**Step 4 — Create the restore trigger file**

> Do this **before** launching the app.

1. Open **Notepad**
2. Type the full path to the ZIP you chose in Step 3. Example:
   ```
   C:\Users\[YourUsername]\AppData\Local\MarketPOS\yedek\gunluk\gunluk_2026-05-31_02-00-00.zip
   ```
3. Go to **File → Save As**:
   - **Location:** `C:\Users\[YourUsername]\AppData\Local\MarketPOS\`
   - **File name:** `pending_restore.flag`
   - **Save as type:** All Files (\*.\*)
   - **Encoding:** UTF-8 — with another encoding the file cannot be read if your username has non-English letters
4. Click **Save**

> Check that the file is named `pending_restore.flag` and not `pending_restore.flag.txt`.

**Step 5 — Launch the app**

Make sure the computer is **connected to the internet** (the license is verified on first launch), then open the app. It will detect the flag file during startup and **automatically restore your database**. Startup can take a few minutes; do not close the app. The result is shown in a message.

**Step 6 — Log in**

Log in with your administrator account credentials. All your data up to the moment of the backup (products, sales, credit accounts, staff) will be restored. Printer settings and quick-product buttons are not part of the backup; set them up again.

---

> 📞 **If you cannot complete these steps — contact us:**
>
> Email **emirhann0077@gmail.com** — we can connect remotely and complete the restore for you.

---

#### Scenario C: New computer ⚠️ Intermediate

Your license moves together with your data; **you do not need a new code.** Install the app on the new computer, but do **not** open it until the move is finished.

**If the old computer still works (no data is lost):**

1. Close the app on the old computer
2. Copy the **whole** `C:\Users\[YourUsername]\AppData\Local\MarketPOS` folder to a USB drive
3. On the new computer, put this folder into `C:\Users\[YourUsername]\AppData\Local\`
4. With an internet connection, open the app and log in with your old username and password
5. Check your products, sales and credit accounts
6. From now on, sell **only on the new computer**; records from two computers cannot be merged later. Keep the folder on the old computer for at least a month

**If the old computer does not start:** If its disk is intact, the `MarketPOS` folder can be recovered from it; contact us before letting anyone format it. If the disk has failed too, follow **Scenario B** exactly as written.

**If the computer was stolen:** Contact us first; we will close the old license and give you a new code.

> 📞 If you would rather not do the move yourself, email **emirhann0077@gmail.com** or message us on WhatsApp and we will do it together remotely. License transfer is **free of charge.**

---

#### Scenario D: Accidentally deleted data ✅ Easy

The app is running and you can log in.

1. **Management Panel → 💾 Backup (Yedek) tab**
2. Select the backup from the date you want to restore
3. Click **↩ Geri Yükle (Restore)**
4. Confirm twice — the app closes itself
5. **Reopen the app** — the backup is applied during startup and the result is shown in a message

> **Note:** A restore takes the app back to the moment the backup was made. Sales, credit records and product changes made after that moment are undone as well.

> Right before restoring, the app automatically backs up your current data (listed as **"geri yukleme oncesi"**). If you picked the wrong date, restore that backup to get back to where you were.

---

### Monthly Health Check

- [ ] Is the Drive `yedek` folder up to date? (At least 1 ZIP from the last 7 days)
- [ ] Are recent ZIP files (larger than 0 KB) present in `yedek\gunluk\`?
- [ ] Does `yedek\dbkey.bak` exist?
- [ ] Do you remember your administrator account password?

> Do **not** try to open the ZIP files by double-clicking — they are encrypted, so Windows reports them as "invalid". This is normal (see the section above).

---

*Son güncelleme / Last updated: 2026-12-20*
