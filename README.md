# Dârü'l-Fünûn — Kişisel Web Sitesi

Projelerim, fikirlerim ve ders notlarım. [Quarto](https://quarto.org) ile yazılır,
GitHub Actions ile GitHub Pages'e otomatik yayınlanır.

## Klasör yapısı

```
_quarto.yml               Site ayarları (menü, tema, LaTeX, dil)
index.qmd                 Ana sayfa
projeler/                 Projeler (her proje kendi klasöründe: <alan>/<proje>/index.qmd)
  aviyonik/ elektronik/ yapay-zeka/
egitim/                   Ders notları (NN-konu.qmd, şekiller sekiller/ altında)
  devre-analizi/ elektronik/ kontrol/
fikirler/                 Kısa notlar (YYYY-AA-GG-baslik.qmd)
hakkimda/                 Hakkımda sayfası
_sablonlar/               Proje ve ders notu şablonları (yayınlanmaz)
.github/workflows/        Otomatik yayın
```

## Günlük kullanım

```bash
quarto preview            # yerel önizleme (http://localhost:...)
git add .
git commit -m "Yeni ders notu: ..."
git push                  # birkaç dakika içinde site güncellenir
```

## Yeni içerik ekleme

- **Proje:** `_sablonlar/proje-sablonu.qmd` dosyasını `projeler/<alan>/<proje-adi>/index.qmd` olarak kopyala.
- **Ders notu:** `_sablonlar/ders-notu-sablonu.qmd` dosyasını `egitim/<konu>/NN-konu-adi.qmd` olarak kopyala.
- **Fikir:** `fikirler/YYYY-AA-GG-baslik.qmd` oluştur.

`draft: true` olan sayfalar yayınlanmaz.

## Lisans

İçerik [CC BY 4.0](LICENSE.md) ile lisanslıdır.
