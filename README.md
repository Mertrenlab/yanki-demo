# Yankı demosu

Enkazdaki telefonu bulan, sonra telefona "sırtını dönüp" çevresindeki hareketi dinleyen anten fikrinin tarayıcıda çalışan 3 boyutlu simülasyonu.

## Açmak

`index.html` dosyasını tarayıcıda aç. Kurulum gerekmez, ama 3 boyutlu sahne (three.js) ve yazı tipleri internetten yüklenir. Sahne açılmazsa göstergeler yine çalışır.

## Neye dayanıyor

- Işıma desenleri: 2,45 GHz'te yedi çubuklu (1 aktif, 6 parazitik) antenin 64 anahtar durumu. İnce çubuk ve sonsuz toprak plakası varsayan basit bir modelle hesaplandı.
- Örnek değerler: yansıma gücü, gürültü, hareket eşiği ve mesaj okuma oranı. Bunlar ölçüm değildir ve kodda `ECHO`, `NOISE`, `LIMIT` adlarıyla durur.

Anten henüz üretilip ölçülmedi. Yankı sınıf ölçeğinde bir gösterim fikridir, kurtarma cihazı değildir.
