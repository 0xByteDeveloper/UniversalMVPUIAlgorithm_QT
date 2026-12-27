# Etap 5 — Tüm Yes Özelliklerini No'ya Çevirme (GERÇEK UI akışı)

**Yöntem:** Options sayfası açıkken her Yes hücresi **çift tıklandı** (`xclick (715, satır_y)`) —
combobox editörü gerçek toggle üretir: özellik setter'i çalışır, görünüm + **proje çekirdeği**
güncellenir (derleme bu çekirdekten okur). Satır y'leri poke-diff piksel kalibrasyonu ile bellek
düzeyinde bulundu.

| Özellik | Önce | Sonra |
|---|---|---|
| MemoryProtection | Yes | No |
| ImportProtection | Yes | No |
| ResourceProtection | Yes | No |
| PackOutputFile | Yes | No |
| StripDebugInfo | Yes | No |

Kanıt SS: `ss_temiz/etap5_hepsi_no.png`.
