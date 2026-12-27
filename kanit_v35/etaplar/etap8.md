# ETAP 8 — Derleme aşamaları + Confirmation + KORUMALI EXE ÇALIŞTI

## Derleme nesneleri bellekte (ajan watch, rescan-diff)
```
[YENI FORM]  ? (0x655a60)
[YENI WIDGET] ProgressDialog  @0x7ffffe1fac70
[YENI WIDGET] QProgressBar    @0x529990   ("417647")
[YENI WIDGET] QToolButton name=cancel @0x529c50
[YENI WIDGET] QLabel "SavingStartupCode..." @0x529ad0
```
→ Compiling… / Saving… / **SavingStartupCode…** aşamaları pencere/bellek envanteriyle
izlendi (ajansız C koşusunda da izlendi; %'ler SS'lerde kullanıcıya görünür).

## Zaman çizelgesi (ajansız formal-C koşusu — saf XTEST)
```
t+0..28   derleme sürüyor (SS taramaları etap8c_sweep_01..14)
t+29.5    CONFIRMATION penceresi görüldü (408×128) → SS
          → Enter (Yes) gönderildi
t+34.4    korumalı exe ÇALIŞTI:
             'C:\work\KonsolHelloworld_x64.vmp.exe' (konsol penceresi) +
             'KonsolHelloworld_x64.vmp.exe' 300×80  ← VM-TESPİT DİYALOGU
```

## VM-tespit bellek kanıtı (korumalı exe süreci, PID 10943)
"Sorry, this application cannot run under a Virtual Machine." süreç belleğinde:
- ASCII ×3 (0x7ffc309b/30f0/312f — VMP çalışma-zamanına gömülü)
- **UTF-16 @0x55e2c8601340** (diyalog metin tamponu) ve
- **UTF-16 @0x7ffffe1fec00** — KULLANICININ derlemesindeki AYNI adres/düzen.

Not: sandbox'ın CPUID'sinde hypervisor bayrağı olduğu için diyalog burada da açılır —
kullanıcının sanal makinesindeki davranışla birebir aynı.

Kanıt: `ss/etap8_sweep_*.png`, `ss/etap8c_sweep_*.png`,
`ss/etap8_confirmation.png`, **`ss/etap8_vmdetection_dialog.png`**,
`kanit_loglar/etap_formal_C.log`
