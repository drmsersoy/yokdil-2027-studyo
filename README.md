# YÖKDİL 2027 Akademik Ajan Stüdyosu

YÖKDİL 2027/1 (Şubat 2027) hazırlığı için tek dosyalık web uygulaması:
8 hazır günlük modül (48 akademik kelime), 5 aşamalı ajan akışı (kelime → harf doldurma → gramer → paragraf → soru),
8 haftalık yol haritası, akşam SM-2 tekrarı ve Gemini ile yeni modül üretimi.

**Canlı adres:** https://drmsersoy.github.io/yokdil-2027-studyo/

## Kullanım

| Cihaz | Nasıl |
|---|---|
| Laptop | Canlı adresi Chrome/Edge'de açın. Adres çubuğundaki "Uygulamayı yükle" simgesiyle masaüstü uygulaması gibi kurabilirsiniz. |
| Android | Canlı adresi Chrome'da açın → ⋮ menü → **Ana ekrana ekle / Uygulamayı yükle**. Bir kez açıldıktan sonra çevrimdışı da çalışır (AI üretici hariç). |

## AI Ders Üretici

"AI Ders Üretici" sekmesine kendi Gemini API anahtarınızı girin (ücretsiz: https://aistudio.google.com/apikey).
Anahtar yalnızca o cihazın tarayıcısında saklanır; bu depoya ve dışa aktarılan yedeğe girmez.

## API'siz yol: modülü sohbetten yapıştırma

Anahtar kullanmak istemezseniz ya da kota dolduysa:
1. "AI Ders Üretici" sekmesinde konu, alan, seviye ve temayı seçin.
2. **İstemi Kopyala**'ya basın; metni Gemini, Claude ya da ChatGPT sohbetine yapıştırın.
3. Sohbetin verdiği JSON yanıtının tamamını **Modülü Sohbetten Yapıştır** kutusuna yapıştırıp **Modülü Ekle**'ye basın.

Yanıttaki açıklama metni ve ```json işaretleri kendiliğinden ayıklanır; birden çok modül içeren bir JSON dizisi de kabul edilir.

## İlerlemeyi cihazlar arasında taşıma

İlerleme her cihazın tarayıcısında ayrı tutulur. "AI Ders Üretici" sekmesindeki
**Dışa Aktar** ile `.json` yedeği alın, diğer cihazda **İçe Aktar** ile yükleyin.

## Dosyalar

- `index.html` – uygulamanın tamamı
- `manifest.webmanifest`, `sw.js`, `icon*.{svg,png}` – Android'e kurulum ve çevrimdışı çalışma
