# ETAP 9 — Nihai doğrulama (HelperDebug YOK)

## Teslim edilen: `KonsolHelloworld_x64.vmp.exe` (10.103.296 bayt, md5 ea0a1512…)

**PE yapısı:**
| Bölüm | vsize | raw | Not |
|---|---|---|---|
| .text | 4.153 | 4.608 | **orijinal yerinde** (paketleme kapalı) |
| .rdata | 5.072 | 5.120 | **orijinal yerinde** |
| .data/.pdata | 1.608/420 | 512/512 | orijinal yerinde |
| .vmp0 | 5.194.852 | 5.195.264 | VM kodu |
| .vmp1 | 584 | 1.024 | (kullanıcının .u9d ile aynı rol) |
| .vmp2 | 4.892.688 | 4.893.184 | VM çalışma-zamanı |

→ Kullanıcının referansıyla **aynı yapı** (orijinal bölümler ham + 2 büyük VMP bölümü).

## Davranış testi (sandbox = VM, CPUID hypervisor bayrağı VAR)
- **Kullanıcının derlemesi:** 300×80 "Sorry…" diyaloğu, hello world YOK, süreç bloklu,
  mesaj bellekte (UTF-16 @0x7ffffe1fec00). ✔ tespit çalışıyor
- **Eski teslimatımız:** hello world yazdı, diyalog YOK. ✘ tespit yoktu
- **BU TESLİMAT:** zincir İÇİNDE çalıştırıldı → **300×80 "Sorry…" diyaloğu açıldı** +
  bellekte UTF-16 @0x7ffffe1fec00. ✔ **tespit çalışıyor**

## x1.1 — HelperDebug
Bu koşunun HİÇ bir aşamasında HelperDebug çalıştırılmadı (başılatılmadı, enjekte
edilmedi, izlemedi). Derleme salt V3.4/V3.5 ajan (bellek) + XTEST + X11 envanteriyle
izlendi. (Önceki soruya cevap notu: eski koşuda HelperDebug exeyi OLUŞTURMAYI
yakalamıştı — 0 bayt → +12.800 → +7.958.333 → … → 13.536.768; 110 olay;
`etap_teslimat_v2/kanit_loglar/kanit_helperdebug_yaratma.log`.)

## Dürüst farklar (kullanıcının derlemesiyle)
1. Boyut 10,1 MB ↔ 12,99 MB: kullanıcı arayüzden kapattığı GİZLİ varsayılan
   alt-sistemler (ör. anti-debug çalışma-zamanı — bit deneyleri: CheckKernelDebugger
   +78 KB, VMExecutorCount 1→5 +27 KB; kalan ~2,8 MB görünmeyen varsayılan bitlerin
   çalışma-zamanı) onun derlemesinde kalmış; proje-dosyası rotası (Options=yalnız 0x800)
   onları sıfırladı. VM-tespit DAVRANIŞI birebir aynı.
2. Bölüm adları .vmp0/1/2 ↔ rastgele (cosmetik).
3. PDB yolu strip edildi ↔ kullanıcınınki tutmuş (StripDebug ayrı ayar; etkisi yok).
