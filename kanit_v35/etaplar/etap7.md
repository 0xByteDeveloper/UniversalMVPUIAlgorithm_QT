# ETAP 7 — Compile düğmesi (bellek + XTEST)

- Ajan `objects class=QToolButton` + `geo` ile araç çubuğu tarandı:
  **Compile düğmesi: QToolButton gx=320 gy=54 w=27 h=27** (önceki oturumun
  (320,5,27×27) + başlık-çubuğu 26/49 ofset kalibrasyonuyla tutarlı).
- **XTEST tıklaması: (333,67)** — düğme merkezi.
- (349,56,32×23) düğmesi ÇALIŞTIR'dur — tıklandığında hedefi çalıştırır/çökertir;
  düğme ayrımı bu koşuda boyut imzasıyla (27×27) yapıldı.

Kanıt: `kanit_loglar/etap_formal_B.log` ("ADAY (27x27): gx=320 gy=54")
