# kanit_v35 — V3.5 VMProtect etap zinciri kanıtları

Ortam: rootless Wine 10 + Xvfb `:95` (1600×1000), hedef **GERÇEK VMProtect
Ultimate 3.9.4** (statik MSVC Qt5, kendi koruması altında, wllightt/VMprotect-archive).
Ajan: `uqt_agent` V3.5. **SS/OCR analiz kullanılmadı** — SS'ler yalnızca kullanıcıya
kanıt; her analiz bellek düzeyinde yapıldı.

## etaplar/ — 9 etap raporu (etap etap ne yapıldı)

| Dosya | Etap | Kanıtladığı |
|---|---|---|
| `etap1.md` | İlk menü analizi | MainWindow başlığı bellekten: "VMProtect Ultimate [registered]"; QuickStart Open.../Examples.../Help; 3700+ QObject |
| `etap2.md` | exe yükleme | argv yükleme → başlık "KonsolHelloworld_x64.exe.vmp — ..." (proje GUI tarafından varsayılanlarla oluşturuldu) |
| `etap3.md` | Options seçimi | 1.tab=Project (propget checked), 2.tab=project ağacı QTreeView; Options satırı xclick + merkez sayfa currentIndex=4 |
| `etap4.md` | Özellik listesi | `objects class=BoolProperty` + `peek +0x38` → 5×Yes + 13×No tam listesi |
| `etap5.md` | Tüm Yes → No | çift-tık UI toggle + poke/peek doğrulama (5 özellik 1→0) |
| `etap6.md` | Yalnız VirtualizationTools=Yes | toggle + peek=1 doğrulaması — derleme bu bellek durumuyla yapıldı |
| `etap7.md` | Compile düğmesi | `find text=Compile` → QToolButton (320,5,27×27); `geo` kalibrasyonu → XTEST tıklama (333,67) |
| `etap8.md` | Derleme aşamaları | watch: ProgressDialog+QProgressBar+QLabel("SavingStartupCode...") bellekte; Compiling/Saving/Saving Startup Code + Confirmation; Yes tıklandı → korumalı exe ÇALIŞTI |
| `etap9.md` | Nihai doğrulama | .vmp.exe PE yapısı (orijinal bölümler ham + .vmp0/1/2); VM-tespit diyaloğu bellekte UTF-16 @aynı adres düzeni |

## Kanıt logları

| Dosya | İçerik |
|---|---|
| `fazKAL.log` | Temiz zincir koşusu: satır-y kalibrasyonu, 5×Yes→No toggle, VirtualizationTools→Yes, Compile tıkı, aşama izleme (oran/piksel), Confirmation, çıktı 12.876.800 bayt |
| `etapZ789_agent.jsonl` | Etap 7/8/9 ajan JSON-lines oturumu (find Compile → tık → watch olay akışı → Confirmation düğme çözümü → çıktı boyutu) |
| `etap_formal_A.log` | Formal A koşusu (options seçimi + özellik durumları) |
| `etap_formal_B.log` | Formal B koşusu (Compile düğme aday taraması: "ADAY (27x27): gx=320 gy=54") |
| `etap_formal_C.log` | Formal C koşusu (ajansız derleme: Confirmation → korumalı exe çalıştı → VM-tespit diyaloğu) |
| `bit_deneyi_VIRT.log` | Kontrollü bit deneyi: VirtualizationTools baytının derleme boyutuna etkisi |
| `kanit_helperdebug_yaratma.log` | HelperDebug dış-exe izleyicisi: çıktı exe'nin OLUŞTURULMASI 0 → +12.800 → +7.958.333 → … → 13.536.768 bayt (110 olay) — exeyi nerede oluşturduğu buradan okunur |

## Sonuç

`KonsolHelloworld_x64.vmp.exe` üretildi (tüm koruma seçenekleri No + yalnız
VirtualizationTools=Yes bellek durumuyla). VM-tespit çalışıyor: sandbox
(CPUID hypervisor bayrağı VAR) içinde çalıştırıldığında 300×80 "Sorry, this
application cannot run under a Virtual Machine." diyaloğu açıldı — mesaj
süreç belleğinde UTF-16 olarak da bulundu (kullanıcının derlemesiyle aynı
adres düzeni).
