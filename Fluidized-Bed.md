# Fluidized Bed

## About
Sizes a fluidized bed: the velocity at which it lifts, the velocity at which it blows out, where the gas you have sits between them, and the pressure drop that follows.

![Inputs](images/screens/fluidbed-inputs.jpg) ![Results](images/screens/fluidbed-results.jpg)

## What This Models

A gas passed upward through a bed of particles. Below a certain velocity the bed sits on the distributor and the gas merely percolates through it. At that velocity the drag on the particles equals their weight, the bed lifts, and it begins to behave like a liquid — this is the minimum fluidization velocity. Well above it, individual particles are carried out of the vessel altogether. Those two velocities bound every fluidized bed, and this case computes both and says where your gas rate falls.

## Inputs
The form opens with a **Set-up** picture of the bed: the gas coming in under the distributor, the bed with its height and first solid, the distributor with its orifice count and size, and the freeboard above. It fills in as you type. Below it the form is grouped **Solid**, **Fluidizing gas**, **Vessel**, then three folded cards, **Bed density**, **Distributor** and **Freeboard**, and finally the optional reaction. Every number with a unit has its own unit menu inside its field. It opens on a bed that fluidizes: 200 µm calcite in a 1 m round bed, fluidized by 450 m³/h of carbon dioxide, the recycled product gas of an electrified calciner.

**Solid** starts with a **Batch** / **Continuous feed** switch. A batch is a fixed amount of solid sitting in the bed, converting over time. A continuous feed reacts against its own feed rate, and the residence time this implies shows up in the results rather than being entered. It also decides what each solid asks for below.

Under the switch, each solid species is one summary row, such as "Calcium carbonate, 200 µm · sphericity 0.86 · 100 % of the bed". Tap a row to edit it in a sheet, then **Done**; **+ Add solid** adds another species and opens its sheet, up to 6. With more than one, each row has an **✕** to remove it, and the sheet also has **Remove this solid**. Each species has its own particle physics. A blend of different particles genuinely segregates: each keeps its own fluidization velocity rather than sharing one, and the bed can be fluidized in one species while another still sits on the distributor. True density is looked up for each; the shape and porosity given turn that into the one the gas actually has to lift — a particle with 40 % internal porosity fluidizes as though it were 40 % lighter. Each solid's sheet has:

- **Solid**, a chemical name or formula (calcium carbonate by default).
- **Mean particle size**, 200 µm by default, with its own unit choice of µm, mm or cm.
- **Sphericity**, 0.86 by default: 1 is a perfect sphere, sand is about 0.86. The terminal-velocity correlation is fitted between 0.5 and 1 and says so when read outside that.
- **Particle void fraction**, 0 by default: porosity inside each particle, 0 for a solid grain.
- **Voidage at minimum fluidization**, 0.48 by default, typically 0.4 to 0.5, and it must be above that species' own bed voidage, because a settled bed is denser than the same bed at the point of lifting.
- **Mass fraction below 45 µm**, 0 by default. This is what separates a Geldart A powder from a B, since the fines let a bed expand smoothly before it bubbles. It is also the share of that species counted as fines, at 45 µm, in its own elutriation estimate (see [Elutriation And Entrainment](#elutriation-and-entrainment)).
- **Share of the bed, by mass** (batch), or **Feed rate** (continuous feed, 500 kg/h by default). Enter each share; the last one is worked out so they always add to 100.

**Fluidizing gas** works the same way: one summary row per gas, such as "Carbon dioxide, 450 m³/h · 20 °C", edited in a sheet, and **+ Add fluidizing gas** for another, up to 6. With more than one gas, each row has an **✕** to remove it. Each gas is fed its own flow on its own basis, the way a real feed is actually specified: so many Nm³/h of nitrogen, so many kg/h of steam, rather than a composition entered as percentages plus one shared total that could disagree with each other. A single row is a pure gas. Each gas's sheet has the gas name, **Fed as** (Volumetric flow at inlet T and P, Mass flow, Molar flow or Normal Volumetric Flow), the value, and the gas's own **Inlet temperature** and **Inlet pressure** (20 °C and 1.01325 bara). A volumetric flow is read at the gas's inlet temperature and pressure and converted to the vessel's; the other bases need no inlet state. When any gas enters at a different temperature or pressure from the vessel, the results add **Gas heating to vessel temperature**: the heat to bring each gas from its inlet state to the vessel's (molar flow × molar enthalpy change, each gas as its own pure gas), per gas and in total. A negative value means the gas is cooled. Only rates are offered, since a batch volume of gas has no superficial velocity. Air and the refrigerant blends cannot be a row, even alone, so enter nitrogen and oxygen separately.

**Vessel temperature** and **Vessel pressure** (20 °C and 1.01325 bara) open the **Vessel** card, side by side. They are the conditions inside the vessel, where the bed runs: the gas properties, the velocities and the pressure drop are all taken there, as the ⓘ on Vessel temperature says; see the next section. A saved set from before the inlet fields existed reads each gas at the vessel's temperature and pressure, exactly as before.

**Vessel** is a **Round** / **Rectangular** switch. Round asks for a **Bed diameter**; rectangular asks for a **Bed width** and **Bed length**. **Bed height** (1 m) goes with the voidage or bulk density below, and together they give the solids inventory, which is what the pressure drop actually measures.

The three folded cards show what they are set to, such as "Set to: bed voidage 0.45" (a freeboard the same as the bed shows nothing), and open with a tap:

- **Bed density** is a **Voidage** / **Bulk density** switch, with a **Bed voidage** (0.45) or a **Bulk density** (1450 kg/m³). These are two ways of saying one thing, each implying the other through the particle density, so it takes either and reports the other rather than letting them contradict.
- **Distributor** takes the plate you actually have. **Distributor orifice diameter**, 2 mm by default, with its own unit choice of mm, µm or cm, and **Number of orifices**, 750 by default. These are what a driller specifies, not a target velocity. Together they set the plate's velocity and pressure drop, and through Darton's correlation the bubble size above it: coarser holes make bigger bubbles. **Required distributor drop, as a fraction of the bed's**, 0.3 by default (0.1 for a deep bed), is the design target, independent of the plate above. Too small a share and the plate does not distribute: the gas finds the easiest path through the bed and the rest sits idle. Each field's ⓘ says the same.
- **Freeboard** is a **Same as the bed** / **Wider top** switch. Wider top asks for a **Freeboard diameter** (or width and length) of 1.5 m by default. A freeboard wider than the bed drops the gas velocity so entrained particles disengage and fall back rather than leaving.

The **Reaction** card comes straight after the solid and the gas, since the reaction is written with what is fed. It is a switch, **No reaction** or **Reaction in the bed**, with the balanced equation, a line saying how much of which reactant reacts, and **Edit reactants and products** under it; see [Reaction, The Freeboard And What Leaves](#reaction-the-freeboard-and-what-leaves). It opens on **Reaction in the bed**, with a calcination. If you change the solid or the gas so that the reaction names a reactant that is no longer fed, an amber line says so: edit the reaction to match, or choose **No reaction**.

Press **Calculate**, pinned at the bottom of the screen. Editing any input, or changing a unit, clears the answer, and you are back at the inputs.

## The Gas State Is Where Beds Go Wrong

Both velocities depend on the gas density and viscosity, and both change sharply with temperature. Air at 850 °C is about a quarter the density and two and a half times the viscosity of air at ambient. A calciner therefore fluidizes at a lower superficial velocity than the same solid in cold air — so properties taken at ambient by mistake move the answer in the wrong direction, not merely by a little. The temperature and pressure entered here are the ones used.

The same applies to the flow. A normal cubic metre at 850 °C occupies nearly four times its volume, so a normal flow read as an actual one understates the velocity fourfold and can make an entraining bed look barely fluidized. Choosing the right basis is what prevents that, and 'normal' means whatever reference you set on the [Units](Units-Tab) tab.

## Two Answers For The Minimum Fluidization Velocity

Both routes turn on the same dimensionless group, the Archimedes number — the ratio of gravity's pull on the particle (net of buoyancy) to viscous drag:

```
Ar = g·ρ_g·(ρ_p − ρ_g)·d_p³ / μ_g²

Ergun (Kunii & Levenspiel):
    Re_mf = (−b + √(b² + 4a·Ar)) / (2a)
    a = 1.75 / (φ·ε_mf³),   b = 150(1 − ε_mf) / (ε_mf³·φ²)
Wen & Yu:
    Re_mf = √(33.7² + 0.0408·Ar) − 33.7
both give   u_mf = Re_mf·μ_g / (ρ_g·d_p)
```

ρ_p and ρ_g are the particle and gas densities, d_p the particle size, μ_g the gas viscosity, φ the sphericity, ε_mf the voidage at minimum fluidization. The Ergun form is exact given φ and ε_mf — but those are rarely measured, and guessing them is worse than a correlation fitted without them. Wen & Yu folds both into its two fitted constants (33.7 and 0.0408) instead. For 200 µm sand in ambient air the two give 0.046 and 0.035 m/s, a 35 % spread. Both are shown rather than averaged, because that spread is a real statement about how well the velocity is known for your powder. Where φ and ε_mf are estimates, Wen & Yu is the safer of the two.

## The Terminal Velocity

Where a lifted particle stops accelerating and is simply carried along — Haider & Levenspiel (1989), through the same Ar-like grouping in a dimensionless size d*:

```
d* = d_p·[ρ_g·g·(ρ_p − ρ_g) / μ_g²]^(1/3)
u_t* = [18/d*² + (2.335 − 1.744φ)/√d*]⁻¹
u_t = u_t*·[μ_g·g·(ρ_p − ρ_g) / ρ_g²]^(1/3)
```

Fitted for sphericity between 0.5 and 1 — flagged when a particle's φ falls outside it, per species.

## Pressure Drop, And Why It Stops Changing

Below minimum fluidization the bed rests on the distributor and the drop is Ergun's own packed-bed form, rising with the gas rate:

```
ΔP/H = 150·μ_g·u·(1 − ε)² / (φ²·d_p²·ε³)     viscous term
     + 1.75·ρ_g·u²·(1 − ε) / (φ·d_p·ε³)       inertial term
```

At and above u_mf the gas carries the bed, and the drop is simply its weight per unit area:

```
ΔP = (ρ_p − ρ_g)·(1 − ε)·g·H          fluidized, independent of u
```

H is the bed height, ε its voidage, u the superficial velocity — the two forms meet exactly at u_mf, which is what defines u_mf in the first place. Above it, ΔP does not rise any further however fast the gas goes: expanding the bed raises its height exactly as much as it raises its voidage, so the solids inventory (1 − ε)·H is unchanged and so is the drop. This is why a measured pressure drop is such a useful diagnostic: one that falls as the gas rate rises means the bed is channelling or has lost inventory.

## Each Species Gets Its Own Velocity

With more than one solid, every one of the figures above — u_mf, both routes, u_t, regime, Geldart group, minimum bubbling velocity, elutriation, and the effect of a reaction — is reported once per species, in its own group, rather than averaged into one number. A settled-looking blend can still be a fine species already entraining over a coarse one that has not even lifted yet, and a single shared velocity would hide exactly that. When the species disagree on regime at the same gas rate, the result says so by name — that is the bed segregating, not a rounding difference. The terminal velocity is for each species' own mean particle size, so it bounds when that species is carried out, not when its dust is: elutriation is governed by the small end of its size distribution, and the fines-size figure reported alongside the mean-size one is the one that governs.

## What Stays One Number For The Whole Bed

Pressure drop, the solids inventory, bulk density and the distributor are properties of the one physical vessel, not of any single species, so they stay aggregate: a mass-weighted blend of each species' own envelope density (volume is additive, not mass, so this is a harmonic mean, not a simple average) and a similarly blended particle size stand in for 'the bed' in these calculations, the same way a Sauter mean diameter would. The Bed group reports this blended density; the Result group, the one pressure drop that follows from it. The Operating window is the range that fluidizes every species without entraining any of them — the highest u_mf and the lowest u_t across the blend, not a weighted average of either — and is flagged empty when no single gas rate can do that at once.

Minimum bubbling velocity is Abrahamsen & Geldart's ratio to u_mf, and is the Geldart A/B classification — a ratio above 1 expands before it bubbles (Group A), at or below 1 it bubbles as soon as it fluidizes (Group B):

```
u_mb / u_mf = 2300·ρ_g^0.126·μ_g^0.523·exp(0.716F)
              / (d_p^0.8·g^0.934·(ρ_p − ρ_g)^0.934)
```

F is the mass fraction of fines below 45 µm. Above u_mb, Darton's correlation gives the bubble diameter at height h above the distributor, and it grows again in a crowd:

```
d_b = 0.54·(u₀ − u_mf)^0.4·(h + 4√A₀)^0.8 / g^0.2
u_br = (u₀ − u_mf) + 0.711·√(g·d_b)
```

A₀ is the distributor area per orifice — a coarser plate makes bigger bubbles everywhere above it, which is why the Bubbling and Distributor groups cannot be sized apart from each other. The Bubbling group reports d_b at the bed surface, u_br, and how far the bed expands — flagging it when d_b grows enough to span the vessel and the bed slugs instead — using that same blended particle population, since a bubble rising through a mixed bed is a bed-scale phenomenon, not a per-species one. The Distributor group takes the orifice diameter and count you specify — what a real plate is actually made from — and reports the velocity and pressure drop that follow, alongside the drop a plate should take to distribute gas evenly (a fraction of the bed's own drop). When the plate you specified falls short of that, it's flagged: the gas will find the easiest path through the bed rather than spread across it.

## Elutriation And Entrainment

Elutriation is the solid carried out of the top of the freeboard by the gas. The case uses the correlation of Geldart, Cullinan, Georghiades, Gilvary and Pope (1979), as given in Kunii & Levenspiel:

```
K*_inf / (ρ_g·u₀) = 23.7·exp(−5.4·u_t / u₀)
E = K*_inf·A_top·x_i
```

The constants 23.7 and 5.4 are used as written. K*_inf is the entrainment flux far above the bed, in kg/(m²·s). E is the rate carried out, in kg/s, and the results show it in kg/h (E × 3600). The symbols are:

- ρ_g, the density of the gas leaving the bed, in kg/m³.
- u₀, the superficial velocity of that gas in the freeboard, in m/s. It is the outlet flow divided by A_top.
- u_t, the terminal velocity of the particle size being considered, in m/s, from the [Haider & Levenspiel form above](#the-terminal-velocity).
- A_top, the freeboard cross-section, in m². It is the bed's own area unless a wider top is given.
- x_i, the mass fraction of the solid that has this size, dimensionless, between 0 and 1.

If u_t is at or above u₀, the rate is set to exactly zero. A particle the gas cannot lift is not entrained, so the exponential is not left to give a small number.

The steps for each solid species are:

1. Take the gas density and viscosity of the outlet gas. With a reaction in flow mode this is the gas after reaction. With no reaction, and in batch mode, it is the fluidizing gas as fed.
2. Take u₀ as the outlet gas flow divided by the freeboard cross-section. This is the velocity shown under **Freeboard**.
3. Mean size. Take u_t for the species' mean particle size on that gas, and use x_i = 1. This gives **Elutriation, mean size**.
4. Fines size. The fines size is fixed at 45 µm for every species. Take u_t for 45 µm, with the same envelope density and sphericity as the species, and use x_i = the species' **Mass fraction below 45 µm**. This gives **Elutriation, fines size**. If that fraction is 0, the fines figure is 0 and no u_t is used for it.
5. In flow mode only, add the fines-size figures of all species. This sum is the **Estimated elutriation (guidance only)** in the Result group. The mean-size figures are not added.

The share of the bed, the feed rate and the bed height do not enter E. The rate depends only on the gas state, the freeboard velocity and area, the particle size and the fines fraction.

How it enters the solids balance. It does not. The Solids balance is solids fed = total solid leaving the bed + gas lost to reaction, and the total leaving comes from the reaction balance alone. The elutriation sum is only compared with that total. If the sum is larger than the total leaving, a warning says the estimate is unreliable at this gas rate. Nothing is subtracted or split.

When it is shown. The mean-size and fines-size figures are shown in every species group, in batch and flow mode. The fines figure turns amber if it is larger than the mean-size figure. The Result-group estimate is shown in flow mode only.

Guidance only, and a lower bound. The correlation holds only above the transport disengaging height (TDH), where entrainment has fallen to its limiting rate. The app does not compute a TDH. The TDH is read from a Zenz & Weil chart, and no chart is built in to check a formula against. Every rate shown is therefore the floor of what leaves, and nearer the distributor the true rate is higher. Other limits:

- Each species is treated at two sizes only, its mean size and 45 µm. A real size distribution is not integrated.
- The mean-size figure takes the whole species as that one size (x_i = 1). It is a different estimate from the fines figure, not a part of it.
- The terminal velocity behind it carries the sphericity range of 0.5 to 1 given under [The Terminal Velocity](#the-terminal-velocity).
- The rate needs a gas density, a velocity, a terminal velocity and an area that are all above zero, and a mass fraction between 0 and 1. Otherwise the calculation stops with a message.

## Reaction, The Freeboard And What Leaves

Choose **Reaction in the bed** on the **Reaction** card and open the editor with **Edit reactants and products**; the balanced equation shows on the card. Its reactants are chosen from the solids and gases already fed above, and **+ Add row** adds products and inerts, each with a name, a phase (Solid, Liquid or Gas) and a role. A reactant no longer fed above takes an **Excess %** instead. **Which reactant's feed rate is known** picks the reference, and **Conversion (%)** sets how far it goes. **Use reaction** applies it, and **Cancel** leaves the previous one in force. An error, such as a row with no name or a conversion that is not a number, appears in the dialog.

A calciner is the case this exists for, and it is the shipped default: CaCO₃ → CaO + CO₂ at 90 % conversion, fluidized by CO₂ itself rather than an inert diluent — the recycled product gas a real electrified calciner runs on. Turning the reaction on opens an editor where you name any number of reactant, product and inert species across any phase, seeded from every solid and gas row already entered. One reactant is picked as the reference. The species must balance into exactly one equation: a set that admits more than one independent reaction is refused with a message asking you to remove a compound. Unlike the [Reaction](Reaction) mode, the editor here has no split ratio to choose between them.

Works in either mode, against a different anchor each way. A continuous flow reacts against its actual fed rate, and CaCO₃ → CaO + CO₂ puts a mole of gas into the freeboard for every mole converted, so the gas leaving is more than the gas that came in — a bed that fluidizes properly at the distributor can be entraining at the top. Each species' own group shows its u_mf and u_t recomputed on that outlet gas, flagged whenever the regime changes. A batch reacts against the solid amount currently charged into the bed, at the conversion given — its Reaction group reports totals (kg, not kg/h): the bed as charged, the bed after reaction (product formed plus whatever reactant did not convert), and the gas produced, assumed to have left via the fluidizing stream by the end of the batch. The fluidizing gas's own u_mf/u_t/elutriation figures stay at their pre-reaction values in batch mode, since there is no feed rate for the reaction's gas to blend into. In both modes, any fed species left out of the reaction's own rows — a carrier gas, an inert solid — passes straight through unreacted; a species that is both fed and one of the reaction's own rows (the default's own recycled CO₂, for instance) has its fed amount folded into the reaction's own balance rather than counted twice.

The freeboard's cross-section is the bed's own unless an expanded top is given, in which case the extra area drops the velocity so entrained solids can disengage and fall back rather than leaving. This module does not compute a specific transport disengaging height, since that is read off a chart rather than a closed form; every elutriation rate given is the floor of what leaves, and the true rate is higher below it.

Bed height is entered directly in both modes. In flow mode, the residence time it implies shows up in the results rather than being entered. The Solids balance group shows the feed, the total solid leaving the bed (accounting for anything converted to gas), and gas lost to reaction. Estimated elutriation appears separately in the Result section, as guidance on how much of that total is likely carried out overhead versus drawn from the bottom — flagged if the estimate would exceed the total that actually leaves.

## What comes back
The results open on their own screen. At the top an **Inputs** strip sums up what was calculated ("Calcium carbonate 200 µm · Carbon dioxide at 20 °C · 1.0 m bed"), and **Edit** takes you back to the form.

The answer comes first, in a dark card: the **Regime** of the first solid species, such as **Fluidized**, with a sentence such as "Running at 2.2 × minimum fluidization, inside the usual 2–5 ×" (or below or above it). Under it a picture of the bed labels the settled bed height, the bed pressure drop, and the gas coming in with its velocity.

Three tiles follow: **Pressure drop**, **Gas velocity** (the superficial velocity) and **Geldart group**, with a word on how that group behaves. Tap a tile's unit to change it.

The **Operating window** card is a gauge on a log scale, since these windows span decades. It marks u_mf, the velocity that fluidizes every species, and u_t, the one at which a species starts being carried out, with your gas velocity u₀ placed between them, all in m/s. A line under it says whether you are inside the window, below it (not every species is fluidized) or above it (a species is being carried out).

Then **All results**: every group folded, with a count of its rows, opening with a tap. A row in amber is one that will not do what you asked of it. Velocities follow the Velocity unit on the [Units](Units-Tab) tab, m/s unless you change it, and each velocity row has its own unit menu.

**One group per solid species**, headed with its position, name and share of the bed, such as "1. Calcium carbonate (100%)". Each has its Regime, u_mf by both routes (Ergun and Wen & Yu), the Terminal velocity, the ratio u₀ / u_mf, the Geldart group, the Minimum bubbling velocity, and the u_mf, u_t and Regime recomputed on the outlet gas *after reaction*. Elutriation is given at the mean size and at the fines size, and turns amber if the fines figure is larger. Regime reads "Fixed bed — the gas is too slow to lift the solids", "Fluidized", or "Entrainment — the gas carries solids out of the bed", and is amber unless the bed is fluidized.

**Result:** the Superficial velocity, the Pressure drop and, in flow mode, an Estimated elutriation given as guidance only.

**Bed:** the blended particle density, bulk density, bed voidage, solids inventory, cross-sectional area, the Archimedes number on the Sauter mean, and in flow mode the Implied solids residence time.

**Operating window:** the gas rate that fluidizes every species and the rate at which one starts entraining, the turndown between them (amber below 1), and each rate as both a volumetric and a mass flow, alongside the gas you entered.

**Bubbling:** the bubble diameter at the surface, the bubble rise velocity and fraction, the expanded height (amber if the bed slugs), the expansion ratio H / H_mf, and how much freeboard that expansion needs.

**Distributor:** the required pressure drop and its share of the bed's, the actual drop (amber if it falls short), the orifice velocity, the orifice count and the pitch of a square array.

**Reaction** (when switched on): see [Reaction, The Freeboard And What Leaves](#reaction-the-freeboard-and-what-leaves). **Freeboard:** its cross-section and the velocity in it, the bed's own when the top is not wider. **Solids balance** (flow mode): the solids fed, the total leaving the bed and the amount lost as gas. The gas produced is two rows, a mass flow and a molar flow.

Every result follows the [Units](Units-Tab) tab, including the orifice pitch, the solid product, the gas produced and the solids balance.

Grey notes under the groups explain that velocities are superficial, why the pressure drop does or does not rise with gas rate, that the terminal velocity bounds when the bed is carried out and not when its dust is, and, when the two u_mf routes disagree, why both are shown. A batch with a reaction adds a note that the per-species "after reaction" figures stay at their pre-reaction values.

Amber warnings follow. Named by species, they say when a species will sit on the distributor, will be carried out, is only just fluidized (below 1.5 times its u_mf, where a working bed runs at 2 to 5), or has a voidage at minimum fluidization below the bed voidage, which cannot be. When Ergun and Wen & Yu differ by more than a quarter, a warning gives both and says Wen & Yu is usually the safer where the sphericity and voidage are estimates. The bed segregating, the freeboard entraining what the bed holds, a distributor that will not distribute, an empty operating window, and an elutriation estimate above what actually leaves are all flagged.

**Solved with:** names where the gas density and viscosity came from, and the source of each solid's density.

## Limits

One mean particle size per species — a wide size distribution within one species still fluidizes progressively rather than at a single velocity, and no single diameter can express that. The terminal-velocity correlation's own sphericity range is checked per species, per [The Terminal Velocity](#the-terminal-velocity) above.

The reaction editor resolves one balanced equation, not independent reactions running side by side, and has no split ratio for a set that could balance more than one way. A batch reaction's reference must be a solid — the fluidizing gas has no batch total, only a flow — and a batch does not recompute a post-reaction bed height even though the reaction changes the solid's mass; before/after composition is reported, not a new geometry. Air and other pseudo-pure blends (refrigerants) can't be fed as the fluidizing gas at all, even alone — enter their real constituents instead (nitrogen and oxygen for air), since they have no CAS of their own and so can never be one component of the mixture a reaction's outlet gas may need to become. No heat transfer and no attrition — this case sizes the bed, bounds its operating window, and says what leaves it.

What was checked against published values, and how far off it was, is on [Accuracy and limits](Accuracy-and-Limits).

## References

Each entry names the formula on this page that it supports.

- Minimum fluidization, Ergun form, and the packed-bed pressure drop below u_mf: Ergun, S. (1952). Fluid flow through packed columns. Chemical Engineering Progress, 48(2). The case takes the form from Kunii & Levenspiel (below).
- Minimum fluidization, Wen & Yu form (33.7 and 0.0408): Wen, C. Y. and Yu, Y. H. (1966). A generalized method for predicting the minimum fluidization velocity. AIChE Journal, 12(3).
- Terminal velocity, dimensionless size d* and u_t*: Haider, A. and Levenspiel, O. (1989). Drag coefficient and terminal velocity of spherical and nonspherical particles. Powder Technology, 58(1). The sphericity range of 0.5 to 1 is the range this case checks.
- Geldart group (A, B, C, D): Geldart, D. (1973). Types of gas fluidization. Powder Technology, 7(5).
- Minimum bubbling velocity, u_mb / u_mf, which also decides Group A or B: Abrahamsen, A. R. and Geldart, D. (1980). Behaviour of gas-fluidized beds of fine powders, Part I: Homogeneous expansion. Powder Technology, 26(1).
- Bubble diameter d_b at height h: Darton, R. C., LaNauze, R. D., Davidson, J. F. and Harrison, D. (1977). Bubble growth due to coalescence in fluidised beds. Transactions of the Institution of Chemical Engineers, 55. 
- Bubble rise velocity, 0.711·√(g·d_b) and the crowd correction: Davidson, J. F. and Harrison, D. (1963). Fluidised Particles. Cambridge University Press. 
- Elutriation rate, K*_inf and E: Geldart, D., Cullinan, J., Georghiades, S., Gilvary, D. and Pope, D. J. (1979). The effect of fines on entrainment from gas fluidised beds. Transactions of the Institution of Chemical Engineers, 57. The case uses it as given in Kunii & Levenspiel.
- Transport disengaging height (not computed; the elutriation rate is a floor because of it): Zenz, F. A. and Weil, N. A. (1958). A theoretical-empirical approach to the mechanism of particle entrainment from fluidized beds. AIChE Journal, 4(4).
- Distributor: the required pressure drop as a fraction of the bed's (0.3 for a shallow bed, 0.1 for a deep one), the orifice discharge coefficient of 0.6, and the orifice pressure drop and velocity: Kunii & Levenspiel (below). The orifice equation itself is the standard one.
- Bed expansion by two-phase theory, the bubble fraction and H / H_mf, and the one-third-of-vessel slugging limit used on this page: Kunii & Levenspiel (below).
- Archimedes number, the fluidized-bed pressure drop (the bed's weight per unit area) and the voidage and bulk density relations: standard definitions and a force balance.
- Kunii, D. and Levenspiel, O. (1991). Fluidization Engineering, 2nd edition. Butterworth-Heinemann. The app takes from it the forms of Ergun, Haider & Levenspiel, the Geldart classification, the bubbling correlations, the distributor rule and the elutriation correlation.
