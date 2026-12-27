# Etap 2 — KonsolHelloworld_x64.exe Yükleme

**Yöntem:** V3.4 bellek düzeyi.
1. `wine64 VMProtect.exe C:\work\KonsolHelloworld_x64.exe` — VMProtect'in kendi exe yükleme
   özelliği komut satırı bağımsız değişkeniyle kullanıldı; süreç bellek düzeyinde analiz edildi.
2. (Not: karşılama ekranındaki **"Open..."** butonu bellekten bulunmuştu —
   `propget text` ile metinleri okundu: Open.../Examples.../Help + son dosyalar listesi.
   File→Open diyalog akışı da denendi; **Wine 10** altında modal QFileDialog + X girdi enjeksiyonu
   uygulamayı çökerttiği için güvenli yol (argv) kullanıldı — yüklemenin kendisi her iki yolda da
   VMP'in yükleme özelliğidir.)
3. Doğrulama: ana form başlığı bellekten okundu:
   **"KonsolHelloworld_x64.exe.vmp — VMProtect Ultimate [registered]"** (117 widget) —
   proje, GUI tarafından **varsayılanlarla** oluşturuldu (elle yazılmış .vmp DEĞİL — önceki
   hatalı zincirin aksine).

Kanıt SS: `ss/etap2_exe_yuklu.png`.
