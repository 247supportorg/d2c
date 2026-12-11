# d2c — Tek Panelden Her Şeyi İzle

**d2c**, internet üzerinden akan her türlü veriyi tek bir dashboard (kontrol paneli) üzerinden gözlemlemeyi amaçlayan bir izleme ve yönetim platformudur. Ağ trafiğinden disk hareketlerine, Zabbix/Prometheus gibi izleme sistemlerinden sosyal medya akışlarına, sohbet botlarından Forgejo ve Woodpecker CI/CD süreçlerine kadar dağınık hâlde duran bilgi kaynaklarını tek bir yerde toplar.

Backend tarafı tamamen **Go** programlama dili ile geliştirilmiştir; ön yüz ise bu backend'i besleyen tek bir web dashboard'udur. Amaç, farklı araçların ayrı ayrı panellerine bakmak zorunda kalmadan, sistemin bütünündeki durumu tek ekranda anlamaktır.

---

## Amaç

Modern altyapılar; sunucular, izleme araçları, CI/CD hatları, sosyal medya hesapları ve otomasyon botları gibi birçok ayrı bileşenden oluşur. Her bileşenin kendi arayüzü, kendi metrikleri ve kendi uyarı mekanizması vardır. Bu dağınıklık hem zaman kaybına hem de gözden kaçan olaylara yol açar.

**d2c** bu dağınıklığı ortadan kaldırmayı hedefler:

- Farklı kaynaklardan gelen verileri **tek bir dashboard** altında toplamak,
- **Gözlemlenebilirliği (observability)** tek noktadan sağlamak,
- Operasyonel ve yönetimsel araçları aynı çatı altında birleştirmek,
- Durumu **gerçek zamanlıya yakın** biçimde görünür kılmak.

---

## Özellikler

### Ağ ve Disk İzleme
- Ağ trafiği (bant genişliği, bağlantılar, paket akışı) takibi
- Disk giriş/çıkış (I/O) trafiği ve doluluk oranlarının izlenmesi
- Kaynak kullanımının (CPU, bellek, ağ, disk) tek panelde görselleştirilmesi

### İzleme ve Gözlemlenebilirlik Araçları
- **Zabbix** entegrasyonu ile host ve servis durumlarının takibi
- **Prometheus** metriklerinin dashboard üzerinden sorgulanması ve gösterimi
- Uyarı (alert) ve anomali durumlarının merkezî görünümü

### Sosyal Medya Takibi
- Birden fazla sosyal medya hesabının/akışının tek yerden izlenmesi
- Paylaşım, etkileşim ve bildirimlerin birleşik görünümü

### Sohbet Botu Yönetimi
- Sohbet botlarının (chat bot) tek noktadan izlenmesi ve yönetilmesi
- Bot durumları, çalışma logları ve etkileşimlerinin takibi

### Yönetimsel Araçlar
- Sistem ve servis yönetimi için ortak kontrol yüzeyi
- Yapılandırma ve durum bilgilerinin merkezî görünümü

### CI/CD Takibi
- **Forgejo** (git sunucusu / depo yönetimi) durumunun takibi
- **Woodpecker CI** ile derleme, test ve dağıtım (pipeline) süreçlerinin izlenmesi
- Pipeline başarı/başarısızlık durumlarının dashboard üzerinden görülmesi

---

## Mimari (Genel Bakış)

```
 ┌──────────────────────────────────────────────────────────────┐
 │                        d2c Dashboard                          │
 │                   (Tek Panel / Web Arayüzü)                   │
 └───────────────────────────────▲──────────────────────────────┘
                                 │ HTTP / API
 ┌───────────────────────────────┴──────────────────────────────┐
 │                    Go Backend (API Katmanı)                   │
 │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐  │
 │  │ Ağ / Disk  │ │ İzleme     │ │ Sosyal     │ │ CI/CD      │  │
 │  │ Toplayıcı  │ │ Adaptörleri│ │ Medya      │ │ Adaptörleri│  │
 │  └────────────┘ └────────────┘ └────────────┘ └────────────┘  │
 └───────┬──────────────┬─────────────┬──────────────┬───────────┘
         │              │             │              │
    ┌────▼────┐   ┌─────▼─────┐  ┌────▼─────┐  ┌─────▼──────┐
    │  Host   │   │ Zabbix /  │  │ Sosyal   │  │ Forgejo /  │
    │ Metrik  │   │ Prometheus│  │ Medya    │  │ Woodpecker │
    └─────────┘   └───────────┘  └──────────┘  └────────────┘
```

Backend, her veri kaynağı için ayrı bir **adaptör/toplayıcı** katmanı kullanır. Böylece yeni bir araç (örneğin başka bir izleme sistemi ya da başka bir CI aracı) eklemek, mevcut yapıyı bozmadan mümkün olur.

> Not: Bu depo, projenin başlangıç aşamasındadır. Yukarıdaki mimari, hedeflenen yapıyı özetler; modüller geliştirildikçe bu bölüm güncellenecektir.

---

## Kullanılan Teknolojiler

- **Dil:** Go (backend)
- **Arayüz:** Tek panel web dashboard
- **Entegrasyonlar (hedeflenen):** Zabbix, Prometheus, Forgejo, Woodpecker CI, sosyal medya API'leri, sohbet botu platformları

---

## Kurulum

> Proje geliştirme aşamasında olduğundan kurulum adımları, ilk sürüm yayımlandığında kesinleşecektir. Aşağıdaki bölüm hedeflenen akışı gösterir.

```bash
# Depoyu klonlayın
git clone <depo-adresi>
cd d2c

# Bağımlılıkları indirin
go mod download

# Çalıştırın
go run ./...
```

### Gereksinimler
- Go (güncel kararlı sürüm)
- Erişilebilir Zabbix / Prometheus / Forgejo / Woodpecker örnekleri (entegrasyonlar etkinleştirilecekse)

---

## Kullanım

Dashboard başlatıldıktan sonra tarayıcıdan erişilir; tüm izleme kaynakları tek ekranda sekme veya kartlar hâlinde sunulur. Yapılandırma ve entegrasyon ayarları, ilgili modüller geliştikçe bu bölümde ayrıntılandırılacaktır.

---

## Yol Haritası

- [ ] Temel Go backend iskeleti ve API katmanı
- [ ] Ağ ve disk metrik toplayıcıları
- [ ] Zabbix ve Prometheus adaptörleri
- [ ] Sosyal medya akış entegrasyonu
- [ ] Sohbet botu yönetim modülü
- [ ] Forgejo ve Woodpecker CI/CD takip modülü
- [ ] Tek panel dashboard arayüzü
- [ ] Kimlik doğrulama ve yetkilendirme
- [ ] Uyarı (alert) mekanizması

---

## Katkı

Katkılar memnuniyetle karşılanır. Bir hata bildirimi veya öneri için issue açabilir, geliştirme için pull request gönderebilirsiniz. Lütfen mevcut kod stiline ve proje yapısına uyum gösterin.

---

## Lisans

MIT License

Copyright (c) 2026-2027 Masscollabs Services

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
