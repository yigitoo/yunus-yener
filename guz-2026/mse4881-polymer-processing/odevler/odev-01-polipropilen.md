# Homework: Polypropylene (PP)

MSE4881 Polymer Processing · [Name Surname] · [Student No] · Yıldız Technical University

> Draft v2: v1 metni humanizer ile düzenlendi. Şekiller (Fig. 1, Fig. 2) ve tablo düzeni PDF'teki gibi kalacak, bu dosya sadece metni içeriyor.

## 1) Chemical structure of the polymer

Polypropylene is made by addition (chain-growth) polymerization of propylene (CH2=CH-CH3). The C=C double bond opens during polymerization, and the monomers join into a long, saturated carbon backbone. Every second carbon in the chain carries a methyl (-CH3) side group, so the repeat unit is [-CH2-CH(CH3)-]n. Industry uses Ziegler-Natta or metallocene catalysts, and most PP is polymerized in gas-phase or bulk (liquid propylene) reactors.

*Fig. 1. Repeat unit of PP*

The methyl group can sit on either side of the chain, which gives PP its tacticity (Fig. 2). In isotactic PP every methyl group is on the same side. In syndiotactic PP they alternate, and in atactic PP they are placed at random. Isotactic and syndiotactic chains are regular enough to pack into crystals; atactic PP cannot crystallize and stays amorphous and soft. Nearly all commercial PP is isotactic, which is why PP is a semi-crystalline thermoplastic.

*Fig. 2. Tacticity of PP (position of the methyl groups along the chain)*

## 2) Properties of the polymer

PP is a synthetic, organic, linear, semi-crystalline thermoplastic. With PE, PVC and PS it is one of the general-purpose (commodity) polymers. The basic form is a homopolymer, but PP is also copolymerized with ethylene: random copolymers are clearer, and impact (block) copolymers are tougher.

| Property group | Typical value / behaviour (isotactic homopolymer)* |
|---|---|
| Physical | Density ≈ 0.90-0.91 g/cm³, the lowest of the commodity plastics · crystallinity ≈ 40-60 % · water absorption < 0.01 % |
| Mechanical | Tensile strength ≈ 30-40 MPa · elastic modulus ≈ 1.1-1.6 GPa · elongation at break > 100 % · good fatigue resistance (used for living hinges) · low notched impact strength, worst below 0 °C |
| Thermal | Tm ≈ 160-165 °C · Tg ≈ -10 to 0 °C · heat deflection temperature ≈ 100 °C (0.45 MPa) · continuous use up to ≈ 100 °C · burns unless flame retardants are added |
| Optical | Translucent to opaque, because the crystals scatter light. Clarifying (nucleating) agents and random copolymers make it clearer. |
| Chemical | Resists water, acids, bases and many solvents very well · degrades under UV light and oxidation unless stabilized |
| Electrical | Very good electrical insulator |

*Typical literature ranges. Exact values depend on the grade and should be taken from the producer's datasheet.

## 3) Processing techniques and additives

PP has a low melt viscosity and stays thermally stable in the melt, so it is easy to process. Processing temperatures are about 200-260 °C. The main techniques are:

- Injection moulding: the most widely used method, for housings, caps, crates, furniture and automotive parts.
- Extrusion: pipes, sheets, and cast or biaxially oriented (BOPP) packaging films.
- Blow moulding: bottles and hollow containers.
- Fiber spinning: fibers and yarns for carpets, ropes and non-woven fabrics.
- Thermoforming: cups and trays formed from extruded sheet.

Additives fall into three groups: those that help processing, those that change properties, and those that extend the service life of the product.

- Processing aids: lubricants, and anti-block agents for films.
- Property modifiers: nucleating/clarifying agents (faster crystallization, higher stiffness, better clarity); fillers such as talc and CaCO3 (higher stiffness, lower cost); glass fibers with a compatibilizer (higher strength); elastomeric impact modifiers (toughness); pigments.
- Property extenders: antioxidants against thermal oxidation during processing and use, UV/light stabilizers, flame retardants.

## 4) Application areas

| Sector | Examples |
|---|---|
| Packaging | Food containers, bottle caps, BOPP films, yoghurt cups |
| Automotive | Bumpers, interior trims, battery cases, dashboards |
| Construction | Hot and cold water pipes (PP-R), fittings |
| Textile | Carpets, ropes, non-woven fabrics (masks, hygiene products) |
| Household / furniture | Garden chairs and tables, sun loungers, storage boxes |
| Medical | Syringes, sterilizable containers |
| Composites | Matrix for glass-fiber reinforced thermoplastic parts |

## 5) Material design proposal: outdoor stackable garden chair

**Required properties.** The chair has to carry a person, about 100-150 kg once dynamic loads are included, without permanent deformation. That sets the minimum stiffness and strength. It stays outdoors all year, so it must also tolerate UV light, rain, and temperatures from about -10 °C in winter to 50-60 °C in direct summer sun. On top of that it should be light, easy to clean, stackable, cheap and recyclable.

**Advantages and disadvantages of PP.** For this product PP has low density (a light chair), low cost, almost no water absorption, good resistance to cleaning agents, good fatigue resistance, and it is easy to recycle. Its weak points are poor UV resistance, brittleness at low temperature, limited stiffness for a thin-walled load-bearing part, and flammability. Choosing the right grade and adding the additives below reduces most of these problems.

**Shaping method.** The chair is injection moulded in one piece. PP flows easily and crystallizes quickly, so cycle times are short and large series are cheap to produce. The design should keep a uniform wall thickness (≈ 3-4 mm) and use ribs under the seat. Ribs add stiffness, and uniform walls limit the sink marks and warpage that crystallization shrinkage would otherwise cause.

| Additive | Reason |
|---|---|
| PP impact copolymer as base resin (or an elastomeric impact modifier) | The rubber phase keeps impact strength up below 0 °C |
| UV stabilizer (HALS + UV absorber) | Prevents chain scission, chalking and colour fading in sunlight |
| Antioxidant | Protects the melt during processing and the chair in hot summer use |
| Talc filler (≈ 10-20 %) | Raises stiffness and dimensional stability, lowers cost |
| Nucleating agent | Faster, more uniform crystallization: shorter cycle time and less warpage |
| Pigment (colour masterbatch) | Colour. Carbon black or TiO2 also add some UV protection. |

**Conclusion.** An impact-modified, talc-filled, UV-stabilized PP grade covers the requirements above: it is light, it survives outdoor use, and it is cheap and recyclable. Injection moulding produces the whole chair in a single step at low cost per part.

## References

1. Callister, W. D., Rethwisch, D. G. *Materials Science and Engineering: An Introduction.* Wiley.
2. Osswald, T. A. *Polymer Processing Fundamentals.* Hanser.
3. Maier, C., Calafut, T. *Polypropylene: The Definitive User's Guide and Databook.* Plastics Design Library, 1998.
4. MSE4881 Polymer Processing lecture notes, Yıldız Technical University, 2026.
5. [Producer datasheet of the PP grade used for the values in Section 2]
