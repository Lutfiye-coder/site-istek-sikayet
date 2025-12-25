# Firebase Kurulum Rehberi

## Adım 1: Firebase Projesi Oluşturma

1. [Firebase Console](https://console.firebase.google.com/) adresine gidin
2. "Add project" (Proje Ekle) butonuna tıklayın
3. Proje adını girin (örn: "site-istek-sikayet")
4. Google Analytics'i isteğe bağlı olarak etkinleştirin
5. "Create project" (Proje Oluştur) butonuna tıklayın

## Adım 2: Web Uygulaması Ekleme

1. Firebase Console'da projenizi seçin
2. Ana sayfada "Web" (</>) ikonuna tıklayın
3. Uygulama adını girin (örn: "Site Yönetim Sistemi")
4. "Register app" (Uygulamayı Kaydet) butonuna tıklayın
5. Yapılandırma bilgilerini kopyalayın (apiKey, authDomain, vb.)

## Adım 3: Firebase Yapılandırmasını Projeye Ekleme

1. Projenizde `src/firebase/config.js` dosyasını açın
2. Firebase Console'dan kopyaladığınız yapılandırma bilgilerini yapıştırın:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...", // Firebase Console'dan kopyalayın
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
}
```

## Adım 4: Authentication'ı Etkinleştirme

1. Firebase Console'da sol menüden **Authentication** seçin
2. "Get started" (Başlayın) butonuna tıklayın
3. **Sign-in method** (Giriş yöntemi) sekmesine gidin
4. **Email/Password** seçeneğini etkinleştirin
5. "Enable" (Etkinleştir) butonuna tıklayın
6. "Save" (Kaydet) butonuna tıklayın

## Adım 5: Firestore Database'i Etkinleştirme

1. Firebase Console'da sol menüden **Firestore Database** seçin
2. "Create database" (Veritabanı oluştur) butonuna tıklayın
3. **Test mode** (Test modu) seçin (geliştirme için)
4. Veritabanı konumunu seçin (örn: europe-west1)
5. "Enable" (Etkinleştir) butonuna tıklayın

## Adım 6: Firestore Kurallarını Ayarlama

1. Firestore Database sayfasında **Rules** (Kurallar) sekmesine gidin
2. Aşağıdaki kuralları yapıştırın:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users collection
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Requests collection
    match /requests/{requestId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update: if request.auth != null && (
        resource.data.residentId == request.auth.uid ||
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin' ||
        resource.data.assignedTo == request.auth.uid
      );
    }
    
    // Request updates collection
    match /requestUpdates/{updateId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
    }
    
    // Dues collection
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

3. "Publish" (Yayınla) butonuna tıklayın

## Adım 7: Firestore Index'lerini Oluşturma

1. Firestore Database sayfasında **Indexes** (İndeksler) sekmesine gidin
2. "Create index" (İndeks oluştur) butonuna tıklayın
3. Aşağıdaki index'leri oluşturun:

### Index 1: requests - residentId + createdAt
- Collection ID: `requests`
- Fields:
  - `residentId` - Ascending
  - `createdAt` - Descending
- Query scope: Collection

### Index 2: requests - assignedTo + createdAt
- Collection ID: `requests`
- Fields:
  - `assignedTo` - Ascending
  - `createdAt` - Descending
- Query scope: Collection

### Index 3: dues - residentId + dueDate
- Collection ID: `dues`
- Fields:
  - `residentId` - Ascending
  - `dueDate` - Descending
- Query scope: Collection

## Adım 8: İlk Kullanıcıyı Oluşturma

### Yöntem 1: Web Arayüzünden (Önerilen)

1. Tarayıcıda `/register` sayfasına gidin
2. Formu doldurun:
   - Email: `admin@site.com`
   - Şifre: Güçlü bir şifre girin
   - Kullanıcı Tipi: **Yönetici**
3. "Kayıt Ol" butonuna tıklayın
4. Giriş sayfasına yönlendirileceksiniz

### Yöntem 2: Firebase Console'dan

1. Firebase Console > **Authentication** > **Users**
2. "Add user" (Kullanıcı ekle) butonuna tıklayın
3. Email ve şifre girin
4. "Add user" butonuna tıklayın
5. Kullanıcının **UID**'sini kopyalayın
6. **Firestore Database** > **Data** sekmesine gidin
7. `users` koleksiyonunu oluşturun (yoksa)
8. Yeni doküman ekleyin:
   - Document ID: Kullanıcının UID'si
   - Fields:
     - `email` (string): Kullanıcının email'i
     - `role` (string): `admin`, `resident` veya `staff`
     - `createdAt` (timestamp): Şu anki tarih
     - `staffType` (string, sadece personel için): `electricity`, `plumbing`, `cleaning`, `security`, `general`

## Adım 9: Test Etme

1. Projeyi çalıştırın: `npm run dev`
2. `/register` sayfasına gidip bir kullanıcı oluşturun
3. `/login` sayfasına gidip giriş yapın
4. Dashboard'u kontrol edin

## Sorun Giderme

### "Firebase yapılandırması eksik" hatası
- `src/firebase/config.js` dosyasında Firebase yapılandırma bilgilerinin doğru olduğundan emin olun
- Firebase Console'dan yapılandırma bilgilerini tekrar kopyalayın

### "Kullanıcı bulunamadı" hatası
- Firebase Authentication'da kullanıcının oluşturulduğundan emin olun
- Firestore'da `users` koleksiyonunda kullanıcı dokümanının olduğundan emin olun

### "Yetki hatası" veya rol sorunları
- Firestore'da `users` koleksiyonunda kullanıcı dokümanının olduğundan emin olun
- `role` alanının doğru olduğunu kontrol edin (`resident`, `staff`, `admin`)

### Firestore index hataları
- Firebase Console'da gerekli index'lerin oluşturulduğundan emin olun
- Index oluşturma işlemi birkaç dakika sürebilir

## Güvenlik Notları

⚠️ **ÖNEMLİ**: 
- Üretim ortamında Firestore kurallarını daha sıkı yapılandırın
- Test modunda bırakmayın
- API anahtarlarını asla public repository'lerde paylaşmayın
- Güçlü şifreler kullanın

