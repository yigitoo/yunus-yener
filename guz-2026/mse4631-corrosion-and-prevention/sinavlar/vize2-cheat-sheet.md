# Final Cheat Sheet: Blok 1–7 (Week 9–13)

> Sayfa numaraları 46 sayfalık defter PDF'ine göredir (2. vize s.28'den başlar, Week 13 s.44–46).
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

# BLOK 5: Week 11, Oxidation, s.38–40

> Mantık: 4 soru. **Oksitlenir mi?** (Ellingham) → **Oksit korur mu?** (PBR) → **Ne hızla?** (rate laws) → **Nasıl dayanıklı yaparız?** (Cr, Al, Si)

## Oksidasyon nedir? (s.38 3. ve 5. slayt)

- **Dry corrosion:** su yok, **sıcak gaz** var (fırın, kazan, egzoz, türbin). Yüzeyde **scale** (oksit tabakası) oluşur.
- 🔑 **Kütle artar** (O₂ yüzeyde oksitte kalır). Sulu korozyonda kütle azalır.
- Elektrolit = **oksit tabakasının kendisi**. Metal/oksit yüzü anot gibi (M → M²⁺ + 2e⁻), oksit/gaz yüzü katot gibi (½O₂ + 2e⁻ → O²⁻). İyon ve elektron tabakanın içinden geçer.
- 🔑 **Tabaka kalınlaşır → yol uzar → oksidasyon yavaşlar** (tabaka = duvar). Tabaka çatlak veya gözenekliyse O₂ metale ulaşır, koruma yok.
- Sıcaklık: ~0.4 Tm üstü (çelikte > ~500 °C).

## Oksitlenir mi? Ellingham diyagramı (s.38 7. ve 2. slayt)

- ΔG° < 0 → oksit oluşabilir. Havada neredeyse bütün metaller oksitlenir.
- 🔑 **Çizgi ne kadar aşağıdaysa** → o kadar kolay oksitlenir, oksidi o kadar kararlı.
- Yukarıdan aşağıya: **Ag → Cu → Ni → Fe → Cr → Si → Al → Mg**.
- 🔑 **Alaşımda en aşağıdaki element önce oksitlenir** (Cr, Al, Si) → koruyucu tabaka (selective oxidation).
- Çizgiler sıcaklıkla yükselir. **Ag₂O çizgisi sıfırın üstüne çıkar** (~200 °C üstü) → gümüş oksit ısıtınca bozunur. Gümüş havada pratikte oksitlenmez (kararma = **Ag₂S**, kükürtten).
- **p(O₂)eq:** ΔG° = R·T × ln p(O₂)eq. Gazdaki p(O₂) > eşik → oksitlenir; < eşik → oksit indirgenir, metal parlak kalır.
- Hava 0.21 atm, çoğu metalin eşiğinin çok üstünde. **Bright annealing:** vakum, H₂, inert gaz.
- Çizgi aşağıdaysa eşik çok düşük → metali parlak tutmak çok zor (Mg, Al).

## Tabaka nasıl büyür? (s.38 4. ve 6. slayt)

- 4 aşama: O₂ tutunur → oksit adacıkları → **ince, sürekli film** (korur) → kalın tabaka (gözenek, çatlak).
- Kalınlaşınca neden çatlar: büyüme gerilmesi birikir (ince film esner, kalın esneyemez), çıkan metal iyonlarının boşlukları birleşip gözenek olur, soğumada farklı büzülme.
- **Metal dışarı çıkar (Fe, Ni, Cu, Co):** metal eksik (p-type) oksit (FeO, NiO, Cu₂O), katyon boşlukları. Yeni oksit **gaz tarafında** → metal/oksit arayüzünde **boşluk** → tabaka **ayrılır**.
- **Oksijen içeri girer (Ti, Zr):** oksijen eksik oksit (TiO₂, ZrO₂), anyon boşlukları. Yeni oksit **metal tarafında** → **sıkışır** → tabaka **çatlar**.
- İyonlar oksitteki **nokta kusurlarından** (boşluklar) atlayarak yürür (Fe₁₋ₓO).

## Oksit korur mu? PBR (Pilling-Bedworth Ratio) (s.38 8. ve 9., s.39 1. slayt)

- **PBR = V(oksit) / V(harcanan metal)** → oksit metalin yerine sığıyor mu?
- **< 1:** oksit küçük, boşluk kalır → **korumaz** (Mg 0.81, Ca 0.65).
- **1–2:** biraz büyük, sıkıca bastırır → **korur** ✅ (Al 1.29, Ni 1.70).
- **> 2:** çok büyük, sığmaz → kabarır, **kalkar** (W 3.4, Nb).
- Hedef: **ince, yavaş büyüyen, yapışık** tabaka.
- **Mg şerit yanar** (PBR 0.8). **Al folyo dayanır** (PBR 1.3, birkaç nm Al₂O₃). **Çelik yünü yanar, çubuk yanmaz** → aynı çelik, fark **yüzey alanı** ve ısının dağılamaması (+ 570 °C üstü FeO).
- 🔑 Yanma = **PBR + açıktaki yüzey alanı**.

## Ne hızla büyür? Rate laws (s.39 3. slayt)

- **Linear** (Δm/A = k_L · t): tabaka **korumuyor**, hız sabit (PBR < 1 veya > 2).
- **Parabolic** ((Δm/A)² = k_p · t): tabaka **koruyor**, difüzyon, hız düşer. Süre ×4 → tabaka ×2.
- **Logarithmic:** ince film, düşük sıcaklık, büyüme neredeyse durur.
- **Breakaway:** önce parabolik, tabaka çatlayınca lineer.
- Genel: xⁿ = k · t (n = 1 lineer, 2 parabolik, 3 kübik).
- 🔑 **Sıcaklık > zaman.** 100 °C artış hızı birkaç kat artırır. Arrhenius: k_p = k₀ × exp(−Q / R·T).

## Temper colours (s.39 5. slayt)

- Parlak çelik, havada **200–350 °C**, birkaç dakika → birkaç on nm oksit filmi.
- Işık oksidin üstünden ve metalden yansır, **girişim** yapar → renk (su üstündeki benzin lekesi gibi).
- **Renk = film kalınlığı = sıcaklık:** açık saman (220) → saman → kahverengi → mor → mavi → gri-mavi (330 °C).
- Demirci sıcaklığı renkten okur. Neredeyse logaritmik büyüme → **sıcaklık, zamandan çok daha önemli**.

## Demir 570 °C üstünde (s.39 7. slayt)

- Katmanlar: Fe | **FeO (wüstit) ≈ %95** | Fe₃O₄ ≈ %4 | Fe₂O₃ ≈ %1 | hava.
- FeO **demir eksik** (Fe₁₋ₓO) → Fe²⁺ çok hızlı dışarı → tabaka hızla büyür. "Wüstite does most of the damage."
- 🔑 **570 °C altında FeO yok** → sadece Fe₃O₄ ve Fe₂O₃ → çok daha yavaş. Karbon çeliği havada ~**500 °C**'ye kadar.

## Dayanıklı alaşımlar: Cr, Al, Si (s.39 2. ve 4. slayt)

- **Selective oxidation:** Ellingham'da en alttaki element önce oksitlenir → ince, yapışık **Cr₂O₃ / Al₂O₃ / SiO₂** → altındaki demiri korur.

| Alaşım | Oksit | Havada maks. |
|---|---|---|
| Karbon çeliği | Yok (FeO) | ~500 °C |
| 304 / 316 | Cr₂O₃ | ~925 °C |
| 309 | Cr₂O₃ | ~1095 °C |
| 310 (25Cr-20Ni) | Cr₂O₃ | ~1150 °C |
| FeCrAl, NiCrAl | **Al₂O₃** | ~1300 °C ve üstü |

- Suda paslanmaz için **%10.5–12 Cr**. Sıcakta: ~850 °C'ye kadar **%18 Cr**, ~1100 °C'ye kadar **%25 Cr**, üstünde **Al**.
- Ekmek makinesi / saç kurutma teli: **Ni-20Cr (nichrome)**. Fırın teli: **FeCrAl (Kanthal)**, gri-beyaz Al₂O₃. Egzoz: %11–18 Cr ferritik paslanmaz. Tavada altın-mavi: temper colours.

## Spalling (pullanma) (s.39 6. ve 8. slayt)

- Koruyucu tabaka **pul pul kalkar**, taze metal açılır → hız sıçrar (**breakaway**).
- 3 sebep: **büyüme gerilmesi** (oksit metalden büyük), **ısıl gerilme** (soğumada farklı büzülme), **ısıl çevrim** (her açma-kapama).
- Çare: ısıl çevrimden kaçın; az **Y, Ce** → yapışma ↑.
- **Kazan boruları:** buhar içte **magnetit** büyütür → kapatınca soğur, pullar kalkar → **dirseklerde** birikir, akış tıkanır → boru aşırı ısınır, creep ile patlar; pullar türbin kanadını aşındırır.

## Diğer sıcak gazlar (s.40 1. ve 3. slayt)

- **Sulfidation:** H₂S ve S → sülfürler oksitten **çok daha hızlı** büyür, düşük erime noktası. Rafinerilerde karbon çeliği ~260–300 °C üstü.
- **Carburization / metal dusting:** CO, CH₄ → C girer, karbür gevrekleştirir; metal dusting'de **toza döner**.
- **Hot corrosion:** **erimiş tuz** (Na₂SO₄, vanadat) koruyucu oksidi **çözer**. Gaz türbini, ağır yakıtlı kazan.
- **Chevron Richmond (6 Ağustos 2012):** 1976'dan beri karbon çeliği boru, > 315 °C kükürtlü yağ → **sulfidation**. Patlayan bölümde sadece **%0.01 Si** (Si sülfürlenmeyi yavaşlatır). ~15.000 kişi hastaneye. Ders: her parçayı muayene et, daha dayanıklı malzeme seç.

## Korunma: 4 yol (s.40 4. slayt)

| Alaşımlama | Kaplama | Atmosfer | İşletme |
|---|---|---|---|
| Cr, Al, Si | Aluminizing, chromizing | p(O₂) < eşik: vakum, H₂ | Sıcaklık sınırına uy |
| Az Y, Ce, Hf (yapışma) | MCrAlY, TBC | Yakıttan S, V, Na temizle | Isıl çevrimden kaçın |
| Kaliteyi sıcaklığa göre seç | Al kaplı egzoz çeliği | Fazla havayı azalt | Tabakayı izle, pulları temizle |

- 🔑 **"Most of all: keep the temperature down."**

## Week 11 özet (s.40 2. slayt)

| Soru | Araç | Sonuç |
|---|---|---|
| Oksitlenir mi? | Ellingham | Havada hemen hepsi; alt çizgi = kararlı oksit |
| Korur mu? | PBR | < 1 gözenekli, 1–2 korur, > 2 pullanır |
| Ne hızla? | Linear, parabolic, log | Parabolik = koruyucu tabaka |
| Sıcaklık? | Arrhenius | Birkaç on °C hızı ikiye katlar |
| Hangi alaşım? | Selective oxidation | Cr₂O₃, Al₂O₃, SiO₂; %20–25 Cr, FeCrAl |
| Ne bozulur? | Spalling, breakaway, S, C, tuz | Kazan borusu, rafineri sülfürlenmesi |

# BLOK 6: Week 12, Environments and Protection, s.41–43

> Defterde s.41 üstü "15 Aralık". Mantık: **Part 1 = ortamlar** (atmosfer, su, deniz suyu, toprak, beton, mikroplar). **Part 2 = nerede müdahale ederiz** (tasarım, ortam, malzeme, kaplama). Katodik koruma Week 13'te.
> 🔑 Ana fikir: **Aynı metal bir ortamda dayanır, öbüründe çürür → "parça nerede kullanılacak?" diye sor.**

## Atmospheric corrosion: havada ne var? (s.41 2. slayt)

- **Gazlar:** **SO₂** (kömür, petrol) → **H₂SO₄**, kışın daha çok. NOₓ, ozon, **H₂S** (Ag ve Cu kararması).
- ⚠️ **CO₂ havada paslanmayı hızlandırmaz**; ama **betonda pH'ı düşürür** ve donatının korumasını kaldırır.
- **Partiküller:** is, tuz, amonyum sülfat. **Higroskopik** (havadaki suyu çeker) → elektrolit olur; altlarında oksijen farkı hücresi.
- **Mikroiklim:** doğu/batı cephe, güneş, rüzgâr, denize veya tuzlanan otoyola uzaklık.

## Atmosferik korozyon su filmi ister (s.41 7. slayt)

- Elektrolit = yüzeydeki **ince nem filmi**. Defter: İstanbul nemli olduğu için atmosferik korozyon görülür.

| Atmosfer | Ajan | Davranış |
|---|---|---|
| Çöl, kutup | Neredeyse sıvı su yok | Çelik yıllarca parlak |
| Kırsal (rural) | Nem, az kirlilik | Düşük hız; galvaniz iyi |
| Kentsel, endüstriyel | SO₂ → H₂SO₄, NOₓ, is | Zn, Ni, Fe için yüksek; Pb ve Cu koruyucu sülfat yapar |
| Deniz (marine) | NaCl damlacıkları | **Denizden uzaklaştıkça hız hızla düşer** |
| Tropik | Uzun ıslak dönem, yüksek sıcaklık | **Çok yüksek** |

- 🔑 **Buz kötü elektrolittir:** donma noktasının altında paslanma ihmal edilebilir.

## Critical relative humidity (kritik bağıl nem) (s.41 9. slayt)

- Altında yüzey kuru kalır; üstünde su filmi oluşur ve korozyon **başlar**.
- Çelik, Cu, Ni, Zn için **%50–70**.
- Higroskopik tuz ve toz kritik nemi **düşürür** (suyu çekerler).
- Gece sıcaklık düşer → nem ↑ → **çiğ (condensation)** yüzeyi ıslatır → korozyon başlar.
- Çok kirli havada kritik nem hiç olmayabilir.
- Çare: nemi **%50'nin altına** düşür (depo, gemi ambarı, müze).

## ISO 9223: korozivite kategorileri (s.41 4. slayt)

- Defter: "Genel kültür", ilk yılın kayıp oranına göre sınıflandıran standart.
- **C1** çok düşük (ısıtılan iç mekân, çöl) → **C2** kırsal → **C3** kentsel, denizden 1–30 km → **C4** endüstriyel, denize ~1 km → **C5** nemli endüstriyel, kıyı → **CX** offshore, aşırı tropik.
- 🔑 **Zn aynı havada çelikten 10–40 kat yavaş** korozyona uğrar → galvanizlemenin temeli.

## Pas ve weathering steel (s.41 3., 6. ve 8. slayt)

- **Opening question:** Boyasız çelik cephe yıllardır sağlam, kahverengi; aynı şehirde boyasız çelik korkuluk kalın pullarla paslanıyor. Aynı demir, aynı yağmur. Fark ne?
- **Cevap: weathering steel (COR-TEN, patinalı çelik):** az **Cu, Cr, Ni, P** katkılı düşük alaşımlı çelik → pası **yoğun ve yapışık** olur, saldırıyı yavaşlatır.
- **Karbon çeliği:** kalın, pul pul, gözenekli, su tutan pas → korumaz.
- 🔑 Weathering steel **ıslak-kuru çevrim** ister (pas kururken yoğunlaşır). **Hep ıslak veya tuzlu** ortamda çalışmaz → defter: "Her yerde kullanıma uygun değil, **Cl⁻ koruyucu tabakaya zarar veriyor**."
- Pas: Fe → Fe²⁺ → Fe(OH)₂ → Fe(OH)₃ → FeOOH, Fe₂O₃·nH₂O.
- **Power law: p = k · tⁿ** (p: korozyon derinliği, k: ilk yıl kaybı, t: yıl).
  - n = 1 → lineer, pas korumuyor. n = 0.5 → parabolik, koruyucu tabaka gibi.
  - Karbon çeliği **n = 0.5–1** (neredeyse lineer). Weathering steel **n < 0.5** (eğri düzleşir, patina korur).
  - Defter: "Sayıları tek tek bilmene gerek yok, grafikteki farkı anla."

## Cu, Zn, Al üzerindeki koruyucu tabakalar (s.41 10. slayt)

- "Not all corrosion products are bad."
- **Cu:** yeşil **patina** (bazik bakır sülfat), yavaş oluşur, yoğun, yüzyıllarca korur → **Özgürlük Heykeli** sağlam.
- **Zn:** ince **çinko karbonat** tabakası korur → galvaniz uzun ömürlü. ⚠️ **Havasız ıslak kalırsa** (üst üste istiflenmiş galvanizli saclar) gevşek, korumayan **"white rust"** (beyaz pas).
- **Al:** görünmez, birkaç nm **Al₂O₃**, anında oluşur ve korur (pencere çerçevesi). ⚠️ **Klorür hariç:** Cl⁻ filmi lokal kırar → **pitting**.

## Natural waters: tatlı su (s.42 1. slayt)

- Musluk, nehir, yeraltı suyu: pH 6–9, az tuz. Katot reaksiyonu = **O₂ indirgenmesi**.
- 🔑 Hızı **çözünmüş O₂** belirler.
- **Sıcaklık:** difüzyonu hızlandırır ama sıcak suda O₂ az çözünür.
  - **Açık sistem:** hız ~80 °C'de maksimum, sonra O₂ suyu terk eder, hız düşer.
  - **Kapalı sistem:** O₂ kaçamaz, hız sürekli artar.
- **Akış hızı** daha çok O₂ getirir (ve erozyon).
- **Sert su** koruyucu **CaCO₃** tabakası çöktürebilir; **yumuşak ve asidik su daha agresif**.
- **Cl⁻, SO₄²⁻** iletkenliği artırır, pasif filmi kırar.
- Eski çelik su borusunda tüberkül (yumru) korozyonu, bulanık su.

## Seawater (deniz suyu) ve bölgeler (s.42 3. slayt)

- **%3.5 tuz** → **yüksek iletkenlik** (galvanik hücre kolay çalışır, aynı yapının uzak parçaları bile), **Cl⁻** (paslanmaz ve Al'da pitting, crevice), yüzeye yakın bol O₂.
- Çelik kazık boyunca bölgeler (yukarıdan aşağı):

| Bölge | Durum | Korozyon |
|---|---|---|
| Atmospheric | Dalga ulaşmaz, sadece tuzlu hava | Orta |
| **Splash zone** (çarpma) | **Hep ıslak, ince su filmi, bol O₂** | **EN YÜKSEK (peak)** |
| Tidal zone (gelgit) | Gelgitle açılıp kapanır | Görece korunan |
| **Just below low tide** | Üstündeki gelgit bölgesinden **az O₂** → **anot** | **İkinci tepe** |
| Submerged (batık) | Derinlikle O₂ ↓, midye, yosun | Az |
| Mud (deniz dibi) | O₂ kıt | **En düşük**; bakteri (MIC) lokal saldırı |

- 🔑 Splash'ta neden en hızlı: su filmi ince, O₂ kolayca çeliğe ulaşır, hep ıslak.
- 🔑 Düşük gelgitin hemen altı neden anot: O₂ farkı hücresi (Blok 2 mantığı).
- Midye, yosun, tortu altı O₂'siz kalır → bakteri → lokal saldırı.

## Soil (toprak) (s.42 5. slayt)

- Etkenler: gözeneklilik, **özdirenç (resistivity)**, tuz, nem, pH, bakteri.
- 🔑 **Toprak önemlidir, çeliğin bileşimi değil** (küçük alaşım farkları işe yaramaz).
- Düşük özdirenç, tuz, asit, kötü havalanma → agresif.
- **Kumlu toprak:** havalı, O₂ ulaşır → **katot**. **Islak kil:** az O₂ → **anot**. Boru kile girdiği yerde saldırı.
- Boru boyunca farklı topraklar → **long-line cells** (uzun hat hücreleri). Defter: uzun hatlarda araya **yalıtkan** konur.
- Gömülü hasar çoğu zaman **derin pitting** → boru için yüksek uniform hızdan daha tehlikeli.

## Concrete (beton içinde çelik) (s.42 7. ve 9. slayt)

- 🔑 **Beton çeliği yüksek pH ile korur:** gözenek suyu **pH 12.5–13** → donatı üzerinde pasif film (Pourbaix) → paslanmaz.
- **Carbonation (karbonatlaşma):** havadaki **CO₂** yıllar içinde betona girer, pH'ı **~9**'a düşürür → cephe donatıya ulaşınca **film kaybolur** → pas başlar.
- **Chloride:** deniz suyu veya **buz çözücü tuzdaki Cl⁻**, pH hâlâ yüksekken bile filmi lokal kırar → pitting. **Köprü ve kıyı yapıları için ana tehlike.**
- 🔑 **Pas, çeliğin 2–6 katı hacimdedir** → içeriden iter → beton **çatlar**, donatı üstü **dökülür (spalling)**.
- Görüntü: **donatı boyunca çatlaklar**, çatlaktan **pas lekesi**, donatı kesiti azalır, betonla bağ kopar.
- Önlem: yeterli **beton örtüsü (cover)**, yoğun, az gözenekli beton, **düşük su/çimento oranı** → CO₂ ve Cl⁻ geç ulaşır.
- Onarım: hasarlı betonu kır, çeliği temizle, yeni örtü, kaplama veya katodik koruma.
- **Vaka: Morandi Köprüsü, Cenova, 14 Ağustos 2018:** 9 numaralı ayak çevresinde 210 m çöktü, **43 ölü**. Gergi kabloları **beton içindeydi**, dışarıdan görülemedi. **Beton çatlaklarından** yıllarca su ve O₂ girdi, çelik korozyona uğradı. Muayene yetersiz, güçlendirme projesi yapılmadı. Ders: **beton korozyonu gizler** → içini gören muayene (karot, endoskopi, izleme).

## MIC: Microbiologically Influenced Corrosion (s.42 4. ve 6. slayt)

- 🔑 "Mikroorganizmalar yeni elektrokimya yaratmaz, **yüzeydeki ortamı değiştirir**."
- **Sülfat indirgeyen bakteriler (SRB):** **anaerobik** (O₂ istemez): ıslak kil, çamur, birikinti altı. SO₄²⁻ → **H₂S**, çelikte **FeS**. Lokal hız çok yüksek.
- **Biyofilm, balçık:** oksijen farkı hücreleri ve asit → boru ve tanklarda **birikinti altı pitting**. O₂ varken bakteriler uyur.
- Kontrol: hattı temiz tut (**pigging**, yıkama), **biyosit**, suyu boşalt, **durgun akıştan kaçın**, kaplama + katodik koruma.
- **Prudhoe Bay 2006:** petrol hattında tortu + su + bakteri → iç korozyon → ~212.000 galon sızıntı.
- **Titanic:** 3800 m derinde, soğuk, karanlık, az O₂, yine de yok oluyor. Gövdede buz sarkıtı gibi **"rusticles"**; içlerinde demiri yiyen bakteriler. 2010'da yeni tür: **Halomonas titanicae**.

## Protection: nerede müdahale ederiz? (s.42 8. slayt)

| Tasarım | Ortam | Malzeme | Kaplama | Katodik / anodik |
|---|---|---|---|---|
| Su tuzağı ve aralık yok | İnhibitör | Ortama göre seç | Metalik: Zn, Al, Ni, Cr | Week 13 |
| Farklı metalleri yalıt | O₂'yi al, havayı kurut | PREN, Cr, weathering steel | Organik: boya | |
| Erişim, korozyon payı | pH ve Cl⁻ kontrolü | Dayanan en ucuz malzeme | Dönüşüm: fosfat, anodik | |

- 🔑 **"The cheapest protection is decided at the design stage; the most expensive is repair."**

## Design stage: iyi ve kötü detaylar (s.42 10., s.43 1. ve 3. slayt)

- 🔑 Her kural, bir korozyon türünün **şartını ortadan kaldırır**.

| Problem | Kötü | İyi | Hangi tür |
|---|---|---|---|
| Su tuzağı | Yukarı açık U profil, düz üst | **Drenaj deliği**, eğimli yüzey, kapalı profil | Durgun su |
| Aralık | Bindirme, cıvata, kesik kaynak | **Alın kaynağı**, sürekli kaynak, sızdırmaz bağlantı | Crevice |
| Galvanik çift | Cu sacda küçük çelik cıvata | **Yalıtkan pul**, aynı metal, büyük anot | Galvanic |
| Akış | Keskin dirsek, ani basamak | **Geniş yarıçaplı dirsek**, düşük hız | Erosion |
| Bakım | Kapalı, erişilemeyen yer | Boya ve muayene için erişim | |

- **Araba gövdesi** (her önlem bir arada): kapı ve eşikte drenaj deliği, çamur cebi yok, dikişler sızdırmaz, boşluklar mumlu; **galvanizli sac**; çelik-Al bağlantıları yalıtılmış; **fosfat** dönüşüm → **katodik e-coat** → astar, renk, vernik. Ana düşman: **yol tuzu**. "Corrosion was designed out, not painted over."

## In the environment: ortamı değiştir, metali değil (s.43 5. ve 7. slayt)

- Hücrenin bir bileşenini çıkar: **O₂, su veya agresif iyon**.
- **O₂'yi al:** kazanda deaeratör + **oksijen çöpçüsü** (sülfit). Kapalı ısıtma devresi neredeyse paslanmaz. Nötr suda O₂ yoksa katot reaksiyonu yok.
- **Havayı kurut:** nem **< %50** → çelik neredeyse paslanmaz (gemi ambarı, depo, müze).
- **Kimya:** kazan suyu pH ~9–10; soğutma suyunda inhibitör ve biyosit; Cl⁻'yi uzaklaştır, durgun sudan kaçın.
- **Taşıma, depolama:** **VCI** kâğıt ve torba, kapalı pakette **silika jel**, işlenmiş yüzeye yağ veya mum.
- ⚠️ Sistemdeki **her metali birden** korur, ama **sadece ortam kontrol altında kaldığı sürece**.

**Inhibitörler:** "Küçük ekleme, büyük etki". Yüzeyde ince film oluşturup korozyonu yavaşlatır.

| Tür | Örnek | Nasıl çalışır |
|---|---|---|
| **Anodic** (pasifleştirici) | Kromat, nitrit, molibdat, ortofosfat | Pasif filme yardım eder. ⚠️ **Az eklenirse pitting yapar** |
| **Cathodic** | Zn²⁺, Ca(HCO₃)₂, polifosfat; As, Sb | Katotta film çöktürür veya H₂ çıkışını zehirler |
| **Adsorption** (karma) | Aminler, organik film yapıcılar | Tüm yüzeye tutunur; asitle temizleme, petrol kuyusu |
| **Oxygen scavengers** (oksijen çöpçüleri) | Sülfit, hidrazin | Çözünmüş O₂'yi alır: kazan suyu |
| **Vapour-phase (VCI)** | Uçucu amin tuzları | Kapalı paketteki parçaları korur |

## In the material: ortama göre malzeme seç (s.43 9. slayt)

- 🔑 **En soy değil, tasarım ömrüne dayanan en ucuz malzeme.**

| Ortam | İyi seçim | Kaçın |
|---|---|---|
| Deniz suyu, splash | Cu-Ni, duplex veya süper ostenitik (**PREN > 40**), Ti | **304** (pitting, crevice), **pirinç** (dezincification) |
| Sıcak klorür + gerilme | Duplex, yüksek Ni | **304, 316 (SCC)** |
| İçme suyu | Bakır, paslanmaz, PE | **Kurşun**; agresif suda sıradan pirinç |
| Dış atmosfer | Weathering steel, galvaniz, Al | C4–C5'te çıplak karbon çeliği |
| Toprak | Kaplamalı çelik + CP, PE boru | Düşük özdirençli toprakta çıplak çelik |
| > ~600 °C sıcak gaz | Cr ve Al oksidi yapan alaşımlar | Karbon çeliği |

- Her malzemeyi zayıf olduğu korozyon türüne göre kontrol et: pitting, SCC, dezincification, hidrojen.

## Metallic coatings: kurban mı, soy mu? (s.43 2. ve 4. slayt)

- 🔑 Davranışı **çizik veya gözenekte ne olduğu** belirler.
- **Sacrificial (kurban): Zn, Al, Cd** çelikte **anodik** → çizikte Zn anot, çelik katot → **çizik korunur**. Hasara toleranslı ama zamanla tükenir.
- **Noble (soy): Ni, Cr, Sn, Cu** çelikte **katodik** → sadece **sağlamken** korur. Gözenekte çelik = **küçük anot, kaplama = büyük katot** → **derin çukur** (Blok 1 alan oranı!). Kalın ve gözeneksiz olmalı.
- **Sıcak daldırma galvaniz:** çelik **~450 °C erimiş Zn**'ye daldırılır. Çelikten dışa: **gamma, delta, zeta** (Fe-Zn) + **eta** (saf Zn). Tipik **~85 µm**, metalurjik bağ. Bariyer + hasarda kurban koruma. Ömür ≈ Zn kalınlığı / Zn korozyon hızı (ISO 9223).
- **Elektrogalvaniz:** daha ince (5–25 µm), sac ve küçük parça.

## Organic coatings: boya sistemleri (s.43 6. ve 8. slayt)

- **Primer (astar):** yapışma + korozyon inhibisyonu, çoğu zaman **çinkoca zengin**.
- **Intermediate (ara kat):** kalınlık, su ve iyon bariyeri (epoksi).
- **Topcoat (son kat):** UV ve hava direnci, renk (poliüretan).
- 🔑 **Kumlama (blast cleaning) şart**: hataların çoğu kötü yüzey hazırlığıyla başlar.
- **Eiffel Kulesi:** 1889'dan beri ayakta, çünkü **her ~7 yılda** elle, fırçayla baştan sona boyanır; her seferde **~60 ton** boya, ~15 tonu rüzgâr ve yağmurla aşınır. Ders: **kaplama tek seferlik iş değil, sabit aralıklı bakım planıdır.**

## Conversion coatings: kaplamayı metalin kendisinden büyüt (s.43 10. slayt)

| Fosfatlama | Anodizing | Kromatlama | Bluing (morartma) |
|---|---|---|---|
| Çelikte Zn veya Fe fosfat kristali | Elektrolitik kalın **Al₂O₃** | Zn ve Al'da ince sarı-mavi film | Çelik aletlerde ince **Fe₃O₄** |
| Araba gövdesi, e-coat öncesi | Pencere çerçevesi, tencere, telefon kasası | **Cr(VI) zehirli** → Cr(III) | **Sadece yağla** korur |
| Boyaya tutunma yüzeyi | Gözenekli: boyanır, sonra kapatılır | Çinko kaplı cıvatalarda | |

- 🔑 Tek başına az korur; **boya veya yağ altında** bütün sistemi çok uzun ömürlü yapar. (Filiform önlemi de buydu.)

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
- Oksidasyon → su gerekmez (elektrolit oksidin kendisi); kütle azalmaz, **artar**.
- Koruyucu oksit → kalın ve hızlı büyüyen **olmamalı** (ince, yavaş, yapışık).
- Spalling sebebi **değildir** → sıcaklığı sabit tutmak.
- Weathering steel → hep ıslak / tuzlu ortamda **çalışmaz** (ıslak-kuru çevrim şart).
- Havadaki CO₂ → çeliğin paslanmasını hızlandırmaz (ama betonda pH'ı düşürür).
- Noble kaplama (Ni, Cr) → çizikte **korumaz** (küçük anot + büyük katot); Zn korur.
- Tasarım kuralı **değildir** → bindirme bağlantı, keskin dirsek, yukarı açık U profil.

# BLOK 7: Week 13, Cathodic and Anodic Protection, s.44–46

> Defterde s.44 üstü "22 Aralık". ⚠️ **Hoca finalde CP/AP'den kesin bir soru soracağını söyledi.**
> 🔑 Ezber cümlesi: **"CP: move down into immunity. AP: move up into passivity."**

![Week 13 şeması](../kaynaklar/week13-sema.png)

## Temel fikir (s.44, sol sütun)

- **Cathodic protection (katodik koruma, CP):** bütün yapıyı **katot** yaparız. Elektronları dışarıdan biz veririz, metal elektron vermek zorunda kalmaz. Potansiyel E_corr'un **altına**, Pourbaix'te **immunity** bölgesine iner. Korozyon **pratikte durur**.
- **Anodic protection (anodik koruma, AP):** potansiyeli **yukarı**, **passivity** bölgesine iteriz. Metal yine çözünmek ister ama pasif film onu durdurur. Korozyon **devam eder ama çok yavaştır** (pasif akım).
- 🔑 İkisinde de yapı bir hücrenin katodudur (CP). Tek fark elektronların nereden geldiği: **kurban anottan** mı, **güç kaynağından** mı?
- 🔑 "Pourbaix nereye gidileceğini, Evans ne kadar akım gerektiğini gösterir."
- **Immunity ile passivity farkı:** immunity'de metal kendiliğinden güvendedir, film gerekmez. Passivity'de metal çözünmek ister, ama film onu durdurur.

## CP yolu 1: Sacrificial anode (kurban anot) (s.44, sağ sütun 1–3. slayt)

- Çelikten **daha aktif** bir metal bağlanır. Kendisi çözünür, verdiği elektronlarla çeliği korur. **Galvanik korozyonun bilerek kullanılması.**
- Güç kaynağı gerekmez, basittir, ayar yoktur. Ama sürücü voltajı küçüktür (≤ ~1 V), yani verebileceği akım sınırlıdır.
- **I = ΔU / R.** ΔU: sürücü voltaj (anot ile çelik arasındaki potansiyel farkı, V), R: ortamın direnci (Ω), I: koruma akımı (A).

| Anot | Özelliği | Nerede? |
|---|---|---|
| **Mg** | **En güçlü itiş:** 0.65–0.9 V | **Toprak ve tatlı su** (R büyük, büyük ΔU gerekir). ⚠️ Deniz suyunda çok çabuk tükenir. |
| **Zn** | **Güvenilir**, en yüksek verim (~%95), ΔU ≈ 0.25 V | **Deniz suyu**, gemi teknesi, tekne motoru |
| **Al** | **En çok akım:** 1 kg Al = 3 kg Zn akımı | **Büyük deniz yapıları**, en ucuzu |

- **Neden toprakta Mg?** Toprağın direnci büyük. Aynı akımı geçirmek için büyük bir voltaj gerekir, onu da Mg verir.
- **Neden denizde Mg değil?** Deniz suyunun direnci küçük. Mg'nin büyük voltajıyla akım çok büyük olur ve anot hızla tükenir.
- Toprakta Mg anot **backfill** (dolgu) içine konur (alçı, bentonit): nemli kalsın ve akım kolay geçsin.
- Devre bir halkadır: **elektronlar kablodan** (anottan boruya), **iyonik akım topraktan** (borudan anoda) geçer.
- **Kaplama + CP:** kaplama yüzeyin çoğunu korur, CP sadece kaplamadaki delik ve çiziklere akım verir. Kaplamalı çelik çıplağa göre yaklaşık **bin kat daha az** akım ister.
- Gemide bronz pervane çelikten soydur ve büyük bir katot gibi davranır, bu yüzden etrafına daha çok anot konur.
- ⚠️ **Anotlar asla boyanmaz.** Boya anodu sudan ayırır, akım veremez.
- Kapasite Faraday yasasından gelir. Anot kendi kendine de biraz çözündüğü için pratik değer daha düşüktür.

## CP yolu 2: ICCP, Impressed Current (dış akımlı koruma) (s.44 sağ sütun 4–5, s.45 sol sütun 1–2)

![ICCP düzeneği](../kaynaklar/iccp-duzenek.png)

- **Rectifier (doğrultucu)** şebekenin AC'sini DC'ye çevirir. **Yapı eksi (−) kutba**, yavaş tükenen anotlar **artı (+) kutba** bağlanır.
- Rectifier toprağın dışındadır. Ama devrenin tamamlanması için akım anottan boruya **toprağın içinden** geçer. Toprak elektrolit görevi görür.
- Anotta metal değil **su ya da Cl⁻** yükseltgenir, bu yüzden anotlar çok yavaş aşınır.
- Anotta gaz çıkar: tatlı su ve toprakta **O₂**, deniz suyunda **Cl₂**, kok dolguda **CO₂**. Her durumda anodun etrafı **asidikleşir**.
- ⚠️ **Kutuplar ters bağlanırsa yapı anot olur ve hızla korozyona uğrar.**
- ⚠️ Hasarlı kablo akımı yanlış yere gönderir ve **stray current** (kaçak akım, Week 10) yapar.
- **Coke breeze (kok dolgu):** anotların etrafına doldurulur. Anot ile toprak arasındaki direnci düşürür. Reaksiyonun bir kısmı kokta olduğu için **anot ömrünü uzatır.**
- **Shallow bed (sığ yatak)** yatay hendekte. **Deep bed (derin yatak)** onlarca metrelik kuyuda: **şehirlerde** (hendeğe yer yok) ve **üst toprağın kuru olduğu yerlerde** (kuru toprak akımı iletmez).
- Kaplama yaşlandıkça delikler artar, **akım rectifier'dan artırılır**. Kurban anotta ise yeni anot eklemek gerekir.
- 🔑 "Kurban anot akımı üretmek için kendini harcar. ICCP anodu akımı sadece geçirir, enerji şebekeden gelir."

**ICCP anot malzemeleri (s.45):**

| Grup | Örnek | Tüketim (kg/A·yıl) | Neden? |
|---|---|---|---|
| **Dissolving (çözünen)** | Hurda çelik | ~9 | Kendisi Fe → Fe²⁺ ile çözünür |
| **Semi-inert (yarı inert)** | Yüksek Si'li dökme demir, Pb-Ag | 0.2 ve 0.025 | SiO₂ ya da PbO₂ filmi anodu korur |
| **Inert** | Platinli titanyum, MMO | ~0.01 | Yüzeyinde sadece gaz çıkar |

## Kurban anot mu, ICCP mi? (s.45)

| | Kurban anot | ICCP |
|---|---|---|
| Güç kaynağı | Gerekmez | Rectifier ve şebeke |
| Sürücü voltaj ve akım | Küçük, sabit | Büyük, ayarlanabilir |
| Uygun yer | **Küçük yapı, iletken su** | **Büyük yapı, dirençli toprak, artan akım ihtiyacı** |
| Başkalarına girişim | Çok düşük | Mümkün, kontrol gerekir |
| Bakım | Tükenen anot değiştirilir | Rectifier ve kablolar kontrol edilir |

## Kriterler ve ölçüm (s.45, sol sütun 3–5)

- **Toprakta:** çelik **Cu/CuSO₄'e göre −0.85 V** ya da daha negatif okuyorsa korunuyordur.
- **Deniz suyunda:** aynı koşul **Ag/AgCl'ye göre −0.80 V**. Koruma aynı, sayı farklı, çünkü referans elektrot farklı (1. vize, s.6: CSE +0.316 V, Ag/AgCl +0.197 V SHE).
- ⚠️ **Çok negatif de iyi değil:** yaklaşık **−1.1 V'un altında** hidrojen çıkar.
- **IR drop:** akım açıkken alınan okuma boruyu olduğundan iyi gösterir. **Akımın kesildiği anda** alınan okuma doğruyu söyler.
- **Coupons (kuponlar):** borunun yanına gömülen küçük çıplak çelik parçalar. Kaplama hatasının yaşadığını taklit ederler. IR'siz potansiyel, akım ve kütle kaybı ölçülür.

**Akım yoğunluğu ihtiyacı (s.45):**

| Ortam | mA/m² |
|---|---|
| Kaplamalı çelik | 0.01–0.1 |
| Betondaki çelik (zaten pasif) | 2–20 |
| Topraktaki çıplak çelik | 10–30 |
| Durgun deniz suyu | 50–100 |
| Akıntılı deniz suyu (taze O₂) | 100–200 |

## Aşırı koruma ve girişim (s.45, sağ sütun)

- **Over-protection (aşırı koruma), −1.1 V'un altı:** su indirgenir, **H₂ ve OH⁻** oluşur.
  - Kaplamanın altına girip onu kaldırır: **cathodic disbondment (katodik ayrılma)**.
  - Yüksek dayanımlı çelikte **hydrogen embrittlement (hidrojen gevrekliği, HE)**.
  - OH⁻ amfoter Al'u çözer.
  - ⚠️ Aşırı korumada çelik anot **olmaz**, fazlasıyla katottur. Çeliğin anot olması kutupların ters bağlanmasıyla olur.
- **Interference (girişim):** korunan A borusunun akımı yakındaki korumasız B borusuna girer. Akım **B'nin A'yı kestiği yerde B'den çıkıp toprağa döner, B tam orada korozyona uğrar** (akımın metalden çıktığı yer anottur, stray current).
  - Çareler: iki boruyu kabloyla bağlamak (bond), B'yi kesişim yerinde kaplamak, anot yatağını uzaklaştırmak.
  - ⚠️ Akımı artırmak çare **değildir**, B'ye kaçan akımı da artırır.

## Uygulamalar (s.45)

- **Evde:** şofbende Mg çubuk. Galvanizli çelikte çinko kaplamanın kendisi anottur. Tekne motorunda Zn anot.
- **Tuzlu köprü tabliyesi:** yüzeye **titanyum ağ anotlar**, ICCP, 2–20 mA/m² yeterli. Beton kırılmadan kurtarılır.
- **Liman örneği (ISO 13174):** rıhtım duvarında kurban anotlar.
  - **Sadece sürekli su altında kalan kısmı korur.** Dalga ve gelgitle ıslanıp kuruyan üst kısım **boyayla** korunur, çünkü akım sadece suyun içinden geçebilir.
  - **Bütün kazık levhalar birbirine kaynaklanır**, yoksa anodu olmayan kazık korunmaz (elektronların her kazığa ulaşması için metalik yol gerekir).
  - Kurban anot seçilme sebeplerinden biri: rıhtıma yanaşan gemilere girişim yapmaz.

## Anodic protection (anodik koruma) (s.46) ⚠️ Hocanın vurguladığı konu

![Anodik koruma eğrisi](../kaynaklar/anodik-koruma-egri.png)

- **Sadece pasifleşebilen metaller** için: karbon çeliği, paslanmaz çelik, titanyum. Pasif bölgesi olmayan bir metalde AP ile gidilecek bir yer yoktur.
- **Bağlantı:** **tank potentiostat'ın artı (+) kutbuna**, tankın içine daldırılan katot eksi (−) kutba. Tank anot olur.
- **Başlangıç (start-up):** **i_crit'in üstünde** büyük bir anodik akım verilip metal pasifleştirilir. Film oluşunca **potentiostat** potansiyeli pasif aralıkta tutar. Referans elektrotla sürekli ölçülür.
- **Çalışma akımı çok küçüktür** (pasif akım). **Throwing power çok yüksektir**: akım tankın uzak köşelerine de ulaşır.
- **Nerede?** **Güçlü asitler**, örneğin derişik sülfürik asit tankları. Zayıftan çok agresife kadar ortamlarda çalışır.
- **Sınırlamalar:**
  - Potansiyel çok düşerse metal **aktif** olur. Çok yükselirse **transpasif** bölgede film bozulur. İki durumda da hızlı korozyon başlar. Defter: "anodik korumada potansiyel fark önemli."
  - ⚠️ **Elektrik kesilirse** potansiyel düşer, metal aktif olur ve hızla çözünür. Film kendi başına kalıcı değildir.
  - ⚠️ **Klorürün yaptığı pitting'i durduramaz.** Cl⁻ filmi yer yer deler, AP o noktayı koruyamaz.
- **Kimyasal yol:** alaşıma az miktarda **Pd ya da Pt** eklemek. Bu soy metaller üstünde katot reaksiyonu kolaylaşır, katodik akım i_crit'i aşar ve metal **kendiliğinden pasifleşir** (1. vize, s.26). Güç kaynağı gerekmez.

## CP ve AP karşılaştırma tablosu (s.46)

| | Cathodic protection | Anodic protection |
|---|---|---|
| Potansiyel | **Aşağı**, immunity | **Yukarı**, passivity |
| Metaller | Bütün metaller | Sadece aktif-pasif metaller |
| Ortam | Zayıf ile orta arası (toprak, deniz suyu) | Zayıftan çok agresife (güçlü asitler) |
| Yapının rolü | **Katot** (− kutba) | **Anot** (+ kutba) |
| Çalışma akımı | Genelde büyük | Çok küçük (pasif akım) |
| Throwing power | Düşük ile orta arası | Çok yüksek |
| Ekipman | Kurban anot ya da rectifier | Potentiostat, referans elektrot, katot |
| Ana risk | Aşırı koruma: H₂, kaplamanın kalkması, HE | Kontrol kaybı: metal aktif olur |
| Korozyon | **Pratikte durur** | **Devam eder, çok yavaş** |

## Week 13 "hangisi doğru değildir?" kalıpları

- CP'de yapı **anot olmaz**, katottur. AP'de ise yapı anottur.
- Toprakta **Zn** ve denizde **Mg** tercih edilmez (Mg denizde çabuk tükenir, Zn toprakta yeterince itemez).
- Kurban anotlar **boyanmaz**.
- ICCP'de yapı **artı kutba bağlanmaz** (eksi kutba).
- Aşırı korumanın sonucu çeliğin anot olması **değildir** (H₂, OH⁻, disbondment, HE).
- Girişimin çaresi akımı artırmak **değildir**.
- Liman duvarında splash bölgesi CP ile **korunmaz** (boya ile korunur).
- AP elektrik kesilince **korumaya devam etmez**, Cl⁻ pitting'ini **durdurmaz**, korozyonu **tamamen durdurmaz**.
- AP pasifleşmeyen metallere **uygulanmaz**.
