JavaFX Desktop Banking Application

Marmara Bank, Marmara Üniversitesi Bilgisayar Mühendisliği kapsamında geliştirilen,
nesne yönelimli tasarım prensiplerine dayalı, çok pencereli (multi-window) bir masaüstü bankacılık uygulamasıdır.

Bu proje, gerçek bir bankacılık sisteminin çekirdek iş akışlarını, katmanlı mimari ve görselleştirme destekli kullanıcı arayüzü ile modellemeyi amaçlamaktadır.

🎯 Projenin Amacı

Bankacılık sistemlerinin temel işlevlerini akademik olarak doğru ve kurumsal bakış açısıyla modellemek

Nesne yönelimli tasarım, katmanlı mimari ve UI–Backend ayrımını uygulamalı göstermek

JavaFX ile profesyonel masaüstü arayüz geliştirme pratiği kazanmak

🧱 Sistem Mimarisi

Uygulama katmanlı mimari yaklaşımıyla tasarlanmıştır:

UI (JavaFX)
│
├── Controllers
│
Service Layer (Application Logic)
│
├── AccountService
├── TransactionService
├── StatementService
├── AuthService
│
Domain Layer (Business Objects)
│
├── Customer
├── Account
├── Transaction
├── TransactionLeg
├── Money
│
Repository Layer (In-Memory)
│
├── InMemoryAccountRepository
├── InMemoryTransactionRepository
├── InMemoryCustomerRepository


📌 Not:
Mevcut sürümde veriler in-memory (bellek içi) olarak tutulmaktadır. Mimari, ileride veritabanı (JPA / JDBC) entegrasyonuna uygundur.

⚙️ Kullanılan Teknolojiler

Java 17

JavaFX 21

FXML + Scene Builder

Maven

CSS (kurumsal tema)

In-Memory Repository Pattern

🖥️ Uygulama Özellikleri
🔐 Giriş (Login)

Kimlik No + Şifre ile giriş

Demo kullanıcı desteği

Kurumsal login ekranı

Finans haberleri ve mikro finans özeti

🧾 Hesap Yönetimi

Checking / Savings hesapları

Çoklu döviz desteği (TRY, USD, EUR, GBP)

Hesap bazlı bakiye görüntüleme

💸 İşlemler

Para yatırma

Para çekme

Hesaplar arası transfer

İşlem açıklamaları

📊 Grafikler

Para Birimi Dağılımı (BarChart)

Para Harcama / Bakiye Trendi (LineChart)

Hesap seçimine duyarlı dinamik grafikler

Tooltip destekli veri noktaları

🧠 Audit Log (Denetim Kayıtları)

Tüm kritik işlemler loglanır:

Kullanıcı kayıt

Giriş

Hesap açma

Para hareketleri

Zaman damgalı (timestamp) kayıtlar

ℹ️ About (Hakkımızda)

Proje açıklaması

Mimari özeti

Demo bilgileri

📈 Grafiklerin Mantığı
Para Birimi Dağılımı

Döviz bazında toplam bakiyeler

Vadeli / vadesiz ayrımı

Bakiye Trend Grafiği

Seçilen hesaba göre çizilir

İşlemler zaman ekseninde gösterilir

Pozitif / negatif hareketler ayırt edilir

🔑 Demo Kullanıcılar
ID: 1000000146
Şifre: 1234

ID: 1000000147
Şifre: 1234

▶️ Uygulamayı Çalıştırma
Gereksinimler

Java 17+

Maven

JavaFX 21

Çalıştırma
mvn javafx:run

📌 Akademik Not

Bu proje:

Eğitim ve demo amaçlıdır

Gerçek bankacılık sistemi değildir

Güvenlik ve regülasyon kapsamı içermez

🚀 Gelecek Geliştirmeler

Veritabanı entegrasyonu (PostgreSQL / MySQL)

Kullanıcı rol yönetimi

Faiz hesaplama modülü

PDF / CSV ekstre çıktıları

REST API entegrasyonu

Gerçek finans API’leri ile veri çekme

👨‍🎓 Geliştirici

Özgür Uylaş
Marmara Üniversitesi
Bilgisayar Mühendisliği
