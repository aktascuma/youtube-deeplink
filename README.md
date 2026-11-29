# YouTube Deep Link Dönüştürücü

YouTube **video**, **Shorts**, **embed** ve **kanal** bağlantılarını Instagram, Facebook veya WhatsApp gibi uygulama içi tarayıcılara takılmadan doğrudan **YouTube mobil uygulamasında** açılan derin bağlantılara (Deep Link) dönüştüren, tek dosyalık ve sıfır bağımlılıklı web aracı.

> **Canlı Demo:** *(GitHub Pages'i etkinleştirdikten sonra buraya kendi `https://KULLANICI_ADINIZ.github.io/REPO_ADINIZ/` adresinizi ekleyin)*

---

## Özellikler

- **Akıllı Link Ayrıştırma (Regex):**
  - Standart video (`youtube.com/watch?v=...`)
  - Kısaltılmış (`youtu.be/...`)
  - YouTube Shorts (`youtube.com/shorts/...`)
  - Embed & Canlı Yayın (`/embed/...`, `/live/...`)
  - Kanal (`youtube.com/@kullaniciadi` ve `youtube.com/channel/UC...`)
- **3 Farklı Çıktı Formatı:**
  1. **Evrensel Mobil Deep Link (`vnd.youtube://`)** — iOS ve Android cihazlarda doğrudan uygulamayı tetikler.
  2. **Android Intent Linki (`intent://...`)** — Instagram / Facebook uygulama içi tarayıcılarından çıkıp YouTube uygulamasını açar.
  3. **Akıllı Yönlendirme Linki (`?open=...`)** — Cihazın `userAgent` bilgisini kontrol eder:
     - **Android:** Doğrudan Android Intent bağlantısına yönlendirir.
     - **iOS (iPhone / iPad):** `vnd.youtube://` dener; uygulama yüklü değilse **1.5 saniye** sonra normal web adresine düşer.
     - **Masaüstü:** Doğrudan YouTube web sayfasını açar.
- **1000+ Kayıt Desteği (`IndexedDB`):** Oluşturulan linkler kısa isimleriyle birlikte tarayıcıda saklanır, aranabilir ve tek tek veya topluca silinebilir.
- **Tıkla & Kopyala:** Üretilen veya kaydedilen herhangi bir bağlantıya tıklandığında anında panoya kopyalanır.
- **Sıfır Bağımlılık:** Tek bir `index.html` dosyasıdır; derleme (`npm`, `build` vb.) veya arka uç sunucusu gerektirmez.

---

## Kurulum ve Kullanım

1. Bu depoyu klonlayın veya `index.html` dosyasını indirin.
2. Doğrudan tarayıcıda açabilir ya da **GitHub Pages** üzerinden ücretsiz yayınlayabilirsiniz.
3. Üstteki kutuya YouTube bağlantısını (ve isteğe bağlı kısa ismini) girip **Dönüştür & Kaydet** butonuna basın.

---

## Katkıda Bulunma ve Lisans

Bu projeyi dilediğiniz gibi düzenleyebilir, kendi markanıza veya ihtiyacınıza göre özelleştirebilirsiniz.
<!-- Buraya kendi iletişim bilgilerinizi veya lisans tercihinizi (örn. MIT) ekleyebilirsiniz. -->
