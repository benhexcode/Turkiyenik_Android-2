# Turkiyenik Android

Android uygulaması. APK Builder ile derlendi ve yüklendi.

| Bilgi | Değer |
|---|---|
| Paket adı | `com.turkiyenik.app` |
| Sürüm | `1.5` |
| Minimum Android SDK | `24` |

## APK indir

[Son sürümü indir](https://github.com/benhexcode/Turkiyenik_Android-2/releases/latest)

## Otomatik build

Her `main` push'unda GitHub Actions APK üretir: **Actions** sekmesinde son çalışmanın *Artifacts* bölümünden indirilebilir.

## Derleme

```bash
./gradlew assembleRelease bundleRelease
```

Ya da projeyi Android Studio ile açıp **Run** ile çalıştırın.
