MSE 3072 ÖDEV — GÖREV DAĞILIMI
Konu: Investigation of thermocouples (J Type Iron–Constantan)
Grup: Group7 (6 kişi)

━━━━━━━━━━━━━━━━━━
HOCANIN ŞARTLARI (herkes okusun)
━━━━━━━━━━━━━━━━━━
• Format: 1 kapak + 1 grup bilgi sayfası + 5–8 sayfa ana metin. Word, 12 punto, tek satır aralığı.
• Puanlama: Teori 50 · Uygulama 30 · Düzen/akış 20
• Detaylı MATEMATİKSEL TEORİ şart. Denklemi sadece yazıp geçmek yok: sembolleri açıklayın ve nereden geldiğini anlatın.
• Konuyu dersten DAHA DETAYLI anlatmamız lazım.
• Metin AI ile yazılırsa not ÇOK DÜŞÜK. AI'yi sadece araştırma için kullanın, kendi cümlelerinizle yazın. Hoca "anlayıp kendi kelimelerinizle açıklayabileceğiniz bir şey olsun" diyor.
• Herkes katkı vermek zorunda.

━━━━━━━━━━━━━━━━━━
HERKES İÇİN ORTAK KURALLAR
━━━━━━━━━━━━━━━━━━
• Her bölüm yaklaşık 1–1,25 sayfa (şekiller dahil).
• Her bölümde en az 1 şekil ya da tablo olsun. Altına kaynağını yazın.
• Denklemleri Word'ün denklem aracıyla yazın (Ekle → Denklem). Fotoğrafını yapıştırmayın.
• Kullandığınız her kaynağı bölümünüzün sonuna ekleyin (yazar, yıl, başlık, link). Kişi 1 hepsini birleştirecek.
• Ortak semboller:
  S = Seebeck coefficient (µV/°C)
  E veya V = thermoelectric voltage (mV)
  T = sıcaklık (°C ya da K)
  Π = Peltier coefficient
  μ = Thomson coefficient
• Dil: İngilizce (ders İngilizce).
• İç teslim: bölümünüzü [TARİH] tarihine kadar Kişi 1'e gönderin.

━━━━━━━━━━━━━━━━━━
BÖLÜMLER
━━━━━━━━━━━━━━━━━━

1) GİRİŞ + THERMOCOUPLE TÜRLERİ  →  Kişi 1: ________
(Ayrıca: kapak, grup bilgi sayfası, kaynakça, metni birleştirme)
• Thermocouple nedir, nasıl çalışır (iki farklı metal, iki uç, sıcaklık farkı → voltaj)
• Kısa tarihçe (Seebeck, 1821)
• J, K, T, E, N, S tiplerinin karşılaştırma tablosu: teller, sıcaklık aralığı, ortalama hassasiyet
• Neden Type J'yi seçtik
• Birleştirme: herkesin bölümünü tek dosyada toplayıp yazı tipini, şekil ve denklem numaralarını tek tipe getirmek, bölümler arasına geçiş cümleleri eklemek (20 puan buradan geliyor)

2) SEEBECK EFFECT  →  Kişi 2: Yunus Yener
• Seebeck effect'in tanımı
• Temel denklem: V = ∫ from T_ref to T_hot of (S_Fe − S_Constantan) dT
• Seebeck coefficient fiziksel olarak ne demek: sıcak uçtaki elektronlar soğuk uca difüze olur, voltaj oluşur
• Metallerde S'nin teorisi (Mott formula, free electron model)
• Neden Fe pozitif, Constantan negatif tel

3) PELTIER, THOMSON EFFECT VE THERMOCOUPLE KANUNLARI  →  Kişi 3: ________
• Peltier effect: bağlantı noktasından akım geçince ısı açığa çıkması ya da emilmesi
• Thomson effect: sıcaklık gradyanı olan tek bir telde akım geçince ısı
• Kelvin relations: Π = S·T ve μ = T·(dS/dT). Üç etkinin birbirine nasıl bağlandığını gösterin.
• Thermocouple kanunları:
  – Law of homogeneous circuit
  – Law of intermediate metals (araya üçüncü metal girerse ne olur)
  – Law of intermediate temperatures: E(T1,T3) = E(T1,T2) + E(T2,T3)

4) MALZEMELER: Fe ve CONSTANTAN  →  Kişi 4: ________
• Pozitif tel saf Fe: kristal yapısı (BCC α-Fe)
• Fe'nin Curie sıcaklığı (~770 °C) ve α→γ dönüşümü (912 °C): Type J'nin üst sıcaklık sınırını bunlar belirliyor. Nedenini açıklayın.
• Negatif tel Constantan (~%55 Cu – %45 Ni): Cu–Ni faz diyagramı (isomorphous / tam katı çözünürlük)
• Constantan neden seçiliyor: Seebeck coefficient'ı büyük ve negatif, direnci sıcaklıkla çok az değişiyor
• Fe'nin oksidasyonu ve paslanması: hangi atmosferde kullanılabilir, hangisinde kullanılamaz

5) ÖLÇÜM VE KALİBRASYON  →  Kişi 5: ________
• Standart referans tablosu ve polinom: E(T) = Σ c_i · T^i (NIST ITS-90 Type J katsayıları)
• Ters polinom: voltajdan sıcaklığa geçiş
• Cold junction compensation: E_ölçülen = E(T_sıcak) − E(T_referans) → E(T_sıcak) = E_ölçülen + E(T_referans)
• SAYISAL ÖRNEK: ölçülen mV + oda sıcaklığı verilip gerçek sıcaklığın hesaplanması (adım adım, birimleriyle)
• Tolerans sınıfları (IEC 60584 standardındaki Type J değerleri)
• Hata kaynakları: uzatma kablosu, gürültü, telin zamanla bozulması (drift)

6) UYGULAMALAR VE SINIRLAMALAR + SONUÇ  →  Kişi 6: ________
• Kullanım alanları: plastik enjeksiyon makineleri, ısıl işlem / tavlama fırınları, vakum ve indirgeyici atmosferler
• Koruyucu kılıf ve izolasyon (MI kablo, koruma tüpü)
• Sınırlamalar: üst sıcaklık limiti, oksitleyici ortamda Fe'nin bozulması, düşük sıcaklıkta paslanma
• Type K ile karşılaştırma: ne zaman J, ne zaman K
• Sonuç paragrafı: ödevin kısa özeti

━━━━━━━━━━━━━━━━━━
Takıldığınız yerde sorun. Bölümler birbirine bağlı (2 ↔ 3, 4 ↔ 6, 2 ↔ 5), komşu bölümle konuşun ki aynı şeyi iki kez yazmayalım.
