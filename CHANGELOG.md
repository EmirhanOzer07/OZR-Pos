# Sürüm Geçmişi / Changelog

---

## v2.3.14 — 2026-12-22

### TR — Değişiklikler

**CSV ile Ürün Yükleme: Hiçbir Satır Sessizce Kaybolmaz**
- Dosyadaki her dolu satır ya yüklenir ya da sebebiyle birlikte listelenir. Yükleme sonucunda; eklenen, sistemde zaten aynısı olan, dosyada tekrar eden, size sorulan ve hatalı satır sayıları ayrı ayrı gösterilir.
- Yüklenmeyen ya da kontrol etmeniz gereken satır varsa Masaüstüne **"OZR Yükleme Raporu"** adlı bir Excel dosyası kaydedilir. Raporda her satırın Excel'deki satır numarası, sebebi ve ne yapmanız gerektiği yazar. Sonuç penceresindeki "📄 Raporu Aç" düğmesiyle hemen açabilirsiniz. Sorulara verdiğiniz cevaplar da rapora işlenir.
- Şu satırlar artık yüklenmez ve raporda gösterilir: fiyatı 0 olanlar, fiyatı 1.000.000 TL ve üzeri olanlar (fiyat sütununda barkod olabilir), barkod yerine "YOK", "YENİ ÜRÜN" gibi yazı bulunanlar, binlik mi ondalık mı olduğu anlaşılamayan fiyatlar ve Excel'in bozduğu barkodlar (örneğin `8,69E+12`).
- Excel'in bozduğu barkodları düzeltmeye çalışmayın: asıl Excel dosyanızı OZR POS destek hattına gönderin, size yüklemeye hazır dosya gönderilir.
- Yüklenen ama kontrol etmeniz önerilen satırlar raporun "Dikkat" sayfasında listelenir: kuruşa yuvarlanan fiyatlar, baştaki 0'ı Excel'de silinmiş olabilecek barkodlar, adında "?" görünen ürünler.
- Türkçe karakterli dosyalar, noktalı virgül/virgül/sekme ile ayrılmış dosyalar, üstünde market adı veya tarih satırı bulunan dosyalar ve hücre içinde alt satıra geçilmiş ürün adları doğru okunur.
- Yalnız adı .csv yapılmış bir Excel dosyası seçilirse anlamsız hatalar yerine dosyayı CSV olarak nasıl kaydedeceğiniz söylenir.
- Aynı barkod için sistemde zaten olan seçeneği seçtiğinizde kayıt değiştirilmez.

**Kasa**
- Satış sürerken bir ürünün fiyatı değiştirilirse sepetteki satır da yeni fiyata güncellenir ve bildirim gösterilir.
- Tartılı ürünlerde ekran, para üstü, fiş ve rapor aynı kuruşu gösterir.
- Fiyat, adet veya verilen para kutusuna yanlışlıkla barkod okutulursa kabul edilmez.
- Adet virgülle de yazılabilir: `1,5*` yazıp barkodu okutun.
- Yüzde indirim uygulanmış sepetin ürünleri tek tek silinirse indirim sonraki müşteriye taşınmaz.
- `7,5` gibi küsuratlı yüzde indirim, pencere yeniden açıldığında doğru görünür.

**Lisans ve Güncelleme**
- Demo süresi bittiğinde davetiye kodunuzu kilit ekranındaki "🔑 Lisans kodum var" düğmesiyle girebilirsiniz; verileriniz aynen kalır.
- Program kilit ekranındayken de yeni sürüm varsa güncelleme teklif edilir.

**Dosya Koruması**
- Programın ayar veya lisans dosyası hasar görürse yedekteki sağlam kopyası kendiliğinden geri konur.

**Genel**
- Yükleme sonucu penceresi Esc tuşuyla veya pencereyi kapatarak da kapanır.
- Kararlılık iyileştirmeleri.

### EN — Changes

**Product Import via CSV: No Row Is Silently Lost**
- Every non-empty row in the file is either imported or listed with its reason. The result shows separately how many rows were added, already existed unchanged, were repeated in the file, were asked to you, and had errors.
- If any row was not imported or needs checking, an Excel file named **"OZR Yükleme Raporu"** (import report) is saved to the Desktop. It lists each row's Excel row number, the reason and what to do. You can open it right away with the "📄 Raporu Aç" (Open Report) button in the result window. Your answers to the questions are also written into the report.
- These rows are no longer imported and are shown in the report: price 0, price of 1,000,000 TL or more (the price column may contain a barcode), text such as "YOK" or "YENİ ÜRÜN" instead of a barcode, prices where it is unclear whether the separator is for thousands or decimals, and barcodes corrupted by Excel (for example `8,69E+12`).
- Do not try to fix barcodes corrupted by Excel yourself: send your original Excel file to OZR POS support and you will receive a file ready to import.
- Rows that were imported but should be checked are listed on the report's "Dikkat" (Attention) sheet: prices rounded to the kuruş, barcodes whose leading 0 may have been removed by Excel, and product names showing "?".
- Files with Turkish characters, files separated by semicolon/comma/tab, files with a store name or date line above the header, and product names with a line break inside the cell are read correctly.
- If you select an Excel file that was only renamed to .csv, you are told how to save it as CSV instead of getting meaningless errors.
- When you choose the option that is already in the system for a barcode, the record is left unchanged.

**Checkout**
- If a product's price is changed while a sale is in progress, the line in the cart is updated to the new price and a notification is shown.
- For weighed products, the screen, change due, receipt and reports all show the same amount.
- A barcode scanned by mistake into the price, quantity or cash received box is not accepted.
- Quantities can also be typed with a comma: type `1,5*` and scan the barcode.
- If the products of a cart with a percentage discount are removed one by one, the discount is not carried over to the next customer.
- Fractional percentage discounts such as `7,5` are shown correctly when the window is reopened.

**License and Updates**
- When the demo period ends, you can enter your invitation code with the "🔑 Lisans kodum var" (I have a license code) button on the lock screen; your data stays as it is.
- Updates are also offered while the app is on the lock screen.

**File Protection**
- If the app's settings or license file is damaged, the intact copy in the backup is put back automatically.

**General**
- The import result window can also be closed with the Esc key or the window's close button.
- Stability improvements.

---

## v2.3.13 — 2026-12-19

### TR — Değişiklikler

**Elektrik Kesintisine Karşı Koruma**
- Program elektrik kesintisi veya zorla kapatma nedeniyle düzgün kapanmadıysa, bir sonraki açılışta veritabanı kontrol edilip yenilenir. Açılış ekranında "Verileriniz korunuyor" yazısını görürseniz lütfen programı kapatmayın; kayıt miktarına ve bilgisayarın hızına göre birkaç dakika sürebilir.
- Kesintiden hemen önceki son birkaç saniyede yapılan işlem kaydedilmemiş olabilir. Elektrik kesintisinden sonra son satışınızı kontrol etmenizi öneririz.

**Yedekleme**
- Ürün ekleme, düzenleme, silme ve toplu yükleme sonrasındaki yedek artık arka planda alınır; kayıtları çok olan marketlerde ürün kaydederken bekleme olmaz. Art arda yapılan değişiklikler tek yedekte birleşir ve yedek yaklaşık 15 saniye sonra listede görünür.
- Yedek alınırken satış yapılsa bile yedekteki kayıtlar birbiriyle tutarlı kalır.
- Yedekler için ayrılan alan dolduğunda önce eski işlem yedekleri silinir; günlük yedek geçmişiniz daha uzun korunur.

**Geri Yükleme**
- Geri yükleme yarıda kesilirse mevcut verileriniz korunur.
- Geri yükleme hazırlanırken bir bekleme penceresi gösterilir; işlem bitince program kendiliğinden kapanır, yeniden açmanız yeterlidir.

**Genel**
- Kararlılık iyileştirmeleri.

### EN — Changes

**Protection Against Power Cuts**
- If the app was not closed properly because of a power cut or a forced shutdown, the database is checked and rebuilt the next time it opens. If you see "Verileriniz korunuyor" (Your data is being protected) on the startup screen, please do not close the app; it can take a few minutes depending on the amount of data and the speed of the computer.
- An action made in the last few seconds before the cut may not have been saved. We recommend checking your last sale after a power cut.

**Backups**
- The backup taken after adding, editing, deleting or bulk-importing products now runs in the background, so stores with a lot of data no longer wait while saving a product. Consecutive changes are combined into one backup, which appears in the list after about 15 seconds.
- Records in a backup stay consistent with each other even if sales are made while it is being taken.
- When the backup storage limit is reached, old per-operation backups are removed first, so your daily backup history is kept longer.

**Restore**
- If a restore is interrupted, your current data is preserved.
- A waiting window is shown while a restore is being prepared; the app closes itself when it is done, and you only need to reopen it.

**General**
- Stability improvements.

---

## v2.3.12 — 2026-12-18

### TR — Değişiklikler

**Şifre Sıfırlama**
- Kasiyer şifresini unutursa yönetici, Yönetim → Personel ekranındaki "🔑 Şifre Sıfırla" düğmesiyle yeni bir şifre verebilir.
- Yönetici şifresini unutursanız: kasanın başındayken OZR POS destek hattını arayın. Size 1 saat geçerli, tek kullanımlık bir kod verilir. Giriş ekranındaki "Şifremi unuttum?" bağlantısından bu kodla yeni şifrenizi belirlersiniz. Satış, ürün ve veresiye kayıtlarınız olduğu gibi kalır.
- Kod 5 kez yanlış girilirse geçersiz olur; yeni kod istemeniz gerekir.
- Destek koduyla sıfırlama lisanslı kurulumlarda kullanılabilir. Demo kullanıyorsanız destek hattını arayın, uzaktan yardımcı olunur.

**Oturum Güvenliği**
- Bir şifre değiştirildiğinde veya sıfırlandığında, o hesapla başka yerde açık kalmış oturumlar kapanır ve yeni şifreyle giriş istenir.

**Genel**
- Güvenlik ve kararlılık iyileştirmeleri.

### EN — Changes

**Password Reset**
- If a cashier forgets their password, the administrator can set a new one with the "🔑 Şifre Sıfırla" (Reset Password) button under Management → Staff.
- If you forget the administrator password: call OZR POS support while you are at the register. You will be given a single-use code valid for 1 hour. Use the "Şifremi unuttum?" (Forgot password?) link on the login screen to set a new password with that code. Your sales, products and credit-ledger records stay as they are.
- A code becomes invalid after 5 wrong attempts; you will need to ask for a new one.
- Resetting with a support code is available on licensed installations. If you are using the demo, call support for remote help.

**Session Security**
- When a password is changed or reset, any other sessions still open with that account are closed and the new password is required.

**General**
- Security and stability improvements.

---

## v2.3.11 — 2026-12-12

### TR — Değişiklikler

**Güncelleme**
- Güncelleme indirildikten sonra program 30 saniye içinde kendiliğinden yeniden başlar; beklemek istemezseniz "Şimdi Yeniden Başlat"a basabilirsiniz.
- Güncelleme teklifi yalnızca giriş ekranında gösterilir; satış sırasında karşınıza çıkmaz.
- Program tamamen kapanmadan yeni sürüm kurulmaz; yeni sürüm açılamazsa önceki sürüme otomatik dönülür.
- **Not:** Bu iyileştirmeler bir sonraki güncellemeden itibaren geçerlidir. Bu sürüme geçerken program kendiliğinden açılmazsa, OZR POS simgesine bir kez çift tıklamanız yeterlidir.

**Fiş**
- Her fişin altına "MALI DEGERI YOKTUR - BILGI FISIDIR" ibaresi eklendi.

**Oturum**
- Oturum süresi 3 günden 7 güne çıkarıldı; program kapatılmadan kullanılan kasalarda yeniden giriş daha seyrek istenir.
- Oturum süresi dolduğunda kasadaki okutulmuş ürünler artık silinmez; yeniden giriş yaptıktan sonra kaldığınız yerden devam edersiniz.

**Yetki ve Kayıt**
- Ürün silme, toplu ürün yükleme (CSV) ve satış raporları yalnızca yönetici hesabıyla kullanılabilir. Kasiyerin kasa ekranındaki işlemleri değişmedi.
- Ürün ekleme, fiyat değişikliği, ürün silme, toplu yükleme ve indirimler işlem kaydına yazılır.

**Genel**
- Güvenlik ve kararlılık iyileştirmeleri.

### EN — Changes

**Updates**
- After an update is downloaded, the program restarts by itself within 30 seconds; press "Restart Now" if you don't want to wait.
- The update offer is shown only on the login screen; it never interrupts a sale.
- The new version is not installed until the program has fully closed; if the new version fails to start, the previous version is restored automatically.
- **Note:** These improvements take effect from the next update onward. If the program does not reopen by itself after moving to this version, simply double-click the OZR POS icon once.

**Receipt**
- Every receipt now ends with the line "MALI DEGERI YOKTUR - BILGI FISIDIR" (no fiscal value — information receipt).

**Session**
- Session lifetime raised from 3 days to 7 days; registers left running are asked to log in again far less often.
- When the session expires, items already scanned at the register are no longer cleared; after logging in again you continue where you left off.

**Permissions and Logging**
- Deleting products, bulk product import (CSV) and sales reports are available to the administrator account only. Cashier actions on the sales screen are unchanged.
- Adding products, price changes, product deletion, bulk imports and discounts are recorded in the activity log.

**General**
- Security and stability improvements.

---

## v2.3.10 — 2026-11-23

### TR — Değişiklikler

**Ürün Yükleme (CSV)**
- Türkçe Excel'in "CSV (virgülle ayrılmış)" ve "Metin (Sekmeyle ayrılmış)" çıktıları artık doğrudan tanınır; Türkçe karakterler bozulmaz.
- Başlık satırı olmayan dosyalarda ilk ürün artık atlanmaz.
- "1.250" gibi binlik mi ondalık mı belli olmayan fiyatlar ve Excel'in bilimsel sayıya çevirdiği barkodlar (ör. `8,69E+12`) sessizce kaydedilmez; hangi satırda olduğu ve nasıl düzeltileceği gösterilir.

**Yedekleme**
- Bir yedeği geri yüklemeden hemen önce mevcut verinizin otomatik bir yedeği alınır; yanlış yedek seçilse bile önceki duruma dönebilirsiniz.
- Geri yükleme sonucu ekranda açıkça bildirilir.
- Yedek dosyaları, yazım sırasında elektrik kesilse bile yarım kalmayacak şekilde kaydedilir.

**Genel**
- Program zaten açıkken tekrar açılmaya çalışılırsa ikinci bir kopya başlatılmaz, "program zaten açık" uyarısı gösterilir.
- Güvenlik ve kararlılık iyileştirmeleri.

### EN — Changes

**Product Import (CSV)**
- Files saved from Turkish Excel as "CSV (comma delimited)" or "Text (tab delimited)" are now recognized directly; Turkish characters are preserved.
- In files without a header row, the first product is no longer skipped.
- Ambiguous prices such as "1.250" and barcodes converted to scientific notation by Excel (e.g. `8,69E+12`) are no longer saved silently; the affected row and how to fix it are shown.

**Backups**
- Before a backup is restored, a backup of your current data is taken automatically, so you can go back even if the wrong backup was chosen.
- The restore result is clearly shown on screen.
- Backup files are written so they are never left half-finished, even after a power cut.

**General**
- If the program is opened while it is already running, a second copy is not started and an "already open" message is shown.
- Security and stability improvements.

---

## v2.3.9 — 2026-10-18

### TR — Değişiklikler

**Veresiye Defteri (yeni)**
- **Kasadan veresiye satış:** `F9` ile müşteri seçip sepeti müşterinin defterine yazabilir, aynı pencereden borç ödemesi (tahsilat) alabilirsiniz. Listede olmayan müşteriyi oradan hemen ekleyebilirsiniz.
- **Yönetim → "📒 Veresiye" sekmesi:** Tüm müşteriler, güncel borçlar ve hesap hareketleri tek yerde. Müşteri bazında isteğe bağlı borç limiti tanımlanabilir; limit aşılınca kırmızı uyarı gösterilir (satış engellenmez).
- **Fişler:** Veresiye fişinde müşteri adı, önceki borç, bu alışveriş ve toplam borç yazar. Ödeme alındığında ayrı bir tahsilat makbuzu basılabilir.
- **Ödeme alırken koruma:** Tutar alanı boş gelir, "Tümünü Öde" kısayolu ve onay penceresi vardır — yanlışlıkla ödeme kaydedilmez.
- **Yetkiler:** Kasiyer veresiye satış, tahsilat ve yeni müşteri ekleme yapabilir; düzeltme, limit, müşteri düzenleme/pasife alma ve içe aktarma yalnızca yönetici (ADMIN) içindir.
- **Raporlar:** Rapor sekmesinde veresiye satış ve tahsilat tutarları ayrıca gösterilir.
- **Defter hiç kaybolmaz:** Veresiye kayıtları şifreli veritabanında tutulur, her değişiklikten sonra yedeklenir ve Excel yedek klasörünüzdeki `veresiye` klasörüne okunabilir bir **Excel defteri** olarak da yazılır (son 60 günün günlük kopyalarıyla birlikte). Program silinse veya bilgisayar değişse bile bu Excel dosyası yeni kuruluma içe aktarılabilir.

**Kasa Ekranı**
- **`F7` — İsimle Ara:** Barkodu okunmayan veya etiketi olmayan ürünü adıyla bulup sepete ekleyin.
- **`F8` — Fiyat Sor:** Müşterinin "bu ne kadar?" diye sorduğu ürünün fiyatını sepete eklemeden görün.

**Destek ve Kararlılık**
- **Teknik sağlık raporu:** Uygulama, internet varken açılış, güncelleme, yedekleme ve hata durumlarına dair kısa teknik bilgileri destek ekibimize iletir; böylece sorunları siz fark etmeden giderebiliriz. Satış, ürün, fiyat, müşteri ve veresiye bilgileri bu rapora **hiçbir koşulda girmez**. Ayrıntılar: [Gizlilik](https://emirhanozer07.github.io/ozrpos-site/gizlilik.html)
- Genel kararlılık iyileştirmeleri.

### EN — Changes

**Credit Ledger ("Veresiye") — new**
- **Credit sales at checkout:** Press `F9` to pick a customer and record the cart on their tab, or take a debt payment from the same window. New customers can be added on the spot.
- **Management → "📒 Veresiye" tab:** All customers, current balances and account history in one place. Optional per-customer credit limit; exceeding it shows a red warning (the sale is not blocked).
- **Receipts:** Credit receipts show the customer, previous balance, this purchase and total balance. A separate payment receipt can be printed when a payment is taken.
- **Safe payment entry:** The amount field starts empty, with a "Pay All" shortcut and a confirmation dialog — no accidental payments.
- **Permissions:** Cashiers can make credit sales, take payments and add customers; corrections, limits, editing/deactivating customers and imports are admin-only.
- **Reports:** Credit sales and collected payments are shown separately on the Report tab.
- **The ledger is never lost:** Records live in the encrypted database, are backed up after every change, and are also written as a readable **Excel ledger** to the `veresiye` folder inside your Excel backup folder (with daily copies for the last 60 days). Even if the program is removed or the computer is replaced, this Excel file can be imported into a new installation.

**Checkout Screen**
- **`F7` — Search by Name:** Find and add a product whose barcode can't be scanned or has no label.
- **`F8` — Price Check:** See a product's price without adding it to the cart.

**Support & Stability**
- **Technical health report:** When online, the app sends short technical information about startups, updates, backups and errors to our support team, so we can fix problems before you notice them. Sales, product, price, customer and credit-ledger data are **never** included. Details: [Privacy](https://emirhanozer07.github.io/ozrpos-site/gizlilik.html)
- General stability improvements.

---

## v2.3.8 — 2026-09-01

### TR — Değişiklikler

**Kararlılık**
- Nadir bir durumda ("erişim engellendi" / uygulama açılmıyor), bilgisayar adı ile Windows kullanıcı adı aynı olduğunda dosya izinleri yanlış ayarlanabiliyordu — düzeltildi.

### EN — Changes

**Stability**
- Fixed a rare case where file permissions could be set incorrectly when the computer name matched the Windows username, causing "access denied" / startup failures.

---

## v2.3.7 — 2026-07-09

### TR — Değişiklikler

**Yönetim Ekranı**
- **Ürün ve kasiyer ekleme/düzenleme ekranları yenilendi:** Daha net ve ferah bir tasarım. Barkodu okutup Enter'a bastıkça sıradaki alana geçersiniz (`↑`/`↓` ile de gezinilir). Hatalar artık pencerenin içinde net görünür.
- **Ürünler sekmesi düzeni iyileştirildi:** Ürün ekleme ile listede arama görsel olarak ayrıldı; arama kutusu artık tabloya bitişik bir "filtre" gibi durur, "buraya barkod yazıp ekleme yapılır mı?" karışıklığı giderildi.

**Kasa Ekranı**
- **Hızlı ürünler artık tam görünür:** Ekrana sığmayan hızlı ürünlere de erişilebilir — hepsi `F4` veya "⤢ Tümü" penceresinde. Ürünleri **sürükleyip bırakarak** istediğiniz sıraya dizebilirsiniz.
- **Başlıkta market adınız ve logonuz:** Sol üstte marketinizin adı görünür. Adı istediğiniz zaman **Yönetim → Yazıcı → "Market Adı"** alanından değiştirebilirsiniz.
- **Satır silme (`Del`) düzeltildi:** Seçili satırı, seçim yoksa son satırı siler; barkod alanı yazımdayken de çalışır.

**Giriş**
- **"Beni hatırla" seçeneği:** Kapalıyken giriş bilgileriniz (şifre dahil) saklanmaz — paylaşımlı kasalarda güvenlik için.

**Yedekleme & Kararlılık**
- Yedekler **günde bir kez** alınır (bazı durumlarda günde iki kez alınması düzeltildi).
- Nadiren görülen **"erişim engellendi"** durumu (lisans önbelleği bozulması) giderildi; genel kararlılık ve güvenlik iyileştirmeleri.

### EN — Changes

**Management Screen**
- **Product & cashier add/edit screens redesigned:** A cleaner, more spacious layout. Scan a barcode and press Enter to jump to the next field (also navigable with `↑`/`↓`). Errors now appear clearly inside the dialog.
- **Products tab layout improved:** Adding products and searching the list are now visually separated; the search box sits as a "filter" attached to the table, removing the confusion of typing a barcode there to add.

**Checkout Screen**
- **Quick products fully visible:** Quick products that don't fit on screen are now reachable — all shown via `F4` or the "⤢ All" window. **Drag and drop** to reorder them.
- **Your store name & logo in the header:** Your store name appears at the top left. Change it anytime from **Management → Printer → "Store Name"**.
- **Row deletion (`Del`) fixed:** Removes the selected row, or the last row if none is selected; works even while typing in the barcode field.

**Login**
- **"Remember me" option:** When off, your login (including password) is not saved — for shared terminals.

**Backup & Stability**
- Backups are taken **once per day** (a case of taking them twice a day was fixed).
- A rare **"access blocked"** situation (license cache corruption) was resolved; general stability and security improvements.

---

## v2.3.6 — 2026-06-17

### TR — Değişiklikler

**Kasa Ekranı**
- **Çoklu sepet (Kasa 1 / 2 / 3):** Aynı anda 3 müşterinin sepetini ayrı tutabilirsiniz. Biri ödeme beklerken diğerinin ürünlerini okutmaya başlayın; `Ctrl+1/2/3` ile kasalar arasında geçin. Sepetler, ürünler ve indirimler birbirinden bağımsızdır; hızlı ürünler ve katalog tüm kasalarda ortaktır.
- **Barkod / Enter düzeltmesi:** Geçersiz barkod sonrası çıkan hata bildirimi, bir sonraki okutmanın Enter'ını yutuyordu; bu yüzden ürünü eklemek için elle Enter'a basmak gerekiyordu. Giderildi — okutma artık kesintisiz devam eder.
- **Nakit ödemede hızlı tam para:** Müşteri tam para verdiyse `F5`–`F5` ile fare/klavyeye dokunmadan satışı kapatın (fişe doğru tutar yazılır).
- **Sepeti temizleme:** `Esc` sonrası açılan onayda `Enter` doğrudan onaylar; iptal için Vazgeç veya tekrar `Esc`.

**Uzun Oturum / Kararlılık**
- **24 saat sorunu giderildi:** Günlerce kapatılmayan kasalarda oturum süresi dolunca "Erişim Engellendi" / ürünler görünmüyor durumu oluşabiliyordu (yeniden başlatma gerekiyordu). Artık net "Oturum süresi doldu — yeniden giriş yapın" uyarısı gelir, giriş sonrası kaldığınız yerden devam edersiniz.
- **Proaktif uyarı her ekranda:** Kasa gibi Yönetim panelinde de, siz hiçbir işlem yapmasanız bile oturum süresi dolunca otomatik uyarı gelir (eskiden yalnız bir işlem yapınca fark ediliyordu).
- **Oturum süresi 24 saatten 3 güne çıkarıldı** — çok daha seyrek yeniden giriş.

**Personel**
- **Yeniden işe alım:** Silinen bir kasiyer, aynı kullanıcı adıyla tekrar eklenebilir (eskiden "bu kullanıcı adı zaten alınmış" hatası veriyordu). Geçmiş satış kayıtları korunur.

**Yedekleme**
- **Uyku sonrası yedek telafisi:** Bilgisayar günlerce uyku modunda kalsa bile, uygulama açık kaldığı sürece günlük yedek ve Excel ürün listesi yedeği otomatik tamamlanır — yeniden başlatmaya gerek kalmadan.
- **Geri yükleme güvenliği:** Geri yükleme sırasında yarım kalma (örn. elektrik kesintisi) ve disk sorunlarına karşı orijinal veriyi koruyan ek güvenceler eklendi.

**Yazıcı**
- **Test fişi durumu net bildiriliyor:** Yazıcı seçili/bağlı değilse artık açık uyarı verir (eskiden her durumda "gönderildi" diyordu).

### EN — Changes

**Sales Screen**
- **Multiple parked carts (Register 1 / 2 / 3):** Hold up to three customers' carts at once. Start scanning a second customer's items while the first waits to pay; switch with `Ctrl+1/2/3`. Carts, products and discounts are independent; quick-product buttons and the catalog are shared across all registers.
- **Barcode / Enter fix:** After scanning an invalid barcode, the error notification consumed the next scan's trailing Enter, forcing a manual Enter to add the product. Fixed — scanning now continues uninterrupted.
- **Fast exact-cash:** When the customer pays the exact amount, press `F5`–`F5` to complete the sale without touching the mouse/keyboard (the receipt records the correct amount).
- **Clear cart:** On the `Esc` confirmation, `Enter` confirms directly; cancel with Cancel or `Esc` again.

**Long Session / Stability**
- **24-hour issue fixed:** On registers left open for days, an expired session could cause "Access Denied" / products not showing (a restart was required). Now a clear "Session expired — please log in again" prompt appears, and you continue where you left off after logging in.
- **Proactive prompt on every screen:** Like the sales screen, the Admin panel now also shows the session-expired prompt automatically even if you take no action (previously it surfaced only when you performed an operation).
- **Session lifetime raised from 24 hours to 3 days** — far less frequent re-login.

**Staff**
- **Re-hire:** A deleted cashier can be re-added with the same username (previously it errored "username already taken"). Past sales records are preserved.

**Backups**
- **Post-sleep backup catch-up:** Even if the computer stays asleep for days, the daily backup and the Excel product-list backup are completed automatically while the app is open — no restart required.
- **Restore safety:** Added safeguards that protect the original data against interrupted restores (e.g., power loss) and disk issues.

**Printer**
- **Clear test-receipt status:** If no printer is selected/connected, a clear warning is now shown (previously it always said "sent").


---

## v2.3.5 — 2026-06-03

### TR — Değişiklikler

**Yönetim Ekranı — Ürün Ekleme**
- **Çift gönderim koruması:** "Ekle" tuşuna veya Enter'a hızlıca iki kez basılınca ürün kaydedildiği hâlde "ürün eklenemedi" uyarısı görülebiliyordu. Kayıt tamamlanana kadar alanlar artık kilitlenir.
- **Anlamlı hata mesajı:** Aynı barkod tekrar eklenmeye çalışılınca "Ürün eklenemedi!" yerine artık "Bu barkod bu markette zaten kayıtlı!" mesajı görünür.
- **Doğru sonuç bildirimi:** Kaydedilemeyen bir ürün için yanlışlıkla "✓ Eklendi" gösterilebiliyordu; artık sonuç her zaman doğru bildirilir.

### EN — Changes

**Management Screen — Product Add**
- **Double-submit protection:** Pressing "Add" or Enter twice quickly could show "product could not be added" even though the product was saved. Fields are now locked until saving completes.
- **Meaningful error message:** Attempting to add a duplicate barcode now shows "This barcode is already registered in this store!" instead of the generic "Product could not be added!"
- **Accurate result message:** A product that could not be saved could incorrectly show "✓ Added"; the result is now always reported correctly.

---

## v2.3.4 — 2026-06-03

### TR — Değişiklikler

**Kasa Ekranı**
- Bildirim kutusu artık kasa ekranının odağını çalmıyor — barkod okumaya devam edilebilir
- Hızlı ürün tuşlarına miktar öneki desteği: `3*barkod` yazıp Enter ile doğrudan 3 adet eklenebilir
- Hızlı ürün tuşlarına sağ tık menüsü eklendi: isim/fiyat düzenleme ve tuşu kaldırma
- Bulunamayan barkodlar listesine zaman damgası eklendi; liste uygulama yeniden başlatılsa bile korunur
- Ağ durumu göstergesi: ürün önbelleği yüklenirken bağlantı başarısız olursa kırmızı uyarı
- **Uzun süreli oturum kararlılığı:** Gece açık kalan marketlerde lisans yenilendikten sonra barkod okutulunca "Erişim Engellendi" hatası oluşabiliyordu; giderildi

**Yönetim Ekranı**
- Rapor sekmesine "Tüm Zamanlar" butonu eklendi — tüm geçmişi tek tıkla görüntüleme
- Ciro sekmesi kaldırıldı (rapor sekmesi tüm ihtiyacı karşılıyor)
- **Fiyat düzenleme:** Negatif fiyat girişi artık engelleniyor (önceden kaydedilmese de ekranda "✓ Güncellendi" görünüyordu)
- **Kasiyer ekleme:** Aynı kullanıcı adı eklenmeye çalışıldığında hata mesajı artık ekranda görünüyor (önceden boş görünüyordu)

**Düzeltmeler**
- **Şifre değiştirme (yeni şifre):** Yeni şifrenin sonunda boşluk olduğunda kullanıcı kendi hesabına giremez hale geliyordu; giderildi
- **Şifre değiştirme (mevcut şifre alanı):** Giriş ekranı mevcut şifreyi boşluklu yazınca kabul ederken şifre değiştirme ekranındaki "mevcut şifre" alanı aynı şifreyi reddediyordu; davranış tutarlı hale getirildi
- **Kasiyer ekleme (şifre depolama):** Kasiyer şifresi boşlukla eklendiğinde kasiyer kendi hesabına giremez hale geliyordu; şifre değiştirme ve ilk kurulumla tutarlı şekilde düzeltildi
- **Uygulama simgesi düzeltildi:** v2.3.2 güncellemesiyle birlikte exe içine gömülen ikon bozulmuştu; Windows varsayılan ikonu görünüyordu. Hem görev çubuğu hem masaüstü kısayolu ikonu artık doğru görünür. Yeni kurulum yapan kullanıcılarda ikon hemen düzelir; oto-güncelleme yapanlarda pencere ikonu düzelir.
- Fatura yazdırma hatası artık yazıcı bulunamasa bile kasa ekranında bildirim olarak gösteriliyor

**Kararlılık**
- Uygulama kapanışı hızlandı (kapanırken gereksiz bağlantı beklemesi kaldırıldı)
- Lisans doğrulamasında bağlantı sorunları daha sağlam karşılanıyor
- Lisans bitiş tarihi her girişte otomatik güncelleniyor — uzun vadede "Erişim Engellendi" riski giderildi
- Tema değişikliği daha hızlı
- Hızlı ürün ekleme/düzenleme ekranlarında fiyat hesaplaması kuruş hassasiyetinde

### EN — Changes

**Sales Screen**
- Notification popup no longer steals focus from the barcode field — scanning can continue uninterrupted
- Quick product buttons now support quantity prefix: type `3*barcode` + Enter to add 3 units at once
- Right-click menu on quick product buttons: edit name/price or remove the button
- Not-found barcode list now shows timestamps; list persists across app restarts
- Network indicator: turns red if product cache fails to load on startup
- **Long-session stability:** Fixed "Access Denied" errors that could occur on barcode scan after a license renewal while the app was left open overnight

**Management Screen**
- "All Time" button added to the Report tab — view full history with one click
- Revenue tab removed (the Report tab covers all use cases)
- **Price editing:** Negative price entry is now blocked (previously the screen showed "✓ Updated" even though nothing was saved)
- **Add cashier:** Duplicate username error message is now displayed correctly (was blank before)

**Fixes**
- **Password change (new password):** A trailing space in the new password caused the user to be locked out of their account; fixed
- **Password change (current password field):** The login screen accepted the current password with trailing spaces, but the "current password" field in the change dialog rejected it; behavior is now consistent
- **Add cashier (password storage):** A cashier added with a trailing space in their password could not log in to their account; fixed to be consistent with password change and initial setup
- **App icon fixed:** After the v2.3.2 update, the icon embedded in the exe was broken — Windows showed the default Java icon. Both taskbar and desktop shortcut icons now display correctly. Fresh installations from v2.3.3 ZIP fix the icon immediately; users updating via auto-update will see the correct window icon.
- Receipt printing errors now shown as in-app notifications even when no printer is found

**Stability**
- Faster app exit (removed an unnecessary connection wait on close)
- License validation handles connection problems more robustly
- License expiry date now auto-synced on every login — eliminates long-term "Access Denied" risk
- Faster theme switching
- Exact (to-the-cent) price calculation in quick product add/edit dialogs

---

## v2.3.3 — 2026-05-30

### TR — Değişiklikler
- **Uygulama simgesi düzeltildi:** v2.3.2 ile bozulan simge yeniden doğru görünür (yeni kurulumda masaüstü kısayolu dahil; otomatik güncellemede pencere ve görev çubuğu).
- **Güncelleme ekranı:** İlerleme penceresi artık donmuyor; tamamlandı/hata bildirimi otomatik gelir.
- Kasa ekranı iyileştirmelerinin ilk bölümü bu sürümde geldi; tam liste v2.3.4 notlarındadır.

### EN — Changes
- **App icon fixed:** The icon broken in v2.3.2 displays correctly again (including the desktop shortcut on fresh installs; window and taskbar via auto-update).
- **Update screen:** The progress window no longer freezes; completion/error notices appear automatically.
- The first part of the checkout-screen improvements shipped in this release; see the v2.3.4 notes for the full list.

---

## v2.3.2 — 2026-05-28

### TR — Değişiklikler

**Düzeltmeler**
- Oturum süresi dolunca uygulama sessizce çalışmaz hâle geliyor ve giriş ekranına dönmüyordu; artık uyarı verip giriş ekranına yönlendiriyor
- Bazı bilgisayarlarda güncelleme dosyası doğrulaması hatalı olarak başarısız oluyordu; giderildi
- Uygulama simgesi düzeltildi (piksel bozulması)

### EN — Changes

**Fixes**
- When the session expired, the app silently stopped working without returning to the login screen; it now warns and redirects automatically
- On some computers the update file verification failed incorrectly; fixed
- Application icon rendering fix (pixel corruption)

---

## v2.3.1 — 2026-05-23

### TR — Değişiklikler

**İyileştirmeler**
- v2.3.0 kullanıcılarının otomatik güncelleme alabilmesi için sürüm numarası güncellendi
- Tablo sütun genişlikleri DPI ölçeğine göre düzeltildi — farklı ekran çözünürlüklerinde görünüm bozulmuyor
- Giriş ekranı tam ekranda açılıyor

### EN — Changes

**Improvements**
- Version number updated so v2.3.0 users receive the auto-update notification
- Table column widths fixed for DPI scaling — layout no longer breaks on non-standard resolutions
- Login screen now opens in full-screen mode

---

## v2.3.0 — 2026-05-22

### TR — Değişiklikler

**Güvenlik**
- Yetki denetimleri güçlendirildi; güvenlik iyileştirmeleri

**Düzeltmeler**
- CSV yükleme: 1 MB'dan büyük dosyalar yüklenemiyordu; artık 5 MB'a kadar destekleniyor
- CSV toplu yüklemeden sonra alınan yedek artık yeni eklenen ürünleri de içeriyor
- İlk kurulumda nadiren görülen takılma riski giderildi
- Büyük dosya yükleme hatası artık "Sunucu hatası oluştu" yerine anlaşılır mesaj veriyor

### EN — Changes

**Security**
- Strengthened authorization checks; security improvements

**Fixes**
- CSV upload: files larger than 1 MB could not be uploaded; now supports up to 5 MB
- The backup taken after a bulk CSV upload now includes the newly added products
- Fixed a rare hang risk during first-time setup
- Large file upload error now returns a clear user message instead of "Server error"

---

## v2.2.11 — 2026-05-22

### TR — Değişiklikler

**Düzeltmeler**
- Güncelleme ekranı: indirme sırasında ilerleme çubuğu boş görünüyordu, animasyon artık düzgün çalışıyor
- Güncelleme tamamlandıktan sonra "Güncelleme başarıyla tamamlandı" onay ekranı bazen görünmüyordu, düzeltildi

**İyileştirmeler**
- Güncelleme indirme sırasında gereksiz arayüz çağrıları azaltıldı → daha akıcı ilerleme göstergesi

### EN — Changes

**Fixes**
- Update screen: progress bar appeared empty during download; animation now works correctly
- "Update completed successfully" confirmation dialog was sometimes missing after update; fixed

**Improvements**
- Reduced unnecessary UI calls during update download for smoother progress display

---

## v2.2.10 — 2026-05-22

### TR — Değişiklikler

**Düzeltmeler**
- Hızlı ürün ekleme: yeni eklenen ürünün barkodu hemen okutulunca "bulunamadı" görünmesi sorunu giderildi
- Ürün güncelleme (F2 hızlı fiyat, yönetim ekranı düzenleme, CSV çakışma çözümü) artık yedek alıyor

**İyileştirmeler**
- Her satıştan sonra gereksiz veritabanı yedekleme kaldırıldı → satış işlemi belirgin şekilde hızlandı
- Uygulamanın kullanabildiği bellek artırıldı (uzun çalışmada çökme riski azaldı)
- Şifreleme anahtarı yoksa uygulama sessiz hata yerine açık hata mesajı veriyor

**Güvenlik**
- Oturum doğrulaması güçlendirildi

### EN — Changes

**Fixes**
- Quick product add: resolved "barcode not found" immediately after adding a new product
- Product updates (F2 quick price, management screen edit, CSV conflict resolution) now trigger backups

**Improvements**
- Removed unnecessary full database dump after every sale → noticeably faster checkout
- Increased the memory available to the app (reduced risk of crashes on long sessions)
- Encryption key errors now fail with a clear message instead of silent failure

**Security**
- Strengthened session validation

---

## v2.2.9 — 2026-05-21

### TR
- Toplu CSV yükleme: aynı barkodda farklı fiyat/isim çakışması tespit ve çözüm ekranı
- Güncelleme kurulduktan sonra aynı güncellemenin tekrar önerilmesi engellendi
- Satış ekranı indirim özelliği (F3)
- Hata düzeltmeleri ve kararlılık iyileştirmeleri

### EN
- Bulk CSV upload: conflict detection and resolution for duplicate barcodes with different data
- The same update is no longer offered again after it has been installed
- Discount feature on sales screen (F3)
- Bug fixes and stability improvements

---

## v2.2.4 — 2026-05-20

- Güncelleme dialog genişliği ve ilerleme çubuğu düzeltmesi
- Güncelleme sonrası nadiren görülen "uygulama açılmıyor" hatası giderildi

## v2.2.3 — 2026-05-20

- Güncelleme döngüsü ve dialog hataları giderildi

## v2.2.2 — 2026-05-16

- Güvenlik yamaları, hata düzeltmeleri

## v2.2.1 / v2.2.0 — 2026-05

- İlk kararlı 2.x serisi
