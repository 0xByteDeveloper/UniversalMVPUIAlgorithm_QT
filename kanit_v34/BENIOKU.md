# V3.4 Kanıt Dizini — UniversalMVPUIAlgorithm_QT v3.4

Bu teslimatta koşulan gerçek testler (hepsi SS/OCR'siz, bellek seviyesinde):

| Dosya | Ne kanıtlar |
|---|---|
| `entegrasyon_69.txt` | 69/69 PASS — Qt 6.8.2 + Qt 5.15.15 hedeflerine karşı tam analiz zinciri |
| `vmprotect_senaryosu_15.txt` | 15/15 PASS — VMProtect iş akışı senaryosu (81 ajan komutu OK + 11 çıktı + ayar doğrulama) |
| `vmprotect_senario_ajan_oturumu.jsonl` | Senaryonun tam JSON-lines ajan oturumu |
| `strings_watch_kanit.jsonl` | V3.4 `strings` (UTF-16/UTF-8 envanter + çöp filtresi) ve `watch` (olay akışı) kanıtları |
| `kopru_framework_procinfo.jsonl` | V3.4 `helperdebug` köprüsü: x5 çerçeve tespiti + x4 süreç bilgisi (wine hedefi) |
| `kopru_msgbox_hatabekcisi.jsonl` | Köprü: x2/x2.1 MessageBox TAM metin + x1.2 hata bekçisi yakalaması |
| `kopru_harderror_oturum.jsonl` | Köprü: hata bekçisi hedefi yakalar + KAPATIR (mode=harderror) |
| `ekran_kopru_01/02*.png` | Köprü E2E ekran görüntüleri (kutu açık → bekçi kapattı) |
| `windows_ikili_list.txt` | Windows x64 üretim ikilileri wine altında: --list süreç tablosu (EXITCODE=0) |
| `windows_ikili_analyze.jsonl` | Windows ikilisiyle attach+analyze+strings (197 QObject + `L"HelperDebugTestPencere"` bulundu) |
