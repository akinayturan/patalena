# Patalena — Otomatik Saksı Sulama Sistemi

Ekin Ön Kuluçka Merkezi Girişimcilik Proje Yarışması başvuru projesi olan
**Otomatik Saksı Sulama Sistemi**'ni tanıtan, derleme gerektirmeyen (build'siz)
statik tanıtım sitesi.

## İçerik

- Proje özeti, yöntemi (C# arayüz, Android uygulaması, Arduino + RTC, sensör, pompa, solenoid vanalar)
- Özgünlük ve pazar analizleri
- Ekip bilgisi ve Ekin Ön Kuluçka Merkezi süreç broşürü

## Yerelde çalıştırma

Herhangi bir derleme adımı yoktur; statik dosyalar `index.html`, `css/`, `js/` ve `assets/` altındadır:

```bash
npx serve .
# veya
python3 -m http.server 8000
```

## Vercel'e dağıtım

```bash
npx vercel deploy --prod
```
