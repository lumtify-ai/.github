# lumtify-ai/.github

Bu depo, [github.com/lumtify-ai](https://github.com/lumtify-ai) organizasyon sayfasında görünen profili tutar.

| Dosya | İçerik |
|---|---|
| `profile/README.md` | Organizasyon sayfasında gösterilen metin (İngilizce, altında açılır Türkçe bölüm) |
| `profile/assets/banner.png` | Başlık görseli (2560×800) |
| `banner-src/banner.html` | Banner'ın kaynağı; metni ya da şemayı değiştirmek için bunu düzenleyin |

## Banner'ı yeniden üretmek

`banner-src/banner.html` dosyasını düzenledikten sonra başsız bir Chromium tarayıcıyla 2x çözünürlükte ekran görüntüsü alın:

```bash
msedge --headless=new --hide-scrollbars --force-device-scale-factor=2 \
  --window-size=1280,400 --virtual-time-budget=8000 \
  --screenshot=profile/assets/banner.png banner-src/banner.html
```

Yazı tipleri (Space Grotesk, Inter, IBM Plex Mono) Google Fonts'tan yüklenir; renkler lumtify.com'un koyu temasıyla aynıdır.
