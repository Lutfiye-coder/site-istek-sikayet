# Firebase Hızlı Kurulum Rehberi

## ⚡ Hızlı Başlangıç (5 Dakika)

### 1. Firebase Projesi Oluşturma

1. **Firebase Console'a gidin**: https://console.firebase.google.com/
2. **"Add project"** (Proje Ekle) butonuna tıklayın
3. Proje adını girin: `site-istek-sikayet` (veya istediğiniz bir isim)
4. Google Analytics'i **atlayabilirsiniz** (isteğe bağlı)
5. **"Create project"** (Proje Oluştur) butonuna tıklayın
6. Birkaç saniye bekleyin, proje oluşturulacak

### 2. Web Uygulaması Ekleme

1. Proje oluşturulduktan sonra, ana sayfada **"Web" (</>)** ikonuna tıklayın
2. Uygulama adını girin: `Site Yönetim Sistemi`
3. **"Register app"** (Uygulamayı Kaydet) butonuna tıklayın
4. Açılan pencerede **yapılandırma bilgilerini** kopyalayın:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",  // Buraya kopyalayın
  authDomain: "...",    // Buraya kopyalayın
  projectId: "...",      // Buraya kopyalayın
  storageBucket: "...",  // Buraya kopyalayın
  messagingSenderId: "...", // Buraya kopyalayın
  appId: "..."          // Buraya kopyalayın
}
```

### 3. Yapılandırmayı Projeye Ekleme

1. Projenizde `src/firebase/config.js` dosyasını açın
2. Firebase Console'dan kopyaladığınız bilgileri yapıştırın
3. Dosyayı kaydedin

### 4. Authentication'ı Etkinleştirme

1. Firebase Console'da sol menüden **"Authentication"** seçin
2. **"Get started"** (Başlayın) butonuna tıklayın
3. **"Sign-in method"** (Giriş yöntemi) sekmesine gidin
4. **"Email/Password"** satırını bulun ve tıklayın
5. **"Enable"** (Etkinleştir) toggle'ını açın
6. **"Save"** (Kaydet) butonuna tıklayın

### 5. Firestore Database'i Etkinleştirme

1. Sol menüden **"Firestore Database"** seçin
2. **"Create database"** (Veritabanı oluştur) butonuna tıklayın
3. **"Start in test mode"** (Test modunda başlat) seçin
4. Veritabanı konumunu seçin (örn: `europe-west1` veya size en yakın)
5. **"Enable"** (Etkinleştir) butonuna tıklayın

### 6. Firestore Kurallarını Ayarlama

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

### 7. İlk Kullanıcıyı Oluşturma

**Yöntem A: Web Arayüzünden (Önerilen)**

1. Tarayıcıda `http://localhost:5173/register` adresine gidin
2. Formu doldurun:
   - Email: `admin@site.com`
   - Şifre: Güçlü bir şifre (örn: `Admin123!`)
   - Kullanıcı Tipi: **Yönetici**
3. **"Kayıt Ol"** butonuna tıklayın
4. Giriş sayfasına yönlendirileceksiniz

**Yöntem B: Firebase Console'dan**

1. Firebase Console > **Authentication** > **Users**
2. **"Add user"** (Kullanıcı ekle) butonuna tıklayın
3. Email ve şifre girin
4. **"Add user"** butonuna tıklayın
5. Kullanıcının **UID**'sini kopyalayın
6. **Firestore Database** > **Data** sekmesine gidin
7. **"Start collection"** (Koleksiyon başlat) butonuna tıklayın
8. Collection ID: `users`
9. Document ID: Kullanıcının UID'si (otomatik oluşturulabilir)
10. Alanları ekleyin:
    - `email` (string): Kullanıcının email'i
    - `role` (string): `admin`
    - `createdAt` (timestamp): Şu anki tarih
11. **"Save"** (Kaydet) butonuna tıklayın

## ✅ Kontrol Listesi

- [ ] Firebase projesi oluşturuldu
- [ ] Web uygulaması eklendi
- [ ] `src/firebase/config.js` dosyası güncellendi
- [ ] Authentication etkinleştirildi (Email/Password)
- [ ] Firestore Database oluşturuldu
- [ ] Firestore kuralları ayarlandı
- [ ] İlk kullanıcı oluşturuldu

## 🎯 Sonraki Adımlar

1. Tarayıcıyı yenileyin (F5)
2. `/login` sayfasına gidin
3. Oluşturduğunuz kullanıcı ile giriş yapın
4. Sistem hazır! 🎉

## ❓ Sorun Giderme

### "Firebase yapılandırması eksik" hatası
- `src/firebase/config.js` dosyasında tüm alanların doldurulduğundan emin olun
- Firebase Console'dan yapılandırma bilgilerini tekrar kopyalayın

### "Kullanıcı bulunamadı" hatası
- Authentication'da kullanıcının oluşturulduğundan emin olun
- Firestore'da `users` koleksiyonunda kullanıcı dokümanının olduğundan emin olun

### Firestore hataları
- Firestore kurallarının doğru yapıştırıldığından emin olun
- "Publish" butonuna tıkladığınızdan emin olun

