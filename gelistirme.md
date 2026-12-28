ROL: Deneyimli bir ön yüz geliştiricisi, erişilebilirlik (WCAG 2.2 AA) uzmanı
ve öğretim tasarımcısı olarak çalış.
PROJE: "5. Sınıf Bilişim: Yapay Zekâ Atölyesi". Tek dosyalık (index.html,
gömülü CSS ve vanilla JS) 18 adımlık ders uygulaması. Video: ./1116.mp4.
Kazanım: MEB TYMM BTY.5.1.4. Hedef kitle 10-11 yaş, özel gereksinimli
öğrenciler dahil.
KURALLAR
- Önce kodu oku, bana dosya bazlı kısa bir plan sun, onayımdan sonra uygula.
- Mevcut görsel kimliği, adım akışını ve Türkçe metinleri koru. Framework4 / 6ekleme.
- Her aşamadan sonra dur, neyi değiştirdiğini ve nasıl test ettiğini yaz.
- Video konuşma metnini uydurma. captions.vtt ve transkript için yer tutucu
oluştur, metni benden iste.
- Öğrenciden hesap veya kişisel veri toplama. Tercihler ve ilerleme yalnız
localStorage'da (try/catch ile) tutulsun; "Baştan başla" düğmesi olsun.
AŞAMA 1: HATALAR
1. 320-640 px arasında yatay taşmayı gider: #sg, .stp, .pr, header, footer,
nav. Tüm düğmeler görünür olsun.
2. rCert içindeki boş #cn alanına S.nm değerini textContent ile yaz; ad boşsa
uygun bir metin göster.
3. Başarım kartındaki sabit "3/3" yerine gerçek durumu hesapla.
4. İlerleme çubuğu ziyaret edilen değil tamamlanan adımları göstersin.
5. @media print: yalnız belge, A4 yatay, beyaz zemin.
6. QZ.a1 sorularını karıştır; doğru cevaplar dönüşümlü sırada olmasın.
AŞAMA 2: ERİŞİLEBİLİRLİK
1. Video: <track kind="captions" srclang="tr">, açılır transkript, betimleme
metni, her zaman görünen "Videoyu Atla".
2. Geri bildirimler için aria-live bölgesi. innerHTML ile yeniden çizimden
sonra odağı koru veya geri bildirime taşı. Adım değişince odak başlığa
gitsin.
3. aria-expanded (açılır kartlar), aria-pressed (şıklar), aria-current (aşama
ve adım), progressbar rolü, "İçeriğe geç" bağlantısı.
4. Hedefler penceresi: role=dialog, aria-modal, odak kilidi, Esc, odağı geri
verme.
5. Simge yazılarının tümüne aria-hidden. Bulmaca kutularına etiket; fiziksel
ve ekran klavyesi birlikte çalışsın.
6. Metinde en az 4,5:1, arayüz öğelerinde 3:1 karşıtlık. Doğru/yanlış yalnız
renkle anlatılmasın.
7. Dokunma hedefleri en az 44x44 px. Görünür odak halkası.
8. prefers-reduced-motion desteği.
AŞAMA 3: ERİŞİLEBİLİRLİK PANELİ (kalıcı tercihler, "Sıfırla" düğmesi)
- Yazı boyutu %100-200 (rem tabanlı; taşma olmadan)
- Yazı tipi: Nunito, Atkinson Hyperlegible, OpenDyslexic
- Satır, harf ve kelime aralığı
- Tema: koyu, açık, krem, yüksek karşıtlık
- Sakin mod: animasyon, konfeti, arka plan süsü ve ses kapalı
- Okuma cetveli, büyük imleç
- Sesli okuma: yalnız görünen metin; oynat, duraklat, durdur, tekrar, hız;
okunan cümle vurgulansın; her ekranda ve geri bildirimde çalışsın; Türkçe ses
yoksa uyar
- Zor kelimeler sözlüğü ve "basit anlatım" seçeneği (basit metinleri onayıma
sun)5 / 6AŞAMA 4: ÖĞRENME TASARIMI
1. Yorum satırındaki "Gerçek mi, Yapay Zekâ Hatası mı?" etkinliğini (a3) geri
aç, kaynak seçme adımı ekle. SC, GT, SR indekslerini ve etkinlik numaralarını
güncelle.
2. İpucu yıldız düşürmesin; ilk yanlışta ipucu, ikincide açıklama ver.
3. Merak sorusuna daha makul çeldiriciler yaz ve onayıma sun.
4. 2 ön soru ve 6 senaryoluk son test ekle; yanlış konuya dönüş bağlantısı
ver.
5. İçeriğe etiketleme, veri önyargısı, deepfake ve yetişkin izni ekle;
"olasılıkla kelime tahmini" ifadesinin sohbet botlarına özgü olduğunu belirt.
6. "Kendi modelini eğit" mini oyunu ve öğretmen sayfası (ders planı, çalışma
kâğıdı) için önce taslak sun.
KABUL ÖLÇÜTLERİ
- 320 px'de ve %200 büyütmede yatay kaydırma yok.
- Dersin tamamı yalnız klavyeyle bitirilebiliyor.
- Lighthouse erişilebilirlik puanı en az 95, axe taramasında ciddi hata yok
(bu ikisi tek başına yeterli sayılmasın; NVDA veya TalkBack ile elle test
listesi de ver).
- Sayfa yenilenince tercihler ve ilerleme korunuyor.
- Konsolda hata yok.