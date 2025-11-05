# Vue iPhone 📱

Basit ve modern bir Vue 3 projesi.

## Özellikler

- ⚡ Vite - Hızlı geliştirme ortamı
- 🎨 Vue 3 - Composition API
- 💅 Modern ve responsive tasarım
- 📱 Mobil uyumlu

## Kurulum

Bağımlılıkları yükleyin:

```bash
npm install
```

## Geliştirme

Geliştirme sunucusunu başlatın:

```bash
npm run dev
```

Tarayıcınızda `http://localhost:3000` adresini açın.

## 📱 iPhone'da Test Etme

Uygulamanızı iPhone'unuzda test etmek için aşağıdaki adımları izleyin:

### Yöntem 1: Yerel Ağ Üzerinden (Önerilen)

**Gereksinimler:**
- iPhone ve Mac aynı WiFi ağına bağlı olmalı
- Uygulama çalışıyor olmalı (`npm run dev`)

**Adımlar:**

1. **Geliştirme sunucusunu başlatın:**
```bash
npm run dev
```

2. **Mac'inizin IP adresini öğrenin:**
```bash
ipconfig getifaddr en0
```
veya
```bash
ifconfig | grep "inet " | grep -v 127.0.0.1
```

3. **iPhone'unuzda Safari'yi açın ve şu adrese gidin:**
```
http://[MAC_IP_ADRESI]:3000
```
Örnek: `http://192.168.1.100:3000`

### Yöntem 2: ngrok ile (İnternetten Erişim)

Farklı ağlardan veya dışarıdan erişim için:

1. **ngrok'u yükleyin:**
```bash
brew install ngrok
```

2. **Uygulamanızı başlatın:**
```bash
npm run dev
```

3. **Yeni bir terminal penceresi açın ve ngrok'u başlatın:**
```bash
ngrok http 3000
```

4. **ngrok tarafından verilen URL'yi iPhone'unuzda açın:**
```
https://abc123.ngrok.io
```

### Sorun Giderme

**Bağlantı sağlanamıyorsa:**

1. **Aynı WiFi ağında olduğunuzu kontrol edin:**
   - iPhone: Ayarlar > WiFi
   - Mac: WiFi menüsünden kontrol edin

2. **Mac Firewall ayarlarını kontrol edin:**
   - System Preferences > Security & Privacy > Firewall
   - Gerekirse 3000 portuna izin verin

3. **Port zaten kullanılıyorsa:**
   - `package.json` dosyasında portu değiştirebilirsiniz
   - Örnek: `"dev": "vite --host --port 3001"`

## Build

Production için build:

```bash
npm run build
```

Build edilen dosyalar `dist` klasöründe yer alacaktır.

## Önizleme

Build'i önizlemek için:

```bash
npm run preview
```

## Proje Yapısı

```
vue-iphone/
├── src/
│   ├── App.vue      # Ana bileşen
│   ├── main.js      # Uygulama giriş noktası
│   └── style.css    # Global stiller
├── index.html       # HTML şablonu
├── package.json     # Bağımlılıklar
└── vite.config.js   # Vite yapılandırması
```

## Teknolojiler

- Vue 3
- Vite
- JavaScript (ES6+)

