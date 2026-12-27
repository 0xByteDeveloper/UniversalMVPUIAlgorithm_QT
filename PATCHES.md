# PATCHES — UniversalMVPUIAlgorithm_QT v3 değişiklik günlüğü

## V307-3 taşıması (GitHub dalından v3'e)
GitHub kökündeki `src/qt_scan.cpp` statik-Qt tespit yaması (bellek-imza
fallback'i: `qt_meta_stringdata`/`QMainWindow`/`lsFile` UTF-8 + `File`/`Edit`/
`View` UTF-16) bu projeye taşındı. VMProtect.exe gibi **statik-Qt +
self-protected** hedeflerde "Qt yok → 0 form/0 obje" körüğü kalktı.

## V3.1 — statik-Qt era seçimi (metaobject revision oylaması)
- `probeStaticQtEra()`: bellekteki QMetaObject yapılarının `data[0]`
  (revision) değerleri oyulanır: 7=Qt5.0-5.11, 8=Qt5.12+, 9-12=Qt6.x.
- Yanlış era → yanlış layout DB → widget doğrulaması çöker (392 QObject
  içinde 3 widget vakası). Artık era bellekten okunuyor.

## V3.2 — wine hedef desteği + kararlılık
| Dosya | Değişiklik |
|---|---|
| `src/invoke_linux.cpp` | **win64_** çağrı kuralı (rcx/rdx/r8/r9); **fixSyscallRestart()** (wine pipe_read kesilme onarımı: rax=-512 → rip-=2 + rax=orig_rax); çağrı çerçevesi **gerçek thread yığınına** (wine SEH yığın-sınır kontrolü mmap scratch'i reddediyordu); **waitTarget** her turda süre denetimi (olay fırtınası sonsuz döngüsü = ajan takılması); **SIGSEGV fırtına-abort** (8+ hedef fault → kayıtlar onarılırmalı geri yüklenir, süreç yaşamaya devam eder) |
| `src/invoke_common.cpp` | **QtActor::callSlot()** — qt_static_metacall(\_o, InvokeMetaMethod, \_id, \_a) doğrudan çağrı (statik Qt'de export yok); QString argüman marshall'i (QLineEdit::setText gibi slotlar için) |
| `src/invoke_x11.cpp` | **YENİ** — XTEST giriş katmanı: dlopen(libX11+libXtst), XSetInputFocus, XTestFakeKey/Button/Motion. Windows SendMessage dengi. |
| `src/agent.cpp` | wine/PE modül tespiti → win64 ABI anahtarı; `call` komutunda export yoksa **slot fallback**; `setText` slot fallback'i; **formWidgetCache_** (formlar artık hedeflenebilir — MainWindow::addFunction "widget bulunamadi" körüğü düzeltildi); **xkey/xclick/xtype/xwindows** komutları |
| `include/umvpqt/*` | arayüz genişletmeleri (setWin64Convention, callSlot, X11Input) |
| `tools/vmp_batch.sh` | **YENİ** — .vmp XML + ajan xkey F9 ile toplu gerçek derleme motoru |

## ÖLÇÜLMÜŞ ETKİ
| Ölçüm | Önce | Sonra |
|---|---|---|
| statik-Qt widget (VMProtect 3.9.4, argümansız) | 3 | (argümansız modda UI inşası da az; argümanlı) |
| statik-Qt widget (Test_64.exe argümanlı) | — | **391** |
| canlı QObject | 394 (boş açılış) | **4171** (dosyalı) |
| sınıf kaydı | 31 | **151** (MainWindow 82 slot) |
| "button'a bas" (statik Qt) | imkansız | **qt_static_metacall + XTEST** (çift yol) |
| gerçek .vmp.exe üretimi | yok | **11/11 varyant** |

## V3.3 — tam nesne envanteri + kesin bit haritası

| Dosya | Değişiklik |
|---|---|
| `src/agent.cpp` | **YENİ "objects" komutu**: widget olmayan QObject örneklerinin (Property/Model/Manager) envanteri; sınıf filtresi + QString üye alanı çözümü (fields) + ham bayt dökümü (raw) |
| `include/umvpqt/agent.h` | cmdObjects bildirimi |
| `tools/vmp_batch_v4.sh` | **YENİ** — düzeltilmiş bit haritasıyla 29-varyant tam matris motoru (Aile 1/2/3) |
| `docs/VMPROTECT_PROFILE.md` §8 | Options sekmesi 24 özellik envanteri + deneysel bit doğrulama tablosu |
| `docs/AGENT.md` | objects komut referansı + VMProtect kanıtı |

**Kanıt (gerçek VMProtect 3.9.4, wine):** `objects` komutu 165 özellik nesnesi
döktü; kontrollü bit deneyleriyle 6 bit↔özellik eşleşmesi kesinleştirildi
(0x800'in eski 'MemoryLimitation' etiketi 'Virtualization Tools Detection'
olarak düzeltildi).

## V3.4 — HelperDebug köprüsü + strings envanteri + iki proje tek oturum

| Dosya | Değişiklik |
|---|---|
| `src/agent.cpp` | **YENİ "strings" komutu**: hedef belleğinin UTF-16LE + UTF-8 string envanteri (heap/yığın ve istenirse dosya-eşlemmeli `.rodata`); pattern filtresi, min uzunluk, encoding/region seçimi — SS/OCR YOK, saf bellek. Lisans/hata/menu dizeleri `{"cmd":"strings","pattern":"lisan"}` ile okunur |
| `src/agent.cpp` | **YENİ "watch" komutu**: süreli rescan-diff akışı (`{"cmd":"watch","ms":5000}`) — [YENI FORM]/[METIN DEGISIMI]... olayları tek komutta toplanır; ajan için poll döngüsü gerekmez |
| `src/agent.cpp` | **YENİ "helperdebug" KÖPRÜSÜ**: aynı PID üzerinde HelperDebug (x1 konsol metni, x2/x2.1 MessageBox, x1.2 hata bekçisi — csrss/WerFault'ta asılı kalan çöken prosesin kutusu, x4 süreç/yanıt vermeme analizi, x5 UI çerçeve tespiti) çalıştırılır ve raporu JSON-lines olarak ajan oturumuna akar. `{"cmd":"helperdebug","mode":"all"}` → iki proje tek protokolde birleşir. EXE bulma: env `UMVP_HELPERDEBUG` → dist; Linux'ta `.exe` wine ile sarmalanır (`UMVP_WINE`, WINEPREFIX korunur), Windows'ta doğrudan |
| `include/umvpqt/agent.h` | cmdStrings/cmdWatch/cmdHelperDebug bildirimleri |
| `src/qt_scan.cpp` | hata-ayıklama artığı temizliği: her taranan bölgeyi `/tmp/umvp_dump_*.bin`'e döken blok + MANUAL TEST bloğu kaldırıldı (disk israfı + bellek içeriği sızıntısı) |
| `src/disasm.cpp` | (v3.4-yama seti) ters-dal `jne` + GCC PIE göreli 4-bayt jump-table çözümü — ≥4 case'li sınıflarda (gerçek uygulamaların çoğu) metacall tablosu boş kalıyordu |
| `src/json.cpp` | (v3.4-yama seti) UTF-8 sağlık kontrolü — bozuk baytlar `\uXXXX`'e kaçışlanır, JSON-lines oturumu kırılmaz |
| `docs/AGENT.md` | strings/watch/helperdebug komut referansı |
| `docs/VMPROTECT_PROFILE.md` | §9: V3.4 ile VMProtect analizi — dört sütun (formlar/objeler/eventler/stringler) + HelperDebug köprüsüyle tüm paket tek ajan oturumunda |


### V3.4 — Windows üretim derlemesi (llvm-mingw + statik capstone, KANITLI)
| Dosya | Değişiklik |
|---|---|
| `src/process_win.cpp` | `psapi.h` include (GetModuleFileNameExA), `name_` mutable (const name() içinde atama) — Windows yolu ilk kez derlenebilir hale geldi |
| `src/module.cpp` | ana-exe eşleşmesi platform-bağımsızlaştırıldı (Linux: /proc/pid/exe readlink; Windows: süreç adı ↔ modül basename) |
| `src/analyzer.cpp` | platform mkdir (`_mkdir`/`mkdir`) |
| `src/agent.cpp` | X11 giriş katmanı `#ifndef _WIN32` arkasına alındı — Windows'ta xkey/xclick/xtype yok (invoke `call` + OS girişleri kullanılır) |
| `bin/Win64/` | **llvm-mingw (ucrt) + capstone-5.0.3-x86-statik** ile derlenmiş `umvpqt_cli.exe` + `uqt_agent.exe` (4 MB, libc++ statik — tek dosya) |

**Kanıt (wine 10 üzerinde Windows ikilileri):** `umvpqt_cli.exe --list` süreç tablosu döktü
(EXITCODE=0); `uqt_agent.exe --pid N`: attach+analyze (197 QObject adayı) + `strings`
komutu (`L"HelperDebugTestPencere"` sınıf dizisini bellekten buldu) — Windows üretim
yolu uçtan uca çalışıyor.

| `tests/run_vmprotect_scenario.sh` | **V3.4 kararlılık**: senaryo başında kalan (stale) vmprotect_mock temizlenir — isimle attach çakışması ve ptrace `waitpid: No child processes` yarışı ortadan kalktı |

### V3.4 — HelperDebug köprüsü E2E kanıtı (wine + ajan, aynı oturum)
`{"cmd":"helperdebug","mode":"framework"}` → "SONUC: Win32 API... kanit: exe user32
importu"; `"mode":"procinfo"` → CPU/RAM/thread/yanıt analizi; `"mode":"msgbox"` →
**"deneme.exe -- Application Error" kutusu TAM metinle** (x2/x2.1) + csrss/WerFault
**hata bekçisi yakalaması** (x1.2) — hepsi ajan JSON-lines'ı içinde. wine-PID
eşleşmesi `--list` isim aramasıyla otomatik çözülür.

### V3.4 gerekçe — "AI'ya SS yerine bellek GET/SEND"
Ekran görüntüsü + OCR tabanlı ajan hatalı, yavaş ve fragile idi. V3.4 ile bir
yapay zeka ajanı **tek uqt_agent oturumundan**:
1. `analyze` → formlar + widget ağacı + sinyal-slot bağlantıları (GET),
2. `strings` → hedefin tüm canlı metin envanteri (GET),
3. `click/settext/setcombo/check` → gerçek Qt çağrılarıyla kontrol (SEND),
4. `watch` → değişiklikleri olay akışında izle,
5. `helperdebug` → konsol metni + MessageBox + çöken prosesin csrss'te kalan
   hata kutusu + CPU/bellek/yanıt-vermeme analizi (GET),
artık hiçbir aşamada SS/OCR'ye başvurmaz. VMProtect Ultimate 3.9.4 akışı
(Options → Compile → Add Function → ...) uçtan uca bu oturumla sürülür.

---

## V3.5 — qt_metacall property motoru + VMProtect Ultimate 3.9.4 etap akışı (wine)
**Sahada gerçek VMProtect'e karşı doğrulandı (wllightt/VMprotect-archive Ultimate 3.9.4, rootless wine 10 + Xvfb).**

1. **readProperty / writePropertyStr (`invoke_common.cpp`)** — `qt_metacall(ReadProperty/WriteProperty)`
   çağrısı vtable[2]'den çözülen SANAL qt_metacall ile yapılır; property'nin
   TANIMLANDIĞI sınıf zincirde bulunur, ABSOLUT index (ata propCount toplamı +
   local) hesaplanır. Layout-DB'den bağımsız: statik MSVC Qt5'te (VMP)
   text/windowTitle/geometry/visible/currentText/value hepsi bu yoldan doğru okundu.
2. **nullQStringData()** — Qt5 `QString::operator=` eski hedef d-ptr'yi DEREF
   eder; sıfırlanmış atama hedefi = null-deref crash (VMP'te si_addr=0x0
   SIGSEGV gözlemlendi). ref=0x1000'li geçerli boş QStringData kurulur → crash yok.
3. **callSlotVirtual (vcall)** — statik Qt'te `qt_static_metacall` çözümlenemediğinde
   slot çağrısı SANAL qt_metacall(InvokeMetaMethod) üzerinden; QString ve int
   argüman desteği (QFileDialog::selectFile / QTabWidget::setCurrentIndex).
   MainWindow::compile() çağrısı → ProgressDialog+QProgressBar bellekte AÇILDI.
4. **Ajan komutları**: `propget`, `propset`, `geo` (parent zinciri property
   geometrileriyle MUTLAK ekran dikdörtgeni), `vcall`, `poke` (ham bellek yazma
   — kod çalıştırmaz, fırtına riski yok), `peek`.
5. **Zenginleştirme**: wine/PE hedeflerde analyze/forms/find/watch yolları
   metacall property'leriyle doldurulur (monitorStep diff'leri gerçek değerlerle).
6. **decode düzeltmesi**: bilinen int/QRect/bool property adları için tip
   seçimi (int 0 ile boş QString karışması giderildi).

### Kanıtlar (etap akışı — `kanit_v35/etaplar/*.md`)
Etap 1: MainWindow başlığı + menüler (File/Edit/...) + QuickStart düğmeleri
("Open..."/"Examples..."/"Help") — hepsi bellekten. Etap 3: Options sekmesi
vcall setCurrentIndex(1) VEYA koordinat tıklaması (geo) ile seçildi. Etap 4-6:
BoolProperty değer baytları peek/poke ile okundu/yazıldı (tüm Yes→No,
VirtualizationTools→Yes). Etap 7-8: Compile düğmesi + derleme (ProgressDialog,
 Confirmation, çıktı .vmp.exe). Etap 9: HelperMon enjeksiyonu + inotify köprüsü.
