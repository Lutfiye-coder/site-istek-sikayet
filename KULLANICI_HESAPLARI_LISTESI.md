# 🔑 Kullanıcı Hesapları ve Şifreler

## 📋 Tüm Test Hesapları

### 🏠 Site Sakinleri

| Email | Şifre | Rol |
|-------|-------|-----|
| sakin1@site.com | Sakin123! | Site Sakini |
| sakin2@site.com | Sakin123! | Site Sakini |
| sakin3@site.com | Sakin123! | Site Sakini |

**Özellikler:**
- İstek ve şikayet oluşturabilir
- İsteklerini takip edebilir
- Aidat bilgilerini görüntüleyebilir

---

### 👨‍💼 Yönetici

| Email | Şifre | Rol |
|-------|-------|-----|
| admin@site.com | Admin123! | Yönetici |

**Özellikler:**
- Tüm istekleri görüntüleyebilir
- İstekleri personellere atayabilir
- İstek durumlarını yönetebilir
- Aidat bilgilerini yönetebilir

---

### 👷 Personel Hesapları

#### ⚡ Elektrik Personeli

| Email | Şifre | Rol | Personel Tipi |
|-------|-------|-----|---------------|
| elektrik@site.com | Elektrik123! | Personel | Elektrik |

#### 🔧 Tesisat Personeli

| Email | Şifre | Rol | Personel Tipi |
|-------|-------|-----|---------------|
| tesisat@site.com | Tesisat123! | Personel | Tesisat |

#### 🧹 Temizlik Personeli

| Email | Şifre | Rol | Personel Tipi |
|-------|-------|-----|---------------|
| temizlik@site.com | Temizlik123! | Personel | Temizlik |

#### 🛡️ Güvenlik Personeli

| Email | Şifre | Rol | Personel Tipi |
|-------|-------|-----|---------------|
| guvenlik@site.com | Guvenlik123! | Personel | Güvenlik |

#### 🔨 Genel Personel

| Email | Şifre | Rol | Personel Tipi |
|-------|-------|-----|---------------|
| genel@site.com | Genel123! | Personel | Genel |

**Personel Özellikleri:**
- Kendisine atanan talepleri görüntüleyebilir
- Durum güncellemeleri yapabilir
- Geri bildirimde bulunabilir
- Çözüm süresini görüntüleyebilir

---

## 🚀 Hızlı Başlangıç

### Yöntem 1: Otomatik Oluşturma (Önerilen)

1. Tarayıcıda `http://localhost:5173/create-users` adresine gidin
2. **"Tüm Hesapları Oluştur"** butonuna tıklayın
3. Tüm hesaplar otomatik olarak oluşturulacak
4. Giriş sayfasına dönüp hesaplarla giriş yapabilirsiniz

### Yöntem 2: Manuel Oluşturma

1. Tarayıcıda `http://localhost:5173/register` adresine gidin
2. Yukarıdaki listeden bir hesap seçin
3. Email, şifre ve kullanıcı tipini girin
4. **"Kayıt Ol"** butonuna tıklayın
5. Her hesap için tekrarlayın

### Yöntem 3: Firebase Console'dan

1. Firebase Console > **Authentication** > **Users**
2. **"Add user"** (Kullanıcı ekle) butonuna tıklayın
3. Email ve şifre girin
4. Kullanıcının **UID**'sini kopyalayın
5. **Firestore Database** > **Data** > **users** koleksiyonuna gidin
6. Yeni doküman ekleyin:
   - Document ID: Kullanıcının UID'si
   - Fields:
     - `email` (string): Kullanıcının email'i
     - `role` (string): `resident`, `admin` veya `staff`
     - `createdAt` (timestamp): Şu anki tarih
     - `staffType` (string, sadece personel için): `electricity`, `plumbing`, `cleaning`, `security`, `general`

---

## ✅ Test Senaryosu

### Senaryo 1: Site Sakini İş Akışı

1. **sakin1@site.com** ile giriş yapın
2. **"İsteklerim"** sayfasına gidin
3. Yeni bir istek oluşturun (örn: "Elektrik arızası")
4. İsteğin durumunu takip edin
5. **"Aidatlarım"** sayfasından aidat bilgilerini görüntüleyin

### Senaryo 2: Yönetici İş Akışı

1. **admin@site.com** ile giriş yapın
2. **"Yönetim Paneli"** sayfasına gidin
3. Site sakini tarafından oluşturulan istekleri görüntüleyin
4. Bir isteği **elektrik@site.com** personeline atayın
5. İstek durumunu **"İşlemde"** olarak güncelleyin

### Senaryo 3: Personel İş Akışı

1. **elektrik@site.com** ile giriş yapın
2. **"Personel Paneli"** sayfasına gidin
3. Size atanan talepleri görüntüleyin
4. Bir talebin durumunu güncelleyin
5. Geri bildirim mesajı ekleyin
6. Talebi **"Tamamlandı"** olarak işaretleyin

---

## 🔒 Güvenlik Notları

⚠️ **ÖNEMLİ:**
- Bu hesaplar sadece test amaçlıdır
- Üretim ortamında güçlü şifreler kullanın
- Şifreleri asla kod içinde veya public repository'lerde saklamayın
- İlk yönetici hesabını oluşturduktan sonra, diğer kullanıcıları yönetici panelinden yönetmeyi düşünün

---

## 📝 Notlar

- Tüm şifreler en az 6 karakter ve büyük/küçük harf + rakam içermelidir
- Personel hesapları kategorilerine göre farklı talepleri görebilir
- Yönetici tüm talepleri görebilir ve yönetebilir
- Site sakinleri sadece kendi taleplerini görebilir

---

## ❓ Sorun Giderme

### "Kullanıcı zaten mevcut" hatası
- Bu normaldir, kullanıcı zaten oluşturulmuş demektir
- Giriş sayfasından direkt giriş yapabilirsiniz

### "Şifre çok zayıf" hatası
- Şifreler en az 6 karakter olmalıdır
- Büyük harf, küçük harf ve rakam içermelidir

### "Yetki hatası" veya rol sorunları
- Firestore'da `users` koleksiyonunda kullanıcı dokümanının olduğundan emin olun
- `role` alanının doğru olduğunu kontrol edin (`resident`, `staff`, `admin`)
- Personel hesapları için `staffType` alanının doldurulduğundan emin olun

