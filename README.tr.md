<p align="right">
  <a href="https://github.com/Hakan-AKILLI"><img src="https://img.shields.io/badge/EN-English-555555?style=flat-square" height="20" alt="English" /></a>
  <img src="https://img.shields.io/badge/TR-aktif-0A66C2?style=flat-square" height="20" alt="Türkçe" />
</p>

# Merhaba, ben Hakan Akıllı 

Ostim Teknik Üniversitesi **Bilgisayar Mühendisliği son sınıf** öğrencisiyim (**GNO: 3.39**); **Java & Spring Boot** backend geliştirme ve **React & TypeScript** ile full-stack geliştirme alanlarına odaklanıyorum.

Temiz ve sürdürülebilir RESTful API'ler geliştirmekten, ilişkisel veritabanlarıyla çalışmaktan, güvenilir otomatik testler yazmaktan ve ağ güvenliği üzerine çalışmaktan keyif alıyorum. Şu anda **uzun dönem staj** ve **junior backend/full-stack** fırsatlarına açığım ve aktif olarak açık kaynak projelere katkı sağlamaya hazırlanıyorum.

<a href="https://www.linkedin.com/in/Hakan-AKILLI"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" height="20" alt="LinkedIn" /></a>
<a href="mailto:hakan.akilli.74@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" height="20" alt="E-posta" /></a>

---

## Teknolojiler

| Kategori | Teknolojiler |
| --- | --- |
| **Backend** |  Java, Spring Boot, Spring Security, Hibernate/JPa, C#  |
| **Veritabanı** |  PostgreSQL, MySQL,  NoSQL  |
| **Frontend** |  React, TypeScript, JavaScript, Tailwind CSS, HTML, CSS  |
| **Araçlar & DevOps** |  Git, Docker, Maven, Gradle, Postman, Linux, Bash, Figma  |
| **Diğer** | Unity, C++, Python  |


---

## Deneyim

**Yazılım Mühendisliği Stajyeri — Infodif** *(Haz 2026 – Tem 2026)*
- Şirketin ERP projesinde aktif rol alarak sistem mimarisine katkı sağladım.
- Uygulama güvenilirliğini artırmak için uçtan uca (E2E) ve entegrasyon testlerinin geliştirilmesine katıldım.

**Yazılım Mühendisliği Stajyeri — Software Persona** *(Nis 2026 – May 2026)*
- SQL ve veritabanı yönetimi, JavaScript web temelleri, Figma UI/UX iş akışları ve Android/iOS mobil uygulama geliştirme kavramları üzerine uygulamalı eğitim tamamladım.

**Yazılım Mühendisliği Stajyeri — Infodif** *(Oca 2026 – Şub 2026)*
- OOP prensipleri ve tasarım desenlerini uygulayarak **Java** ve **Spring Boot** ile backend servisleri ve RESTful API'ler geliştirdim.
- **PostgreSQL** ve **MySQL** üzerinde veritabanı görevleri ve sorgu optimizasyonu konularında çalıştım.
- Kod kalitesini ve uygulama kararlılığını artırmak için unit test yazımına katkı sağladım.

---

## Öne Çıkan Projeler

### [Barber-Reservation](https://github.com/Hakan-AKILLI/Barber-Reservation) — Full-Stack Berber Randevu Sistemi
`Java` `Spring Boot` `Spring Security (JWT)` `PostgreSQL` `React` `TypeScript` `Tailwind CSS` `Twilio`
- Müşteri randevu akışı ve yönetici paneli içeren uçtan uca randevu platformu.
- Veritabanı düzeyinde tekillik kısıtlarıyla (unique constraint) çakışan rezervasyonlara karşı korunan dinamik zaman dilimi yönetimi.
- Geçmiş zaman dilimlerini temizlemek ve Twilio üzerinden otomatik WhatsApp hatırlatmaları göndermek için zamanlanmış arka plan görevleri.

### [Enterprise Game Backend System](https://github.com/Hakan-AKILLI/ENTERPRISE-GAME-DATA-MANAGEMENT-SYSTEM-)
`Java` `Spring Boot` `PostgreSQL` `REST API`
- Temiz katmanlı mimari ve ilişkisel veri modellemesi etrafında tasarlanmış backend veri yönetim servisi.

### [Anomaly Detection with SMOTE](https://github.com/Hakan-AKILLI/Anomaly-Detection-with-SMOTE) — Makine Öğrenmesi Ağ Saldırı Tespiti & API
`Python` `Scikit-Learn` `SMOTE` `Random Forest` `FastAPI` `Jupyter`
- NSL-KDD veri seti üzerinde çok sınıflı saldırı tespiti (`Normal`, `DoS`, `Probe`, `R2L`, `U2R`); veri sızıntısını (data leakage) önlemek için `imblearn` pipeline içinde SMOTE ile şiddetli sınıf dengesizliği yönetimi.
- `GridSearchCV` ile Decision Tree, Random Forest ve AdaBoost modelleri karşılaştırılarak nadir saldırı sınıflarının tespiti iyileştirildi (`R2L` F1: `0.99`, `U2R` F1: `0.67`, macro F1: `0.93`).
- Modüler eğitim/tahmin script'leri (`train.py`, `predict.py`) ve bir **FastAPI** servis katmanı (`GET /health`, `POST /predict`) ile paketlendi.

### [Network Anomaly Detection System](https://github.com/Hakan-AKILLI/NETWORK-ANOMALY-DETECTION-SYSTEM) — Gerçek Zamanlı ARP Spoofing Tespit Aracı
`Java` `ARP Protocol` `Network Security` `Cross-Platform CLI`
- Yerel işletim sisteminin ARP tablosunu (Windows'ta `arp -a`, Linux/macOS'ta `arp -n`) 5 saniyelik aralıklarla sürekli izleyen, harici bağımlılığı olmayan hafif Java CLI güvenlik aracı.
- IP-MAC eşleşmelerini bellekte takip eder ve bir IP adresi beklenmedik şekilde farklı bir MAC adresine çözümlendiğinde gerçek zamanlı konsol uyarısı üretir (ARP spoofing / MAC klonlama göstergesi).

### [CubeWars](https://github.com/Hakan-AKILLI/CubeWars) — 3D First-Person Shooter Oyunu
`Unity` `C#` `Physics Raycast` `Animator` `Windows Release`
- Düşmanların rastgele doğma noktalarından sürekli olarak gelip oyuncuyu takip ettiği birinci şahıs hayatta kalma FPS oyunu.
- Fare ile kamera kontrolü, Canvas UI nişangah, `Physics.Raycast` tabanlı ateş etme mekaniği, silah geri tepme animasyonları ve düşman yok edildiğinde parçacık (VFX) efektleri geliştirildi.
- Çarpışma tabanlı oyuncu canı ve Game Over durum yönetimi oluşturuldu ve oynanabilir [v1.0.0 Windows sürümü](https://github.com/Hakan-AKILLI/CubeWars/releases) ile paketlendi.

---

## Eğitim & Diller

- **Ostim Teknik Üniversitesi** — Bilgisayar Mühendisliği Lisans *(Son sınıf, GNO: 3.39)*
- **Diller:** Türkçe *(Ana dil)* · İngilizce *(B2)*
