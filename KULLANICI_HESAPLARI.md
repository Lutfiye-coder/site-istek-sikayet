# Kullanıcı Hesapları ve Şifreler

## Önemli Not

**Sistemde henüz kullanıcı hesapları oluşturulmamıştır.** Kullanıcılar iki yöntemle oluşturulabilir:

1. **Web arayüzünden kayıt olma** (Önerilen)
2. **Firebase Console'dan manuel oluşturma**

## Yöntem 1: Web Arayüzünden Kayıt

1. Tarayıcıda `/register` sayfasına gidin
2. Formu doldurun:
   - Email adresi
   - Şifre (en az 6 karakter)
   - Kullanıcı tipi seçin (Site Sakini, Personel, Yönetici)
   - Personel ise personel tipini seçin (Elektrik, Tesisat, Temizlik, Güvenlik, Genel)
3. "Kayıt Ol" butonuna tıklayın
4. Kayıt sonrası giriş sayfasına yönlendirileceksiniz

## Yöntem 2: Firebase Console'dan Oluşturma

### Adım 1: Firebase Authentication'da Kullanıcı Oluşturma

1. Firebase Console'a gidin: https://console.firebase.google.com
2. Projenizi seçin
3. Sol menüden **Authentication** > **Users** seçin
4. **Add user** butonuna tıklayın
5. Email ve şifre girin
6. Kullanıcıyı oluşturun

### Adım 2: Firestore'da Kullanıcı Bilgilerini Ekleme

1. Firebase Console'da **Firestore Database** > **Data** sekmesine gidin
2. `users` koleksiyonunu seçin (yoksa oluşturun)
3. Yeni doküman ekleyin:
   - **Document ID**: Firebase Authentication'daki kullanıcının UID'si
   - **Alanlar (Fields)**:
     - `email` (string): Kullanıcının email adresi
     - `role` (string): `resident`, `staff` veya `admin`
     - `createdAt` (timestamp): Oluşturulma tarihi
     - `staffType` (string, sadece personel için): `electricity`, `plumbing`, `cleaning`, `security` veya `general`

## Örnek Kullanıcı Hesapları

Aşağıdaki örnek hesapları oluşturabilirsiniz:

### Site Sakini
- **Email**: `sakin1@site.com`
- **Şifre**: `123456`
- **Rol**: `resident`

### Yönetici
- **Email**: `admin@site.com`
- **Şifre**: `admin123`
- **Rol**: `admin`

### Personel - Elektrik
- **Email**: `elektrik@site.com`
- **Şifre**: `elektrik123`
- **Rol**: `staff`
- **Personel Tipi**: `electricity`

### Personel - Tesisat
- **Email**: `tesisat@site.com`
- **Şifre**: `tesisat123`
- **Rol**: `staff`
- **Personel Tipi**: `plumbing`

### Personel - Temizlik
- **Email**: `temizlik@site.com`
- **Şifre**: `temizlik123`
- **Rol**: `staff`
- **Personel Tipi**: `cleaning`

### Personel - Güvenlik
- **Email**: `guvenlik@site.com`
- **Şifre**: `guvenlik123`
- **Rol**: `staff`
- **Personel Tipi**: `security`

## Kullanıcı UID'sini Bulma

Firestore'da kullanıcı dokümanı oluştururken UID'ye ihtiyacınız var:

1. Firebase Console > Authentication > Users
2. Kullanıcıyı seçin
3. UID'yi kopyalayın
4. Firestore'da bu UID'yi Document ID olarak kullanın

## Güvenlik Notları

⚠️ **ÖNEMLİ**: 
- Üretim ortamında güçlü şifreler kullanın
- Şifreleri asla kod içinde saklamayın
- İlk yönetici hesabını oluşturduktan sonra, diğer kullanıcıları yönetici panelinden yönetmeyi düşünün
- Test ortamında bile hassas bilgileri paylaşmayın

## Hızlı Test İçin

Test amaçlı hızlı kullanıcı oluşturma:

1. `/register` sayfasına gidin
2. Yukarıdaki örnek hesaplardan birini oluşturun
3. Giriş yapın ve sistemi test edin

## Sorun Giderme

### "Kullanıcı bulunamadı" hatası
- Firebase Authentication'da kullanıcının oluşturulduğundan emin olun
- Email ve şifrenin doğru olduğunu kontrol edin

### "Yetki hatası" veya rol sorunları
- Firestore'da `users` koleksiyonunda kullanıcı dokümanının olduğundan emin olun
- `role` alanının doğru olduğunu kontrol edin (`resident`, `staff`, `admin`)

### Personel atama sorunları
- Personel kullanıcılarının `staffType` alanının doldurulduğundan emin olun

