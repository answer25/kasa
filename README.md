# Kasa Defteri

Android WebView uygulaması; günlük giriş ve çıkışları cihazda saklar.

Önceki APK farklı bir imzayla dağıtıldığı için güncel uygulama telefona
`Kasa Defteri (Yeni)` adıyla ayrı kurulur. Eski uygulama ve kayıtları korunur;
yeni uygulamanın kayıtları eskisinden ayrı ve başlangıçta boştur.

## APK oluşturma

GitHub deposundaki **Actions** sekmesinden **APK Derle** iş akışını çalıştırın.
İşlem tamamlandığında çalışmanın **Artifacts** bölümünden `KasaDefteri-apk`
dosyasını indirin ve içindeki `app-debug.apk` dosyasını Android telefona kurun.

Yerel derleme için Android SDK (API 35), JDK 17 ve Gradle 8.9 gerekir:

```sh
gradle assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`
