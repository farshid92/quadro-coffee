# Quadro Coffee web sitesi: teslim notları

İşletme sahibi için kısa özet. Teknik ayrıntılar `README.md` ve `docs/cms-setup.md` dosyalarında.

## Site

- **Adres:** https://quadrocoffee.com (alan adı bağlanana kadar: https://quadro-coffee.farshidcheraghchian.workers.dev)
- **Diller:** Türkçe (`/`) ve İngilizce (`/en/`). Tam menü sayfası: `/menu/`
- Sitede her sayfada WhatsApp düğmesi ve telefon bağlantısı var.

## İçeriği kendiniz değiştirmek

**Giriş:** Tarayıcıda `quadrocoffee.com/admin` adresini açın → **GitHub ile Giriş Yap**. Bilgisayarda ve telefonda çalışır.

Değiştirebilecekleriniz:

| Bölüm | Neler |
|---|---|
| Etkinlikler | Maç gösterimleri ve canlı müzik geceleri (tarih, saat, takımlar, ad, fotoğraf) |
| Menü ve fiyatlar | Ürün adları, fiyatlar, fotoğraflar, yeni ürün, ürünü gizlemek |
| Çalışma saatleri ve iletişim | Saatler, telefon, WhatsApp, Instagram, Facebook, adres, harita bağlantısı |
| Ana sayfa yazıları | İlk ekrandaki yazılar ve öğrenci indirimi metinleri (Türkçe ve İngilizce) |

**Kaydetmek:** Sağ üstteki **Kaydet** düğmesine basın. Değişiklik 1–2 dakika içinde sitede görünür.

**Bazı ipuçları:**
- **Fiyat:** sadece rakam yazın, örneğin `240`. İki boy için: `190 / 210`.
- **Ürünü geçici olarak kaldırmak:** ürünü açın → **Sitede gizle** → Kaydet.
- **Saatler:** her gün için `08:00-23:00` gibi yazın; kapalı günler için `Kapalı`.
- **Etkinlikler:** geçmiş etkinlikleri silmenize gerek yok; site her zaman sıradakini gösterir. Maç listesi 29 Aralık'ta bitiyor: Ocak maçlarını ekleyin, yoksa maç bölümü boş kalır.
- **Fotoğraf:** telefonla çekilmiş fotoğraf yeterli; site otomatik küçültür.
- **Hata yapmaktan korkmayın:** her kayıt saklanır ve geri alınabilir.

Tasarım ve sayfa düzeni bu panelden değiştirilemez; bunun için Farshid'e yazın.

## Hesaplar

| Ne | Nerede | Kimde |
|---|---|---|
| Sitenin dosyaları | GitHub: github.com/farshid92/quadro-coffee | Farshid (sizin GitHub hesabınızın düzenleme izni var) |
| Barındırma (hosting) | Cloudflare | Farshid'in Cloudflare hesabı |
| Alan adı (quadrocoffee.com) | Cloudflare | Her yıl yenilenir |
| Ziyaretçi sayıları | Cloudflare Web Analytics (çerezsiz) | İstediğinizde Farshid paylaşır |

Şifreler ve gizli anahtarlar bu dosyada ve sitenin kodunda yok.

## Kime yazmalı

**Farshid Chian** (siteyi yapan)
- GitHub: https://github.com/farshid92
- WhatsApp / telefon: TODO: Farshid's number

Şunlar için yazın: tasarım değişikliği, yeni bölüm veya sayfa, panele giriş sorunu, sitede bir şey yanlış görünüyorsa.

---

## For the next developer (English)

- Stack, file map and how to run it: `README.md`. Editor set-up and its quirks: `docs/cms-setup.md`. Client brief and open items: `brief.md`.
- Hosting: Cloudflare Worker `quadro-coffee` with static assets, auto-deployed from `main`. The editor's GitHub sign-in runs on a second Worker, `sveltia-cms-auth`; its OAuth client secret is stored only in that Worker's settings.
- Build variable: `PUBLIC_CF_ANALYTICS_TOKEN` (Cloudflare Web Analytics). See `.env.example`.
