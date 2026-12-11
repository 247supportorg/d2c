# Değişiklik Kaydı (Changelog)

Bu dosya, **d2c** projesinde ilk commit'ten itibaren yapılan tüm değişiklikleri Türkiye Türkçesiyle kronolojik olarak kaydeder.

Biçim, [Keep a Changelog](https://keepachangelog.com/tr/1.1.0/) yaklaşımından esinlenmiştir. Sürüm numaralandırması ilerleyen aşamalarda etiketlerle (tag) birlikte kullanılacaktır.

---

## [Yayımlanmamış] — 2026-12-11

Projenin henüz kodu bulunmayan, yalnızca temel belge ve yapılandırma dosyalarının oluşturulduğu başlangıç aşaması. Açıkçası bu, "inşaata başlamadan önce evrak işlerini toparlayalım" aşaması.

### Eklenenler

- **README.md** — Projenin amacını Türkiye Türkçesiyle açıklayan kapsamlı belge eklendi. Belge; internet üzerinden akan her türlü verinin (ağ trafiği, disk trafiği, yönetimsel araçlar, Zabbix/Prometheus gibi izleme ve monitör araçları, sosyal medya akışları, sohbet botları, Forgejo ve Woodpecker CI/CD süreçleri) tek bir dashboard üzerinden gözlemlenmesini hedefleyen bir Go tabanlı backend projesinin tanıtımını, özelliklerini, hedeflenen mimarisini, teknoloji seçimlerini, kurulum/kullanım akışını, yol haritasını ve katkı rehberini içerir.
- **.gitignore** — Hem **Go** hem de **Emacs** geliştirme ortamına yönelik ignore kuralları eklendi:
  - Go: derleme çıktıları ve ikili dosyalar (`*.exe`, `*.so`, `*.dll`, `*.test` vb.), kapsam (coverage) çıktıları (`*.out`), yerel derleme dizinleri (`/bin/`, `/build/`, `/dist/`), Delve hata ayıklayıcı çıktıları (`__debug_bin*`) ve profil/iz (trace) dosyaları (`*.prof`, `*.pprof`, `*.trace`).
  - Emacs: derlenmiş Lisp dosyaları (`*.elc`, `*.eln`), yerel derleme önbelleği, kilit ve otomatik kayıt dosyaları (`.#*`, `#*#`), yedek dosyalar (`*~`), masaüstü/oturum/geçmiş dosyaları ve TRAMP geçmişi.
  - Ayrıca işletim sistemi ve editör artıkları (`.DS_Store`, `Thumbs.db`, `.vscode/`, `.idea/`) ile ortam/gizli dosyaları (`.env`, `.env.example` hariç) için kurallar eklendi.
  - `go.sum` dosyasının commit edilmesi gerektiği için bilinçli olarak ignore edilmedi.

### Eklenenler (Lisans)

- **LICENSE** — Proje, **MIT Lisansı** ile lisanslandı. Telif hakkı: *Copyright (c) 2026-2027 Masscollabs Services*.
- **README.md** — "Lisans" bölümü, önceden yer alan "Lisans bilgisi, proje olgunlaştığında eklenecektir." ifadesi yerine MIT lisans metniyle güncellendi.

### Eklenenler (Belgeler ve ChangeLog)

- **CHANGELOG.md** — İlk commit'ten itibaren yapılan her şeyi Türkiye Türkçesiyle kaydeden değişiklik günlüğü.
- **README.en.md** — `README.md`'nin ABD İngilizcesi çevirisi; New York ağzıyla, gündelik ve sokak diline yakın bir tonla yazıldı. Aynı yapı ve teknik içerik korundu; lisans metni hukuki olduğu için birebir bırakıldı.
- **CHANGELOG.en.md** — `CHANGELOG.md`'yi madde madde aynalayan bu ABD İngilizcesi değişiklik günlüğü.

---

## Commit Günlüğü

| Tarih | Commit | Açıklama |
|-------|--------|----------|
| 2026-12-11 | `2eafa78` — *ilk* | Proje deposunun başlatılması; `README.md` ve `.gitignore` eklendi. |
| 2026-12-11 | `8928016` — *lisans* | `LICENSE` (MIT) eklendi ve README'nin lisans bölümü güncellendi. |
| 2026-12-11 | `bca3363` — *ChangeLog eklendi* | `CHANGELOG.md` eklendi. |
| 2026-12-11 | `71e2616` — *NewYorkUS* | `README.en.md` ve `CHANGELOG.en.md` eklendi. |

---

## Notlar

- Bu kayıt, depodaki ilk commit (`2eafa78`) ile başlar ve sonraki tüm commit'lerle birlikte güncellenmelidir.
- Yeni değişiklikler eklendikçe ilgili başlık altında (**Eklenenler**, **Değiştirilenler**, **Düzeltilenler**, **Kaldırılanlar**, **Güvenlik**) toplanması önerilir.
