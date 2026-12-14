# Gazetecilik ve Editörlük Portfolyosu

Statik site (HTML + CSS + JavaScript). Sunucu, veritabanı ya da ücretli servis gerektirmez.

## Dosyalar
- `index.html` — Sayfa iskeleti ve SEO / paylaşım etiketleri
- `style.css` — Tüm görünüm (renkler en üstteki `:root` bölümünde)
- `script.js` — Verileri sayfaya yerleştirir (değiştirmenize gerek yok)
- `data.js` — **Sizin düzenleyeceğiniz tek dosya**: ad, tanıtım metni, iletişim, kategoriler, haberler
- `assets/` — Kendi görsellerinizi (ör. paylaşım görseli `og-image.jpg`) koyabileceğiniz klasör

## Yeni haber ekleme
`data.js` içindeki `ARTICLES` listesine, son kaydın `}` işaretinden sonra virgül koyup şunu ekleyin:

    {
      title: "Haber başlığı",
      url: "https://...",
      image: "https://...",
      date: "2026-12-14",
      publisher: "Yayın kuruluşu",
      category: "Dünya",
      description: "Kısa açıklama (isteğe bağlı)"
    }

`category`, `CATEGORIES` listesindeki yazımla birebir aynı olmalı.
