[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextDevOps

## NextDevOps nedir?

NextLife'ın tüm HCC projelerine hizmet veren bağımsız derleme, sürüm hazırlığı ve operasyonel süreklilik çalışma alanıdır. Otonom üretim erişimi olmadan tekrarlanabilir derleme, teslimat, ortamlar, gözlemlenebilirlik, yedekleme/geri yükleme ve yerel sürekliliği planlar.

**Durum:** Özel kuruluş dokümantasyonu çalışma alanı; çalışan servis, konuşlandırılmış ajan, yetki, doğrulanmış proje sonucu veya otomatik kural uygulaması söz konusu değildir.

## Rol ve çalışma standartları

[NextDeveloper](https://github.com/human-centered-computing/nextdeveloper) içindeki **DevOps Uzmanı** rolü burada yetkilendirilmiş insan, yapay zekâ veya hibrit olarak çalışır. İnsan sorumluluğu, bağımsız inceleme ve insan onayı gereklidir.

- Sürümlü derleme/operasyon kılavuzları, ortam önkoşulları, sabit bağımlılıklar ve çıktı kökeni.
- Sürüm hazırlığı, dağıtım ve geri alma planları, asgari yetki sınırları ve onay aşamaları.
- Gerçek test kanıtı ve bilinen kısıtlarla yedekleme, geri yükleme, yerel/çevrimdışı süreklilik ve felaket kurtarma planları.
- NextMonitor ve NextLog ile koordinasyon, bağımsız NextSecurity kontrolleri ve NextAudit kanıt incelemesi; insan yayın onayının kaydı.

NextRoadmap planlamayı, NextDevOps operasyon çalışma kayıtlarını yönetir; gerçek CI/CD ve ortam yapılandırması yetkili depo/ortamda kalır. Varsayılan olarak dağıtım, kimlik bilgileri veya üretim erişimi yoktur.

## Proje çalışma alanları ve iş akışı

- Her projenin/modülün sabit kimliği ile kökte tek klasör kullanılır. Yetkilendirilmiş çalışma başladığında klasör oluşturulup burada listelenir; sonraki güncellemelerde aynı klasör kullanılır. Yinelenen veya boş proje klasörleri oluşturulmaz.
- Önce onaylı [NextRoadmap](https://github.com/human-centered-computing/nextroadmap) proje analizi ve ilgili HCC politikaları okunur. [Çalışma kayıt şablonu](templates/WORKSPACE.md) kullanılır.
- Kapsam, rol, sorumlu insan, kesin kaynak sürümü, kanıt, karar, kısıtlar, ölçülebilir kabul ve insan faydası, bağımsız inceleme ve gerekli insan onayı kaydedilir. Kapsamı belirli değişiklikler incelenebilir PR'larla sunulur.
- Gizli bilgiler, kişisel veriler ve hassas kanıtlar olağan Git geçmişinde tutulmaz; yetki dahilinde erişim kontrollü kanıta bağlantı verilir. Kendi çalışmasını onaylama, kapsamı sessizce genişletme ve kanıtsız sonuç iddiası yasaktır.

## Projeler

Henüz projeye özel çalışmaya başlanmamıştır.

## Ortak politika

[Mühendislik standartları](https://github.com/human-centered-computing/.github/blob/main/ENGINEERING-STANDARDS.md) · [Yapay zekâ yönetişimi](https://github.com/human-centered-computing/.github/blob/main/AI-GOVERNANCE.md) · [Güvenlik](https://github.com/human-centered-computing/.github/blob/main/SECURITY.md).

İngilizce esas sürümdür. Kök README dosyaları dört dilli standarda uyar. Depo özeldir; gelecekte yayın ve lisanslama uygun inceleme gerektirir. Yayın veya lisans hakkı verildiği anlamına gelmez.
