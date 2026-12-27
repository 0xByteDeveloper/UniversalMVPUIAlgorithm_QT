# Etap 1 — İlk Menü (Karşılama Ekranı) Analizi

**Yöntem:** UniversalMVPUIAlgorithm_QT_v3 (V3.4) bellek düzeyinde (`attach` + `analyze` + `forms` + `objects`).
Ekran görüntüsü analizi **kullanılmadı**.

**Bulunanlar (bellek düzeyi):**
- Ana form: `MainWindow`, başlık **"VMProtect Ultimate [registered]"** (X11 pencere envanteri ile de teyit).
- analyze: 3700+ Qt nesnesi, ~400 widget, 3 form (MainWindow + desktop formları).
- Karşılama sayfası: sağ sütunda 3 büyük buton — **"Open..."** (811,506), **"Examples..."** (811,533), **"Help"** (811,560);
  sol sütunda son projeler listesi (örn. "KonsolHelloworld_x64.exe.vmp", test_*.vmp kayıtları).
- Sol tarafa ait Project/Functions/Resources radyo grubu henüz oluşturulmamış (proje yokken instantiate edilmiyor).

Kanıt SS: `ss_temiz/etap1_vmp_acilis.png` (yalnızca kanıt; analiz için kullanılmadı).
