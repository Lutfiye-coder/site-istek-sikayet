# 🔥 Firebase Yapılandırma Adımları

## ⚠️ ÖNEMLİ: Bu adımları tamamlamadan sistem çalışmayacaktır!

## 📋 Adım Adım Yapılandırma

### 1️⃣ Firebase Projesi Oluşturma

1. **Firebase Console'a gidin**: https://console.firebase.google.com/
2. **"Add project"** (Proje Ekle) butonuna tıklayın
3. Proje adını girin (örn: `site-istek-sikayet`)
4. Google Analytics'i atlayabilirsiniz (isteğe bağlı)
5. **"Create project"** (Proje Oluştur) butonuna tıklayın
6. Birkaç saniye bekleyin

### 2️⃣ Web Uygulaması Ekleme

1. Proje oluşturulduktan sonra ana sayfada **"Web" (</>)** ikonuna tıklayın
2. Uygulama adını girin: `Site Yönetim Sistemi`
3. **"Register app"** (Uygulamayı Kaydet) butonuna tıklayın
4. **Yapılandırma bilgilerini kopyalayın** - Şu formatta görünecek:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
}
```

### 3️⃣ Yapılandırmayı Projeye Ekleme

1. Projenizde `src/firebase/config.js` dosyasını açın
2. Firebase Console'dan kopyaladığınız bilgileri yapıştırın
3. **Dosyayı kaydedin** (Ctrl+S)

**Örnek:**
```javascript
const firebaseConfig = {
  apiKey: "AIzaSyAbCdEfGhIjKlMnOpQrStUvWxYz1234567",
  authDomain: "site-istek-sikayet.firebaseapp.com",
  projectId: "site-istek-sikayet",
  storageBucket: "site-istek-sikayet.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef123456"
}
```

### 4️⃣ Authentication'ı Etkinleştirme

1. Firebase Console'da sol menüden **"Authentication"** seçin
2. **"Get started"** (Başlayın) butonuna tıklayın
3. **"Sign-in method"** (Giriş yöntemi) sekmesine gidin
4. **"Email/Password"** satırını bulun ve tıklayın
5. **"Enable"** (Etkinleştir) toggle'ını açın
6. **"Save"** (Kaydet) butonuna tıklayın

### 5️⃣ Firestore Database'i Etkinleştirme

1. Sol menüden **"Firestore Database"** seçin
2. **"Create database"** (Veritabanı oluştur) butonuna tıklayın
3. **"Start in test mode"** (Test modunda başlat) seçin
4. Veritabanı konumunu seçin (örn: `europe-west1`)
5. **"Enable"** (Etkinleştir) butonuna tıklayın

### 6️⃣ Firestore Kurallarını Ayarlama

1. Firestore Database sayfasında **"Rules"** (Kurallar) sekmesine gidin
2. Aşağıdaki kuralları yapıştırın:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    match /requests/{requestId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update: if request.auth != null && (
        resource.data.residentId == request.auth.uid ||
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin' ||
        resource.data.assignedTo == request.auth.uid
      );
    }
    match /requestUpdates/{updateId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
    }
    match /dues/{dueId} {
      allow read: if request.auth != null && (
        resource.data.residentId == request.auth.uid ||
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin'
      );
      allow write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
  }
}
```

3. **"Publish"** (Yayınla) butonuna tıklayın

### 7️⃣ İlk Kullanıcıyı Oluşturma

**Yöntem A: Web Arayüzünden (Önerilen)**

1. Tarayıcıda `http://localhost:5173/register` adresine gidin
2. Formu doldurun:
   - Email: `admin@site.com`
   - Şifre: Güçlü bir şifre (örn: `Admin123!`)
   - Kullanıcı Tipi: **Yönetici**
3. **"Kayıt Ol"** butonuna tıklayın
4. Giriş sayfasına yönlendirileceksiniz

## ✅ Kontrol Listesi

Yapılandırmayı tamamladıktan sonra kontrol edin:

- [ ] Firebase projesi oluşturuldu
- [ ] Web uygulaması eklendi ve yapılandırma bilgileri kopyalandı
- [ ] `src/firebase/config.js` dosyası güncellendi (YOUR_API_KEY gibi placeholder'lar değiştirildi)
- [ ] Authentication etkinleştirildi (Email/Password)
- [ ] Firestore Database oluşturuldu
- [ ] Firestore kuralları ayarlandı ve yayınlandı
- [ ] İlk kullanıcı oluşturuldu

## 🎯 Sonraki Adımlar

1. **Tarayıcıyı yenileyin** (F5 veya Ctrl+R)
2. `/login` sayfasına gidin
3. Oluşturduğunuz kullanıcı ile giriş yapın
4. Sistem hazır! 🎉

## ❓ Sorun Giderme

### "Firebase yapılandırması eksik" hatası

**Çözüm:**
1. `src/firebase/config.js` dosyasını açın
2. Tüm `YOUR_API_KEY`, `YOUR_AUTH_DOMAIN` gibi placeholder'ların Firebase Console'dan kopyaladığınız gerçek değerlerle değiştirildiğinden emin olun
3. Dosyayı kaydedin
4. Tarayıcıyı yenileyin

**Kontrol:**
- Tarayıcı konsolunu açın (F12)
- "✅ Firebase başarıyla yapılandırıldı!" mesajını görmelisiniz
- Eğer "⚠️ Firebase yapılandırması eksik!" görüyorsanız, yapılandırmayı tekrar kontrol edin

### "Kullanıcı bulunamadı" hatası

**Çözüm:**
1. Firebase Console > Authentication > Users
2. Kullanıcının oluşturulduğundan emin olun
3. Firestore Database > Data > users koleksiyonunda kullanıcı dokümanının olduğundan emin olun

### Firestore hataları

**Çözüm:**
1. Firestore kurallarının doğru yapıştırıldığından emin olun
2. "Publish" butonuna tıkladığınızdan emin olun
3. Tarayıcıyı yenileyin

## 📞 Yardım

Sorun yaşıyorsanız:
1. Tarayıcı konsolunu açın (F12) ve hata mesajlarını kontrol edin
2. `FIREBASE_HIZLI_KURULUM.md` dosyasına bakın
3. Firebase Console'da proje ayarlarını kontrol edin

