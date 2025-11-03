# Profil Kartı Uygulaması - Lab 6

**Öğrenci Numarası:** [240404925]  
**Öğrenci Adı:** [Amirali Daneshvar]

## Proje Açıklaması

Bu proje, React Native ve Expo kullanılarak geliştirilmiş bir "Profil Kartı" uygulamasıdır. Uygulama, yeniden kullanılabilir bileşenler, StyleSheet ile stil verme ve Flexbox kullanarak elemanları düzenleme gibi temel React Native kavramlarını içermektedir.

## Özellikler

 Yeniden kullanılabilir ProfileCard bileşeni
 StyleSheet API ile profesyonel stil tasarımı
 iOS ve Android için platform-özel gölge efektleri
 ScrollView ile kaydırılabilir profil listesi
 TouchableOpacity ile kartlara dokunma etkileşimi
 Alert ile kullanıcı geri bildirimi

## Ön Gereksinimler

- Node.js ve npm yüklü olmalıdır
- Fiziksel cihazınızda (iOS veya Android) Expo Go uygulaması yüklü olmalıdır
- Git yüklü olmalıdır (versiyon kontrolü için)

## Kurulum Adımları

### 1. Bağımlılıkları Yükleyin

Proje klasörüne gidin ve bağımlılıkları yükleyin:

```bash
cd ProfileApp
npm install
```

**Not:** `react-native-safe-area-context` paketi zaten `package.json` dosyasında mevcuttur.

### 2. Profil Resimlerini Ekleyin

Uygulamanın düzgün çalışması için `assets` klasörüne aşağıdaki profil resimlerini eklemeniz gerekmektedir:

- `ada.png` - Ada Lovelace için
- `grace.png` - Grace Hopper için
- `hedy.png` - Hedy Lamarr için

**Önemli:** Bu resimler kare formatında olmalıdır (örn: 200x200 px veya 300x300 px). Resimleri internetten indirebilir veya kendi profil resimlerinizi kullanabilirsiniz.

### 3. Uygulamayı Çalıştırın

Terminalde proje klasöründeyken:

```bash
npx expo start
```

### 4. Cihazınızda Görüntüleyin

1. Expo Go uygulamasını fiziksel cihazınızda açın
2. Terminalde görünen QR kodu tarayın (iOS için Camera uygulaması, Android için Expo Go uygulaması)
3. Uygulama cihazınızda yüklenecek ve çalışacaktır

## Proje Yapısı

```
ProfileApp/
├── assets/
│   ├── ada.png          # Ada Lovelace profil resmi
│   ├── grace.png        # Grace Hopper profil resmi
│   ├── hedy.png         # Hedy Lamarr profil resmi
│   └── ...              # Diğer varsayılan Expo resimleri
├── components/
│   └── ProfileCard.js   # Yeniden kullanılabilir profil kartı bileşeni
├── App.js               # Ana uygulama dosyası
├── package.json         # Proje bağımlılıkları
└── README.md           # Bu dosya
```

## Kullanım

Uygulama açıldığında üç profil kartı görüntülenecektir:
- **Ada Lovelace** - Mathematician
- **Grace Hopper** - Computer Scientist
- **Hedy Lamarr** - Inventor

Her bir profil kartına dokunduğunuzda, o kişinin adını içeren bir uyarı mesajı görüntülenecektir.

Liste içeriği ekrandan uzunsa, ekranı kaydırarak tüm kartları görüntüleyebilirsiniz.

## Teknik Detaylar

### ProfileCard Bileşeni

`components/ProfileCard.js` dosyası aşağıdaki prop'ları kabul eder:

- `name` (string): Profil sahibinin adı
- `role` (string): Profil sahibinin rolü/mesleği
- `imageSource` (require): Profil resminin yolu

### Stil Özellikleri

- **Card**: Beyaz arka plan, yuvarlatılmış köşeler, gölge efektleri
- **Avatar**: Dairesel görünüm, 100x100 px
- **Name**: Büyük ve kalın yazı tipi
- **Role**: Gri renkli, daha küçük yazı tipi

## Geliştirme Notları

- Tüm bileşenler fonksiyonel bileşenler olarak yazılmıştır
- StyleSheet API kullanılarak performans optimizasyonu yapılmıştır
- iOS ve Android için platform-özel gölge stilleri uygulanmıştır
- SafeAreaView ile güvenli alan desteği sağlanmıştır

## Commit Mesajları

Proje geliştirilirken aşağıdaki commit mesajları kullanılmıştır:

1. `init` - İlk proje kurulumu
2. Bölüm 1 - Proje kurulumu ve ilk bileşen
3. Bölüm 2 - ProfileCard bileşeni oluşturuldu
4. Bölüm 3 - Profil listesi ve ScrollView eklendi
5. Bölüm 4 - TouchableOpacity ve Alert etkileşimi eklendi

## Sorun Giderme

### Uygulama çalışmıyor
- Node.js ve npm'in güncel versiyonlarının yüklü olduğundan emin olun
- `npm install` komutunu tekrar çalıştırın
- Metro bundler'ı temizlemek için: `npx expo start --clear`

### Resimler görünmüyor
- Resimlerin `assets` klasörüne doğru şekilde eklendiğinden emin olun
- Resim dosya adlarının büyük/küçük harf duyarlı olduğunu unutmayın
- Resim formatının `.png` olduğundan emin olun




