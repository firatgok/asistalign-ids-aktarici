# Asistalign – IDS Hasta Aktarıcı

Invisalign Doctor Site'taki (IDS) hasta listenizi okuyup bilgisayarınıza kaydeden küçük bir Windows programı.
Kaydedilen dosyayı **Asistalign**'da *Hasta dosyaları → İçe aktar* ile yüklersiniz.

**[Programı indir (Asistalign-IDS-Aktarici.exe)](https://github.com/firatgok/asistalign-ids-aktarici/releases/latest/download/Asistalign-IDS-Aktarici.exe)**

Kurulum gerekmez; indirip çift tıklamanız yeterlidir. Windows 10/11 ve bilgisayarda Chrome ya da Edge gerekir.

## Nasıl kullanılır

1. Programı açın ve **Taramayı başlat**'a basın. Bir tarayıcı penceresi açılır.
2. O pencerede Invisalign hesabınıza **kendiniz** giriş yapın.
3. Liste okunurken pencereyi kapatmayın. Bitince masaüstünüzde iki dosya oluşur:
   - `Asistalign-IDS-hastalar.json` — Asistalign'a yükleyeceğiniz dosya
   - `Asistalign-IDS-hastalar.csv` — aynı liste, Excel'de açmak için
4. Asistalign'da *Hasta dosyaları → İçe aktar* ile JSON dosyasını seçin.

## Windows uyarısı

Program dijital olarak imzalı olmadığı için ilk açılışta "Windows kişisel bilgisayarınızı korudu" uyarısı çıkabilir.
**Ek bilgi → Yine de çalıştır** ile devam edebilirsiniz.

## Gizlilik

- Program kullanıcı adı ya da şifre istemez, görmez, saklamaz; girişi tarayıcıda siz yaparsınız.
- Hasta listesi yalnızca sizin bilgisayarınıza yazılır; hiçbir yere gönderilmez.
- Tarama için geçici bir tarayıcı profili kullanılır ve iş bitince silinir; Invisalign oturumunuz o pencereyle birlikte kapanır.
- Dosyalar hasta adı içerir; kişisel veri olarak saklayın ve paylaşmayın.

## Dosya bütünlüğü

Her sürümün SHA-256 değeri sürüm notlarında yazılıdır.

---

Bu program Align Technology ile bağlantılı değildir. Invisalign, Align Technology, Inc. şirketinin tescilli markasıdır.
