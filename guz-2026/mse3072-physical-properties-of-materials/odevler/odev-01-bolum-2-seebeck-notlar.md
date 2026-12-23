# Ödev 01 — Bölüm 2: Seebeck Effect (Yunus'un çalışma notu)

> Bu not **anlamak için**. Ödev metnini buradan kopyalama, kendi cümlelerinle yaz. Hoca AI ile yazılmış metne çok düşük not veriyor.

## 1. Olay: tek bir telde ne oluyor?

- Bir metal çubuğun bir ucu sıcak ($T_H$), diğer ucu soğuk ($T_C$) olsun.
- Sıcak uçtaki elektronların ortalama enerjisi ve hızı daha yüksek. Bu yüzden elektronlar sıcak uçtan soğuk uca doğru net bir **difüzyon** yapar.
- Soğuk uçta elektron birikir, soğuk uç **negatif** yüklenir. Sıcak uçta elektron eksilir, sıcak uç **pozitif** kalır.
- Bu yük ayrışması çubuk içinde bir elektrik alan oluşturur. Bu alan elektronları geri iter.
- Devre açıkken net akım sıfırdır: difüzyon akımı, bu alanın oluşturduğu drift (sürüklenme) akımına eşit olunca denge kurulur. Uçlar arasında kalıcı bir $\Delta V$ oluşur.

**Seebeck coefficient** (Seebeck katsayısı) tanımı:

$$S = \frac{dV}{dT}$$

- $S$: Seebeck coefficient [V/K]. Metallerde genelde µV/K mertebesinde.
- $dV$: soğuk ucun sıcak uca göre potansiyeli [V]
- $dT$: sıcaklık farkı [K]

İşaret: elektronlar soğuk uca gidip orayı negatif yapıyorsa $S < 0$ olur. İşaret konvansiyonu kitaptan kitaba değişebilir. Hangi kaynağı kullanıyorsan onun tanımını yaz ve ödev boyunca aynısını kullan.

## 2. Neden tek telle ölçemiyoruz, neden iki metal gerekiyor?

- Voltmetreyi bağlamak için ikinci bir tel gerekir, o tel de aynı sıcaklık farkını görür.
- İkinci tel aynı metalse onun da aynı büyüklükte bir Seebeck voltajı olur ve iki voltaj birbirini götürür. Net sıfır.
- Farklı iki metal ($A$ ve $B$) kullanılırsa $S$ değerleri farklı olduğu için net bir voltaj kalır. **Thermocouple'ın çalışma prensibi bu.**

$$V_{AB} = \int_{T_0}^{T} \left(S_A - S_B\right)\, dT = \int_{T_0}^{T} S_{AB}\, dT$$

- $V_{AB}$: thermocouple'ın ürettiği voltaj (thermoelectric emf) [V]
- $S_A, S_B$: iki telin mutlak Seebeck katsayıları [V/K]
- $S_{AB} = S_A - S_B$: çiftin (relative) Seebeck katsayısı [V/K]
- $T_0$: referans (soğuk) uç sıcaklığı, $T$: ölçüm (sıcak) uç sıcaklığı

$S_{AB}$ sabit kabul edilirse integral kolayca alınır: $V_{AB} \approx S_{AB}\,(T - T_0)$.

**Type J için:** Fe ($A$, pozitif tel), Constantan ($B$, negatif tel). 0 °C civarında $S_{AB} \approx 50\ \mu V/°C$.

### Sayısal örnek

- **Verilenler:** Type J, referans uç $T_0 = 0$ °C, sıcak uç $T = 100$ °C
- **İstenen:** $V_{AB}$
- **Çözüm:** Standart referans tablosundaki değer $E(100\,°C) = 5{,}269$ mV.
  Ortalama katsayı: $\bar S_{AB} = \dfrac{5{,}269\ \text{mV}}{100\ °C} \approx 52{,}7\ \mu V/°C$.
  Bu değer 0 °C'deki ~50 µV/°C'den büyük, demek ki $S_{AB}$ sıcaklıkla artıyor. Yani eğri tam doğrusal değil.
- **Birim kontrolü:** mV / °C → µV/°C ✔

> Doğrusal olmaması önemli: Bölüm 5 (kalibrasyon polinomu) bunun üzerine kurulu. Bölüm 5'i yazan kişiyle konuş.

## 3. Mikroskobik teori 1: free electron model ile basit türetme

Metalde elektronlar Fermi-Dirac dağılımına uyar. Sıcaklık değiştiğinde sadece Fermi enerjisi $E_F$ civarında, yaklaşık $kT$ genişliğindeki elektronlar etkilenir. Elektronların çoğu "donmuş" durumdadır.

Free electron gas'ta elektron başına ortalama enerji:

$$E_{av} = \frac{3}{5}E_F\left[1 + \frac{5\pi^2}{12}\left(\frac{kT}{E_F}\right)^2\right]$$

- $E_{av}$: elektron başına ortalama enerji [J ya da eV]
- $E_F$: Fermi enerjisi [eV], metallerde birkaç eV
- $k$: Boltzmann sabiti ($8{,}617\times10^{-5}$ eV/K)
- $T$: sıcaklık [K]

Sıcaklığa göre türevi alınırsa:

$$\frac{dE_{av}}{dT} = \frac{\pi^2 k^2 T}{2E_F}$$

Basit enerji argümanı şöyle: sıcaktan soğuğa giden elektronun taşıdığı fazla enerji, oluşan potansiyel farkıyla dengelenir, yani $e\,dV \approx -dE_{av}$. Buradan:

$$S = \frac{dV}{dT} \approx -\frac{\pi^2 k^2 T}{2\,e\,E_F}$$

- $e$: elektron yükü ($1{,}602\times10^{-19}$ C)

Bu türetmeyi kendin, adım adım yapabilmen lazım. Hocanın istediği "detaylı matematiksel teori" bu.

### Büyüklük kontrolü

- **Verilenler:** $E_F = 5$ eV, $T = 300$ K, $kT = 0{,}02585$ eV, $k/e = 86{,}17\ \mu V/K$
- **Çözüm:** $S = -\dfrac{\pi^2}{2}\cdot\dfrac{k}{e}\cdot\dfrac{kT}{E_F} = -4{,}93 \times 86{,}17\ \mu V/K \times 0{,}00517 \approx -2{,}2\ \mu V/K$
- **Sonuç:** Basit model metallerde $S$'nin birkaç µV/K mertebesinde ve **negatif** olduğunu söylüyor.

**Modelin sınırı:** Bu model Cu gibi bazı metallerde $S$'nin işaretini bile yanlış tahmin ediyor (deneyde pozitif çıkıyor). Fe ve Constantan'ın neden bu kadar büyük $S$ değerleri olduğunu da açıklayamıyor. Bunun için Mott formülüne geçiyoruz. "Dersten daha detaylı" kısmı burası.

## 4. Mikroskobik teori 2: Mott formula

$$S = -\frac{\pi^2 k^2 T}{3e}\left[\frac{\partial \ln \sigma(E)}{\partial E}\right]_{E=E_F}$$

- $\sigma(E)$: enerjisi $E$ olan elektronların iletkenliğe katkısı. Hem durum yoğunluğuna, hem de saçılmaya (mean free path) bağlıdır.
- Köşeli parantez: iletkenliğin, Fermi enerjisi civarında enerjiyle ne kadar hızlı değiştiği

**Yorum:**
- $\sigma(E)$, $E_F$ civarında enerjiyle artıyorsa $S < 0$ olur. Normal metallerin çoğu böyle.
- $\sigma(E)$, $E_F$ civarında enerjiyle azalıyorsa $S > 0$ olur.
- $S$'nin işaretini ve büyüklüğünü sadece elektron sayısı değil, **Fermi seviyesindeki band yapısı ve saçılma** belirler.

$\sigma(E) \propto E^{x}$ gibi basit bir bağımlılık varsayılırsa formül şuna indirgenir:

$$S = -\frac{x\,\pi^2 k^2 T}{3\,e\,E_F}$$

$x = 3/2$ alınırsa 3. kısımdaki free electron sonucu ($-\pi^2k^2T/2eE_F$) aynen çıkar. Bunu ödevde göstermen güzel olur: iki yaklaşımın birbirine bağlandığını gösterir.

## 5. Type J'ye uygulama: neden Fe (+), Constantan (−)?

- **Constantan (Cu–Ni), büyük negatif $S$:**
  - Ni'nin d-bandı Fermi seviyesinde kısmen boş, burada durum yoğunluğu çok yüksek.
  - İletimi yapan s elektronları bu d durumlarına saçılıyor (s–d scattering, Mott). Saçılma enerjiyle hızla değiştiği için $\partial \ln\sigma/\partial E$ büyük ve pozitif çıkıyor, bu da büyük negatif $S$ demek.
- **Fe, pozitif $S$, magnon drag:**
  - Sadece elektron difüzyonuna bakılırsa saf Fe'nin $S$ değeri oda sıcaklığında yaklaşık **−15 µV/K** (negatif).
  - Fe ferromanyetik. Sıcaklık gradyanı manyetik dalgaları (magnon, spin dalgası) da sıcaktan soğuğa akıtır, magnonlar da elektronları beraberlerinde sürükler. Bu **magnon drag** katkısı yaklaşık **+30 µV/K**.
  - Toplamda $S_{Fe} = S_{difüzyon} + S_{magnon\,drag} > 0$ çıkıyor. Fe'yi pozitif tel yapan şey bu.
  - Kaynaklar: Blatt et al. (1967) ve Gomes et al. (2023), aşağıda. Bu kısım Mott formülünün ötesinde. "Dersten daha detaylı" için çok iyi bir nokta.
- **Sonuç:** Biri pozitif, biri büyük negatif iki tel seçmek $S_{AB} = S_A - S_B$ farkını büyütüyor. Thermocouple hassas oluyor (~50 µV/°C). Karşılaştırma için Cu–Al gibi bir çift sadece birkaç µV/°C verir.
- **Bağlantı:** Magnon drag Fe'nin manyetik düzenine bağlı. Curie sıcaklığına (~770 °C) yaklaşınca manyetik düzen bozuluyor, bu yüzden Fe'nin $S$ değeri de değişiyor. Bölüm 4'teki "üst sıcaklık sınırı" konusuna buradan atıf yapabilirsin.

> **Doğrulanan sayılar:** Oda sıcaklığında Fe ≈ +14 µV/K (Gomes et al. 2023; nanowire ölçümü, makaleye göre bulk Fe ile aynı). Type J: 0 °C'de 50,381, 25 °C'de 51,752, 100 °C'de 54,361 µV/°C ve E(100 °C) = 5,2689 mV (NIST Monograph 175, Section 6). Constantan ≈ 14 − 51,8 ≈ −38 µV/K bu iki kaynaktan **hesaplandı**, doğrudan ölçüm değil.
>
> Kısa referans metin (~1,35 sayfa): [odev-01-bolum-2-seebeck-referans.docx](odev-01-bolum-2-seebeck-referans.docx)

## 6. Yazım planı (paragraf paragraf)

Hedef uzunluk: ~1,25 sayfa, yani yaklaşık 400–500 kelime düz metin + 5–7 denklem + 1 şekil + 1 tablo. Her paragrafta önce sorulara **kendi cümlelerinle** cevap ver, sonra metni toparla.

| P | Konu | ~Kelime | Cevaplaman gereken sorular | Ekler |
|---|------|---------|----------------------------|-------|
| 1 | Tanım ve fiziksel resim | 80 | Telde ne gözleniyor? Elektronlar neden soğuk uca gidiyor? Ne zaman duruyorlar (denge)? $S$ nedir, birimi ne, işareti neyi gösterir? | Denklem (1) $S=dV/dT$ · **Şekil 1:** kendi çizdiğin çubuk (sıcak/soğuk uç, elektron okları, + ve −) |
| 2 | Thermocouple denklemi | 80 | Neden tek tel yetmez? İki farklı metal neden net voltaj verir? $S$ sabitse denklem neye indirgenir? | Denklem (2) $V_{AB}=\int S_{AB}\,dT$ · 100 °C örneği (5,269 mV, NIST) · Bölüm 5'e geçiş cümlesi (doğrusal olmama) |
| 3 | Free electron türetmesi | 120 | Neden sadece $E_F$ civarındaki elektronlar önemli? $E_{av}$ nereden geliyor? Türev nasıl alınıyor? Enerji dengesi nasıl kuruluyor? | Denklem (3) $E_{av}$, (4) $dE_{av}/dT$, (5) $S\approx-\pi^2k^2T/2eE_F$ · −2,2 µV/K büyüklük hesabı |
| 4 | Modelin sınırı ve Mott formula | 80 | Basit model nerede yanılıyor (Cu örneği)? Mott formülünde $S$'nin işaretini ne belirliyor? $\sigma\propto E^x$ ile denklem (5)'e nasıl dönülüyor? | Denklem (6) Mott, (7) $x$'li hali |
| 5 | Type J'ye bağlantı | 80 | Fe neden +, Constantan neden −? s–d scattering ne demek? Fark neden thermocouple'ı hassas yapıyor? | **Tablo 1:** Fe, Constantan, Cu'nun $S$ değerleri (kaynaklı) · Bölüm 3/4'e geçiş cümlesi |

### Kendi cümlelerinle yazmak için ipuçları

- Kaynağı kapat, önce Türkçe ya da İngilizce kendi anladığın gibi yaz. Sonra kaynağı açıp doğruluğunu kontrol et.
- Her paragrafı bir arkadaşına sesli anlatıyormuş gibi yaz. Anlatamıyorsan henüz anlamamışsın demektir.
- Türetmede her adımı ayrı satıra yaz ve bir cümleyle ne yaptığını söyle ("taking the derivative with respect to T…").
- Şekli kendin çiz (PowerPoint ya da draw.io). İnternetten alırsan altına kaynağını yaz.
- Kısa, düz cümleler kur. Hoca kendi cümlelerini arıyor, süslü bir dil aramıyor.

## 7. Kaynaklar (künyeleri doğrulandı, okuyup kullan)

**Ders kitabı / temel:**
- S. O. Kasap, *Principles of Electronic Materials and Devices*: thermoelectric effects kısmı. Dersin önerilen kitabı, notasyonu buna uydur.
- S. O. Kasap, *Thermoelectric Effects in Metals: Thermocouples* (e-booklet, 1997–2001, 11 sayfa). Free electron türetmesi ve $S$'nin işareti burada var. Resmî kaynak değil, [Scribd kopyası](https://www.scribd.com/document/455775240/Thermoelectric-Seebeck-pdf).

**Makaleler:**
- N. F. Mott, "The Resistance and Thermoelectric Properties of the Transition Metals," *Proc. R. Soc. Lond. A* **156**, 368–382 (1936). doi:10.1098/rspa.1936.0154. s–d scattering ve Constantan/Ni'nin büyük negatif $S$'si için ana kaynak.
- F. J. Blatt, D. J. Flood, V. Rowe, P. A. Schroeder, J. E. Cox, "Magnon-Drag Thermopower in Iron," *Phys. Rev. Lett.* **18**, 395–396 (1967). doi:10.1103/PhysRevLett.18.395. Fe'nin $S$'sinde magnon drag'ın baskın olduğunu ilk kez gösteren çalışma.
- C. Gomes, F. Abreu Araujo, L. Piraux, "Interplay between diffusion and magnon-drag thermopower in pure iron and dilute iron alloy nanowire networks," *Sci. Rep.* **13**, 9280 (2023). doi:10.1038/s41598-023-36391-y. [Açık erişim](https://www.nature.com/articles/s41598-023-36391-y). −15 µV/K difüzyon ve +30 µV/K magnon drag değerleri buradan.

**Standart / veri:**
- G. W. Burns et al., *Temperature-Electromotive Force Reference Functions and Tables for the Letter-Designated Thermocouple Types Based on the ITS-90*, NIST Monograph 175 (1993). doi:10.6028/NIST.MONO.175. [PDF](https://nvlpubs.nist.gov/nistpubs/Legacy/MONO/nistmonograph175.pdf). 100 °C → 5,269 mV değeri buradaki Type J tablosundan.

**Kitaplar (kütüphanede bak):**
- D. D. Pollock, *Thermoelectricity: Theory, Thermometry, Tool*, ASTM STP 852 (1985)
- D. K. C. MacDonald, *Thermoelectricity: An Introduction to the Principles* (1962)

## Kendini test et (anladın mı?)

- [ ] Tek telde neden voltaj oluşuyor, ama neden tek telle ölçülemiyor?
- [ ] $V_{AB} = \int S_{AB}\,dT$ denklemindeki her sembolü ve birimini açıklayabiliyor musun?
- [ ] $E_{av}$'dan başlayıp $S = -\pi^2k^2T/2eE_F$'ye kâğıt üzerinde ulaşabiliyor musun?
- [ ] Mott formülüne göre $S$'nin işaretini ne belirler?
- [ ] Constantan neden negatif tel ve neden büyük $S$'ye sahip?
- [ ] Fe neden pozitif? Magnon drag nedir?
