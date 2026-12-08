
<div class="kunye">
<b>Ad Soyad:</b> Yunus YENER &nbsp;|&nbsp; <b>No:</b> 2205C046 &nbsp;|&nbsp; <b>Ders:</b> MSE4951 Aerospace and Aviation Materials &nbsp;|&nbsp; <b>Öğretim Üyesi:</b> Dr. Öğr. Üyesi Ahmet Sağın &nbsp;|&nbsp; 2. Vize yerine ödev (%10)
</div>

# Yolcu Uçağı İniş Takımlarında Poyra (Wheel Hub): Tanım, Malzemeler ve Beklentiler

## 1. Poyra nedir?

**Poyra** (*wheel hub*, tekerlek göbeği), iniş takımı (*landing gear*) tekerleğinin merkezinde yer alan ve **rulmanlar** (*bearings*) üzerinden **aks** (*axle*) etrafında dönen göbek kısmıdır. Yolcu uçaklarında poyra, **iki parçalı jant** (*split wheel*) tasarımının bir parçasıdır: iç ve dış jant yarıları (*wheel halves*) yüksek mukavemetli **bağlantı cıvatalarıyla** (*tie bolts*) birleştirilir, iç lastiksiz (*tubeless*) lastik bu iki yarının arasına oturur [1, 2]. Poyranın içindeki yuvalara **konik makaralı rulmanlar** (*tapered roller bearings*) preslenir; iç jant yarısına bağlı **sürücü kamalar** (*drive keys*) fren rotor disklerini tekerlekle birlikte döndürür [1].

**Yük yolu:** Pist → lastik → jant → **poyra** → rulman → aks → amortisör (*shock strut*) → gövde/kanat.

**Görevleri:**

- Uçak ağırlığını ve iniş darbesini (radyal + yanal yük) aksa aktarmak,
- Fren torkunu (*brake torque*) drive key'ler üzerinden tekerleğe iletmek,
- Lastik iç basıncını (*inflation pressure*, yolcu uçaklarında ana tekerde ≈ 200 psi ≈ 14 bar mertebesi) taşımak,
- Frenden gelen ısıya dayanmak ve aşırı basınç/sıcaklıkta lastiğin patlamasını önlemek [1, 4].

## 2. Kullanılan malzemeler (numerik)

**Tablo 1.** Poyra ve bağlı parçalarda kullanılan malzemeler — kimyasal bileşim (ağ. %) ve tipik oda sıcaklığı özellikleri [3, 5, 6, 7].

| Parça | Malzeme | Bileşim (ağ. %) | $\rho$ (g/cm³) | $\sigma_y$ (MPa) | $\sigma_{UTS}$ (MPa) | Not |
|---|---|---|---|---|---|---|
| Jant yarıları / poyra | **2014-T6 (T61)**, dövme (*forged*) Al | Cu 3.9–5.0, Si 0.5–1.2, Mn 0.4–1.2, Mg 0.2–0.8 | 2.80 | ≈ 414 | ≈ 483 | E ≈ 72 GPa, uzama ≈ %13 |
| Fren tarafı (sıcak bölge) alternatif | **2618-T61** Al | Cu 1.9–2.7, Mg 1.3–1.8, Fe 0.9–1.3, Ni 0.9–1.2 | 2.76 | ≈ 370 | ≈ 440 | Fe–Ni fazları sayesinde yüksek sıcaklıkta dayanımı korur |
| Aks (poyranın döndüğü mil) | **300M** çelik (AMS 6257) | C 0.40–0.45, Si 1.45–1.80, Mn 0.65–0.90, Cr 0.70–0.95, Ni 1.65–2.00, Mo 0.30–0.50, V ≥ 0.05 | 7.83 | ≈ 1650–1700 | ≈ 1930–2070 | $K_{IC}$ ≈ 55–70 MPa√m |
| Aks alternatifi | **4340** çelik | C 0.38–0.43, Ni 1.65–2.00, Cr 0.70–0.90, Mo 0.20–0.30 | 7.85 | ≈ 1500–1600 | ≈ 1790–1980 | 300M'in Si'siz öncülü |
| Rulman | **AISI 52100** | C 0.98–1.10, Cr 1.30–1.60 | 7.81 | — | — | Sertlik 60–64 HRC |
| Fren ısı yutucu (*heat sink*) | **Karbon–karbon (C/C) kompozit** | Karbon elyaf + karbon matris | ≈ 1.7–1.9 | — | — | 1000 °C üzerinde çalışabilir, çeliğe göre çok hafif |

- **Neden alüminyum?** Poyra büyük hacimli bir parçadır; 2014-T6'nın yoğunluğu çeliğin ≈ 1/3'ü olduğu için ağırlık kazancı büyüktür. Eski ve hafif uçaklarda **magnezyum** döküm jantlar da kullanılmıştır, ancak korozyon ve yangın riski yüzünden büyük ölçüde terk edilmiştir [1].
- **Neden 300M?** Aks, küçük kesitte çok yüksek eğilme yükü taşır. 300M, 4340'a %1.5–1.8 Si ve V eklenerek elde edilir; Si temperlenme direncini artırır, böylece yüksek dayanımda daha iyi tokluk sağlanır [5, 6].
- **Özgül dayanım** ($\sigma_{UTS}/\rho$) karşılaştırması:

$$\frac{\sigma_{UTS}}{\rho}\Big|_{2014\text{-}T6} = \frac{483}{2.80} \approx 172\ \text{kN·m/kg}, \qquad \frac{\sigma_{UTS}}{\rho}\Big|_{300M} = \frac{2000}{7.83} \approx 255\ \text{kN·m/kg}$$

$\sigma_{UTS}$: çekme dayanımı (MPa), $\rho$: yoğunluk (g/cm³); MPa/(g/cm³) = kN·m/kg. 300M daha yüksek özgül dayanıma sahip olsa da büyük hacimli poyrada rijitlik/hacim, işlenebilirlik ve maliyet Al'u avantajlı kılar.

**Yüzey işlemleri:** Al jant → anodik oksitleme (*anodizing*) + astar/boya (korozyon); çelik aks → bilyeli dövme (*shot peening*, yüzeye basma artık gerilmesi → yorulma ömrü ↑), rulman yataklarında sert krom veya HVOF WC–Co kaplama, kaplama sonrası hidrojen gevrekliğini önlemek için fırınlama (*baking*) [2, 5].

## 3. Poyradan neler beklenir?

1. **Yüksek özgül dayanım ve rijitlik:** Her kg iniş takımı ağırlığı, uçağın ömrü boyunca yakıt maliyeti demektir. Jant, lastik basıncı altında aşırı esnememeli, rulman yuvaları ovalleşmemelidir.
2. **Yorulma (*fatigue*) dayanımı:** Tekerlek her turda bir radyal yük çevrimi görür; ömür boyunca milyonlarca çevrim oluşur. Çatlaklar genellikle **lastik oturma yüzeyi** (*bead seat*) ve **cıvata delikleri** çevresinde başlar. Bu nedenle tekerlekler sertifikasyonda yuvarlanma (*roll*) testlerinden geçirilir [4, 8].
3. **Kırılma tokluğu ve hasar toleransı:** Yüksek basınçlı lastik + jant bir "basınçlı kap"tır; jant kırılması patlama (*burst*) etkisi yaratır. Malzeme, çatlak kritik boya ulaşmadan muayenede yakalanabilecek kadar tok olmalıdır (lastik değişimlerinde *eddy current* muayenesi) [1].
4. **Isıl dayanım:** Reddedilen kalkışta (*rejected take-off*, RTO) fren diskleri 1000 °C'nin üzerine çıkabilir; ısı jant ve lastiğe geçer. Al alaşımların dayanımı ≈ 150–200 °C üzerinde hızla düşer. Bu nedenle fren ile jant arasına **ısı kalkanı** (*heat shield*) konur ve jantta **eriyebilir tapalar** (*fusible plugs*) bulunur: belirli sıcaklıkta eriyip lastiği kontrollü olarak söndürür (ör. Sn–9Zn ötektik, $T_m$ ≈ 199 °C) [4, 9].
5. **Aşırı basınca karşı koruma:** 14 CFR §25.731, tekerlek–lastik grubunun aşırı şişirilmesinden doğabilecek hasarı önleyecek bir yol (basınç tahliye valfi, *overpressure relief valve*) ister [4].
6. **Korozyon direnci:** 2xxx serisi Al alaşımları (Al–Cu) oyuk korozyonu (*pitting corrosion*) ve gerilmeli korozyon çatlamasına (*stress corrosion cracking*, SCC) duyarlıdır; pist kimyasalları (buz çözücüler) bunu hızlandırır → anodik kaplama ve boya şarttır. 300M ise hidrojen gevrekleşmesine (*hydrogen embrittlement*) duyarlıdır [3, 5].
7. **Sertifikasyon ve bakım:** Tekerlekler FAA TSO-C135a / EASA ETSO-C135a standardına göre test edilir (radyal/yanal yük, yuvarlanma, aşırı basınç, maksimum fren enerjisi testleri) ve 14 CFR Part 25 (§25.731 Wheels, §25.735 Brakes) şartlarını sağlamalıdır [4, 8].

**Sonuç:** Poyra; hafiflik için **dövme 2014-T6/2618 Al**, onu taşıyan aks için **300M ultra yüksek mukavemetli çelik**, dönmeyi sağlayan **52100 rulman çeliği** ve frende **C/C kompozit** kullanan çok malzemeli bir sistemdir. Tasarımda belirleyici kriterler özgül dayanım, yorulma ömrü, kırılma tokluğu, ısıl dayanım ve korozyon direncidir.

## Kaynaklar

1. FAA, *Aviation Maintenance Technician Handbook – Airframe*, Vol. 2, FAA-H-8083-31, "Aircraft Landing Gear Systems" bölümü (aircraft wheels, fusible plugs, wheel inspection).
2. N. S. Currey, *Aircraft Landing Gear Design: Principles and Practices*, AIAA Education Series, 1988.
3. ASM International, *ASM Handbook, Vol. 2: Properties and Selection: Nonferrous Alloys and Special-Purpose Materials*, 1990.
4. 14 CFR Part 25 – Airworthiness Standards: Transport Category Airplanes, §25.731 Wheels, §25.733 Tires, §25.735 Brakes and braking systems.
5. A. P. Mouritz, *Introduction to Aerospace Materials*, Woodhead Publishing / AIAA, 2012 (uçak çelikleri, Al alaşımları ve korozyon bölümleri).
6. ASM International, *ASM Handbook, Vol. 1: Properties and Selection: Irons, Steels, and High-Performance Alloys*, 1990.
7. Battelle / FAA, *MMPDS – Metallic Materials Properties Development and Standardization* (eski MIL-HDBK-5).
8. FAA, TSO-C135a, *Transport Airplane Wheels and Wheel and Brake Assemblies*, 2009; EASA, ETSO-C135a, CS-ETSO.
9. SKYbrary Aviation Safety, "Fusible Plug", https://skybrary.aero/articles/fusible-plug
