🇹🇷 Türkçe | [🇬🇧 English](README.en.md)

# Personel Mesai Takip Sistemi

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node%2Ejs-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express 5](https://img.shields.io/badge/Express_5-000000?style=for-the-badge&logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) ![React 19](https://img.shields.io/badge/React_19-149ECA?style=for-the-badge&logo=react&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=white) ![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) 

## 📌 Genel Bakış

Çok şubeli kafe ve restoran işletmeleri için geliştirilen personel mesai takip sistemi. Tek bir uygulamadan değil; **sunucu, mobil uygulama, web yönetim paneli ve şubede çalışan cihaz yazılımından** oluşan uçtan uca bir yapıdır.

## 📊 Ölçek

| 4 uygulama | 1 ortak paket | 300'e yakın TypeScript/JavaScript dosyası | 50+ test dosyası |
| :---: | :---: | :---: | :---: |

## 🧩 Sistem Bileşenleri

| Bileşen | Görevi | Teknoloji |
| --- | --- | --- |
| Sunucu | API ve veri katmanı | Node.js, Express 5, MongoDB |
| Mobil uygulama | Çalışanların kullandığı istemci | Expo, React Native |
| Web paneli | Yönetim arayüzü | React 19, Vite, Tailwind CSS |
| Şube yazılımı | Şubedeki donanımla haberleşme | Node.js, seri port |
| Ortak paket | Uygulamalar arası paylaşılan tipler ve sözleşmeler | TypeScript |

## 🛠️ Teknoloji Yığını

| Alan | Araçlar |
| --- | --- |
| Backend | Node.js, Express 5, TypeScript, Zod, JOSE, express-rate-limit |
| Veritabanı | MongoDB, Mongoose |
| Web | React 19, React Router, Vite, Tailwind CSS, Lucide |
| Mobil | React Native, Expo, Expo Router, Secure Store, bildirimler |
| Donanım | serialport, esbuild |
| Raporlama | ExcelJS, PDFKit |
| Test ve kalite | Vitest, Supertest, ESLint, Oxlint |

## ⚙️ Mühendislik Yaklaşımı

- Tek depoda çoklu uygulama, ortak sözleşme paketiyle tip güvenliği
- Girdi doğrulama, token tabanlı kimlik doğrulama ve istek sınırlama
- API ve paylaşılan kod için otomatik testler

## 🔄 Geliştirme ve Yayın Süreci

```mermaid
flowchart LR
    A[Issue] --> B[Geliştirme] --> C[Pull request] --> D[İnceleme ve test] --> E[Staging] --> F[Production]
```

| Aşama | Yapılan iş |
| --- | --- |
| Planlama | İş tanımlanır ve issue açılır |
| Geliştirme | Değişiklik ayrı bir dalda yapılır |
| Kalite kontrol | Pull request test edilir |
| Staging | Değişiklik canlıya benzer ortamda doğrulanır |
| Production | Onaylanan sürüm yayınlanır |

## 👤 Rolüm: Teknik Ekip Lideri

Projede işin tanımlanmasından canlıya alınmasına kadarki akışı yönettim:

- **İş planlama:** İhtiyaçları issue'lara dönüştürmek
- **Kalite kontrol:** Pull request'leri test etmek
- **Staging yayınları:** Değişiklikleri staging ortamına almak ve doğrulamak
- **Production yayınları:** Onaylanan sürümleri canlıya almak

---

> 🔒 Bu proje özel bir kod tabanıdır. Kaynak kod, iş mantığı ve müşteri bilgileri paylaşılmaz.
