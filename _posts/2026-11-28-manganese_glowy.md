---
title: "Neat Crystal-Crystal Transitions in Cesium Trichloromanganate and much ado about Inorganic Luminescence"
author: trichloroarylate
image: https://isopropyletherperoxide.github.io/assets/images/2026_manganese/manganese_thumb.webp
layout: post
subtitle: "manganese makes its sudden reappearance"
twittercard: summary_large_image
toc: true
---

Back in September we put up a pretty large (by our standards, please don't laugh) post talking about cesium tetrachlorometalates and in it we made some vague threats with regards to writing more about this topic and that Manganese would make a reappearance this year. We are still alive, mostly sane, and fully capable of acting upon our previously made statements.

This is a Trichloromanganate that exhibits both fluorescent (phosphorescent, really, but we will refer to it as a fluorescence from now on) and solvatochromic properties, as described by Xiao et al[^1]

<img src="/assets/images/2026_manganese/manganese_thumb.webp"><br>

This compound is interesting in a few different ways, namely that it is initially fluorescent without the addition of any sort of organic ligand or rare earth metal, and that it exhibits an interesting form of inorganic solvatochromism which you seldom encounter in chemistry. 

### Who even likes Manganese? 
Manganese is decidedly not the poster child for inorganic fluorescence unless You're In The Know. Outside of inorganic chemistry research, The most obvious use manganese has seen in Fluorescence was in glassmaking where it ended up as a somewhat disappointing uranium glass lookalike and not much else. To find out why this is the case, let's look at it in comparison to a more interesting ion like Eu3+.

Eu3+ is notable because of a strong shielding effect present on some of its orbitals and the strong spin-orbit coupling that is inherent to lanthanides. When the electrons on the strongly shielded f orbitals are excited by something like, let's say, UV light, the most favored way to lose that energy is to give it away as photons, and in case of Eu3+ you get a nice pink-red visible light emission when the electrons go from a metastable state into a ground state. This emission can be seen in standard crystalline materials and solutions, which is why we use Europium for everything fluorescent. Although these transitions are, in fact, spin- and laporte- forbidden, the strong spin-orbit coupling in Lanthanides allows them to happen nonetheless. Putting our lanthanide ion in an unsymmetrical coordination sphere is also of great help, as it relaxes the Laporte rules and drastically increases phosphorescence intensity. 

In contrast, Manganese is a droll transition metal with rather exposed and vulnerable d orbitals, and therefore the predominant mode of getting rid of surplus energy is non-radiative, where the energy goes into lattice vibrations & other boring non-fluorescent things. For more information on handling of surplus energy, consult (Bataille, 1949)[^2]. 

However! There are ways of getting around this, so let's make a fluorescent manganese complex of our own and then look at some of the Theoretical Underpinnings of Similar Materials.

### Experimental Section 
The complex was synthesized by dissolving 1.65 grams of Cesium Carbonate (as a standin for CsCl) and 1.98 grams of manganese chloride tetrahydrate in concentrated hydrochloric acid (~50 ml), evaporating down half of the solution and then letting it cool down. For such a simple reaction there are a few caveats, like the fact that if you don't use enough solvent your product will precipitate out as a fine powder that is a pain to redissolve. We suggest preparing dilute-ish solutions of the precursor in HCl, preheating them and mixing them under strong magnetic stirring.

The resulting product has the formula of CsMnCl3 * 2H2O & it is a pale-orangish pink intensely hygroscopic solid that fluoresces slightly orangeish-pink under 365 nm excitation.

<img src="/assets/images/2026_manganese/mn_pink_orange.webp"><br>

### Solvatochromism
Now that our fluorescent solid is ready, let's look at its allegedly reversible solvatochromic properties.

The solid is added to a vial and is then drowned in a few mls of dimethylformamide (DMF). With some time the emission color changes from the orange-pink to a ghastly green, and then the solid slowly discolors. 

<img src="/assets/images/2026_manganese/manganese_green.webp"><br>

Taking a picture of this complex was a somewhat frustrating task, as glass tends to block and reflect a bunch of the UV right back into the lens, making our picture overexposed to all hell. This is a task befit a quartz cuvette. Which we sorely lack. Donations for quartz glassware & other similar things are very welcome at our <a href="https://ko-fi.com/aryl">ko-fi</a>. 

There are some caveats though. Getting the bulk solid to fluoresce the green colour ended up being a non-trivial task and the paper was vague enough about it that we have no idea what we even did wrong. An educated guess is that maybe DMF is too aggressive of a solvent compared to the dimethylacetamide (DMAc) employed in the paper. (they mentioned that it works for both!). Another hypothesis we have is that crystal quality also plays a major role in this, as during some of the attempts only a small fraction of the solid had a bright green fluorescence while the bulk of it displayed no optical properties of note. Reversion to the orange fluorescence was seen in one of the runs but also could not be consistently replicated. 

An attempt at replicating the "indicator paper" prepared in the article was also made but the language was vague enough and all we got in the end is the same crystal structure ruin that we got in our previous attempts. 

### How does this work? 
According to Xiao et al[^1], the addition of the DMF to our complex forms a short lived hydrogen-bonded adduct, which strips a few water ligands forming an unstable tetrahedral complex with the lifespan of a minute or so. All of this happens without the solid going into solution proper, so this is actually a solid-solid transition happening right there before our eyes! This unstable adduct, over the course of a few minutes then reattaches water from its surroundings, now in a different position that is non-conducive to ligand removal. The final form of our compound is another octahedron, which is supposed to have an orange Luminescence quite similar to our initial complex. (though in some of our attempts it just discolors, probably the crystal structure being ruined by DMF). In the case of Mn2+ based luminescent materials, an orange glow is inherent to octahedral structures, while the ghastly green is inherent to tetrahedrons, which was confirmed by the authors via structural analysis.

<img src="/assets/images/2026_manganese/various_mn.png"><br>

"Dimensionality" in this case refers to chains possibly formed by our compounds. So a 0D complex exists as isolated octahedra, a 1D complex is a long strand of edge-connected polyhedra and 2D or 3D complexes would be big grids/nets spanning the crystal lattice. 

A topic that's worth discussing is the origin of the fluorescence in this compound, as usually manganese halides (pure MnCl2, for example) are not fluorescent. In a previous post[^3] we have already prepared a similar complex (Cs2[MnCl4(H2O)2]) that only exhibited marginal luminescent properties. Why? 

Our previously prepared Cs2MnCl4 (dihydrate) is only weakly luminescent because of two reasons, a) the spin- & laporte-forbidden nature of the emissive transitions in the octahedral Manganese structure, and b) the Mn-Mn quenching that happens in a tightly packed lattice. Now, to obtain luminescent complexes we usually mix in a fluorophore ligand and the metal just serves as some sort of Enhancer for it, but this is clearly not what is happening here with chloride. In the case of manganese (II), another option to improve luminescent properties without the addition of fluorescent ligands is to increase the distance between our Mn ions to minimize Mn-Mn losses. Usually this is done by drastically dropping the concentration down to the levels where manganese is considered only a dopant within some sort of larger inorganic matrix. A very interesting paper by Li et al[^4] does this by adding a ligand that increases Mn-Mn distance, in their case pyridine, which, predictably, leads to less non-radiative transitions from metal to its brethren and hence stronger fluorescence. But that only applies to the tetrahedral structure, and in the other compound described in[^4], the Mn-Mn distance is actually closer to what we have in our complex, while the Luminescence is stronger than in the Cs2MnCl4 dihydrate. What gives?

<img src="/assets/images/2026_manganese/manganese_symmetries.png"><br>

The reason behind this lies partially in the lower symmetry possessed by our complex and also possibly the 1D chain-like structure formed by the trichloromanganate. The two aquo ligands present in a cis- configuration drastically lower the symmetry of the ion and hence allow a Laporte-forbidden transition to proceed, giving us our orange emission. But this is only part of the effect and even in the Li paper they struggle to describe what in particular causes this effect in chain structures (perhaps, according to a hypothesis raised therein, ferromagnetic coupling between Mn atoms in the 1D chain structure?).

### Tanabe-Sugano Diagrams 
We already covered the basic relations of electron configuration and colour in the halometallate issue[^3], so today we will dig a bit deeper and learn a bit about a very useful spectroscopy tool, namely the Tanabe-Sugano diagram. 

<img src="/assets/images/2026_manganese/tanabe_suganos.png"><br>
Source: <a href="https://en.wikipedia.org/wiki/Tanabe%E2%80%93Sugano_diagram">Tanabe-Sugano diagram, Wikipedia</a>, diagrams by user TungstenEinsteinium, CC-BY-SA 4.0 

A Tanabe-Sugano diagram resembles a pile of broken spaghetti and tells us about various electronic transitions which can happen in a metal ion, relating them to the UV-Vis spectra of the compound. 

The X axis in such a diagram is the ligand field splitting parameter (LFSP, also known as 10Dq or Δoct if in an octahedral field), which is decided by ligand strength, divided by the Racah Parameter **B**; the leftmost parts, demarked by the letters on the diagram correspond to the energy in a free ion with no ligands attached. The y axis stands for energy relative to the ground state, also divided by the B parameter. The Racah parameters are a set of constants used to explain electron repulsion in a many-electron atom. Telling a mathematician friend of ours about this **usually** empirically derived constant elicited a very strong disgust response. Every line on the diagram corresponds to a state described by an electron term, and a point on this line is considered to be the energy of transition from the ground state to the term at hand, with the LFSP taken into account.

Some ions, like for example, Manganese (II), can undergo a high spin to low spin transition under the influence of a strong enough ligand, and this is signified by a big vertical line drawn on the diagram. Such a transition is marked by the change of the ground state and a sudden break in our lines. 

<img src="/assets/images/2026_manganese/d5.png"><br>
Source: <a href="https://en.wikipedia.org/wiki/Tanabe%E2%80%93Sugano_diagram">Tanabe-Sugano diagram, Wikipedia</a>, diagrams by user TungstenEinsteinium, CC-BY-SA 4.0 

This doesn't happen in our complex (if we managed to do a spin crossover at room temperature we'd have done something actually impressive for once!), but is still worth mentioning.

Now, the smarter of the fruitcakes among our audience will know that the basic principle of UV-Vis spectroscopy lies in passing light of various wavelengths (read energies) through our sample and seeing what is absorbed and how strongly. Given an absorption spectrum & the electron configuration of our atom at hand, we can now look at the relations between the peaks and map them to the diagram (this is decided by finding out the ratio between absorption peak wavelengths and picking a line on the diagram where the ratio between two transitions remains the constant with the spectroscopic data). Our actions now allow us to find the aforementioned Racah Parameter B, from which we can now calculate the ligand field splitting energy. This is a very rough tool unsuited for precise quantitative analysis, but its applications allow a rough estimate of ligand strength and the diagram also serves as a handy reference of what electron transitions are allowed in our complex. The real world is quite a bit more complicated and in it we have to deal with charge-transfer bands, the Jahn-Teller effect and also complex trauma. 

For those who want to learn how to use them to actually estimate Δoct and B, consult the very well written <a href="https://chem.libretexts.org/Bookshelves/Inorganic_Chemistry/Supplemental_Modules_and_Websites_(Inorganic_Chemistry)/Crystal_Field_Theory/Tanabe-Sugano_Diagrams">libretexts page</a>.

The paper that this article is based on is kind enough to actually reason about the optical changes in Tanabe-Sugano terms[^5]. But not kind enough to explain some of the particularities or to give a correct explanation. Our thoughtful critique of the section can be read below.

<img src="/assets/images/2026_manganese/im_angry.png"><br>

Something worth mentioning is that most references will provide you with diagrams only for octahedral ions. So what about our tetrahedral complex? You can actually get the Tanabe-Sugano diagram for a tetrahedral ion by simply subtracting the amount of d subshell electrons from d10! Manganese is pretty unique in this case, as d10-d5 is equal to d5, so the diagram remains basically the same with the exception of changed Racah Parameters. Pretty cool huh?

By using a trick we found in an article by Morad et al[^6], we can take a look at how these transitions actually look like on one single Tanabe-Sugano diagram (though the changed value of B is not taken into account, so this is no longer very useful as a quantitative tool). 

<img src="/assets/images/2026_manganese/mn_field_strength.png"><br>
Original Diagram: by Wikipedia user TungstenEinsteinium, CC-BY-SA 4.0, edits made by us 


Because we're dealing with emission and not absorption this time, we are actually going down from an excited state to a ground state. The transition we care about is the spin-forbidden 4T1(G) -> 6A1 (the flat baseline) transition, marked in the color red on the diagram. The 4T1(G) line droops down as we go from low field strength to high field strength, shrinking the gap between the excited state and the ground state, decreasing the energy of the transition and increasing the wavelength (redshifting from green to orange).

### Conclusions
With the exception of the inconsistencies in this paper, this topic was quite fun to pursue! We might write more about this in the future. As always, donations are welcome at <a href="https://ko-fi.com/aryl">our ko-fi</a>. aryl.org is Viewer Supported Public Access edutainment and its continuation would not be possible without our Dear Benefactors. To Serve You is Our Greatest Pleasure.

### Footnotes 
[^1]: Xiao, H.; Dang, P.; Yun, X.; Li, G.; Wei, Y.; Wei, Y.; Xiao, X.; Zhao, Y.; Molokeev, M. S.; Cheng, Z.; Lin, J. Solvatochromic Photoluminescent Effects in All‐Inorganic Manganese(II)‐Based Perovskites by Highly Selective Solvent‐Induced Crystal‐to‐Crystal Phase Transformations. Angew Chem Int Ed 2020, 60 (7), 3699–3707. https://doi.org/10.1002/anie.202012383
[^2]: <a href="https://cominsitu.wordpress.com/wp-content/uploads/2021/02/the-accursed-share-volume-1-consumption-by-georges-bataille-robert-hurley-z-lib.org_.pdf">https://cominsitu.wordpress.com/wp-content/uploads/2021/02/the-accursed-share-volume-1-consumption-by-georges-bataille-robert-hurley-z-lib.org_.pdf</a>
[^3]: <a href="https://aryl.org/2026/09/29/halometallate_abyss.html">Cesium Chlorometallates Near the Perovskite Abyss, aryl.org, 2026</a>
[^4]: Li, C.; Bai, X.; Guo, Y.; Zou, B. Tunable Emission Properties of Manganese Chloride Small Single Crystals by Pyridine Incorporation. ACS Omega 2019, 4 (5), 8039–8045. https://doi.org/10.1021/acsomega.8b03661 
[^5]: double entendre, ha
[^6]: Morad, V.; Cherniukh, I.; Pöttschacher, L.; Shynkarenko, Y.; Yakunin, S.; Kovalenko, M. V. Manganese(II) in Tetrahedral Halide Environment: Factors Governing Bright Green Luminescence. Chemistry of Materials 2019, 31 (24), 10161–10169. https://doi.org/10.1021/acs.chemmater.9b03782

