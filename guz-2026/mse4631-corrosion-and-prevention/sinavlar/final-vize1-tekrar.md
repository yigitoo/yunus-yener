# Final Hazırlık: 1. Vize Konuları Tekrarı (Week 1–7)

> **Neden bu PDF?** Final 2. vize ağırlıklı olacak. 1. vize konularından 1–2 soru çıkarsa hazırlıksız yakalanmamak için hafif bir tekrar.
> **Nasıl kullanılır:** Her hafta önce kısa konu anlatımı, sonra soruları var. Cevap her sorunun **sağ alt köşesinde** küçük ve soluk yazıyla duruyor. Hemen altındaki **Açıklama** kısmında doğru şıkkın neden doğru, diğer şıkların neden yanlış olduğu yazıyor.
> **Sayfa numaraları** defter PDF'ine göre. s.2'den itibaren sol taraf el yazısı notlar, sağ taraf slayt fotoğrafları. Slaytlar yukarıdan aşağı sayıldı.

| Hafta | Konu | Sayfa |
|---|---|---|
| 1–2 | Korozyon hücresi, Faraday yasaları, hücre ve elektrot potansiyeli | s.1–8 |
| 3 | ΔG, Nernst, "korozyon mümkün mü?", anot nerede? | s.8–12 |
| 4 | Pourbaix diyagramları | s.13–17 |
| 5 | Polarizasyon, i₀, Tafel | s.18–19 |
| 6 | Karışık potansiyel, Evans diyagramı, korozyon hızı | s.20–22 |
| 7 | Kütle kaybı, ömür, pasiflik | s.23–26 |

# Week 1–2: Hücre, Faraday ve elektrot potansiyeli (s.1–8)

## Korozyon hücresi (s.1)

Her korozyon olayı küçük bir pil gibidir. Dört parçası vardır:

| Parça | Görevi |
|---|---|
| **Anode (anot)** | **Oxidation (yükseltgenme)** olur. Metal elektron verir ve iyon olarak çözünür. **Metal kaybı burada olur.** |
| **Cathode (katot)** | **Reduction (indirgenme)** olur. Anottan gelen elektronlar burada harcanır. **Metal kaplama burada olur.** |
| **Electrolyte (elektrolit)** | İyonları taşıyan sıvı (su, nemli toprak). |
| **Electrical path (elektriksel yol)** | Elektronların anottan katoda gittiği yol. Korozyonda çoğu zaman metalin kendisidir. |

Dördünden biri ortadan kalkarsa hücre durur. 2. vizedeki bütün korunma yöntemleri bu dört parçadan birini hedef alıyordu: boya elektroliti metalden ayırır, plastik pul elektriksel yolu keser.

![Korozyon hücresi](../kaynaklar/sekiller/korozyon-hucresi.svg)

## Faraday yasası: akımdan kütleye (s.2)

**Ana fikir: elektron saymak.** Her metal atomu çözünürken belirli sayıda elektron verir (Fe → Fe²⁺ + 2e⁻ reaksiyonunda 2 elektron). Geçen toplam yükü bilirsek kaç atomun çözündüğünü de biliriz.

**Benzetme:** Otoparktan çıkan her araba kasaya 2 jeton bırakıyor. Kasada 1000 jeton varsa 500 araba çıkmıştır. Jetonlar elektronlar, arabalar metal atomlarıdır.

**Dört adım** (s.2, 5. slayt):

1. Geçen yük: **Q = I × t** (A × s = C)
2. Elektronların mol sayısı: **n_e = Q / F** (F = 96 485 C/mol)
3. Metalin mol sayısı: **n_M = n_e / z** (her atom z elektron verir)
4. Kütle: **m = n_M × M**

Hepsi birleşince: **m = M × I × t / (z × F)**. Slayttaki zincir: *"charge → moles of electrons → moles of metal → grams."*

**Akım verimi** (s.2, son slayt): akımın bir kısmı yan reaksiyonlara (çoğunlukla H₂ çıkışına) gider. **η = m_ölçülen / m_Faraday** ve **I_eff = η × I**. Kromda verim sadece %10–25'tir.

**Örnek (s.3, Ni kaplama):** A = 2.5 dm² = 250 cm², I = 1.25 A, t = 75 dk = 4500 s, η = %95, M = 58.7 g/mol, z = 2, ρ = 8.9 g/cm³.
I_eff = 1.1875 A → m = 58.7 × 1.1875 × 4500 / (2 × 96 485) = **1.626 g** → V = m / ρ = 0.1827 cm³ → h = V / A = 7.3 × 10⁻⁴ cm = **7.3 µm**.

**Örnek (s.3–4, korozyon):** 0.50 mA bir yıl boyunca akarsa Q = 1.577 × 10⁴ C, n_e = 0.1634 mol, n_Fe = 0.0817 mol ve **4.56 g Fe** kaybolur.

**En sık hatalar** (s.4, 2. slayt): süreyi saniyeye çevirmemek, z'yi yarı reaksiyondan almamak (Al için 3), verimle bölmek (çarpılır), birimleri cm'ye çevirmemek.

## Hücre tipleri ve E°cell (s.5–7)

- **Kimyasal reaksiyonda** değerlik değişmez (Fe²⁺ + 2OH⁻ → Fe(OH)₂). **Elektrokimyasal reaksiyonda** elektron aktarılır (Fe → Fe²⁺ + 2e⁻). Metal çözünmek için önce yükseltgenmek zorunda olduğu için **korozyon elektrokimyasaldır** (s.5, 1. slayt).
- **Anot her zaman yükseltgenmenin, katot indirgenmenin olduğu yerdir. Değişen sadece işarettir** (s.5, 2. slayt):

| Hücre | Anot | Katot |
|---|---|---|
| Galvanic (pil, korozyon): kendiliğinden yürür | − | + |
| Electrolytic (kaplama, elektroliz): güç kaynağı zorlar | + | − |

- Aynı metal ama farklı derişim de hücre yapar: **concentration cell**. Defterdeki not: *"Even one metal can make a cell."*

**İki formül her hücre için yeter** (s.7, 3. slayt):

**E°cell = E°katot − E°anot** ve **ΔG° = −z × F × E°cell**

- E değeri daha negatif olan metal anottur.
- **E > 0 ise ΔG < 0, reaksiyon kendiliğinden yürür.**
- ⚠️ **Potansiyeller katsayılarla çarpılmaz** (s.7, kırmızı not).

Daniell hücresi (Zn | Cu): E°cell = 0.337 − (−0.763) = **+1.100 V**, ΔG° = **−212 kJ/mol**.
Fe–Cu: Fe anot, +0.777 V (bakır kaplamadaki çizik çeliği oyar). Fe–Zn: Zn anot, Fe korunur, +0.323 V (galvanizleme).

**Açık devre** (s.6, 1. slayt): kablo yoksa Cu²⁺ doğrudan Zn ile reaksiyona girer, enerji ısıya döner, hücre kendini yer. Paslanan boru da böyle bir hücredir: anot ve katot aynı metalin üstündedir.

## Referans elektrot (s.6–7)

Bir metalin potansiyeli tek başına ölçülemez, sabit bir referansa göre ölçülür. Ölçeğin sıfırı **SHE**'dir (0.000 V). Slayttaki kural: *"Always write the reference: −0.5 V(SCE), never just −0.5 V."*

**E(SHE) = E(ref) + E_ref(SHE)**

| Referans | SHE'ye göre |
|---|---|
| SCE | +0.241 V |
| Ag/AgCl | +0.197 V |
| Cu/CuSO₄ (CSE) | +0.316 V |

**Benzetme:** Bir binada birinin zeminden, birinin bodrumdan kat saymasına benzer. Oda aynı, numara farklı.

**Örnek (s.6):** Deniz suyunda çelik −0.500 V(SCE) → −0.500 + 0.241 = **−0.259 V(SHE)** → −0.259 − 0.316 = **−0.575 V(CSE)**.

**S1.** Korozyon hücresinde metal kaybı nerede olur ve orada hangi reaksiyon yürür?

a) Katotta, indirgenme  
b) Elektrolitte, nötrleşme  
c) Anotta, yükseltgenme  
d) Elektriksel yolda, iletim  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: c</div>

**Açıklama:** Anotta metal elektron verir (yükseltgenme) ve iyon olarak çözünür (s.1). Defterdeki not: "Metal kaplama işi katotta, metal kaybı (korozyon) anotta."

- **a)** Katotta indirgenme olur ve orada metal kaybolmaz, tersine kaplanır.
- **b)** Elektrolit sadece iyonları taşır, metal kaybı orada olmaz.
- **d)** Elektriksel yol sadece elektronları taşır, reaksiyon yürümez.

---

**S2.** 2 A akım 30 dakika boyunca CuSO₄ çözeltisinden geçiyor, verim %100. Katotta kaç gram Cu birikir? (M = 63.5 g/mol, z = 2)

a) 1.18 g  
b) 0.020 g  
c) 2.37 g  
d) 0.66 g  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: a</div>

**Açıklama:** t = 30 × 60 = 1800 s. m = 63.5 × 2 × 1800 / (2 × 96 485) = 1.18 g (s.2).

- **b)** Süre dakika olarak (30) kullanılınca bu değer çıkar. En sık yapılan hata (s.4).
- **c)** z = 1 alınınca bu değer çıkar, yani iki katı. z yarı reaksiyondan alınır: Cu²⁺ + 2e⁻ → Cu.
- **d)** Hesapla ilgisi olmayan bir değer.

---

**S3.** Elektrolitik bir hücrede (örneğin kaplamada) anodun işareti ve orada yürüyen reaksiyon hangisidir?

a) Eksi (−), indirgenme  
b) Artı (+), indirgenme  
c) Eksi (−), yükseltgenme  
d) Artı (+), yükseltgenme  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: d</div>

**Açıklama:** Anot her zaman yükseltgenmenin olduğu yerdir. Sadece işareti hücre tipine göre değişir: galvanik hücrede −, elektrolitik hücrede + (s.5, 2. slayt). 2. vizedeki anodik korumada da tank artı kutba bağlanıp anot oluyordu.

- **a)** Anotta indirgenme olmaz.
- **b)** Anotta indirgenme olmaz.
- **c)** Bu galvanik hücredeki anot.

---

**S4.** Fe (E° = −0.440 V) ile Zn (E° = −0.763 V) birbirine bağlanıyor. Hangisi doğrudur?

a) Fe anottur, E°cell = +0.323 V  
b) Zn anottur, Fe katottur ve korunur, E°cell = +0.323 V  
c) Zn katottur, E°cell = −0.323 V  
d) Fe anottur, E°cell = −1.203 V  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: b</div>

**Açıklama:** E değeri daha negatif olan metal anottur, yani Zn. E°cell = E°katot − E°anot = −0.440 − (−0.763) = +0.323 V. Pozitif çıktığı için reaksiyon kendiliğinden yürür. Galvanizlemenin prensibi bu (s.7, Example 6).

- **a)** Anot yanlış seçilmiş. Fe, Zn'den daha soydur.
- **c)** Zn katot yapılınca hücre potansiyeli negatif çıkar, yani o yönde reaksiyon kendiliğinden yürümez.
- **d)** Anot yanlış, potansiyeller de toplanmış.

---

**S5.** Bir çelik numunenin potansiyeli −0.700 V(SCE) olarak ölçülüyor. SHE'ye göre değeri nedir? (SCE = +0.241 V SHE)

a) −0.459 V(SHE)  
b) −0.941 V(SHE)  
c) +0.459 V(SHE)  
d) −0.700 V(SHE)  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: a</div>

**Açıklama:** E(SHE) = E(ref) + E_ref(SHE) = −0.700 + 0.241 = −0.459 V (s.6, son slayt).

- **b)** 0.241 çıkarılınca bu değer çıkar, işaret hatası.
- **c)** İşaret tamamen ters.
- **d)** Dönüşüm yapılmamış hâli.

---

**S6.** Aşağıdaki ifadelerden hangisi ya da hangileri doğrudur?

I. Reaksiyon 2 ile çarpılırsa E° da 2 ile çarpılır.  
II. Faraday hesabında akım verimi çarpan olarak girer: I_eff = η × I.  
III. E > 0 ise ΔG < 0 olur ve reaksiyon kendiliğinden yürür.  

a) Yalnız I  
b) I ve II  
c) II ve III  
d) I, II ve III  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: c</div>

**Açıklama:** Her maddeyi tek tek kontrol edelim.

- **Madde I, yanlış.** Potansiyeller katsayılarla çarpılmaz (s.7, kırmızı not). Reaksiyon iki katına çıkınca z de iki katına çıkar, ΔG = −zFE iki katına çıkar ama E aynı kalır.
- **Madde II, doğru.** Verim 1'den küçüktür ve akımı küçültür. Verimle bölmek hatalar tablosundaki yanlıştır (s.4).
- **Madde III, doğru.** z ve F pozitif sayılardır, E pozitifse ΔG = −zFE negatif olur (s.8).

**Şıklar:** Doğrular II ve III, yani **c**.

- **a)** I yanlış.
- **b)** I yanlış.
- **d)** I yanlış.

---

# Week 3: Termodinamik ve Nernst (s.8–12)

## ΔG ve denge (s.8–9)

- Metaller cevherden enerji harcanarak üretilir. Korozyon metali düşük enerjili kararlı hâline (oksit) geri döndürür, bu yüzden çoğu metal için **ΔG < 0**. Altının oksidi için ΔG° pozitiftir (+163 kJ/mol), altın oksitlenmez (s.8).
- 🔑 *"ΔG tells whether a reaction can go, never how fast."* Hızı kinetik belirler (Week 5–6).
- Herhangi bir derişimde: **ΔG = ΔG° + R × T × ln Q**. Q = ürünler / girenler. Katıların ve suyun aktivitesi 1'dir.
- Dengede ΔG = 0 ve Q = K: **ΔG° = −R × T × ln K**. Daniell hücresi için K = 1.8 × 10³⁷, yani reaksiyon pratikte tamamen yürür (s.9).

## Nernst denklemi (s.9)

E° sadece 1 M ve 25 °C içindir. Başka derişimde:

**E = E° − (0.0592 / z) × log Q** (25 °C)

Tek bir elektrot için: **E = E° + (0.0592 / z) × log a(Mᶻ⁺)**

🔑 Çözeltide iyon azaldıkça E daha negatif olur, metal daha aktif davranır. Fe için a = 10⁻⁶: E = −0.440 + 0.0296 × (−6) ≈ **−0.62 V**. a = 10⁻⁶ "korozyon başlıyor" değeridir ve Pourbaix diyagramlarında kullanılır.

## Korozyon mümkün mü? (s.10) ⭐

Suda metalden elektron alabilecek iki katot reaksiyonu vardır:

- **H çizgisi (a):** 2H⁺ + 2e⁻ → H₂, **E_H = −0.0592 × pH**. pH 7'de −0.414 V.
- **O₂ çizgisi (b):** O₂ + 4H⁺ + 4e⁻ → 2H₂O, **E_O = 1.229 − 0.0592 × pH** (+ P_O₂ terimi). pH 7'de havada ≈ +0.805 V.

**Kriter:** **E_cell = E_katodik − E_metal > 0 ise korozyon mümkündür.** Yani metalin potansiyeli katot reaksiyonunun altındaysa metal korozyona uğrayabilir.

| Metal (a = 10⁻⁶, pH 7) | E_metal | H₂ ile | O₂ ile |
|---|---|---|---|
| Fe | −0.618 V | +0.204 V → **uğrar** (O₂ olmasa bile) | Uğrar |
| Cu | +0.159 V | −0.573 V → **uğramaz** | +0.646 V → uğrar |

🔑 **Demir H çizgisinin altında, oksijensiz suda bile korozyona uğrar. Bakır H çizgisinin üstünde, ancak O₂ varken korozyona uğrar. Altın iki çizginin de üstünde, hiç uğramaz.** Bu test hızı söylemez.

![Korozyon kriteri](../kaynaklar/sekiller/korozyon-kriteri.svg)

## Anot nerede? (s.11–12)

2. vizedeki bütün korozyon türlerinin temeli bu tablodur (s.12, sağ sütun):

| Sebep | Anot hangisi? | Örnek |
|---|---|---|
| Farklı metaller | Galvanik seride daha aktif olan | Tuzlu havada çeliğe bağlı Al |
| Metal iyonu derişimi | **Seyreltik** taraf | Hızlı akan suda bakır alaşımı |
| Farklı havalanma | **O₂'si az** taraf | Crevice, su hattı, kildeki boru |
| Mikroyapı | Tane sınırı, aktif faz (ferrit) | Asitte perlitik çelik |
| Soğuk deformasyon | Deforme olmuş bölge | Çivinin başı ve ucu |
| Alan oranı | Küçük anot en çok zarar görür | Bakır levhada çelik perçin |

- **Derişim hücresi:** ΔE = (0.0592 / z) × log(a_yüksek / a_düşük). E°'lar birbirini götürür, çünkü iki taraf aynı metal.
- **Farklı havalanma:** ΔE = (0.0592 / 4) × log(P_yüksek / P_düşük). Kumdan (0.21 atm) kile (0.0021 atm) geçen boruda ΔE = 0.030 V, **kil tarafı anottur** (s.11).
- **EMF serisi** hesap için kullanılır (saf metal, kendi iyonları, standart koşul). **Galvanik seri** gerçek bir ortamda ölçülür ve gerçek çiftleri değerlendirmek için kullanılır. Paslanmaz çelik galvanik seride iki yerde bulunur (s.11).

**S7.** Oksijensiz saf suda (pH 7) demir ve bakır için hangisi doğrudur?

a) İkisi de korozyona uğramaz  
b) Bakır uğrar, demir uğramaz  
c) Demir H çizgisinin altında olduğu için uğrar, bakır H çizgisinin üstünde olduğu için uğramaz  
d) İkisi de uğrar  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: c</div>

**Açıklama:** Fe −0.618 V, H çizgisi −0.414 V: E_cell = +0.204 V > 0, korozyon mümkün. Cu +0.159 V, H çizgisinin üstünde: E_cell = −0.573 V < 0, korozyon mümkün değil. Bakırın korozyona uğraması için O₂ gerekir (s.10, Example 4).

- **a)** Demir oksijensiz suda da korozyona uğrar (H₂ çıkar).
- **b)** Tersi.
- **d)** Bakır oksijensiz suda uğramaz.

---

**S8.** Nernst denklemine göre bir metalin çözeltisindeki iyon derişimi azalırsa potansiyeline ne olur?

a) Daha pozitif olur, metal daha soy davranır  
b) Daha negatif olur, metal tablodaki değerinden daha aktif davranır  
c) Değişmez  
d) Sıfıra eşit olur  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: b</div>

**Açıklama:** E = E° + (0.0592 / z) × log a. a 1'den küçükse log a negatiftir ve E düşer. Slayt: "Fewer ions → more negative E → the metal behaves as more active than its table value" (s.9).

- **a)** Yön ters.
- **c)** Nernst denkleminin bütün amacı potansiyelin derişimle değişmesini hesaplamak.
- **d)** Böyle bir durum yok.

---

**S9.** Kumlu topraktan ıslak kile geçen bir çelik boruda anot neresidir?

a) Kumlu kısım, çünkü O₂ çoktur  
b) İki kısım da eşit derecede  
c) Hiçbir kısım, çünkü aynı metal  
d) Kildeki kısım, çünkü O₂ azdır ve potansiyeli düşüktür  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: d</div>

**Açıklama:** Farklı havalanmada O₂'si az olan taraf anottur. Kilde E_O = +0.775 V, kumda +0.805 V. Potansiyeli düşük olan kil tarafı anottur ve korozyona uğrar. Elektronlar boru duvarının içinden kilden kuma akar (s.11, Example 6).

- **a)** O₂'nin çok olduğu kum tarafı katottur ve korunur.
- **b)** O₂ farkı potansiyel farkı yaratır, eşitlik olmaz.
- **c)** Aynı metal de hücre yapabilir: "Even one metal can make a cell."

---

**S10.** Bir çivinin en önce başından ve ucundan paslanmaya başlamasının sebebi nedir?

a) Baş ve uç en çok soğuk deformasyona uğramış bölgelerdir, depolanan enerji onları anot yapar  
b) Baş ve uç daha soydur  
c) Çivinin ortası daha çok O₂ alır ve anot olur  
d) Baş ve uç farklı bir metalden yapılır  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: a</div>

**Açıklama:** s.12: çivinin başı ve ucu üretimde en çok plastik deformasyona uğrar. Depolanan enerji (ΔE = ΔG_stored / zF) bu bölgeleri anot yapar. Fark sadece birkaç mV olsa da deformasyon koruyucu filmleri de kırar ve küçük deforme anot büyük bir katotla karşı karşıya kalır.

- **b)** Deforme bölge daha aktiftir, soy değil.
- **c)** Çivinin gövdesi az deforme olduğu için katottur.
- **d)** Çivi tek parça aynı metaldir.

---

# Week 4: Pourbaix diyagramları (s.13–17)

## Ne gösterir? (s.13)

Pourbaix diyagramı bir metalin suda hangi formda kararlı olduğunu gösteren bir **haritadır**. Yatay eksen pH, düşey eksen E (V, SHE). 25 °C'de çizilir.

| Bölge | Kararlı tür | Anlamı |
|---|---|---|
| **Immunity (bağışıklık)** | Metalin kendisi | Korozyon yok. Düşük potansiyelde. |
| **Corrosion (korozyon)** | Çözünmüş iyon | Metal çözünmek ister. **Ne kadar hızlı olduğunu söylemez.** |
| **Passivity (pasiflik)** | Katı oksit ya da hidroksit | Yüzeyde film oluşur. Film yoğunsa korur. |

**Ne zaman "korozyona uğruyor" deriz?** Pourbaix'in kuralı: çözünmüş iyon aktivitesi **10⁻⁶**'yı geçerse metal korozyona uğruyor kabul edilir (s.13). Bu yüzden immunity çizgisi E° − (0.355 / z) değerindedir. Fe için yaklaşık −0.62 V.

## Çizgi tipleri (s.15, sol sütun 1. slayt)

| Reaksiyonda ne var? | Çizgi | Nasıl hesaplanır? |
|---|---|---|
| Sadece elektron | **Yatay** | Nernst, pH terimi yok (Fe²⁺ + 2e⁻ ⇌ Fe) |
| Sadece H⁺ | **Dikey** | Nernst kullanılamaz (z = 0), **denge sabiti K** ile (Fe₂O₃ + 6H⁺ ⇌ 2Fe³⁺ + 3H₂O) |
| İkisi de | **Eğik** | Nernst, pH terimiyle |

s.17'deki pratik kural: sadece e⁻ varsa formüldeki pH terimini sil. Sadece H⁺ varsa Nernst'i bırak, K formülünü yaz. İkisi de varsa formülün tamamını kullan.

## Suyun iki çizgisi ve metaller (s.15)

- **a çizgisinin altında** su indirgenir, H₂ çıkar. **b çizgisinin üstünde** su oksitlenir, O₂ çıkar. **Arada su kararlıdır.** İki çizgi paraleldir, aralarında her pH'ta 1.23 V vardır.
- Metal **a'nın altındaysa** oksijensiz suda da korozyona uğrar (Fe, Zn, Al). **a ile b arasındaysa** sadece O₂ varken uğrar (Cu). **b'nin üstündeyse** hiç uğramaz (Au, Pt).

![Fe–H₂O Pourbaix diyagramı](../kaynaklar/sekiller/pourbaix-fe.svg)

## Üç metal (s.15–16)

- **Demir:** immunity yaklaşık −0.62 V'un altında. Asitte ve nötr suda korozyon, yüksek pH'ta oksit (pasiflik). **Beton ve yağmur suyu** (s.15): betonun gözenek suyu pH 12.5–13.5'tir, çelik pasif bölgededir ve on yıllarca dayanır. Yağmur suyunda (pH yaklaşık 5.5–7) korozyon bölgesindedir. 2. vizedeki karbonatlaşma konusunun temeli bu.
- **Alüminyum: amphoteric (amfoter).** Hem asitte (pH < 4, Al³⁺) hem bazda (pH > 9, AlO₂⁻) çözünür. Arada (pH 4–9) yoğun Al₂O₃ filmi pasif tutar. Normal suda dayanmasının sebebi bu.
- **Bakır: soy metal.** Immunity çizgisi (+0.16 V) a çizgisinin üstünde, H⁺ bakırı yükseltgeyemez. Oksijensiz suda bakır bağışıktır, bakır borular bu yüzden uzun ömürlüdür.

## Sınırlamalar

Pourbaix bir **termodinamik** haritadır: hız göstermez (korozyon bölgesinde metal çok yavaş da çözünebilir). Saf su ve 25 °C içindir. Cl⁻ gibi iyonları göstermez, oksidin gerçekten koruyup korumadığını da söylemez. 2. vizedeki ifadeyle: *"Pourbaix nereye gidileceğini, Evans ne kadar akım gerektiğini gösterir."*

**S11.** Pourbaix diyagramında passivity (pasiflik) bölgesi ne anlama gelir?

a) Metalin kendisi kararlıdır, hiç korozyon olmaz  
b) Çözünmüş iyon kararlıdır, metal hızla çözünür  
c) Su H₂ ve O₂'ye ayrışır  
d) Katı bir oksit ya da hidroksit kararlıdır, yüzeyde film oluşur ve yoğunsa metali korur  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: d</div>

**Açıklama:** s.13 "The three regions" slaytı: pasiflik bölgesinde kararlı tür katı bir oksit ya da hidroksittir. Film yoğun ve yapışıksa metal korunur.

- **a)** Bu immunity (bağışıklık) bölgesi.
- **b)** Bu korozyon bölgesi. Ayrıca diyagram hızı göstermez, "hızla" demek de yanlış.
- **c)** Bu suyun a ve b çizgilerinin dışındaki bölgeler.

---

**S12.** Pourbaix diyagramında Fe₂O₃ + 6H⁺ ⇌ 2Fe³⁺ + 3H₂O reaksiyonu nasıl bir çizgi verir ve nasıl hesaplanır?

a) Yatay çizgi, Nernst denklemiyle  
b) Dikey çizgi, denge sabiti K ile, çünkü reaksiyonda elektron yok  
c) Eğik çizgi, Nernst denklemiyle  
d) Hiç çizgi vermez  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: b</div>

**Açıklama:** Reaksiyonda sadece H⁺ var, elektron yok (z = 0). Nernst'teki 0.0592 / z tanımsız olur, bu yüzden denge sabiti K kullanılır. Sonuç sabit bir pH değeridir, yani dikey çizgi (s.15–17).

- **a)** Yatay çizgi sadece elektron içeren reaksiyonlardan çıkar.
- **c)** Eğik çizgi hem elektron hem H⁺ içeren reaksiyonlardan çıkar.
- **d)** Her denge reaksiyonu bir sınır çizgisi verir.

---

**S13.** Alüminyumun amphoteric (amfoter) olması ne anlama gelir?

a) Hem asitte hem bazda çözünür, arada (yaklaşık pH 4–9) Al₂O₃ filmi onu pasif tutar  
b) Hiçbir pH'ta korozyona uğramaz  
c) Sadece asitte çözünür  
d) Sadece O₂ varken korozyona uğrar  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: a</div>

**Açıklama:** s.16: "Amphoteric: attacked by acids and by alkalis." pH < 4'te Al³⁺, pH > 9'da alüminat olarak çözünür. Arada yoğun Al₂O₃ filmi korur. 2. vizedeki bağlantı: aşırı katodik korumada oluşan OH⁻ alüminyumu bu yüzden çürütüyordu.

- **b)** Asitte ve bazda korozyona uğrar.
- **c)** Bazda da çözünür. Amfoter kelimesinin anlamı da bu.
- **d)** Bu bakırın davranışı. Alüminyum a çizgisinin çok altındadır.

---

**S14.** Bakır boruların oksijensiz suda uzun süre dayanmasının sebebi nedir?

a) Bakırın üstünde hep kalın bir oksit filmi vardır  
b) Bakır suda çözünmez, çünkü amfoterdir  
c) Bakırın immunity çizgisi (+0.16 V) suyun a çizgisinin üstündedir, H⁺ bakırı yükseltgeyemez  
d) Bakır Pourbaix diyagramında hiç korozyon bölgesine sahip değildir  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: c</div>

**Açıklama:** s.16: "Copper's immunity line (+0.16 V) lies above line a: H⁺ cannot oxidize copper. In water without O₂ copper is immune." Week 3'teki korozyon kriteriyle aynı sonuç.

- **a)** Sebep film değil, termodinamik bağışıklık.
- **b)** Amfoter olan alüminyumdur.
- **d)** Bakırın da korozyon bölgesi vardır (O₂'li asitte çözünür).

---

# Week 5: Polarizasyon (s.18–19)

## Açılış sorusu (s.18)

Çinko seyreltik HCl'de yavaş çözünüyor. Bir platin tel değdirince çok hızlı çözünmeye başlıyor ve H₂ kabarcıkları **platinin üstünde** çıkıyor. Neden? Cevap i₀'da: H₂ çıkışı platinde çinkodan milyonlarca kat kolaydır. (Week 6'da bunun Evans diyagramını göreceğiz.)

## Aşırı gerilim (s.18)

Akım geçince elektrotların potansiyeli denge değerinden uzaklaşır. Buna **polarization (polarizasyon)** denir. Uzaklaşmanın miktarı **overpotential (aşırı gerilim)**:

**η = E − E_eq**

- **Anotta η > 0** (potansiyel yukarı çıkar), **katotta η < 0** (aşağı iner).
- ⚠️ E_eq tablodaki E° değil, gerçek derişimle **Nernst'ten** hesaplanan değerdir. Ölçülen potansiyel önce SHE'ye çevrilir.

## Polarizasyonun üç sebebi (s.18)

| Tip | Ne yavaş? | Benzetme |
|---|---|---|
| **Activation (aktivasyon)** | Elektron aktarım adımının kendisi, bir enerji engeli var. Tafel denklemiyle tarif edilir. Düşük akımda baskındır. | Tırmanılacak bir tepe |
| **Concentration (derişim)** | Reaktan yüzeye yeterince hızlı gelemiyor (difüzyon). | Kapıdaki kuyruk |
| **Ohmic (IR drop)** | Elektrolitin ya da filmin direnci. | Daralan bir boru |

## Exchange current density i₀ (s.19)

Dengede ileri ve geri reaksiyonlar eşit hızda yürür, net akım sıfırdır. Bu eşit hızın akım cinsinden değeri **i₀**'dır. Hem reaksiyona hem **yüzeye** bağlıdır. H₂ çıkışı için:

| Metal | i₀ (A/cm²) |
|---|---|
| Pt | 10⁻³ |
| Fe | 10⁻⁶ |
| Hg | yaklaşık 10⁻¹² |

🔑 s.19'daki kural: **i₀ ne kadar büyükse reaksiyon o kadar kolay yürür ve gereken aşırı gerilim o kadar küçüktür.** Çinkoya platin değdirme sorusunun cevabı da bu.

## Tafel merdiveni (s.19)

**|η| = |b| × log(|i| / i₀)**

Akımı her 10 katına çıkarmanın bedeli sabittir: b kadar volt. b = 0.12 V/dekad ve hedef akım 10⁻² A/cm² ise:
- Pt: 1 dekad → 0.12 V
- Fe: 4 dekad → 0.48 V
- Hg: yaklaşık 10 dekad → yaklaşık 1.2 V

![Tafel merdiveni](../kaynaklar/sekiller/tafel-merdiven.svg)

## Derişim polarizasyonu ve sınır akımı (s.19)

Reaktan yüzeye δ kalınlığındaki durgun bir tabakadan difüzyonla gelir. Yüzeydeki derişim sıfıra inince akım daha fazla artamaz:

**i_L = z × F × D × C_b / δ**

- i_L: limiting current density (sınır akım yoğunluğu)
- D: difüzyon katsayısı, C_b: çözeltideki derişim (mol/cm³), δ: difüzyon tabakası kalınlığı

Karıştırma δ'yı inceltir ve i_L'yi artırır. Havalı sudaki O₂ indirgenmesi tipik olarak derişim kontrollüdür.

**S15.** Bir katotta ölçülen potansiyel denge potansiyelinin altındadır. Aşırı gerilim için hangisi doğrudur?

a) η = E − E_eq ve η < 0'dır  
b) η = E° − E ve η > 0'dır  
c) η her zaman pozitiftir  
d) Katotta aşırı gerilim olmaz  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: a</div>

**Açıklama:** η = E − E_eq. Katotta potansiyel aşağı iner, yani η < 0 olur. Anotta ise η > 0 (s.18, s.19 hatalar tablosu: "Cathode: η < 0; anode: η > 0").

- **b)** η, E°'dan değil Nernst'le bulunan E_eq'dan ölçülür ve işaret ters yazılmış.
- **c)** Katotta negatiftir.
- **d)** Akım geçen her elektrot polarize olur.

---

**S16.** Asitteki çinkoya platin tel değdirince çinkonun çok hızlı çözünmesinin sebebi nedir?

a) Platin çinkoyu kimyasal olarak çözer  
b) Platin asidin pH'ını düşürür  
c) Platin anot olur ve çözünür  
d) H₂ çıkışının platin üzerindeki i₀'ı çinko üzerindekinden çok büyüktür, katot reaksiyonu platinde kolayca yürür  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: d</div>

**Açıklama:** s.18–19: H₂ çıkışı için i₀ platinde yaklaşık 10⁻³, çinkoda çok daha küçüktür. Platin kolay bir katot yüzeyi sağlar. Katot reaksiyonu hızlanınca çinkonun anodik çözünmesi de aynı hızda artmak zorundadır (I_a = I_c).

- **a)** Platin soy bir metaldir, çinkoyla kimyasal reaksiyona girmez.
- **b)** Platin çözeltiyi değiştirmez.
- **c)** Platin çinkodan soydur, katot olur. H₂ kabarcıkları da platinde çıkar.

---

**S17.** Hangisi concentration polarization (derişim polarizasyonu) için doğrudur?

a) Elektron aktarım adımının yavaş olmasından kaynaklanır  
b) Reaktan yüzeye difüzyonla yeterince hızlı gelemez. Akım i_L = zFDC_b / δ değerinde sınırlanır  
c) Elektrolitin direncinden kaynaklanır  
d) Sadece anotta görülür  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: b</div>

**Açıklama:** s.19: reaktan (örneğin O₂) yüzeye δ kalınlığındaki durgun tabakadan difüzyonla gelir. Yüzeydeki derişim sıfıra inince akım sınır değerde kalır. Benzetme: kapıdaki kuyruk.

- **a)** Bu activation polarization (tırmanılacak tepe).
- **c)** Bu ohmic polarization (IR drop).
- **d)** En tipik örneği katotta O₂ indirgenmesidir.

---

**S18.** Tafel eğimi b = 0.12 V/dekad. Demir üzerinde H₂ çıkışı için i₀ = 10⁻⁶ A/cm². Akım yoğunluğu 10⁻² A/cm² olunca gereken aşırı gerilimin büyüklüğü nedir?

a) 0.12 V  
b) 0.24 V  
c) 0.48 V  
d) 1.20 V  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: c</div>

**Açıklama:** 10⁻⁶'dan 10⁻²'ye 4 dekad vardır. |η| = 0.12 × 4 = 0.48 V. Tafel merdiveni: her on katlık artış aynı bedeli ister (s.19, Example 2).

- **a)** Bu 1 dekad, yani platin için cevap (i₀ = 10⁻³).
- **b)** 2 dekad olurdu.
- **d)** Yaklaşık 10 dekad, cıvaya yakın bir değer.

---

# Week 6: Evans diyagramı ve korozyon hızı (s.20–22)

## Karışık potansiyel (s.20)

Korozyona uğrayan bir metalde **aynı yüzeyde iki reaksiyon** birlikte yürür: anodik (Zn → Zn²⁺ + 2e⁻) ve katodik (2H⁺ + 2e⁻ → H₂). Metalde yük birikemeyeceği için:

**Toplam anodik akım = toplam katodik akım**

Bu eşitliğin sağlandığı potansiyel **E_corr** (korozyon potansiyeli), o andaki akım yoğunluğu **i_corr**'dur (korozyon hızı).

## Evans diyagramı (s.20)

Düşey eksen E, yatay eksen log |i|. Her reaksiyon kendi (log i₀, E_eq) noktasından başlayan bir Tafel doğrusudur: anodik doğru yukarı, katodik doğru aşağı gider. **İki doğrunun kesiştiği nokta E_corr ve i_corr'u verir.** E_corr iki E_eq'nun arasındadır.

![Evans diyagramı, çinko asitte](../kaynaklar/sekiller/evans-zn.svg)

## Daha soy, daha yavaş demek değil (s.20–21) ⭐

**Açılış sorusu:** Demir EMF serisinde çinkodan soydur (−0.44 V ve −0.76 V). Aynı oksijensiz asitte hangisi daha hızlı çözünür?
**Cevap: demir.** i_corr(Fe) = 1.3 × 10⁻⁴ A/cm², i_corr(Zn) = 1.7 × 10⁻⁵ A/cm². Demir yaklaşık **8 kat daha hızlı** çözünür. Sebep: H₂ çıkışının i₀'ı demirde çinkodakinden çok büyüktür.

🔑 Hızı termodinamik değil, kinetik belirler. EMF serisi "kimin korozyona uğrayabileceğini" söyler, "ne kadar hızlı" olduğunu söylemez.

## Hızı kim kontrol eder? (s.21)

**Hangi reaksiyon daha çok polarize oluyorsa (doğrusu daha dikse) hızı o kontrol eder.** Dört tip var: anodik kontrol, katodik kontrol, karışık kontrol ve direnç kontrolü.

**Oksijen difüzyon kontrolü** (s.21): havalı nötr sudaki çelikte hızı metal değil **su** belirler. **i_corr = i_L**. Durgun suda yaklaşık 19–20 µA/cm². Karıştırma ya da akış i_L'yi artırır ve korozyon hızlanır.

## Galvanik çift ve alan oranı (s.21)

- Zn ve Cu asitte birbirine değerse H₂ çıkışı bakıra taşınır (bakırda i₀ daha büyük), çinko daha hızlı çözünür.
- **A_a × i_a = A_c × |i_c|.** Katot alanı 10 kat büyürse katodik doğru bir dekad sağa kayar ve anodun hızı artar. Küçük anot + büyük katot = tehlike (2. vizedeki LaQue deneyi).

## Ölçüm ve birimler (s.21–22)

- Serbestçe korozyona uğrayan metalde net akım sıfırdır. Ampermetre bir şey okumaz, ama metal i_corr hızıyla çözünür. Polarizasyon eğrisi **üç elektrotlu hücreyle** (çalışma, referans ve karşı elektrot) ve potentiostat ile ölçülür.
- **Tafel ekstrapolasyonu:** E_corr'un etrafında yaklaşık ±0.25 V eğri ölçülür, Tafel doğruları E_corr'a uzatılır ve kesişimden i_corr okunur.
- **Akımdan mm/yıl'a:** **CR (mm/y) = 3.27 × 10⁻³ × i_corr × M / (z × ρ)** (i_corr: µA/cm²). Demir için **1 µA/cm² ≈ 0.0116 mm/y**.
- 1 mm/y = 39.4 mpy. Fontana ölçeğinde 1 mpy altı outstanding, 1–5 excellent, 5–20 good.

**Örnek (s.22):** durgun deniz suyunda çelik, i_corr = 19 µA/cm²: CR = 3.27 × 10⁻³ × 19 × 55.85 / (2 × 7.86) = **0.22 mm/y** (8.7 mpy).

**S19.** Evans diyagramında E_corr ve i_corr nasıl bulunur?

a) Anodik reaksiyonun E_eq değeri E_corr'dur  
b) Katodik doğrunun başladığı nokta i_corr'dur  
c) Anodik ve katodik Tafel doğrularının kesiştiği noktanın potansiyeli E_corr, akımı i_corr'dur  
d) İki E_eq değerinin toplamı E_corr'dur  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: c</div>

**Açıklama:** s.20: metalde yük birikemeyeceği için anodik akım katodik akıma eşit olmalıdır. Bu eşitlik iki doğrunun kesişme noktasında sağlanır. E_corr iki E_eq'nun arasında bir karışık potansiyeldir.

- **a)** E_corr metalin Nernst potansiyeli değildir, karışık potansiyeldir (s.22 hatalar tablosu).
- **b)** Doğrunun başladığı nokta i₀'dır.
- **d)** E_corr iki değerin arasındadır, toplamı değildir.

---

**S20.** Aynı oksijensiz asitte demir (E° = −0.44 V) ile çinko (E° = −0.76 V) karşılaştırılıyor. Hangisi doğrudur?

a) Çinko her zaman daha hızlı çözünür, çünkü daha aktiftir  
b) İkisi aynı hızda çözünür  
c) Demir hiç çözünmez  
d) Demir yaklaşık 8 kat daha hızlı çözünür, çünkü H₂ çıkışının i₀'ı demirde daha büyüktür  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: d</div>

**Açıklama:** s.20–21: i_corr(Fe) = 1.3 × 10⁻⁴, i_corr(Zn) = 1.7 × 10⁻⁵ A/cm². Slayt başlığı: "Nobler does not mean slower." Hızı katot reaksiyonunun o yüzeydeki i₀'ı belirler.

- **a)** Bu en sık yapılan hata: "The less noble metal always corrodes faster" (s.22 hatalar tablosu).
- **b)** Hızlar arasında yaklaşık 8 kat fark var.
- **c)** Demir H çizgisinin altındadır, asitte çözünür.

---

**S21.** Havalı, durgun nötr sudaki çeliğin korozyon hızını genellikle ne belirler?

a) Suyun içindeki O₂'nin yüzeye difüzyon hızı: i_corr = i_L  
b) Çeliğin karbon içeriği  
c) Çeliğin rengi  
d) Sadece suyun sıcaklığı  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: a</div>

**Açıklama:** s.21: "Oxygen diffusion control: the water, not the metal, sets the rate." Katot reaksiyonu (O₂ indirgenmesi) sınır akımında kalır ve korozyon hızı i_L'ye eşit olur. Akış i_L'yi artırır.

- **b)** Difüzyon kontrolünde metalin küçük bileşim farkları hızı değiştirmez. 2. vizedeki "toprak önemlidir, çeliğin bileşimi değil" fikrinin aynısı.
- **c)** Rengin etkisi yok.
- **d)** Sıcaklık etkiler ama ana belirleyici O₂ difüzyonudur.

---

**S22.** Demir için i_corr = 10 µA/cm². Korozyon hızı yaklaşık ne kadardır? (Demir için 1 µA/cm² ≈ 0.0116 mm/y)

a) 0.0116 mm/y  
b) 0.116 mm/y  
c) 1.16 mm/y  
d) 11.6 mm/y  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: b</div>

**Açıklama:** CR = 10 × 0.0116 = 0.116 mm/y. Uzun formülle: 3.27 × 10⁻³ × 10 × 55.85 / (2 × 7.86) = 0.116 mm/y (s.22).

- **a)** Bu 1 µA/cm² için değer.
- **c)** Bu 100 µA/cm² için değer.
- **d)** Bu 1000 µA/cm² için değer.

---

**S23.** Serbestçe korozyona uğrayan bir metale ampermetre bağlansa ne okunur?

a) i_corr değeri  
b) Sonsuz akım  
c) Sıfır, çünkü E_corr'da anodik ve katodik akımlar eşit ve zıttır. Net akım sıfırdır ama metal yine de çözünür  
d) Sadece katodik akım  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: c</div>

**Açıklama:** s.21: "At E(corr) the anodic and cathodic currents are equal and opposite: the net current is zero. An ammeter on a freely corroding metal reads nothing, although the metal dissolves." Bu yüzden i_corr Tafel ekstrapolasyonuyla dolaylı olarak bulunur.

- **a)** i_corr doğrudan ölçülemez, sadece net akım ölçülebilir.
- **b)** Anlamsız.
- **d)** Ampermetre net akımı ölçer, tek bir reaksiyonun akımını ayıramaz.

---

# Week 7: Kütle kaybı, ömür ve pasiflik (s.23–26)

## Kütle kaybı testi (s.23)

ASTM G31: kupon hazırlanır, tartılır, ortamda bekletilir, korozyon ürünü temizlenir, tekrar tartılır.

**CR = K × W / (A × T × D)**

- W: kütle kaybı (g), A: alan (cm²), T: süre (**saat**), D: yoğunluk (g/cm³)
- K = 8.76 × 10⁴ (mm/y için)

**Örnek (s.23):** 5.0 × 2.5 × 0.30 cm çelik kupon, 720 saatte 0.118 g kaybediyor. A = 2(5.0 × 2.5 + 5.0 × 0.30 + 2.5 × 0.30) = 29.5 cm². CR = 8.76 × 10⁴ × 0.118 / (29.5 × 720 × 7.86) = **0.062 mm/y**. ⚠️ Alan için kuponun **bütün yüzleri** sayılır.

## Ortalama değil, en derin nokta (s.24)

- **Pitting factor = P / p** (P: en derin çukur, p: ortalama incelme).
- **Ömür = (et kalınlığı − minimum kalınlık) / CR**

**Örnek (s.24):** 8 mm duvar, minimum 5 mm, ortalama hız 0.12 mm/y, pitting factor 4. Düzgün kabul edilirse ömür 3 / 0.12 = **25 yıl**. En derin çukura göre 3 / (4 × 0.12) = **6.3 yıl**. Rapor edilmesi gereken ~6 yıldır.

![Aynı kütle kaybı, farklı hasar](../kaynaklar/sekiller/oyuklanma.svg)

## Pasiflik (s.25–26)

**Açılış sorusu (s.25):** Demir seyreltik nitrik asitte şiddetle çözünür. Çok daha güçlü bir oksitleyici olan derişik nitrik asitte ise neredeyse hiç reaksiyona girmez. Neden? Derişik asit yüzeyde bir **pasif oksit filmi** oluşturur.

**Aktif-pasif eğri** (s.25): potansiyel arttıkça akım önce artar (aktif), **E_pp**'de **i_crit** tepe değerine ulaşır, sonra küçük **i_pass** değerine düşer (pasif) ve çok yüksek potansiyelde tekrar artar (transpasif). 2. vizedeki anodik korumanın eğrisi bu.

![Aktif-pasif eğri](../kaynaklar/sekiller/aktif-pasif.svg)

- **Flade potansiyeli** (s.25): film E_F'nin üstünde kalır, altında çözünür. Demir için **E_F ≈ 0.63 − 0.059 × pH**.
- **İyi pasif film:** ince, sürekli (gözeneksiz, çatlaksız), yapışık, iyon ve elektron geçirmeyen, ortamda çözünmeyen ve çizilince kendini onaran filmdir. Al₂O₃ korur, Cu₂O korumaz (s.25).

**Kendiliğinden pasifleşme** (s.26): 🔑 **Katodik reaksiyonun sağlayabildiği akım i_crit'ten büyükse metal kendiliğinden pasifleşir.** Zayıf oksitleyicide metal aktif kalır ve korozyona uğrar, güçlü oksitleyicide pasifleşir.

- **Paslanmaz çelik:** en az yaklaşık %11–12 Cr (tanım olarak ≥ %10.5) sürekli Cr₂O₃ filmi verir. Cr, E_pp'yi ve i_crit'i düşürür, yani pasifleşmeyi kolaylaştırır.
- **Örnek (s.26):** havalı durgun suda i_L = 20 µA/cm². Paslanmaz çelikte i_crit = 10 < 20, yani **pasif**. Karbon çeliğinde i_crit = 100 > 20, yani **aktif** ve i_corr = i_L = 20 µA/cm² (0.23 mm/y).
- **Klorür** (s.26): Cl⁻ filmi lokal olarak kırar. **E_pit** potansiyelinin üstünde çukurlar büyür. Cl⁻ arttıkça E_pit düşer. 2. vizedeki pitting konusunun temeli bu.

**S24.** Kütle kaybı formülü CR = K × W / (A × T × D) ile ilgili hangisi doğrudur?

a) T saat olarak girer ve mm/y için K = 8.76 × 10⁴'tür  
b) T saniye olarak girer  
c) A sadece kuponun bir yüzüdür  
d) W korozyon ürünüyle birlikte tartılan kütledir  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: a</div>

**Açıklama:** s.23: "W = mass loss (g); A = exposed area (cm²); T = time (h); D = density (g/cm³)." K = 8.76 × 10⁴ birimleri mm/y'a çevirir (10 mm/cm × 8760 h/y).

- **b)** Faraday hesabında süre saniyedir. Bu formülde saattir, karıştırma.
- **c)** Ortamda kalan bütün yüzler sayılır (örnekte 29.5 cm²).
- **d)** Korozyon ürünü tartmadan önce temizlenir, W gerçek metal kaybıdır.

---

**S25.** 8 mm duvarlı bir borunun minimum kalınlığı 5 mm. Ortalama korozyon hızı 0.12 mm/y ve pitting factor 4. Rapor edilmesi gereken ömür yaklaşık kaç yıldır?

a) 25 yıl  
b) 12.5 yıl  
c) 100 yıl  
d) 6.3 yıl  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: d</div>

**Açıklama:** s.24: en derin çukurun hızı 4 × 0.12 = 0.48 mm/y. Ömür = 3 / 0.48 = 6.3 yıl. Slayt: "Report about 6 years, not 25." Hasarı ortalama değil, en derin nokta belirler.

- **a)** Bu düzgün korozyon varsayımıyla bulunan ömür, çukurları hesaba katmıyor.
- **b)** Pitting factor 2 olsaydı bu çıkardı.
- **c)** Anlamsız, ortalama hızla bile 25 yıl çıkıyor.

---

**S26.** Demirin derişik nitrik asitte neredeyse hiç reaksiyona girmemesinin sebebi nedir?

a) Derişik asit zayıf bir oksitleyicidir  
b) Güçlü oksitleyici demirin yüzeyinde pasif bir oksit filmi oluşturur  
c) Demir derişik asitte katot olur  
d) Derişik asitte H⁺ yoktur  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: b</div>

**Açıklama:** s.25 açılış sorusu: derişik nitrik asit çok güçlü bir oksitleyicidir. Katodik akım i_crit'i aşar ve demir pasifleşir. Seyreltik asitte katodik akım yetmez, demir aktif kalır ve şiddetle çözünür.

- **a)** Tersi: derişik nitrik asit seyreltikten çok daha güçlü bir oksitleyicidir.
- **c)** Demir yine anottur, ama pasif bölgede çok yavaş çözünür.
- **d)** Derişik asitte de H⁺ vardır. Sebep pasif film.

---

**S27.** Bir metalin kendiliğinden pasifleşmesi için hangi koşul gerekir?

a) Ortamda hiç oksitleyici olmaması  
b) Metalin i_crit değerinin çok büyük olması  
c) Katodik reaksiyonun sağlayabildiği akımın i_crit'ten büyük olması  
d) Ortamda bol Cl⁻ bulunması  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: c</div>

**Açıklama:** s.26: katodik eğri anodik eğriyi pasif bölgede keserse metal pasif kalır. Bunun için katodik akım, aktif-pasif eğrinin burnundaki i_crit'i aşmalıdır. Örnek: havalı suda i_L = 20 µA/cm². Paslanmaz çelikte i_crit = 10 olduğu için pasif, karbon çeliğinde i_crit = 100 olduğu için aktif.

- **a)** Oksitleyici olmazsa katodik akım olmaz, metal pasifleşemez.
- **b)** Tersi: i_crit küçük olan metal kolay pasifleşir. Cr bu yüzden paslanmaz çeliği kolay pasifleşir yapar.
- **d)** Cl⁻ pasif filmi kırar ve pitting yapar (E_pit).

---

**S28.** Aşağıdaki ifadelerden hangisi ya da hangileri doğrudur?

I. Paslanmaz çelikte Cr, E_pp'yi ve i_crit'i düşürerek pasifleşmeyi kolaylaştırır.  
II. Flade potansiyelinin altında pasif film çözünür.  
III. Ortamdaki Cl⁻ arttıkça pitting potansiyeli (E_pit) yükselir.  

a) Yalnız I  
b) I ve II  
c) II ve III  
d) I, II ve III  

<div style="text-align:right;font-size:7.5pt;color:#c4c4c4;margin-top:-4pt">cevap: b</div>

**Açıklama:** Her maddeyi tek tek kontrol edelim.

- **Madde I, doğru.** s.26: "Cr lowers E(pp) and i(crit)." En az yaklaşık %11–12 Cr sürekli bir Cr₂O₃ filmi verir.
- **Madde II, doğru.** s.25: "the film survives above E(F) and dissolves below it."
- **Madde III, yanlış.** Tersi doğrudur. Cl⁻ arttıkça E_pit **düşer**, yani film daha düşük potansiyelde bozulur. Slayttaki yaklaşık değerler: az Cl⁻'de +0.4 V, çok Cl⁻'de +0.1 V (s.26).

**Şıklar:** Doğrular I ve II, yani **b**.

- **a)** Eksik, II de doğru.
- **c)** III yanlış.
- **d)** III yanlış.

---

# Bütün formüller tek tabloda

| Konu | Formül | Not |
|---|---|---|
| Faraday | m = M × I × t / (z × F) | t saniye, z yarı reaksiyondan |
| Akım verimi | I_eff = η × I | Çarpılır |
| Kaplama kalınlığı | h = m / (ρ × A) | A cm² |
| Hücre | E°cell = E°katot − E°anot | Potansiyel katsayıyla çarpılmaz |
| Serbest enerji | ΔG° = −z × F × E°cell | E > 0 ise ΔG < 0 |
| Referans | E(SHE) = E(ref) + E_ref(SHE) | SCE +0.241, Ag/AgCl +0.197, CSE +0.316 |
| Nernst | E = E° − (0.0592 / z) × log Q | Q = ürünler / girenler |
| Tek elektrot | E = E° + (0.0592 / z) × log a | a = 10⁻⁶ "korozyon başlıyor" |
| H çizgisi | E_H = −0.0592 × pH | pH 7'de −0.414 V |
| O₂ çizgisi | E_O = 1.229 − 0.0592 × pH | Havada pH 7'de ≈ +0.805 V |
| Kriter | E_katodik − E_metal > 0 | Korozyon mümkün |
| Aşırı gerilim | η = E − E_eq | Katotta < 0, anotta > 0 |
| Tafel | \|η\| = \|b\| × log(i / i₀) | Her dekad b kadar volt |
| Sınır akımı | i_L = z × F × D × C_b / δ | Difüzyon kontrolü |
| Alan oranı | A_a × i_a = A_c × \|i_c\| | Küçük anot tehlikeli |
| Hız | CR = 3.27 × 10⁻³ × i_corr × M / (z × ρ) | i µA/cm²; Fe: 1 µA/cm² ≈ 0.0116 mm/y |
| Kütle kaybı | CR = K × W / (A × T × D) | T saat, K = 8.76 × 10⁴ |
| Ömür | (t_duvar − t_min) / ((P/p) × CR) | En derin çukur |
| Flade (Fe) | E_F ≈ 0.63 − 0.059 × pH | |

## Cevap anahtarı

|  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|
| 1 c | 2 a | 3 d | 4 b | 5 a | 6 c | 7 c |
| 8 b | 9 d | 10 a | 11 d | 12 b | 13 a | 14 c |
| 15 a | 16 d | 17 b | 18 c | 19 c | 20 d | 21 a |
| 22 b | 23 c | 24 a | 25 d | 26 b | 27 c | 28 b |
