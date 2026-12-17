# 2. Vize Cheat Sheet: Blok 1–4 (Week 9–10)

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
| Mikroyapı (Cr'u azalmış tane sınırı) | Intergranular |
| Gerilme (sabit / tekrarlı) | SCC / Corrosion fatigue |
| Çeliğe giren atomik H | Hydrogen damage |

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
                             Galvanic, Crevice,   Intergranular, SCC,
                             Pitting, Filiform,   Corrosion fatigue,
                             Erosion, Cavitation, Hydrogen damage
                             Selective leaching,
                             Stray current
```

*Kaynak: s.37 "Completing the map" slaytı. Mikroyapıda görülenler yüzeyi neredeyse sağlam bırakır ama metal mukavemetini kaybeder.*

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

# BLOK 4: Week 10, s.35–37

## Intergranular corrosion (tane sınırı korozyonu) (s.36 7., s.35 3., s.37 6. ve 8. slayt)

- Saldırı **tane sınırında**; taneler neredeyse sağlam. **Sınır anot, taneler katot.** Mukavemet gider, taneler düşebilir.
- **Sensitization (paslanmaz çelik):** **425–815 °C** → tane sınırında **Cr₂₃C₆** çöker → yanındaki bantta **Cr < %12** → pasif film yok → **anot** → bant yenir.
- Kısaca: **ısı → karbür → Cr çekilir → film gider → küçük anot (bant) + büyük katot (tane).**
- **Weld decay:** kaynak dikişi sağlam; saldırı **birkaç mm uzakta**, 425–815 °C'ye ısınan iki HAZ bandında (kaynağa paralel). Çok pasolu kaynak riski ↑.
- **Önlemenin 3 yolu** ("take away the carbon, tie it up, or dissolve the carbides"):
  1. **Low carbon:** **304L, 316L** (C ≤ %0.03) → karbür yapacak C yok. Kaynaklı parça için standart.
  2. **Stabilized:** **321 (Ti)**, **347 (Nb)** → Ti/Nb karbonu Cr'dan önce kapar (TiC, NbC).
  3. **Solution annealing:** **1050–1100 °C + quench** → karbür çözünür, hızlı soğuma yeniden oluşturmaz (fırına sığan parça).
- ⚠️ **Knife-line attack:** stabilize kalitede kaynağın hemen yanında ince çizgi; tekrar ısıtma düzeltir.

## SCC: Stress Corrosion Cracking (s.37 1. ve 7., s.36 5. ve 6., s.35 4. slayt)

- **3 şart aynı anda:** **tensile stress** (uygulanan veya artık: kaynak, soğuk iş) + **susceptible material** + **specific environment** (çoğu zaman hafif: eser Cl⁻, NH₃, OH⁻).
- **Tensile tehlikeli, compressive korur.** Az metal kaybı, **ani kırılma, akma gerilmesinin altında**.
- Mantık: gerilme çatlak ucunu açar → taze metal korozyona uğrar → çatlak ilerler → tekrar.
- **Transgranular** (taneler içinden, dallanmış: 304 + sıcak Cl⁻) / **Intergranular** (sınırdan: pirinç + NH₃). Çatlak yolu = malzeme–ortam çiftinin parmak izi.

| Malzeme | Ortam | Adı / örnek |
|---|---|---|
| 304, 316 | **Sıcak klorür** (> ~60 °C) | Isı eşanjörü, havuz tavanı (transgranular) |
| α-pirinç | **Amonyak**, amin | **Season cracking** (fişek kovanı) |
| Karbon çeliği | **Sıcak NaOH**, nitrat | **Caustic embrittlement** (kazan) |
| Boru hattı çeliği | Karbonat-bikarbonat, toprak suyu | Gömülü gaz boruları |
| Yüksek mukavemetli Al | Klorür, nemli hava | Uçak dövme parçaları |

- Hiçbir alaşım her yerde SCC'ye bağışık değil.
- **Gömülü boru:** çatlaklar **eksen boyunca** koloniler (iç basınç → **hoop stress**, çatlak ona dik). Ayrılmış kaplama altında başlar.
- **Önlem: 3 şarttan birini kaldır.** Gerilme: **stress-relief annealing**, **shot peening** (yüzeyi basmaya çevirir, ucuz), düşük gerilme. Malzeme: duplex / Ni alaşımı, L kalite. Ortam: Cl⁻/NH₃/OH⁻ uzaklaştır, sıcaklık ↓, kaplama, inhibitör, CP.

## Corrosion fatigue (s.35 9. ve 5. slayt)

- **Cyclic** yük + korozif ortam (tatlı su, deniz suyu, nemli hava bile).
- Havada çeliğin **fatigue limit**'i var; deniz suyunda **kaybolur** (S-N eğrisi düşmeye devam eder).
- Çatlak **korozyon çukurundan** başlar, daha hızlı büyür.
- ⚠️ Havada güçlü çelik avantajlı; deniz suyunda **avantaj yok**. Çözüm: korozyonu durdur (kaplama, CP).
- Kırık yüzeyi: **origin** (çukur) → **beach marks** (koyu halkalar) → **final fracture** (küçük, pürüzlü, parlak). Aloha 243 (1988).

| | SCC | Corrosion fatigue |
|---|---|---|
| Gerilme | Sabit çekme | Tekrarlı (cyclic) |
| Ortam | Belirli | Her korozif ortam |

## Hydrogen damage (s.37 3. ve 4. slayt)

- Kaynak: korozyon, **katodik koruma**, pickling, kaynak. H⁺ + e⁻ → H (atomik).
- Çoğu H + H → H₂ olup uçar; bir kısmı **atomik H olarak çeliğe girer**. **Atomik H girer, H₂ giremez.**
- **"Low-strength steels blister; high-strength steels break."**
  - **Blistering:** inklüzyonda H₂ birikir, basınç kabartır (düşük mukavemet).
  - **HIC:** kabarcıklar iç çatlaklarla birleşir (**sour service, H₂S**).
  - **Hydrogen embrittlement:** yüksek mukavemet (≳ 1000 MPa) gerilme altında ani kırılır.
- Önlem: temiz çelik, **sertlik ↓**, kaplama sonrası **baking**, **aşırı katodik korumadan kaçın**.

## Other forms (s.35 7. slayt)

- **LME:** gerilmeli katı metal sıvı metalle ıslanınca çatlar. **Hg + Al/pirinç**, **erimiş Zn + çelik** (galvanizleme).
- **Exfoliation:** haddelenmiş Al'un uzamış tanelerinde intergranular; ürün katmanları **kitap sayfası gibi** ayırır (Al-Cu, Al-Zn-Mg).
- **MIC:** bakteriler (sülfat indirgeyen) → Week 12.

## Vakalar

- **Silver Bridge (15 Aralık 1967, s.35):** eyebar 330 göz deliğinde **korozyon çukuru** → **SCC + corrosion fatigue** → gevrek kırılma. Halkada 2 eyebar → tek çatlak zinciri düşürdü. <1 dk, **46 ölü** → 2 yılda bir köprü muayenesi.
- **Bay Bridge (2013, s.36):** 96 galvanizli yüksek mukavemetli çubuk, **%70** gerilme → **32'si** 2 haftada kırıldı → **hydrogen embrittlement**. %40'a düşünce durdu. Formül: **yüksek mukavemet + yüksek çekme + H kaynağı**.
- **Mihama-3 (9 Ağustos 2004, s.37):** orifis arkası türbülans → **flow-accelerated (erosion) corrosion** → 10 mm → 1.4 mm (min 4.7), 28 yıl muayene yok → **5 ölü**. Ders: akışın bozulduğu her noktada et kalınlığını ölç.

## Week 10 özet tablosu (s.35 8. slayt)

| Form | İkinci faktör | Nerede | Önlem |
|---|---|---|---|
| Erosion-corrosion | Hız, türbülans | Dirsek, orifis, pompa | Hız ↓, geometri, sert alaşım |
| Cavitation | Çöken kabarcık | Pompa girişi, pervane | Basınç ↑, pürüzsüz/sert yüzey |
| Selective leaching | Bir element çözünür | Pirinç, dökme demir boru | DZR pirinç, inhibitör, Cu-Ni |
| Stray current | Dış DC | DC demiryolu yakını borular | Yalıt, bağla, drenaj |
| Intergranular | Cr'u azalmış sınır | Kaynaklı 304, HAZ | L kalite, 321/347, solution anneal |
| SCC | Çekme gerilmesi | Kaynak, soğuk işlenmiş parça | Gerilme giderme, peening, alaşım |
| Corrosion fatigue | Tekrarlı gerilme | Mil, offshore, uçak | Gerilme ↓, kaplama, CP |
| Hydrogen damage | Atomik H | Sour service, yüksek mukavemetli cıvata | Temiz çelik, sertlik ↓, baking |

# Hızlı tekrar: "Hangisi gerekli değildir?" kalıpları

- Galvanic → yüksek sıcaklık gerekmez.
- Crevice → ikinci metal gerekmez.
- Filiform → kuru hava olmaz (%65–95 nem şart).
- Pitting → aralık gerekmez (kendi kazar).
- Stray current → iki farklı metal gerekmez (dış DC akım yeter).
- Cavitation → kum gerekmez (kabarcık yeter).
- SCC → tekrarlı yük gerekmez (sabit çekme yeter); büyük metal kaybı da olmaz.
- Corrosion fatigue → belirli ortam gerekmez (her korozif ortam).
- Sensitization önlemi **değildir** → 425–815 °C'de uzun tutmak.
