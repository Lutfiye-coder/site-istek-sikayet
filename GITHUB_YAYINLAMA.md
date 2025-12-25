# GitHub'a Yayınlama Talimatları

## Yöntem 1: GitHub Desktop (Önerilen - Daha Kolay)

1. **GitHub Desktop İndir ve Kur**
   - https://desktop.github.com/ adresine git
   - İndir ve kur

2. **GitHub Hesabı ile Giriş Yap**
   - GitHub Desktop'ı aç
   - GitHub hesabınla giriş yap

3. **Repository Ekle**
   - File > Add Local Repository
   - Bu klasörü seç: `C:\Users\CASPER\Documents\site-proje\site_istek_sikayet`
   - "Add repository" butonuna tıkla

4. **İlk Commit**
   - Sol panelde değişiklikleri gör
   - Alt kısımda commit mesajı yaz: "İlk commit - Site İstek/Şikayet Yönetim Sistemi"
   - "Commit to main" butonuna tıkla

5. **GitHub'a Yayınla**
   - Sol altta "Publish repository" butonuna tıkla
   - Repository adını belirle (örn: `site-istek-sikayet`)
   - "Keep this code private" seçeneğini istersen işaretle
   - "Publish repository" butonuna tıkla

## Yöntem 2: Komut Satırı (Git Kurulumu Gerekli)

### Adım 1: Git Kurulumu
1. https://git-scm.com/download/win adresine git
2. Git'i indir ve kur
3. Kurulum sırasında varsayılan ayarları kabul et
4. Terminali (PowerShell) kapat ve yeniden aç

### Adım 2: Git Repository Oluştur
```bash
git init
git add .
git commit -m "İlk commit - Site İstek/Şikayet Yönetim Sistemi"
```

### Adım 3: GitHub'da Repository Oluştur
1. https://github.com/new adresine git
2. Repository adını belirle (örn: `site-istek-sikayet`)
3. Public veya Private seç
4. "Initialize this repository with a README" seçeneğini **İŞARETLEME**
5. "Create repository" butonuna tıkla

### Adım 4: Local Repository'yi GitHub'a Bağla
GitHub'da oluşturduğun repository sayfasında gösterilen komutları kullan:
```bash
git remote add origin https://github.com/KULLANICI_ADIN/site-istek-sikayet.git
git branch -M main
git push -u origin main
```

**Not:** `KULLANICI_ADIN` yerine kendi GitHub kullanıcı adını yaz.

## Önemli Notlar

- `.gitignore` dosyası zaten mevcut ve `node_modules`, `dist`, `.firebase` gibi klasörleri ignore ediyor
- Firebase yapılandırma dosyaları (`firebase.json`, `.firebaserc`) `.gitignore`'da, bu yüzden yayınlanmayacak
- Eğer Firebase yapılandırma dosyalarını da paylaşmak istersen, `.gitignore` dosyasından ilgili satırları kaldır

## Sonraki Adımlar

Repository yayınlandıktan sonra:
- Kod değişikliklerini commit ve push yaparak güncelleyebilirsin
- GitHub'da README.md dosyası otomatik görünecek
- İstersen GitHub Pages veya başka bir hosting servisi ile projeyi canlıya alabilirsin

