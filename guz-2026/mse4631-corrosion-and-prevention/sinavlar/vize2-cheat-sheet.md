# 2. Vize Cheat Sheet: Blok 1–3 (Week 9–10)

> Sayfa numaraları 43 sayfalık defter PDF'ine göredir (2. vize s.28'den başlar).
> 🔑 = kilit nokta · ⚠️ = sınav tuzağı · ↑ artar · ↓ azalır · → sonucu

## 0. Büyük resim

- **Dry vs Wet** → sıvı var mı? **Uniform vs Localized** → hasar her yerde mi, bir noktada mı? İki ayrı sınıflandırma.
- Week 9–10'daki bütün türler **wet** (elektrolit ister). Dry corrosion = Week 11 (Oxidation).
- Her wet korozyon: **anot + katot + elektrolit + elektron yolu**. Türler şu soruyla ayrılır: anodu küçük bir bölgeye ne topladı?

| Anodu oluşturan sebep | Tür |
|---|---|
| İki farklı metal | Galvanic |
| O₂ farkı (dar aralık) | Crevice, Filiform, Pitting |
| Akış filmi söküyor | Erosion-corrosion, Cavitation |
| Alaşımın içindeki aktif element | Selective leaching |
| Dışarıdan gelen DC akım | Stray current |

- 🔑 Altın kural: **O₂ az → anot → metal çözünür. O₂ çok → katot → korunur.**
- 🔑 Metalin çözünmesi O₂ istemez; O₂'yi isteyen katot reaksiyonudur. Elektronlar metalin içinden O₂'nin olduğu yere akar (metal = tel).
- 🔑 **Küçük anot + büyük katot = tehlike** (bütün akım küçük noktaya toplanır). Galvanic, crevice, pitting, filiform hepsinde aynı.

```
                      KOROZYON
            ┌────────────┴─────────────┐
           DRY                        WET
    Week 11: Oxidation         Week 9–10: bütün türler
                       ┌───────────┴───────────┐
                    UNIFORM                LOCALIZED
                                   ┌───────────┴───────────┐
                             Gözle görülen        Mikroyapıda görülen
                             Galvanic, Crevice,   Intergranular,
                             Pitting, Filiform,   Selective leaching,
                             Erosion, Cavitation  SCC
```

*Not: Defterde (s.29) "Seen in the Microstructure" altı boş bırakılmış; sağ dal Week 10 içeriğine göre dolduruldu.*

# BLOK 1: Week 9, s.28–31

## Dry vs Wet corrosion (s.28)

| | Dry | Wet |
|---|---|---|
| Ortam | Sıcak gaz, sıvı yok | Su, nem filmi, toprak |
| Mekanizma | Yüzeyde doğrudan kimyasal reaksiyon | Elektrokimyasal hücre (anot + katot) |
| Hız | Oda sıcaklığında yavaş | Genelde hızlı |
| Ürün | Saldırı yerinde (oxide scale) | Anotta çözünür, pas başka yerde çökebilir |
| Dağılım | Genelde uniform | Anotların yerine bağlı |

- 🔑 "All forms of corrosion today are wet corrosion: they need an electrolyte."

## Opening question: Özgürlük Heykeli (s.28)

- **Soru:** Bakır kaplama 100 yıl dayandı, demir iskelet çürüdü (1850 çubuk değişti). Aynı hava, aynı yağmur. Neden demir?
- **Cevap:** Galvanic corrosion. Fe, Cu'dan aktif → Fe anot (çürür), Cu katot (korunur). Cu yeşil = **patina** (koruyucu tabaka).

## Uniform corrosion (s.29)

- Tüm yüzey **eşit** incelir; anot ve katot **sürekli yer değiştirir** (localized türlerde anot sabit kalır).
- Nerede: atmosferde (açık hava + nem filmi), asitte, toprakta çelik; galvanizli çelikteki Zn.
- Tonaj olarak **en çok** kayıp, ama **en az tehlikeli** (tahmin edilebilir). ⚠️ En yaygın ≠ en tehlikeli.
- Önlem: kaplama, inhibitör, katodik koruma, **daha kalın et** (corrosion allowance).
- Bütün hız formülleri (kütle kaybı, Faraday) uniform varsayar. Çukur varsa çukur derinliği de ölçülür.
- Asitte katot reaksiyonu H₂ çıkışı → H₂ hacmiyle hız ölçülür. Havada katot = O₂ indirgenmesi.

## Galvanic corrosion (s.30–31)

- **3 şart aynı anda:** iki farklı metal + **electrical contact** + **common electrolyte**. Birini kaldır → hücre durur.
- Aktif metal → **anot** → yalnız olduğundan **daha hızlı** çürür. Soy metal → **katot** → korunur.
- Saldırı **birleşme yerinin hemen yanında** (akım yolu en kısa).
- **EMF serisi değil galvanic series:** EMF standart koşul içindir, gerçek ortam (deniz suyu) standart değildir.
- Deniz suyu serisi (aktif → soy): **Mg → Zn → Al → çelik/dökme demir → 316 aktif → pirinç/bronz → Cu → Cu-Ni → 316 pasif → Ti → grafit**
- ⚠️ Paslanmaz çelik seride iki yerde: pasif hâli soy tarafta, aktif hâli aktif tarafta. Film olması yetmez, kendini koruyabilmeli.
- Çelik (yaklaşık −0.65 V) Cu'dan (yaklaşık −0.33 V) aktiftir → çelik anot.
- Evans (s.30): birleşince katot reaksiyonu iki yüzeyde yürür → aktif metalin i_corr ↑. Soy metal = **ekstra katot alanı**.

## Area ratio (alan oranı) (s.31)

- **I_a = I_c.** Büyük katot → çok elektron ister → hepsini anot verir. Anot küçükse akım yoğunluğu (i = I / A) ↑↑ → hızla yenir.
- **Büyük katot + küçük anot = korozyon fazla ❌.** Büyük anot + küçük katot = güvenli ✅.
- LaQue (deniz suyu): **Cu levha + çelik perçin** → perçin yenir ❌. **Çelik levha + Cu perçin** → levha az ve eşit paslanır ✅.
- Günlük örnek: Al levha + paslanmaz vida → Al vidanın etrafında oyulur. Galvanizli boru + pirinç vana → pas pirincin yanında.
- 🔑 **Boyama katotta olsun.** Anodu boyarsan çizik = küçük anot + büyük katot = en kötü durum.

## Galvanik korozyonu önleme (s.31)

- **Choose:** seride birbirine yakın metaller. **Insulate:** plastik pul, dielectric union, kuru tut.
- **Area:** aktif metal büyük parça olsun; tek parça boyanacaksa katot.
- **Sacrifice:** bilerek daha aktif metal ekle (Zn anot) = katodik koruma.
- 🔑 Faydalı yüzü: galvanizleme ve **sacrificial anode** bu mekanizmayla çeliği korur.

## Vaka: Guadalajara, 22 Nisan 1992 (s.34)

- Bakır su borusu, çelik benzin hattının yanına döşendi → nemli toprakta **Cu katot, çelik anot** → hat delindi → benzin kanalizasyona → patlamalar.
- Galvanic vakası. Ders: hangi metal anot, elektrolit var mı, borunun yanında ne var?
- *(Slayt bulanık: ölü sayısı kesin okunamadı.)*

# BLOK 2: Week 9, s.32–34

## Crevice corrosion (aralık korozyonu) (s.33)

- Nerede: conta (gasket), cıvata ve perçin başı, lap joint, birikinti altı. Aralık yaklaşık 0.025–0.1 mm (sıvı girer, yenilenmez).
- En çok **pasif metallerde**: paslanmaz çelik, Al, Ti.
- **Mekanizma, "acid pocket":**
  1. İçerideki O₂ katot reaksiyonunda harcanır, dar aralıktan yenisi gelmez → **O₂ biter**.
  2. İçeride katot durur, **çözünme devam eder** (M → Mⁿ⁺ + ne⁻). Elektronlar metalden dışarı gider → **içerisi anot, dışarısı katot**.
  3. İçerisi pozitif yüklenir → sudaki (NaCl) **Cl⁻ içeri göç eder**.
  4. Hidroliz: **MCl + H₂O → MOH + HCl** → **pH 1–3** → pasif film bozulur.
- Kısaca: **O₂ gider → anot olur → Cl⁻ gelir → asit olur → film bozulur → daha çok çözünme.** Süreç kendini besler: **autocatalytic**.
- 🔑 **İkinci metal gerekmez.** Aynı alaşım hem anot hem katot (ortam farklı). ⚠️ Galvanikle karıştırma.
- Önlem: aralık bırakma, cıvata yerine **kaynak**, emici olmayan conta, temizlik, **Mo'lu** alaşım (316, duplex).

## Filiform corrosion (ipliksi korozyon) (s.33)

- "Worm tracks under the paint" = **boya altındaki hareket eden crevice**.
- Al (en tipik), çelik, Mg. Boya çiziğinden başlar. **Nem %65–95 + tuz** gerekir.
- **Head (baş):** O₂ az, asidik, Al³⁺ + Cl⁻ → **anot** → metal sadece burada çözünür.
- **Tail (kuyruk):** kuru, gözenekli **Al(OH)₃** → O₂ ve su buradan girer → inactive (eski izler, yeni kayıp yok).
- Kimya crevice ile aynı: Cl⁻ başa çekilir → **AlCl₃ + 3H₂O → Al(OH)₃ + 3HCl** → pH ↓.
- **Neden hep ileri gider?** Arkaya O₂ gelir → orası anot olamaz → O₂'siz nokta hep en önde → baş öne kayar. Kuyruktan başa doğru büyür.
- İplikler **birbirini kesmez** (öteki ipliğin kuyruğu O₂'li ve kuru) → yön değiştirir ya da birleşir.
- Önce kozmetik, sonra boyayı kaldırır. Nem %65 altı → durur.
- Önlem: boyamadan önce **conversion coating**, hasarlı kenar bırakma.

## Pitting corrosion (çukur korozyonu) (s.33–34)

- Pasif (dayanıklı) yüzeyde küçük ama derin delikler. **"The most insidious form"** (en sinsi).
- Tipik: **Cl⁻** içinde paslanmaz çelik ve Ni-Cr; deniz suyunda Al.
- 🔑 **"A pit is a self-made crevice"**: aynı kimya, aralığı metal kendisi kazar.
- **Başlama (3 yol):** film hasarı (çizik), ikinci faz (**MnS** inklüzyonu, intermetalik), ortam (yerel Cl⁻, O₂, birikinti; sıcaklık ↑ → kolaylaşır). Başlama rastgele, büyüme hızlı.
- **Mekanizma:**
  - İç (anot): Fe → Fe²⁺ + 2e⁻ · Dış pasif yüzey (katot): ½O₂ + H₂O + 2e⁻ → 2OH⁻
  - Pozitif iç → Cl⁻ çekilir → **FeCl₂ + 2H₂O → Fe(OH)₂ + 2HCl** → pH yaklaşık 6'dan 2–3'e
  - Ağızda **Fe(OH)₂ kapağı** → çukur daha da izole olur

## PREN (s.34)

- **PREN = %Cr + 3.3 × %Mo + 16 × %N** (ağırlıkça). ⚠️ Ni formülde **yok**. En büyük katsayı **N** (16).
- 304 ≈ 19 · 316L ≈ 25 · 904L ≈ 35 · 2205 ≈ 35 · **2507 ≈ 42**
- PREN ↑ → CPT (critical pitting temperature) ↑ → çukur direnci ↑. Mo ve N filmi Cl⁻'ye karşı güçlendirir.
- 🔑 Deniz suyu: **PREN ≥ 40** → sadece 2507 (super duplex). Sahilde 304 yerine **316** (Mo var).

## Crevice vs Pitting (s.34)

| | Crevice | Pitting |
|---|---|---|
| Nerede başlar | Var olan aralıkta | Açık yüzeydeki zayıf noktada |
| Başlatan | **O₂ tükenmesi** | **Film bozulması** |
| Kolaylık | **Daha kolay** (düşük T ve Cl⁻ yeter) | Daha agresif koşul ister |
| Çare | Aralığı tasarımdan çıkar | PREN, temiz yüzey, düşük Cl⁻ |

- Crevice'e dayanan alaşım pitting'e de dayanır; **tersi doğru değil**.

## Week 9 özet tablosu (s.34)

| Form | Nerede | Ne yürütür | Önlem |
|---|---|---|---|
| Uniform | Havada, asitte, toprakta çelik | Anot ve katot her yerde | Kaplama, inhibitör, CP, et payı |
| Galvanic | Farklı metal birleşimi | Potansiyel farkı + elektrolit | Yalıt, yakın metal, büyük anot |
| Crevice | Conta, cıvata, birikinti | O₂ tükenmesi → asit + Cl⁻ | Aralık yok, kaynak, temizlik, Mo |
| Filiform | Boya altı, nemli hava | Hareket eden crevice hücresi | Ön işlem, kenar sızdırmazlığı |
| Pitting | Cl⁻'de pasif metaller | Film bozulması, otokatalitik | Yüksek PREN, düşük Cl⁻, temizlik |

# BLOK 3: Week 10, s.35–36

> Week 10 slaytları defterde karışık sırada. Slayt numarasına göre takip et: 1 Erosion/Cavitation · 2 Selective leaching · 3 Stray current · 4 Intergranular · 5 SCC · 6 Fatigue · 7 Others.

## Erosion-corrosion (s.36 3. slayt, s.35 2. slayt)

- Sıvı ile metal arasında hareket → akış, türbülans, kum **filmi söker** → çıplak metal korozyona uğrar → ürünü akış götürür.
- Görüntü: akış yönünde oluk, **horseshoe (at nalı) çukur**, **içinde ürün yok**.
- Nerede: dirsek, T bağlantı, pompa, boru girişi, vana ve orifis arkası (akışın hızlandığı veya döndüğü yer).
- 🔑 **Synergy:** erozyon + korozyon birlikte > ikisinin ayrı toplamı.
- Artıran: yumuşak alaşım (Cu, Al), kum, yüksek hız, türbülans, keskin dirsek, düşük pH, Cl⁻, sıcaklık, O₂.
- Azaltan: sert alaşım (Cu-Ni, paslanmaz, Ti), filtre, **büyük çap** (hız ↓), **geniş yarıçaplı dirsek** (türbülans ↓), su arıtma.
- 🔑 En basit çare: **geometri**.

## Cavitation (kavitasyon) (s.36 1. ve 4. slayt)

- "A special form of erosion". Basınç < buhar basıncı → sıvı kaynar → kabarcık → yüksek basınçta **çöker (implosion)** → **mikro-jet + şok dalgası** → film tekrar tekrar kırılır → **süngerimsi çukurlar**.
- Nerede: pompa çarkı (giriş, alçak basınç tarafı), pervane.
- 🔑 Kural: **basıncı her yerde buhar basıncının üstünde tut** (pompa girişinde NPSH ↑). Çoğu zaman tek başına yeter.
- Diğer çareler: hızı düşür, ani kesit değişimi olmasın, pürüzsüz yüzey, sert alaşım (paslanmaz, Ni-Al bronz, stellite), elastomer kaplama.
- ⚠️ **Sıcak su daha kolay kavitasyon yapar** (buhar basıncı ↑: 20 °C'de 2.3 kPa, 80 °C'de 47 kPa).

| | Erosion-corrosion | Cavitation |
|---|---|---|
| Filmi söken | Akış, türbülans, kum | Çöken kabarcığın mikro-jeti |
| Görüntü | Oluk, at nalı çukur | Süngerimsi çukur |
| Ana çare | Hız ↓, geometri | Basınç ↑ |

## Selective leaching / Dealloying (s.35 6. slayt, s.36 2. slayt)

- Alaşımdaki **aktif element çözünür**, soy elementin **zayıf, gözenekli iskeleti** kalır (alaşımın içinde galvanik).
- 🔑 Parça **şeklini korur** ama zayıflar → sinsi.
- **Dezincification (pirinç, Cu-Zn):** Zn gider → **kırmızı, gözenekli Cu** kalır. Tipleri: **layer** (düzgün) / **plug** (lokal, derin).
  - Kötüleştiren: sıcak, durgun, klorürlü veya yumuşak su; **Zn > %15**.
  - Çare: DZR pirinç, **As, Sb, P** katkılı (inhibe) pirinç, Zn < %15 kırmızı pirinç.
- **Graphitic corrosion (gri dökme demir):** ferrit (Fe) gider, **grafit** pasla tutunur kalır → boru sağlam görünür ama **bıçakla kesilir**. Eski gömülü su ve gaz boruları.

| Alaşım | Giden | Adı |
|---|---|---|
| Pirinç (Cu-Zn) | Zn | Dezincification |
| Gri dökme demir | Fe | Graphitic corrosion |
| Cu-Ni | Ni | Denickelification |
| Al bronz | Al | Dealuminification |

- 🔑 Giden hep **aktif** element; kalan iskelet hep **soy** (Cu, grafit).

## Stray current corrosion (kaçak akım) (s.35 1. slayt)

- Kaynak: **DC** tren ve tramvay, kaynak makineleri, başka yapıların katodik koruması.
- Raydan toprağa kaçan akım gömülü boruyu iletken olarak kullanır.
- **Akımın girdiği yer → katot → korunur. Akımın çıktığı yer → anot → çürür** (Fe → Fe²⁺ olarak toprağa geçer).
- 🔑 **1 A × 1 yıl ≈ 9 kg Fe** kaybı (Faraday).
- Çare: yalıtkan bağlantı, boruyu ray dönüşüne **bağlamak (bonding)**, drenaj, rayları iyi yalıtmak.
- ⚠️ Galvanikte akımı metaller üretir; stray current'ta akım **dışarıdan** gelir.

## Hızlı tekrar: "Hangisi gerekli değildir?" kalıpları

- Galvanic → yüksek sıcaklık gerekmez.
- Crevice → ikinci metal gerekmez.
- Filiform → kuru hava olmaz (%65–95 nem şart).
- Pitting → aralık gerekmez (kendi kazar).
- Stray current → iki farklı metal gerekmez (dış DC akım yeter).
- Cavitation → kum gerekmez (kabarcık yeter).
