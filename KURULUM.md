# Tetris Çevrimdışı Android APK Oluşturma

Bu proje, `app/src/main/assets/tetris.html` dosyasını tam ekran, çevrimdışı ve internet izni gerektirmeyen bir Android uygulamasına paketlemek için hazırlanmıştır.

## Yöntem 1: Android Studio (En Kolay)
1. Bu klasörü bilgisayarında çıkar.
2. **Android Studio**'yu aç → **Open** seçeneğiyle bu klasörü seç.
3. Gradle senkronizasyonu tamamlanınca üst menüden:
   **Build → Build Bundle(s) / APK(s) → Build APK(s)** yolunu izle.
4. Oluşan APK şu klasörde yer alır:
   `app/build/outputs/apk/debug/app-debug.apk`
5. `app-debug.apk` dosyasını telefonuna atıp dokunarak kur.

## Yöntem 2: Bilgisayara Program Kurmadan (GitHub Actions)
1. Bu klasörün içindeki tüm dosyaları yeni bir GitHub deposuna yükle.
2. GitHub'da **Actions** sekmesine gir → **Build Android APK** iş akışının tamamlanmasını bekle.
3. İş akışı bittiğinde **Artifacts → tetris-offline-apk** bölümünden hazır APK dosyasını indir ve telefonuna kur.
