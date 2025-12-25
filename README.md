# Site İstek/Şikayet Yönetim Sistemi

Bu proje, site yönetimi için bir istek ve şikayet takip sistemi sağlar. React ve Firebase kullanılarak geliştirilmiştir.

## Özellikler

### Site Sakini
- İstek ve şikayet oluşturma
- İsteklerinin durumunu takip etme
- Aidat bilgilerini görüntüleme (tutar, ödeme tarihi, ödeme durumu)

### Yönetici
- Tüm istekleri görüntüleme
- İstekleri personellere atama
- İstek durumlarını yönetme
- İstek takibi

### Personel
- Kendisine atanan talepleri görüntüleme
- Durum güncellemeleri yapma
- Geri bildirimde bulunma
- Çözüm süresini görüntüleme

## Kurulum

1. Projeyi klonlayın veya indirin
2. Bağımlılıkları yükleyin:
```bash
npm install
```

3. Firebase yapılandırması:
   - `src/firebase/config.js` dosyasını açın
   - Firebase projenizin yapılandırma bilgilerini ekleyin

4. Firebase Firestore'da aşağıdaki koleksiyonları oluşturun:
   - `users` - Kullanıcı bilgileri
   - `requests` - İstekler
   - `requestUpdates` - İstek güncellemeleri
   - `dues` - Aidat bilgileri

5. Firebase Authentication'ı etkinleştirin (Email/Password)

6. Geliştirme sunucusunu başlatın:
```bash
npm run dev
```

## Firebase Yapılandırması

### Firestore Kuralları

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

### Firestore Indexes

Aşağıdaki composite index'leri oluşturun:

1. `requests` koleksiyonu:
   - `residentId` (Ascending) + `createdAt` (Descending)
   - `assignedTo` (Ascending) + `createdAt` (Descending)

2. `dues` koleksiyonu:
   - `residentId` (Ascending) + `dueDate` (Descending)

## Kullanıcı Rolleri

Sistemde üç tip kullanıcı vardır:

1. **resident** - Site sakini
2. **staff** - Personel (elektrik, tesisat, temizlik, güvenlik, genel)
3. **admin** - Yönetici

Kullanıcılar Firebase Authentication ile giriş yapar ve rolleri Firestore'daki `users` koleksiyonunda saklanır.

## Proje Yapısı

```
src/
├── components/          # Yeniden kullanılabilir bileşenler
│   ├── Layout.jsx
│   └── Layout.css
├── contexts/           # React Context'ler
│   └── AuthContext.jsx
├── firebase/           # Firebase yapılandırması
│   └── config.js
├── pages/              # Sayfa bileşenleri
│   ├── Login.jsx
│   ├── Dashboard.jsx
│   ├── Requests.jsx
│   ├── RequestDetail.jsx
│   ├── Dues.jsx
│   ├── AdminPanel.jsx
│   └── StaffPanel.jsx
├── App.jsx             # Ana uygulama bileşeni
├── main.jsx            # Giriş noktası
└── index.css          # Global stiller
```

## Kullanım

### İlk Kurulum

1. **Kullanıcı Oluşturma**:
   - Web arayüzünden: `/register` sayfasına gidip kayıt olun (Önerilen)
   - Veya Firebase Console'dan manuel olarak oluşturun (detaylar için `KULLANICI_HESAPLARI.md` dosyasına bakın)

2. **Kullanıcı Rolleri**:
   - Her kullanıcı için Firestore'da `users` koleksiyonunda bir doküman oluşturulmalı:
     - `email`: Kullanıcı email'i
     - `role`: 'resident', 'staff' veya 'admin'
     - `staffType`: Personel için (opsiyonel): 'electricity', 'plumbing', 'cleaning', 'security', 'general'

3. **Test Senaryosu**:
   - Site sakini olarak giriş yapın ve istek oluşturun
   - Yönetici olarak giriş yapın ve istekleri personellere atayın
   - Personel olarak giriş yapın ve atanan istekleri güncelleyin

Detaylı kullanıcı oluşturma talimatları için `KULLANICI_HESAPLARI.md` dosyasına bakın.

## Teknolojiler

- React 18
- React Router DOM 6
- Firebase (Authentication, Firestore)
- Vite
- Lucide React (İkonlar)

## Lisans

Bu proje eğitim amaçlıdır.

