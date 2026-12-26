# ST Subs APK — Android Studio kullanmadan GitHub üzerinden derleme

Bu depo, Android Studio açmadan GitHub Actions ile Android APK üretmek için hazırlanmıştır.

## İlk kurulum (GitHub web sitesi)

1. GitHub'da kendi hesabınızla giriş yapın.
2. **New repository** ile boş bir depo oluşturun. Öneri: `st-subs-android`.
3. Bu ZIP'in içindeki dosyaları depo köküne yükleyin. `.github/workflows/build-apk.yml` dosyasının yolu aynen korunmalıdır.
4. Depoda **Actions** sekmesini açın. İlk kullanımda Actions'ı etkinleştirin.
5. Soldaki **Build Android APK** iş akışını seçin.
6. **Run workflow** düğmesine basın; dal olarak `main` seçili kalsın.
7. Derleme tamamlandığında aynı sayfadaki **Artifacts** bölümünden `ST-Subs-Android-APK` dosyasını indirin.
8. İnen ZIP'i telefonda açın; içindeki `ST-Subs-debug.apk` dosyasını kurun. Android sorarsa tarayıcıya/dosya yöneticisine bu kurulum için izin verin.

## Sonraki güncellemeler

Kaynak kodda GitHub üzerinden yaptığınız her commit, izlenen Android kaynaklarını değiştirdiğinde iş akışını otomatik başlatır. İstediğiniz zaman **Actions → Build Android APK → Run workflow** yoluyla elle de başlatabilirsiniz.

## Önemli notlar

- Bu iş akışı **debug APK** üretir. Kişisel test ve telefona elle kurulum içindir; Play Store yayını için imzalı release/AAB süreci ayrıdır.
- Özel imza anahtarı veya API anahtarı depoya eklenmez. DeepL/Gemini gibi kullanıcı anahtarları uygulama içinden girilmelidir.
- Özel oyun paketi deposu erişim bilgileri ve TV paketleri olmadan da APK derlemesi yapılabilsin diye TV paketleri zorunlu tutulmamıştır. Bu, APK üretimini kolaylaştırır; özel sunucudan oyun paketi indirme özelliği için uygulamanın kendi sunucu yapılandırması ayrıca gerekir.
- GitHub Actions derleme günlükleri herkese açık depoda görünür. Parola, API anahtarı veya imza dosyasını kaynak koda yazmayın.
- APK'yı aynı uygulamanın sonraki sürümüyle güncelleyebilmek için ileride release imza anahtarını güvenli GitHub Secrets olarak eklemek gerekir. Bu ilk debug derlemesi debug imzasıyla yapılır.

## Derleme başarısız olursa

GitHub'da **Actions → başarısız çalışma → Build APK** adımını açıp hata günlüğünü paylaşın. Günlükte gizli değer görünüyorsa paylaşmadan önce silin/karartın.
