# Neslia Casino

[Oyunu Safari veya başka bir tarayıcıda aç](https://kontrolsoft.github.io/neslia-casino/)

Neslia Casino, React, TypeScript, Vite ve Three.js tabanlı, tek oyunculu bir tarayıcı oyunudur. Tüm krediler sanaldır. GitHub Pages yayını statik dosyalardan çalışır.

## Oyun akışı

1. Karakter oluştur, salona gir ve kasadan ücretsiz sanal kredi yükleyerek kartını al.
2. Zemine dokunarak, yön düğmelerini kullanarak veya WASD ile yürü. Kısayollar seçili konuma yürütür.
3. Ruby Classic veya Pearl Reef’e otur, kartı tak, tur bedelini seç ve çevir. Salondaki rulet masaları ve diğer kabinler ortamın bir parçasıdır.
4. Ruby Classic üç makaralıdır. Pearl Reef beş makaralıdır ve altı inciyle Hold & Spin bonusu açılır. Yeni inci kalan deneme sayısını üçe çıkarır, bütün hücreler dolarsa Grand ödenir. Bonus, başlangıçtaki tur bedelini kullanır. Seçilen yeni bedel bir sonraki ücretli turda geçerli olur.

Kart, karakter, bakiye, ayarlar ve yarım kalan bonus tarayıcıdaki `localStorage` içinde `azure-bay-v1` anahtarıyla saklanır. Kayıt site adresine ve tarayıcıya bağlıdır.

## Geliştirmeye devam et

Düzenlenebilir React ve TypeScript dosyaları, proje sahibinden alabileceğin `neslia-casino-source.zip` devir arşivindedir. Depo kökündeki `index.html`, karma adlı JS/CSS dosyaları ve görseller çalışan Pages sürümünün derlenmiş çıktısıdır. Değişiklikleri arşivdeki kaynak dosyalarda yap.

Node.js 24 ile:

```sh
npm ci
npm run dev
npm test
```

| Değişiklik | Başlangıç dosyası |
| --- | --- |
| Tur bedeli, kredi paketleri, makine sonuçları, jackpot ve bonus | `src/game.ts` |
| Karakter, kasa, yürüme, kart, makine kontrolleri ve tarayıcı kaydı | `src/main.tsx` |
| Makara animasyonu, şeritler ve kolon duruşları | `src/Reels.tsx` ve `src/reelMotion.ts` |
| Salon yerleşimi, geçiş rotaları ve hareket sınırları | `src/layout.ts` |
| WebGL sahnesi ve arka plan kabinleri | `src/Scene.tsx` ve `src/Floor.tsx` |
| WebGL kapalıyken çalışan perspektifli salon | `src/WalkFallback.tsx` |
| Kabin görselleri, semboller, stiller ve sesler | `src/MachineArt.tsx`, `src/style.css`, `src/audio.ts` ve `public/` |

Sonuç `game.ts` içinde bir kez üretilir. Tur ve bakiye animasyondan önce kaydedilir, makara şeritleri bu sonuca göre durur. Bonus ve kayıt değişikliklerinde `tests/game.test.mjs` ile başlayıp yenilemede çift kredi hareketi oluşmadığını kontrol et. `tests/layout.test.mjs` yürüme rotalarını, `tests/reels.test.mjs` makara şeritlerini ve yüksek tur bedelini kapsar.

## GitHub Pages’i güncelle

```sh
npm test
npm run build -- --base=./
node scripts/prepare-pages.mjs
```

Betik yeni bir çalışma kopyasında `pages-release/` klasörüne, mevcut dağıtımla aynı düzende statik dosyaları hazırlar. GitHub Pages kaynağı `main` dalının kök dizinidir. Yeni yayın dosyalarını bir commit ile köke aktar. Düzenlenebilir proje kopyasını güncel tut. Önceki sürümün artık kullanılmayan karma adlı JS/CSS dosyalarını aynı değişiklikte kaldırabilirsin.

Yayın tamamlanınca Safari’de giriş, kasadan kart alma, iki makineden birine oturma, makara görselleri ve sayfa yenilemesinden sonra bakiyeyi kontrol et. WebGL kapalı görünümü de kontrol et. Fiziksel iPhone performansı ölçülmedi.

DejaVu Serif yazı tipi lisansı `public/resort-font-license.txt` ve yayın kökündeki `resort-font-license.txt` dosyasında bulunur.
