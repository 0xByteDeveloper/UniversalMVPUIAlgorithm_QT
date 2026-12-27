# Etap 3 — Tab2'de Options Seçimi (bellek düzeyi, SS analizsiz)

**Yöntem (2. tür — koordinat + bellek doğrulaması):**
1. Sol panel dikey tab1 (radyo grubu): `project / functions / details(objectName)` —
   `propget checked` ile **project** radyosunun seçili olduğu doğrulandı (değiştirilmedi; tab1=1. seçenek).
2. Tab2 = sol ağaç (`QTreeView objectName=project` @ (65,87,320x893)).
   Satır taraması V3.4 ile yapıldı: `xclick` + `propget currentIndex` (sağ içerik stack 0x2cde20):
   satır bantları y≈117→idx1, y≈144→idx14, y≈171→idx1, y≈198→idx3, **y≈216-243→idx4**.
3. **Kanıt (poke-diff):** VirtualizationTools değer baytı 0→1 poke edilip sayfa değiştirilip geri gelindiğinde
   yalnızca **y=225 satırının sayfası** grid'de yerel piksel farkı üretti (Yes/No hücresi) → o sayfa
   Options listesini görüntülüyor. (Önceki oturumda y=217 yanlışlıkla bir üst satır olan **Files**'a denk
   gelmişti — bu kez satır doğrulaması yapıldı.)
4. **Options satırı tıklandı: `xclick (225,229)` → içerik stack currentIndex = 4 (=4 = Options).**

Kanıt SS: `ss_temiz/etap3_options_secili.png`.
