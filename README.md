# Asistalign – IDS Hasta Aktarıcı

Invisalign Doctor Site'taki (IDS) hasta listenizi ve isterseniz her hastanın onaylı tedavi planlarını okuyup bilgisayarınıza **tek bir dosya** olarak kaydeden küçük bir Windows programı. Dosyayı **Asistalign**'da *Hasta dosyaları → İçe aktar* ile yüklersiniz.

**[Programı indir (Asistalign-IDS-Aktarici.exe)](https://github.com/firatgok/asistalign-ids-aktarici/releases/latest/download/Asistalign-IDS-Aktarici.exe)**

Kurulum gerekmez. Windows 10 ya da 11 ve bilgisayarda Chrome ya da Edge gerekir.

## Nasıl kullanılır

1. Programı boş bir klasöre koyun ve çift tıklayın. Sonuç dosyası da bu klasöre yazılır.
2. İki kutu işaretli gelir: **Her hastanın onaylı planlarının PDF'lerini de indir ve IPR planlarını ekle** ve **ClinCheck bağlantılarını da al ve Asistalign'a (sunucuya) yaz**. Yalnızca hasta listesini istiyorsanız PDF kutusunun, ClinCheck bağlantılarının alınmasını istemiyorsanız ikinci kutunun işaretini kaldırın.
   Dilerseniz **Dental Monitoring bağlantılarını da al** ve **Dentsoft bağlantılarını da al** kutularını da işaretleyin (aşağıda).
3. **Taramayı başlat**'a basın. Bir tarayıcı penceresi açılır; orada Invisalign hesabınıza **kendiniz** giriş yapın. (Şifrenizi programa kaydettiyseniz pencere açılmaz, giriş kendiliğinden yapılır; aşağıda.)
4. Tarama bitene kadar o pencereyi kapatmayın. Programda kaçıncı hastada olduğu, geçen süre ve tahmini bitiş saati yazar.
5. Bitince programın yanında `Asistalign-IDS-paket.zip` oluşur. Asistalign'da *Hasta dosyaları → İçe aktar* ile bu dosyayı **açmadan** seçin.
6. Sonraki taramalarda inmiş planlar yeniden indirilmez. Tarama yarıda kalırsa ya da **İptal** ederseniz yeniden başlatınca kaldığı yerden sürer.

Yalnızca hasta listesi 1–2 dakika sürer. Planlarla birlikte süre, hasta ve plan sayısına bağlıdır; yüzlerce hastada bir saati bulabilir.

ZIP'in içinde hasta listesi (Excel'de açılan `.csv` ile birlikte), okunan IPR planları ve inen PDF'ler vardır.

## Dental Monitoring ve Dentsoft bağlantıları (isteğe bağlı)

Program, hastalarınızın **Dental Monitoring** ve **Dentsoft** sayfalarının adreslerini de alabilir; Asistalign'da hasta seçilince **ClinCheck'i aç** düğmesinin yanında **Dental Monitoring** ve **Dentsoft** düğmeleri çıkar.

- Her biri için pencerede bir kutu ve **Giriş…** düğmesi vardır. **Giriş…** ile o sitenin kullanıcı adını (Dentsoft'ta telefon numaranız) ve şifresini kaydederseniz girişi program yapar; kaydetmezseniz taramada tarayıcı açılır, girişi siz yaparsınız.
- Bilgisayarda **PortalAlign** kuruluysa ve o site için giriş kaydettiyseniz giriş penceresinde **PortalAlign'daki girişi kullan** düğmesi çıkar; basınca aynı giriş buraya alınır.
- Hastalar Invisalign listesiyle **adla** eşlenir. Aynı adı taşıyan iki hasta varsa ya da ad iki yerde farklı yazılmışsa o hastanın bağlantısı alınmaz; Asistalign'da **Bağlantı ekle** ile adresi elle yapıştırabilirsiniz.
- Bu sitelerden yalnızca hasta adı ve sayfa adresi okunur; eşleşmeyen hastalar hiçbir yere yazılmaz. Dentsoft'taki TC kimlik no, telefon ve öbür bilgiler alınmaz.
- Bağlantılar şifre taşımaz: açmak için o tarayıcıda o siteye giriş yapılmış olmalıdır.

## Şifreyi kaydetme ve otomatik güncelleme (isteğe bağlı)

Giriş pencerelerinde (Invisalign, Dental Monitoring, Dentsoft) **Kaydet**'e bastığınızda program bu bilgilerle bir kez giriş yapıp doğrular; bu arka planda olur, tarayıcı penceresi açılmaz. Giriş yapılamazsa şifre kaydedilmez ve "Şifre yanlış" yazar; yapılırsa "Giriş yapıldı" yazar.

**Invisalign girişi…** düğmesinde Invisalign kullanıcı adınızı ve şifrenizi kaydederseniz **Taramayı başlat**'a bastığınızda girişi program yapar; tarayıcı penceresi açılmaz, tarama arka planda ilerler ve programın penceresinden izlenir.

Aynı pencerede **Ayrıca her gün şu saatte kendiliğinden güncelle** kutusunu işaretlerseniz program her gün o saatte kendiliğinden çalışır, yeni hastaları ve yeni planları alır. Bilgisayar açık, Windows oturumunuz açılmış olmalıdır.

- Sonuç, programın yanındaki `Asistalign-IDS-guncelleme.json` dosyasına yazılır. Asistalign'a yine *İçe aktar* ile siz yüklersiniz.
- Invisalign şifreyi kabul etmezse program bir daha denemez ve size haber verir. Doğrulama kodu istenirse o adımı geçmeye çalışmaz: taramada tarayıcıyı açar, girişi siz tamamlarsınız.
- Vazgeçmek için aynı pencerede **Şifreyi unut**'a basın: şifre silinir, günlük çalışma kaldırılır. Asistalign bağlantınız varsa o kalır.
- Programı başka klasöre taşırsanız günlük güncellemeyi yeniden kaydedin. Programı silmeden önce **Şifreyi unut**'a basın.

## Asistalign'a bağlan (isteğe bağlı)

Asistalign'da klinik hesabınız varsa listeyi elle yüklemeniz gerekmez:

1. Asistalign'da *Hasta dosyaları → Klinik hesabı*'ndan bir **bağlantı kodu** oluşturup kopyalayın.
2. Programda **Asistalign'a bağlan…** düğmesine basın, kodu yapıştırın, **Bağlan**'a basın. Şifre sorulmaz.
3. Bundan sonra her tarama bitince güncel liste Asistalign'a kendiliğinden gider; sonuç pencerede yazar ("Asistalign'a gönderildi: … hasta, … yeni, … değişen").

- **Giden:** hasta adı, Invisalign numarası, arşiv durumu, planların IPR bilgisi ve onay tarihi, hastanın ClinCheck bağlantısı (Invisalign'ın kendi adresi; açmak için Invisalign'a giriş gerekir) ve aldıysanız Dental Monitoring ve Dentsoft sayfa adresleri. **Gitmeyen:** PDF'ler, fotoğraflar, Invisalign, Dental Monitoring ve Dentsoft kullanıcı adlarınız ve şifreleriniz.
- Planı henüz alınmamış hastalar varsa (PDF kutusu kapalıydı ya da tarama yarıda kaldı) hasta listesi yine tam gider; IPR planı yalnızca PDF'i alınan hastalarda gider. Pencere bunu yazar.
- Gönderilemezse (internet yok, kod iptal edilmiş …) dosya yine yazılır; pencerede nedeni ve **Yeniden gönder** düğmesi çıkar, yeniden taramanız gerekmez.
- Vazgeçmek için aynı pencerede **Bağlantıyı kaldır**'a basın. Kodu Asistalign'dan da iptal edebilirsiniz.

## Program güncellemesi

Program yeni sürümü çıktığında **kendini günceller**: açıldığında, açık kaldıkça birkaç saatte bir ve günlük güncellemenin başında yeni sürüm var mı diye bakar; varsa indirir, dosyanın bozulmadığını (SHA-256) denetler ve kendi yerine koyar. Pencerenin altında "Yeni sürüm … kuruldu" yazar; **Yeniden başlat**'a basınca ya da programı bir sonraki açışınızda yeni sürüm çalışır.

- Hemen bakmak için pencerenin altındaki **Güncellemeleri denetle** düğmesine basın.
- Kendiliğinden kurulamazsa (örneğin program yazılamayan bir klasördeyse) pencere nedenini yazar ve düğme **İndirme sayfasını aç** olur; yeni sürümü bu sayfadan elle indirip eskisinin yerine koyun.
- Bu denetimde yalnızca programın sürümü gönderilir; hasta bilgisi, hesap ya da bilgisayar adı gönderilmez.
- 1.9.0'dan eski sürümler kendini güncelleyemez; onları bir kez bu sayfadan indirdiğiniz sürümle değiştirin.

## Windows uyarısı

Program dijital olarak imzalı değildir. Bu yüzden tarayıcınız indirirken, Windows da ilk açılışta uyarı gösterebilir ("Windows kişisel bilgisayarınızı korudu"). Programı bu sayfadan indirdiyseniz **Ek bilgi → Yine de çalıştır** ile devam edebilirsiniz.

Dosyanın değişmediğini denetlemek isterseniz PowerShell'de şu komutun sonucunu, [sürüm notundaki](https://github.com/firatgok/asistalign-ids-aktarici/releases/latest) SHA-256 değeriyle karşılaştırın:

    Get-FileHash .\Asistalign-IDS-Aktarici.exe

## Şifreniz ve hasta verisi nerede durur

| Ne | Nerede durur | Nereye gider |
| --- | --- | --- |
| Invisalign şifresi, kaydetmediyseniz | Hiçbir yerde. Tarayıcıda siz yazarsınız, program görmez | Yalnızca Invisalign giriş sayfasına |
| Invisalign şifresi, kaydettiyseniz | Bu bilgisayarda, Windows Kimlik Bilgisi Yöneticisi'nde (`Asistalign-IDS`), Windows kullanıcınıza bağlı ve şifreli | Yalnızca Invisalign giriş sayfasına |
| Hasta listesi, IPR planları, PDF'ler | Programın klasöründe | Hiçbir yere; Asistalign'a siz yüklersiniz. **Asistalign'a bağlandıysanız** liste ve IPR planları (PDF'ler değil) kliniğinizin Asistalign hesabına gider |
| Asistalign bağlantı kodu | Bu bilgisayarda, Windows Kimlik Bilgisi Yöneticisi'nde (`Asistalign-Sunucu`) | Yalnızca Asistalign sunucusuna |

- Tarama için geçici bir tarayıcı profili açılır, iş bitince Invisalign oturumuyla birlikte silinir.
- Programın klasöründeki dosyalar hasta adı içerir. Kişisel sağlık verisi olarak saklayın; başkasıyla ya da herkese açık bir yerde paylaşmayın.
- Aynı Windows oturumunu kullanan herkes kayıtlı şifreden yararlanabilir. Şifrenizi yalnızca kendi Windows kullanıcınızda kaydedin.

## Sorun olursa

- **Hasta listesi okunamadı:** Invisalign sayfasını değiştirmiş olabilir. Programın klasöründeki `Asistalign-IDS-hastalar-tani.txt` yalnızca sayfanın yapısını içerir, hasta bilgisi içermez.
- **Otomatik güncelleme çalışmadı:** Programın klasöründeki `Asistalign-IDS-gunluk.txt` her çalışmanın sonucunu yazar; hasta adı içermez.

---

Bu program Align Technology ile bağlantılı değildir. Invisalign, Align Technology, Inc. şirketinin tescilli markasıdır.
