# 🚀 Hızlı Başlangıç Rehberi

## ⚠️ ÖNEMLİ: İlk Kullanıcıları Oluşturmanız Gerekiyor!

Giriş yapabilmek için önce kullanıcı hesaplarını oluşturmanız gerekiyor.

## 📝 Adım 1: Test Hesaplarını Oluşturma

### En Kolay Yöntem (Önerilen)

1. **Tarayıcıda şu adrese gidin:**
   ```
   http://localhost:5173/create-users
   ```

2. **"Tüm Hesapları Oluştur"** butonuna tıklayın

3. Tüm hesaplar otomatik olarak oluşturulacak (yaklaşık 10-15 saniye)

4. Oluşturma tamamlandıktan sonra giriş sayfasına dönün

### Alternatif: Giriş Sayfasından

1. Giriş sayfasında **"🚀 Test Hesapları Oluştur"** linkine tıklayın
2. Aynı sayfaya yönlendirileceksiniz

## 📋 Adım 2: Giriş Yapma

Hesaplar oluşturulduktan sonra aşağıdaki hesaplardan biriyle giriş yapabilirsiniz:

### 🏠 Site Sakini
- **Email:** `sakin1@site.com`
- **Şifre:** `Sakin123!`

### 👨‍💼 Yönetici
- **Email:** `admin@site.com`
- **Şifre:** `Admin123!`

### 👷 Personel (Elektrik)
- **Email:** `elektrik@site.com`
- **Şifre:** `Elektrik123!`

**Tüm hesaplar için:** `KULLANICI_HESAPLARI_LISTESI.md` dosyasına bakın

## ✅ Kontrol Listesi

- [ ] Firebase yapılandırması tamamlandı (`src/firebase/config.js`)
- [ ] Firebase Authentication etkinleştirildi (Email/Password)
- [ ] Firestore Database oluşturuldu
- [ ] Test hesapları oluşturuldu (`/create-users` sayfasından)
- [ ] Giriş yapıldı ve dashboard görüntülendi

## 🔍 Sorun Giderme

### "Giriş başarısız" hatası

**Neden:** Hesaplar henüz oluşturulmamış

**Çözüm:**
1. `http://localhost:5173/create-users` adresine gidin
2. "Tüm Hesapları Oluştur" butonuna tıklayın
3. Hesaplar oluşturulduktan sonra tekrar giriş yapmayı deneyin

### "Kullanıcı bulunamadı" hatası

**Neden:** Hesap Firebase Authentication'da yok

**Çözüm:**
1. `/create-users` sayfasından hesabı tekrar oluşturun
2. Veya `/register` sayfasından manuel olarak oluşturun

### "Email veya şifre hatalı" hatası

**Kontrol edin:**
- Email adresinin doğru yazıldığından emin olun
- Şifrenin doğru yazıldığından emin olun (büyük/küçük harf duyarlı)
- Şifre listesini kontrol edin: `KULLANICI_HESAPLARI_LISTESI.md`

### Firebase yapılandırması hatası

**Çözüm:**
1. `src/firebase/config.js` dosyasını açın
2. Firebase Console'dan yapılandırma bilgilerini kontrol edin
3. Tüm alanların doldurulduğundan emin olun

## 🎯 Sonraki Adımlar

1. ✅ Hesapları oluşturun
2. ✅ Giriş yapın
3. ✅ Sistemi test edin:
   - Site sakini olarak istek oluşturun
   - Yönetici olarak istekleri görüntüleyin ve atayın
   - Personel olarak atanan talepleri güncelleyin

## 📞 Yardım

Sorun yaşıyorsanız:
1. Tarayıcı konsolunu açın (F12) ve hata mesajlarını kontrol edin
2. `KULLANICI_HESAPLARI_LISTESI.md` dosyasına bakın
3. Firebase Console'da Authentication ve Firestore'u kontrol edin

