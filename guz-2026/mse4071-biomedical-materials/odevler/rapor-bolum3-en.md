---
title: "Polymers and Surface Nanotopography for Antibacterial and Antifouling Medical Device Surfaces"
subtitle: "MSE4071 Biomedical Materials · Group 5 · Part 3"
author: "Yunus Yener"
---

# 1. Introduction

Medical devices such as catheters, orthopaedic implants and dental implants are frequently colonised by bacteria. Once attached, bacteria form a biofilm that protects them from antibiotics and from the immune system, which makes device-associated infections difficult to treat (Hasan et al., 2013).

Metallic coatings based on silver and copper kill bacteria by **releasing ions**. This approach is effective, but it has three main weaknesses: the ion reservoir is depleted over time, high ion concentrations can be cytotoxic to human cells, and there are concerns about bacterial resistance.

This report therefore addresses a different question: **can bacteria be controlled without releasing anything from the surface?** Two non-release strategies are discussed:

1. **Polymer chemistry**: surfaces that kill bacteria on contact, and surfaces that prevent attachment (antifouling).
2. **Surface geometry**: nanoscale topography, including bio-inspired surfaces that kill bacteria mechanically.

The strategies can be placed in a simple classification:

| | Kill (bactericidal) | Repel (anti-adhesive / antifouling) |
|---|---|---|
| **Release-based** | Ag⁺, Cu²⁺ ion release | rare |
| **Contact / non-release** | Cationic polymers, nanopillars | PEG, zwitterionic polymers, topography |

# 2. Antibacterial (Contact-Killing) Polymers

## 2.1 Principle

The bacterial cell envelope carries a net **negative charge** (phosphate groups of lipopolysaccharide in Gram-negative bacteria, teichoic acids in Gram-positive bacteria). If a **positively charged (cationic)** polymer is immobilised on a surface, bacteria are attracted electrostatically. The cationic chains then interact with and disrupt the cell membrane, leading to leakage of cell contents and cell death. Because the polymer is covalently attached, nothing is released; the effect is limited to the surface. This is called **contact-killing** (Tiller et al., 2001).

## 2.2 Examples

**Chitosan** is a natural polysaccharide obtained by deacetylation of chitin. It is biocompatible and biodegradable. Its antibacterial activity comes from protonated amine groups (–NH₃⁺). However, the pKa of these groups is about 6.5, so the positive charge is strong only in acidic conditions. At physiological pH (7.4) the charge density decreases and the antibacterial effect becomes weaker.

**Quaternary ammonium compounds (QAC)** carry a nitrogen atom bonded to four organic groups (N⁺). The charge is **permanent** and does not depend on pH, so they remain active at body pH. Tiller et al. (2001) showed that surfaces grafted with long, N-alkylated poly(vinylpyridine) chains kill airborne and waterborne bacteria on contact. The disadvantage is that high charge density can also damage mammalian cells.

## 2.3 Limitation

Dead bacteria and adsorbed proteins remain on the surface and gradually **cover the active cationic sites**. Once the surface is masked, new bacteria can attach on top of this layer. This limitation motivates the next strategy: preventing attachment in the first place.

# 3. Antifouling Polymers

## 3.1 Principle

Bacteria rarely attach directly to a bare material. In the body, a **conditioning film** of adsorbed proteins forms on the surface within seconds to minutes, and bacteria adhere to this protein layer. If protein adsorption is prevented, bacteria have nothing to anchor to.

Antifouling polymers achieve this with a tightly bound **hydration layer**. For a protein to adsorb, it must displace this water, which is energetically unfavourable, so proteins and bacteria are repelled. Ostuni et al. (2001) summarised the common features of protein-resistant surfaces: they are hydrophilic, contain hydrogen-bond acceptors, contain no hydrogen-bond donors, and are electrically neutral overall.

## 3.2 Examples

**Poly(ethylene glycol) (PEG)** is the "gold standard" antifouling polymer. PEG chains grafted at high density form a brush that binds water through hydrogen bonding and resists protein adsorption through hydration and steric repulsion. Its main drawback is limited long-term stability: PEG undergoes **oxidative degradation** in biological environments.

**Zwitterionic polymers** (e.g. poly(sulfobetaine methacrylate), poly(carboxybetaine methacrylate)) carry both a positive and a negative charge in each repeating unit, so they are neutral overall. They bind water through ionic solvation, which is stronger than the hydrogen bonding of PEG. As a result they show "ultralow fouling" behaviour and better chemical stability (Jiang & Cao, 2010).

## 3.3 Limitation

Antifouling surfaces **do not kill** bacteria; they only reduce attachment. Any bacteria that do attach, for example where the coating is damaged, can still grow into a biofilm.

## 3.4 Attaching polymers to the surface

In both contact-killing and antifouling strategies, the polymer must be fixed to the device surface so that it is not washed away. Two routes are used:

- **Grafting-to**: pre-made polymer chains with a reactive end group are bonded to the surface. This is simple, but already-attached chains block new ones, so the brush density is limited.
- **Grafting-from**: initiator molecules are first bonded to the surface, and the chains are then grown directly from it (surface-initiated polymerisation). This gives much denser brushes, which is important for antifouling performance.

An intermediate anchor layer is often used to bond the polymer to the substrate, for example a **silane** layer on oxide surfaces such as glass or TiO₂, or a **polydopamine** layer, which adheres to almost any material.

# 4. Surface Nanotopography

## 4.1 Size relative to the bacterium

The physical shape of the surface can also control bacterial adhesion without any change in chemistry. The key parameter is the **feature size relative to the bacterium**, which is typically 1–2 µm:

- **Features larger than the bacterium**: valleys and grooves act as sheltered sites, increasing the contact area and protecting bacteria from shear. Adhesion **increases**. This is one reason why rough implant surfaces are more prone to infection.
- **Features comparable to the bacterium**: the cell can only contact the tops of the features, so the contact area is reduced and adhesion **decreases**.
- **Features much smaller than the bacterium** (sub-100 nm to a few hundred nm): in some geometries the surface becomes **bactericidal** (Section 5).

**Superhydrophobic** surfaces combine roughness with low surface energy. Air is trapped between the features (the "lotus effect"), so bacteria are in contact with only a small fraction of solid surface.

## 4.2 Fabrication

Nanostructured surfaces can be produced by **top-down** methods, which remove or shape material, or by **bottom-up** methods, which grow structures on the surface:

- **Lithography** (e.g. electron-beam lithography, nanoimprint lithography): precise, well-ordered patterns; slow and expensive for large areas.
- **Plasma (reactive ion) etching**: etches dense nanopillar arrays into silicon, producing **black silicon**.
- **Anodization**: electrochemical oxidation of titanium produces ordered **TiO₂ nanotube** arrays.
- **Hydrothermal synthesis**: grows **TiO₂ nanopillars** on titanium in a heated alkaline solution.
- **Glancing angle deposition (GLAD)**: a vapour deposition method in which the substrate is tilted so that columns grow; used to produce cicada-wing-inspired surfaces (Qu et al., 2023).

Anodization and hydrothermal treatment are particularly relevant for titanium orthopaedic and dental implants.

# 5. Biomimetic Mechanobactericidal Surfaces

## 5.1 Natural examples

Some insect wings are covered with dense arrays of **nanopillars** that are much smaller than a bacterium.

- **Cicada wing**: The wing of *Psaltoda claripennis* is covered with pillars about 200 nm high. Ivanova et al. (2012) showed that this surface kills the Gram-negative bacterium *Pseudomonas aeruginosa* within minutes, purely by its physical structure.
- **Dragonfly wing**: The pillars are sharper and more densely packed. Dragonfly wings and their synthetic analogue, **black silicon**, killed both Gram-negative and Gram-positive bacteria, including endospores (Ivanova et al., 2013). Gram-positive bacteria are generally more resistant because of their thicker peptidoglycan wall.

Figure 1 shows the surface of a North American cicada wing with a bacterium resting on the nanopillars.

![Figure 1. (a) A dog-day cicada (*Neotibicen canicularis*) next to a coin for scale. (b) SEM image of the wing surface showing nanopillar arrays with a bacterium on top (scale bar 1 µm). Image: Qu et al. (2023), *Scientific Reports*, open access.](../kaynaklar/gorseller/cicada-sem-qu2023.png){width=55%}

## 5.2 Synthetic copies

Man-made mechanobactericidal surfaces include **black silicon** (produced by reactive ion etching), **TiO₂ nanopillars** (hydrothermal synthesis on titanium) and polymer nanopillar arrays. Qu et al. (2023) produced cicada-wing-inspired surfaces by glancing angle deposition (GLAD).

## 5.3 Killing mechanism

The most widely accepted model has three steps (Linklater et al., 2021):

1. **Sits**: the bacterium adheres to the tips of the nanopillars.
2. **Stretches**: the cell envelope sags into the gaps between pillars and is stretched.
3. **Ruptures**: when the strain exceeds a critical value, the membrane ruptures and the cell lyses.

However, the mechanism **depends on the surface**. On TiO₂ nanopillars, Jenkins et al. (2020) found that pillars deform and penetrate the cell envelope, and that **oxidative stress** contributes to cell death, rather than simple stretching and lysis. The mechanism is therefore determined by both the geometry and the material.

## 5.4 Advantages and limitations

- **Advantage**: Killing is physical rather than biochemical, so there is no single molecular target. It is therefore very difficult for bacteria to develop resistance, which is important in the context of antimicrobial resistance (AMR).
- **Limitations**: Nanopillars can be damaged by **wear** and by **sterilization**; dead cells and proteins can accumulate between the pillars and bury them; and large-area, low-cost production is still difficult.

# 6. Comparison of Strategies

| Strategy | Efficacy | Biocompatibility | Durability | Main limitation |
|---|---|---|---|---|
| Cationic polymers (kill) | High | Medium | Medium | Dead-cell build-up |
| PEG (repel) | Medium | High | Low | Oxidizes, does not kill |
| Zwitterionic (repel) | High | High | Medium–high | Does not kill, cost |
| Nanotopography (repel) | Medium | High | Medium | Very size-sensitive |
| Nanopillars (kill) | High | Good | Low–medium | Wear, scale-up |

*Qualitative comparison based on general trends in the literature.*

No single strategy is ideal. Contact-killing surfaces become masked, antifouling surfaces do not kill, and nanostructured surfaces are mechanically fragile. The current trend is therefore to **combine** approaches in one surface: a surface that first **repels** bacteria and then **kills** those that still attach.

# 7. Conclusion

Polymers and surface nanotopography offer antibacterial strategies that do not rely on releasing ions or drugs. Cationic polymers kill bacteria on contact through electrostatic membrane disruption; PEG and zwitterionic polymers prevent protein and bacterial attachment through a hydration layer; and nanotopography controls adhesion through feature size, with nanopillar surfaces killing bacteria mechanically. Each approach has a clear limitation, so multifunctional "repel and kill" surfaces are the most promising direction.

Finally, most of the results discussed here were obtained in the laboratory. The real test for these surfaces is whether they keep their performance inside a patient, on a catheter or a hip implant, after sterilization and long-term use.

# References

1. Hasan, J., Crawford, R. J., & Ivanova, E. P. (2013). Antibacterial surfaces: the quest for a new generation of biomaterials. *Trends in Biotechnology*.
2. Ivanova, E. P., et al. (2012). Natural bactericidal surfaces: mechanical rupture of *Pseudomonas aeruginosa* cells by cicada wings. *Small*.
3. Ivanova, E. P., et al. (2013). Bactericidal activity of black silicon. *Nature Communications*.
4. Jenkins, J., et al. (2020). Antibacterial effects of nanopillar surfaces are mediated by cell impedance, penetration and induction of oxidative stress. *Nature Communications*.
5. Jiang, S., & Cao, Z. (2010). Ultralow-fouling, functionalizable, and hydrolyzable zwitterionic materials and their derivatives for biological applications. *Advanced Materials*.
6. Linklater, D. P., et al. (2021). Mechano-bactericidal actions of nanostructured surfaces. *Nature Reviews Microbiology*.
7. Ostuni, E., et al. (2001). A survey of structure–property relationships of surfaces that resist the adsorption of protein. *Langmuir*.
8. Qu, C., Rozsa, J. L., Jung, H.-J., Williams, A. R., Markin, E. K., Running, M. P., McNamara, S., & Walsh, K. M. (2023). Bio-inspired antimicrobial surfaces fabricated by glancing angle deposition. *Scientific Reports, 13*, 207.
9. Tiller, J. C., Liao, C.-J., Lewis, K., & Klibanov, A. M. (2001). Designing surfaces that kill bacteria on contact. *Proceedings of the National Academy of Sciences (PNAS)*.
