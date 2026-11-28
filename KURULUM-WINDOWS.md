# Windows'ta Sıfırdan Kurulum ve İlk Yayın

Bu rehber, sitenin Windows bilgisayarda sıfırdan kurulup GitHub Pages'te yayına alınmasını
adım adım anlatır. Aşağıdaki `yusufturkoglu-ai` ifadesini her yerde kendi GitHub kullanıcı adınla değiştir.

> Sürüm bilgileri 28 Kasım 2026 itibarıyla kontrol edildi: Quarto'nun kararlı sürümü 1.11.x, `actions/checkout@v7`, `quarto-dev/quarto-actions@v2` (son sürüm v2.2.0).
> Kurarken her zaman indirme sayfasındaki güncel kararlı sürümü al.

## Neden Quarto?

| İhtiyaç | Quarto | Astro + Starlight |
|---|---|---|
| LaTeX ağırlıklı içerik | Hazır gelir (MathJax/KaTeX), numaralı denklem ve `@eq-` atıfları dahil | Ek remark/rehype eklentileri ve ayar gerekir |
| Python/MATLAB içerik | Python kodu sayfada çalıştırılıp grafiği gömülebilir, MATLAB kodu renklendirilir | Sadece kod gösterimi |
| Şekil/denklem numaralama, çapraz atıf | Yerleşik (`@fig-`, `@eq-`) | Yok, elle yapılır |
| Bakım yükü | Tek program (Quarto), Node.js/npm bağımlılığı yok | Node.js + npm paketleri, düzenli güncelleme ister |
| Türkçe arayüz | `lang: tr` ile | Var |
| PDF ders notu çıktısı | Aynı dosyadan PDF alınabilir | Yok |
| Uzun vadeli büyüme | Website → kitap/ders (book) projesine genişler | Dokümantasyon için çok iyi |

Starlight hız ve modern arayüz açısından güçlü, ama bu site matematik, çözümlü örnek ve
mühendislik hesabı ağırlıklı olacağı için Quarto daha az ayarla daha çok şey veriyor.

---

## 1. GitHub hesabı

Hesabın yoksa <https://github.com/signup> adresinden aç. Kullanıcı adın sitenin adresi olacak:
`https://yusufturkoglu-ai.github.io`.

## 2. Git'i kur

1. <https://git-scm.com/downloads/win> adresinden "Git for Windows" kurulum dosyasını indir ve kur.
   Varsayılan seçenekler uygundur. (Alternatif: PowerShell'de `winget install --id Git.Git -e`)
2. Kurulumdan sonra **PowerShell**'i aç ve kendini tanıt:

```powershell
git --version
git config --global user.name "İsmail Türkoğlu"
git config --global user.email "github-epostan@ornek.com"
git config --global init.defaultBranch main
git config --global core.autocrlf true
```

## 3. VS Code'u kur

1. <https://code.visualstudio.com/> adresinden indir ve kur. Kurulumda
   "Add to PATH" ve "Open with Code" seçeneklerini işaretle.
   (Alternatif: `winget install --id Microsoft.VisualStudioCode -e`)
2. VS Code'da sol menüden **Extensions** (Ctrl+Shift+X) aç, **Quarto** eklentisini kur
   (yayıncı: Quarto). Önizleme, renklendirme ve denklem önizlemesi sağlar.

## 4. Quarto'yu kur

1. <https://quarto.org/docs/download/> adresinden **Windows** için kararlı sürümün `.msi`
   dosyasını indir ve kur.

   > ⚠️ **Windows kullanıcı adında Türkçe karakter varsa** (ör. `C:\Users\İsmail`), `.msi`
   > Quarto'yu bu klasörün altına kurar ve `quarto check` "Non-ASCII characters in Quarto path"
   > hatası verir. Bu durumda `.msi` yerine şunu yap:
   > 1. <https://github.com/quarto-dev/quarto-cli/releases/latest> sayfasından `quarto-<sürüm>-win.zip` indir.
   > 2. `C:\quarto` klasörüne çıkar (`C:\quarto\bin\quarto.exe` oluşmalı).
   > 3. PowerShell'de PATH'e ekle:
   >    `[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";C:\quarto\bin", "User")`
2. PowerShell'i kapatıp yeniden aç ve kontrol et:

```powershell
quarto --version
quarto check
```

`quarto check` içinde Python/Jupyter veya LaTeX eksik uyarısı görmen normaldir; site için gerekmez.

**İsteğe bağlı, Python kodunu sayfada çalıştırmak istersen:** <https://www.python.org/downloads/>
adresinden Python kur ("Add python.exe to PATH" işaretli), sonra:

```powershell
py -m pip install jupyter matplotlib numpy
```

`_quarto.yml` içindeki `freeze: auto` ayarı sayesinde hesaplama yalnızca senin bilgisayarında
yapılır ve sonuç `_freeze/` klasörüne kaydedilir. Bu klasörü de commit'lemelisin; GitHub
Actions Python kurmadan yayınlar.

## 5. GitHub'da repo aç

1. <https://github.com/new> adresine git.
2. **Repository name:** tam olarak `yusufturkoglu-ai.github.io`
3. **Public** seç.
4. README, .gitignore ve lisans **ekleme** (dosyalar bizde hazır).
5. **Create repository**.
6. Repoda **Settings → Actions → General → Workflow permissions** bölümünde
   **Read and write permissions** seç, **Save**. (Yayın iş akışı `gh-pages` dalına yazabilsin diye.)

## 6. Dosyaları bilgisayarına yerleştir

1. `C:\site\yusufturkoglu-ai.github.io` klasörünü oluştur. Yolda Türkçe karakter ve boşluk olmasın
   (kullanıcı klasörün `İsmail` gibi Türkçe karakter içeriyorsa `Belgeler` altını kullanma).
2. Bu iskeletteki tüm dosya ve klasörleri (`.github` ve `.vscode` dahil) içine kopyala.
3. Klasörü VS Code'da aç (**File → Open Folder**).
4. Ad, GitHub kullanıcı adı ve adresler dosyalara zaten işlendi; değiştirmen gereken bir şey yok.

## 7. Yerel önizleme

VS Code'da **Terminal → New Terminal** aç:

```powershell
quarto preview
```

Tarayıcıda site açılır. Dosyayı kaydettikçe sayfa kendini yeniler. Durdurmak için `Ctrl+C`.

## 8. İlk gönderim (push)

```powershell
git init
git add .
git commit -m "Site iskeleti: Quarto yapılandırması, şablonlar ve yayın iş akışı"
git branch -M main
git remote add origin https://github.com/yusufturkoglu-ai/yusufturkoglu-ai.github.io.git
git push -u origin main
```

İlk `push` sırasında tarayıcıda GitHub girişi istenir (Git Credential Manager). Onayla.

Bu ilk push, **Actions** sekmesinde bir iş akışı başlatır. `gh-pages` dalı henüz olmadığı
için başarısız olabilir; bu normaldir, bir sonraki adım bunu düzeltir.

## 9. Tek seferlik yerel yayın

Quarto'nun resmi belgesi, Actions'ın çalışması için bir kez yerelden yayın yapılmasını ister.
Bu komut `gh-pages` dalını ve `_publish.yml` dosyasını oluşturur:

```powershell
quarto publish gh-pages
```

Soruya `Y` ile cevap ver. Ardından oluşan `_publish.yml` dosyasını gönder:

```powershell
git add _publish.yml
git commit -m "gh-pages yayın ayarı eklendi"
git push
```

## 10. GitHub Pages kaynağını ayarla

Kullanıcı sitelerinde (`yusufturkoglu-ai.github.io`) bu ayar elle yapılmalı:

**Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `gh-pages` / `(root)` → Save.**

Birkaç dakika sonra site `https://yusufturkoglu-ai.github.io` adresinde yayında olur.

## 11. Bundan sonra günlük akış

```powershell
quarto preview                      # yazarken önizle
git add .
git commit -m "Yeni ders notu: Kirchhoff yasaları"
git push                            # Actions siteyi derleyip yayınlar
```

Yayın durumunu repodaki **Actions** sekmesinden izleyebilirsin.

## Sorun çıkarsa

- **Actions'ta "Permission denied" / 403:** 5. adımın 6. maddesindeki izni kontrol et.
- **Site güncellenmiyor:** Actions'ta son çalışmanın yeşil olduğunu ve Pages kaynağının `gh-pages` olduğunu kontrol et.
- **Python içeren sayfa Actions'ta hata veriyor:** Sayfayı yerelde `quarto render` ile derle ve `_freeze/` klasörünü commit'le.
- **`quarto` komutu bulunamadı:** PowerShell'i/VS Code'u kapatıp yeniden aç; olmazsa Quarto'yu yeniden kur.

## Kaynaklar

- Quarto GitHub Pages belgesi: <https://quarto.org/docs/publishing/github-pages.html>
- Quarto indirme: <https://quarto.org/docs/download/>
- quarto-actions: <https://github.com/quarto-dev/quarto-actions>
- GitHub Pages belgeleri: <https://docs.github.com/pages>
