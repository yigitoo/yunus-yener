# Nernst Denklemi: Full Paket

> Defterde s.8–11 (Week 3), s.13–17 (Pourbaix) ve s.18 (Week 5). 1. vizede **iki soru** doğrudan Nernst'ten geldi (Soru 1 ve Soru 2, `cikmis-sorular-1-cozum.md`).

## 1. Nereden geliyor? (s.8–9)

İki bağıntıyı birleştiriyoruz:

- **ΔG = ΔG° + R × T × ln Q** (herhangi bir derişimde serbest enerji)
- **ΔG = −z × F × E** (serbest enerji ile potansiyel arasındaki köprü)

İkincisini birincinin içine yazıp her tarafı −zF'ye bölünce:

$$E = E^\circ - \frac{RT}{zF}\ln Q$$

25 °C'de ln x = 2.303 × log x ve 2.303 × R × T / F = 0.0592 V olduğundan:

$$E = E^\circ - \frac{0.0592}{z}\log Q$$

| Sembol | Anlamı | Birim |
|---|---|---|
| E | Gerçek koşuldaki potansiyel | V |
| E° | Tablodaki standart potansiyel (1 M, 25 °C, 1 atm) | V |
| R | Gaz sabiti, 8.314 | J/(mol·K) |
| T | Sıcaklık (**kelvin**) | K |
| z | Aktarılan elektron sayısı | – |
| F | Faraday sabiti, 96 485 | C/mol |
| Q | Reaction quotient (reaksiyon oranı) | – |

⚠️ **0.0592 sadece 25 °C'de geçerlidir.** Soruda başka bir sıcaklık varsa ya da sıcaklık soruluyorsa ln'li formu kullan: R × T / (z × F). 25 °C'de z = 2 için R × T / (2F) = 0.0128 V.

## 2. Q nasıl yazılır? (en çok hata burada yapılır)

**Q = ürünler / girenler.** Her türün aktivitesi, denklemdeki katsayısı kadar üs alınır.

| Tür | Aktivitesi |
|---|---|
| Saf katı (metal, oksit) | **1** (Q'dan düşer) |
| Su (çözücü) | **1** (Q'dan düşer) |
| Gaz | Kısmi basınç, atm (P_H₂, P_O₂) |
| Çözünmüş iyon | Derişim, M (seyreltik çözeltide a ≈ c) |
| H⁺ | 10^(−pH) |

**Örnek:** Cu + 2H⁺ → Cu²⁺ + H₂ için

Q = (a_Cu²⁺ × P_H₂) / (a_Cu × a_H⁺²) = a_Cu²⁺ × P_H₂ / a_H⁺²

Cu katı olduğu için düştü. H⁺ katsayısı 2 olduğu için karesi alındı.

## 3. Formun altı hali: hangisini ne zaman kullanırım?

| Durum | Formül | Defter |
|---|---|---|
| **A. Hücre (iki elektrot)** | E_cell = E°_cell − (0.0592 / z) × log Q | s.9 |
| **B. Tek metal elektrot** | E = E° + (0.0592 / z) × log a(Mᶻ⁺) | s.9, 2. slayt |
| **C. Derişim hücresi** | ΔE = (0.0592 / z) × log(a_yüksek / a_düşük) | s.11 |
| **D. Farklı havalanma** | ΔE = (0.0592 / 4) × log(P_yüksek / P_düşük) | s.11 |
| **E. Su çizgileri (pH'lı)** | E_H = −0.0592 × pH; E_O = 1.229 − 0.0592 × pH + (0.0592 / 4) × log P_O₂ | s.10 |
| **F. Pourbaix genel formu** | E = E° − (0.0592 × m / z) × pH − (0.0592 / z) × log(a_B / a_A) | s.13, s.17 |

### Neden B'de işaret "+"?

Tek elektrot reaksiyonu indirgenme olarak yazılır: Mᶻ⁺ + z e⁻ → M. Ürün katı (a = 1), giren iyon. Yani Q = 1 / a. log(1 / a) = −log a olduğu için eksi işaret artıya döner (s.17: "−log(1/x) = +log x").

🔑 **Sonuç:** iyon derişimi azaldıkça E düşer ve metal daha aktif davranır.

### Neden C'de E° yok?

İki taraf da aynı metal, E° değerleri birbirini götürür. Geriye sadece derişim oranı kalır. **Seyreltik taraf anottur.**

### Neden D'de 4 var?

O₂ + 4H⁺ + 4e⁻ → 2H₂O reaksiyonunda z = 4. İki tarafta pH aynıysa pH terimleri de birbirini götürür, sadece basınç oranı kalır. **O₂'si az taraf anottur.** Defterdeki yeşil not: "İki tarafta O₂ var, E° yok!"

### F (Pourbaix) için karar kuralı (s.17)

- m: denklemdeki H⁺ sayısı, z: elektron sayısı
- **Sadece e⁻ varsa** (m = 0): pH terimi silinir, **yatay çizgi**. Örnek: Fe²⁺ + 2e⁻ ⇌ Fe, E = −0.618 V (a = 10⁻⁶).
- **Sadece H⁺ varsa** (z = 0): Nernst kullanılamaz, **denge sabiti K** ile hesaplanır, **dikey çizgi**.
- **İkisi de varsa:** formülün tamamı, **eğik çizgi**. Örnek: Fe₃O₄ + 8H⁺ + 8e⁻ ⇌ 3Fe + 4H₂O, E = −0.085 − 0.0592 × pH.

## 4. Nernst'in kullanıldığı yerler (bağlantılar)

- **Korozyon mümkün mü?** (s.10) Metalin potansiyeli Nernst'le a = 10⁻⁶ alınarak bulunur, sonra H ve O₂ çizgileriyle karşılaştırılır. Fe −0.618 V, Cu +0.159 V.
- **Pourbaix'teki 10⁻⁶ kuralı** (s.13): immunity çizgisi E° − 0.355 / z.
- **Aşırı gerilim** (s.18): η = E − E_eq. Buradaki E_eq tablodaki E° değil, gerçek derişimle Nernst'ten hesaplanan değerdir.
- **Anot nerede?** (s.12) Nernst'teki her terim bir potansiyel farkı kaynağıdır: E° (farklı metal), a (iyon derişimi), P_O₂ (havalanma), T (sıcaklık).

## 5. Çözümlü örnekler

### Örnek 1: Tek elektrot (s.9, Example 2)

**Verilenler:** 0.010 M Zn²⁺ içinde Zn, E° = −0.763 V, z = 2
**İstenen:** E_Zn
**Çözüm:** E = −0.763 + 0.0296 × log(0.010) = −0.763 + 0.0296 × (−2) = **−0.822 V**
**Birim kontrolü:** log birimsiz, 0.0296 V. Sonuç V ✓

Aynı örneğin devamı:
- 1.0 × 10⁻⁴ M Cu²⁺ içinde Cu: E = 0.337 − 0.118 = **+0.219 V**
- Fe −0.500 V okuyorsa a_Fe²⁺ ne kadar? −0.500 = −0.440 + 0.0296 × log a, buradan log a = −2.03 ve **a = 9.4 × 10⁻³**

### Örnek 2: Hücreden bilinmeyen derişim (s.10, klasik soru)

**Verilenler:** Cu ve Pb elektrotlar, [Cu²⁺] = 0.6 M, Pb oksitleniyor, E_cell = 0.507 V. E°(Cu) = +0.337 V, E°(Pb) = −0.126 V
**İstenen:** [Pb²⁺]
**Çözüm:**
1. Reaksiyon: Pb + Cu²⁺ → Pb²⁺ + Cu, z = 2
2. E°_cell = 0.337 − (−0.126) = 0.463 V
3. Q = [Pb²⁺] / [Cu²⁺] (katılar düştü)
4. 0.507 = 0.463 − 0.0296 × log([Pb²⁺] / 0.6), buradan log([Pb²⁺] / 0.6) = −1.49
5. [Pb²⁺] = 0.6 × 10⁻¹·⁴⁹ = **0.020 M**

**Kontrol:** E_cell > E°_cell çıktı. Bu Q < 1 olmasıyla, yani ürün derişiminin girenden düşük olmasıyla tutarlı ✓

### Örnek 3: 1. vize Soru 1 (maksimum Cu²⁺ aktivitesi)

**Verilenler:** pH 2 sülfürik asitte bakır, P_H₂ = 1 atm, E°(Cu) = 0.34 V, 25 °C
**İstenen:** Çözeltideki maksimum a_Cu²⁺
**Fikir:** Bakır çözündükçe Cu²⁺ birikir ve E_cell düşer. **E_cell = 0 olunca reaksiyon durur.** O andaki aktivite maksimumdur.
**Çözüm:**
1. Cu + 2H⁺ → Cu²⁺ + H₂, z = 2. E°_cell = 0 − 0.34 = −0.34 V
2. Q = a_Cu²⁺ × 1 / (10⁻²)² = a_Cu²⁺ / 10⁻⁴
3. 0 = −0.34 − 0.01284 × ln Q, buradan ln Q = −26.48 ve Q = 3.16 × 10⁻¹²
4. a_Cu²⁺ = 3.16 × 10⁻¹² × 10⁻⁴ = **3.2 × 10⁻¹⁶**

**Yorum:** Çok küçük bir değer. Bakır oksijensiz asitte pratikte korozyona uğramaz (s.10'daki sonuçla aynı).

### Örnek 4: 1. vize Soru 2 (sıcaklığı bulmak)

**Verilenler:** Cd | 0.05 M Cd²⁺ || 0.25 M Cu²⁺ | Cu, E_cell = 0.762 V, E°(Cd) = −0.403 V, E°(Cu) = 0.34 V
**İstenen:** T
**Çözüm:**
1. E°_cell = 0.34 − (−0.403) = 0.743 V
2. Q = 0.05 / 0.25 = 0.20, ln Q = −1.609
3. Sıcaklık soruluyor, 0.0592 kullanılamaz. ln'li form: 0.762 = 0.743 − (8.314 × T / (2 × 96 485)) × (−1.609)
4. 0.019 = 6.93 × 10⁻⁵ × T, buradan **T = 274 K**

Devamı: ΔG = −zFE = **−147.0 kJ/mol**, ΔS = −R × ln Q = **+13.4 J/(mol·K)**, ΔH = ΔG + TΔS = **−143.4 kJ/mol**.

### Örnek 5: Farklı havalanma (s.11)

**Verilenler:** Boru kumda (P_O₂ = 0.21 atm) ve kilde (0.0021 atm), pH 7
**Çözüm:** ΔE = 0.0148 × log(0.21 / 0.0021) = 0.0148 × 2 = **0.030 V**. Kil tarafı anottur.

## 6. Sık yapılan hatalar

| Hata | Doğrusu |
|---|---|
| Katıyı ve suyu Q'ya yazmak | Aktiviteleri 1'dir, düşer |
| Katsayıyı üs olarak yazmamak | 2H⁺ varsa a_H⁺² |
| Q'yu girenler / ürünler yazmak | **Ürünler / girenler** |
| Tek elektrotta işareti eksi bırakmak | İndirgenme olarak yazılınca **+ log a** olur |
| 0.0592'yi her sıcaklıkta kullanmak | Sadece 25 °C'de. Diğer durumlarda R × T / (z × F), T kelvin |
| log ile ln'i karıştırmak | 0.0592 → log, R × T / (z × F) → ln |
| Reaksiyonu 2 ile çarpınca E°'yu çarpmak | Potansiyeller katsayılarla çarpılmaz (s.7) |
| η'yı E°'dan ölçmek | η = E − E_eq, E_eq Nernst'ten |

## Sınavda çıkabilir

- Hücre geriliminden bilinmeyen bir iyon derişimini bulmak (Örnek 2 tipi).
- "Maksimum aktivite" sorusu: E_cell = 0 koşulunu kurmak (Örnek 3).
- Verilen E_cell'den sıcaklığı bulmak, ardından ΔG, ΔS, ΔH (Örnek 4).
- a = 10⁻⁶ ile metal potansiyelini hesaplayıp H ve O₂ çizgileriyle karşılaştırmak.
- Derişim hücresi ve farklı havalanmada ΔE hesabı ve anodu belirlemek.
