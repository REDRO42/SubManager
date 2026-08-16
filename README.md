# SubManager 🚀
> Bireylerin ve şirketlerin dijital abonelik, fatura ve yinelenen ödeme süreçlerini güvenle yönetmesini sağlayan modern SaaS platformu.

![PHP](https://img.shields.io/badge/PHP-8.5+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Filament](https://img.shields.io/badge/Filament-v5-F59E0B?style=for-the-badge&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Iyzico](https://img.shields.io/badge/Iyzico_Payment-0051C8?style=for-the-badge)

## 📌 Proje Hakkında

Günümüzde bireysel kullanıcılar ve KOBİ'ler, kullandıkları onlarca farklı SaaS uygulamasının (Netflix, Spotify, bulut sunucular, CRM araçları) yenilenme tarihlerini ve maliyetlerini takip etmekte zorlanmaktadır. Unutulan iptaller, sürpriz kredi kartı kesintileri ve dağınık fatura süreçleri ciddi maliyet kayıplarına yol açar.

**SubManager**, bu problemi çözmek amacıyla tasarlanmış merkezi bir abonelik yönetim sistemidir. Platform; kullanıcılara aboneliklerini tek ekrandan takip etme, yaklaşan ödemeler için otomatik bildirimler alma ve detaylı finansal raporlar oluşturma imkanı sunar. Son kullanıcı deneyimini (UX) ön planda tutan, güvenlik ve KVKK uyumluluğu merkeze alınarak inşa edilmiş, ölçeklenebilir bir mimariye sahiptir.

## ✨ Öne Çıkan Özellikler

- **Gelişmiş Abonelik Takibi:** Kullanıcılar tüm dijital üyeliklerini, ödeme döngülerini ve fatura tarihlerini kategori bazlı olarak kolayca organize edebilir.
- **Akıllı Hatırlatıcılar:** Yenilenme tarihi yaklaşan abonelikler için arka planda asenkron çalışan e-posta ve sistem bildirimleri ile sürpriz ödemelerin önüne geçilir.
- **Sosyal Hesaplarla Hızlı Giriş (OAuth):** Google, GitHub gibi sağlayıcılar ile pürüzsüz ve güvenli bir kayıt/giriş deneyimi sunulur.
- **Dinamik Fatura ve PDF Çıktıları:** Kullanıcılar finansal giderlerini raporlayabilir ve bu dökümleri anında PDF olarak dışa aktarabilir.
- **Frictionless (Kesintisiz) Checkout:** Pro plana geçişlerde gereksiz form doldurma adımları kaldırılarak, yüksek dönüşüm (conversion) odaklı kesintisiz bir ödeme akışı sağlanır.

## 🏗 Teknik Mimari

Proje, güncel tasarım desenleri ve solid mühendislik prensipleri üzerine inşa edilmiştir.

| Katman | Teknoloji / Kütüphane | Açıklama |
| --- | --- | --- |
| **Backend** | Laravel 13.x | Sistemin çekirdek mimarisi, API uçları ve iş mantığı. |
| **Admin & User Panel** | Filament v5 | TALL stack (Tailwind, Alpine, Laravel, Livewire) tabanlı reaktif, SPA hissiyatlı panel deneyimi. |
| **Veritabanı** | MySQL / Doctrine DBAL | İlişkisel veri modellemesi ve güvenli sorgu yönetimi. |
| **Kuyruk / Asenkron İşlemler** | Redis & Laravel Horizon | Yaklaşan ödeme bildirimleri ve bulk (toplu) veri işlemlerinin bellek dostu yönetimi. |
| **Ödeme Altyapısı** | İyzico (iyzipay-php 2.0+) | Kredi kartı tahsilatları, abonelik planı yükseltmeleri ve webhook entegrasyonu. |
| **Yetkilendirme (Auth)** | Spatie Roles & Permissions / Socialite | Rol bazlı erişim denetimi (RBAC) ve sosyal medya ile OAuth 2.0 girişi. |
| **Medya & Doküman** | Intervention Image / DomPDF | Profil/logo görsellerinin optimize edilmesi ve dinamik PDF fatura/rapor üretimi. |
| **Lokalizasyon** | Laravel Lang | Uygulamanın çok dilli (multi-language) desteğinin altyapısı. |

## 🛠 Öne Çıkan Teknik Kararlar ve Zorluklar

Bu proje geliştirilirken karşılaşılan teknik zorluklar ve uygulanan mühendislik çözümleri aşağıda özetlenmiştir:

### 1. Webhook Güvenliği ve Idempotency (Replay Attack Koruması)
Ödeme sağlayıcısından (İyzico) gelen webhook bildirimlerinin güvenliğini sağlamak için iki katmanlı bir mimari kuruldu:
- `X-IYZ-SIGNATURE-V3` header verisi kullanılarak gelen isteklerin gerçekten İyzico'dan geldiği kriptografik olarak doğrulandı.
- Ağ gecikmeleri veya retry (yeniden deneme) mekanizmaları yüzünden aynı isteğin mükerrer işlenmesini önlemek adına **Idempotency** altyapısı kuruldu. İşlenen webhook'lar `processed_webhooks` tablosunda hash'lenerek tutulup tekrar oynatma saldırılarına (Replay Attacks) karşı koruma sağlandı.

### 2. Ödeme Akışında Sunucu Taraflı Fiyat Doğrulaması (Tampering Prevention)
İstemci tarafında (Client-Side) yapılabilecek fiyat veya plan manipülasyonlarını engellemek adına, callback URL üzerinden gelen veriler yerine doğrudan İyzico API'sinden `getPaidPrice()` ile çekilen **gerçek tahsilat tutarı** baz alındı. Beklenen plan fiyatı ile tahsil edilen tutarın uyuşmazlığı durumunda işlem iptal edilerek `security` log kanalına alarm bırakılması sağlandı.

### 3. KVKK Uyumlu Deterministik Algoritmik TCKN Üretimi
İyzico'nun dijital ürün satışlarında bile zorunlu tuttuğu TCKN alanı, kullanıcı gizliliğini (KVKK) ihlal etmemek adına yeniden tasarlandı. Gerçek TCKN toplamak yerine, kullanıcının benzersiz ID ve E-posta bilgileri ile sistemin `APP_KEY` verisi kullanılarak **deterministik (aynı kullanıcı için her zaman aynı sonucu veren) sanal TCKN'ler** üreten bir algoritma geliştirildi. Bu algoritma, resmi Nüfus ve Vatandaşlık (mod 10) doğrulama kurallarını matematiksel olarak geçecek şekilde tasarlandı.

### 4. Bulk (Toplu) İşlemler İçin Redis ve Job Chunking
Abonelik süresi dolan yüz binlerce kullanıcıyı tespit edip statülerini güncellemek veya onlara e-posta atmak, standart `foreach` döngüleriyle sunucuda darboğaza (OOM - Out of Memory) sebep olmaktadır. Bu sorunu çözmek için `CheckExpiredSubscriptions` komutu, bellek dostu `chunkById` yapısına geçirildi. Ağır işlemler (veritabanı güncellemeleri ve SMTP istekleri) doğrudan işlenmek yerine `ProcessUserDowngrade` isimli asenkron Job'lara dönüştürülerek Redis kuyruğuna (Queue) aktarıldı.

### 5. Strict Model Security (Mass Assignment Koruması)
Ayrıcalık yükseltme (Privilege Escalation) risklerine karşı Eloquent modellerindeki `is_admin`, `plan` gibi kritik veriler `$fillable` dizilerinden çıkartıldı. Ek olarak `Model::preventSilentlyDiscardingAttributes()` küresel olarak aktif edilerek, sisteme dışarıdan sızılmaya çalışılan alanlar sessizce yoksayılmak yerine loglanarak güvenlik bildirimlerine dönüştürüldü.

## 📸 Ekran Görüntüleri

*<!-- Ekran görüntüleri yayına alım aşamasında eklenecektir. -->*

![Dashboard Genel Bakış](gorsel-linki-gelecek)
![Abonelik Yönetimi](gorsel-linki-gelecek)
![Ödeme Ekranı](gorsel-linki-gelecek)

## 🚀 Proje Durumu / Yol Haritası

- ⏳ **Durum:** Aktif geliştirme aşamasında. Çok yakında MVP (Minimum Viable Product) olarak canlıya alınacak.
- ✅ Temel abonelik takip altyapısı ve CRUD operasyonları.
- ✅ İyzico ile ödeme alma, webhook işleme ve güvenlik optimizasyonları.
- ✅ Redis kuyruk destekli asenkron hatırlatıcı bildirim ve e-posta modülleri.
- 🚧 Çoklu dil desteği entegrasyonunun tamamlanması.
- 🚧 Kullanıcı istatistikleri ve gelişmiş analitik panolarının bitirilmesi.

## 📜 Önemli Not

> **Bu repo, SubManager projesinin teknik mimarisini, mühendislik yaklaşımını ve dokümantasyonunu sergilemek amacıyla oluşturulmuş olup yalnızca bir "Showcase" niteliğindedir. Projenin kaynak kodları, güvenlik politikaları gereği Private (Gizli) tutulmaktadır.**
"# SubManager" 
