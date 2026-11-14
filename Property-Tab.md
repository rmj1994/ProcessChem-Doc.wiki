# Property Tab

## About
Here you can look up the properties of a single chemical or a mixture of chemicals at the temperature and pressure you choose.

![Inputs](images/screens/property-inputs.jpg) ![Results](images/screens/property-results.jpg)

Type a name or formula, set the temperature and pressure, and tap **Calculate properties**. The results open on their own screen: the phase, density and boiling point as three tiles, a chart of one property against temperature, the rest of the properties in two groups, and a **Hazards info** chip for safety and hazard data. The **Docs ↗** pill in the header opens this page; the **⋯** menu beside it saves, opens and resets your inputs (see [Getting around](Getting-Around)).

## Inputs
The **What** card chooses between **Single substance** and **Mixture** (see [Mixtures](#mixtures)).

**Name or formula** takes a common name, a formula, a CAS number or a synonym. As you type, matching chemicals appear under the field with their formulas, and the field shows how many match; tap one to fill it in. Where the formula names only that one substance, picking it writes the formula, so calcium carbonate becomes CaCO3, but ethanol stays ethanol because C2H6O is also dimethyl ether.

**Recent** chips under the field are the substances you calculated last. Tap one to fill it in again.

The **Conditions** card holds **Temperature** and **Pressure**, which start at 20.0 °C and 1.0 bara. The unit sits inside each field: it starts on the unit chosen on the [Units](Units-Tab) tab and follows that tab until you pick another unit from the field's own menu. From then on that field keeps its own unit. Changing a field's unit converts what you have typed rather than reinterpreting it.

**Calculate properties** is pinned at the bottom of the screen.

## Results
The results screen starts with an **Inputs** strip that repeats what was calculated, such as "Ethanol · 20.0 °C · 1.0 bara". Tap **Edit**, or tap the **Property** tab again, to go back to the inputs. Editing an input or changing a unit discards the result, so a number is never left on screen under inputs it no longer matches.

Under the strip is the substance's name, its formula and its molar mass in g/mol, and the **Hazards info** chip (see [Health and safety data](#health-and-safety-data)).

Three tiles follow: **Phase** at your temperature, **Density**, and **Boils at** (see [Phase-change temperatures](#phase-change-temperatures)). The remaining values are rows in two cards, **Thermal** and **Transport**. Whether a value moves with the temperature and pressure you entered depends on what it is.

| Value | Where | What it shows | Not available when |
| --- | --- | --- | --- |
| Phase | Tile | Solid, liquid or gas at your conditions, or supercritical above both the critical temperature and pressure. | — |
| Density | Tile | At your conditions. | The source has no volumetric data (see [What can be looked up](#what-can-be-looked-up)). |
| Boils at | Tile | The boiling point at your pressure. | Above the critical pressure, or where the source has no vapor-pressure data. |
| Specific heat capacity | Thermal | At your temperature. | A mineral or NASA-only species is outside its verified range. |
| Vapor pressure | Thermal | At your temperature. | Above the critical temperature, where none exists. Also for mixtures, blends, minerals and plastics. |
| Enthalpy of vaporization | Thermal | At your temperature. | The chemical is not a liquid. |
| Enthalpy of formation | Thermal | At the standard reference state (298.15 K, 1 bar). | No formation data exists. |
| Gibbs energy of formation | Thermal | At the same reference state. | Always, for an ordinary chemical: only cement minerals and NASA-only species carry it. |
| Freezing point | Thermal | At 1 atm. | No melting data exists. |
| Compressibility factor (Z) | Thermal | How far a gas departs from ideal behaviour. | The chemical is not a gas. |
| Viscosity | Transport | At your conditions. | The chemical is a solid, which has no viscosity model. |
| Thermal conductivity | Transport | At your conditions. | No data exists; common for solids. |
| Surface tension | Transport | At your temperature. | The chemical is not a liquid. |
| Electrical conductivity | Transport | Of the pure substance, at the temperature it was measured. | No measurement exists, which is the usual case. |

A tile with no value reads N/A. A row with no value is left out, and a line under the cards names everything missing, such as "Not available for ethanol: gibbs energy of formation, compressibility factor (Z)". For a mixture, a blend, a mineral, a plastic or a NASA-only species, a note after that says how the substance was modelled.

A few values do not follow your conditions. Enthalpy and Gibbs energy of formation are reference-state quantities and never change with the temperature or pressure entered. Electrical conductivity comes from a table of single measurements rather than a correlation, so it belongs to the temperature its ⓘ names, and it is not the conductivity of a solution, which depends strongly on concentration.

### Changing units on a value
Each value carries its unit beside it. Tap the unit to choose another, and that value is shown in it. The change applies to that one value for as long as the app is open: the [Units](Units-Tab) tab and every other value are left as they were. Because the molar mass is known here, a value such as specific heat capacity can also be shown per mole.

### Property vs temperature chart
Between the tiles and the groups, a chart plots one property against temperature at your pressure, from 60 K below your temperature to 60 K above it (never below absolute zero). The chips choose the property: **Cp**, **Density**, **Vapor pressure** or **Viscosity**. The card's title changes to match, such as "Heat capacity vs temperature", with the value at your temperature beside it.

The line changes colour where the phase changes, a dashed line marks the boiling point, and a dot marks your temperature. A temperature the lookup refuses is left out rather than guessed, and a property with nothing to plot nearby says so. The chart is drawn for a single substance only: a mixture has no single curve to draw.

## Phase-change temperatures
- **Boils at** is the boiling point at the pressure you entered. Below the triple-point pressure there is no liquid, so the tile reads **Sublimes at** instead, and above the critical pressure there is no boiling point to give. For a mixture the tile gives the **bubble point**, and a **Dew point** row in the Thermal card gives the dew point.
- **Freezing point** in the Thermal card is always at 1 atm: it does not move with the pressure you enter.
- **Decomposes at** replaces the freezing point for a solid that breaks down before it could melt, such as calcium carbonate. Its ⓘ explains why the figure is not a melting point. Where there is no boiling point either, the third tile reads **Decomposes at** too.

## Health and safety data
Tap the **Hazards info** chip beside the substance's name to open the hazard sheet. The chip looks the same for every substance; it is not itself a warning. The sheet groups what is known:

- **Fire**: flash point, autoignition temperature, flammable range in air (vol %), and the NFPA 30 class
- **Exposure limits — Norway**: the legal limit values from the Norwegian Labour Inspection's list (see below): the 8 h average, a short-term value (15 min) or a ceiling where one is set, separate values for total and respirable dust where given, and its notes in a few words (skin uptake, carcinogen, mutagen, reproductive toxicant, sensitiser, EU indicative or binding limit). A compound covered only by an element group shows the group, such as **Lead compounds (as Pb)** for lead oxide.
- **Exposure limits — Ontario (Canada)**: 8 h average (TWA), short-term (STEL), ceiling, and whether the chemical is absorbed through the skin
- **Health & environment**: carcinogen classification from IARC and from the US National Toxicology Program (NTP), global warming potential (100 yr) and ozone depletion potential

### Where the exposure limits come from
- **Norway**: *Forskrift om tiltaksverdier og grenseverdier for fysiske og kjemiske faktorer i arbeidsmiljøet* (forskrift om tiltaks- og grenseverdier, FOR-2011-12-06-1358), **vedlegg 1** "Liste over grenseverdier for forurensninger i arbeidsatmosfæren", as amended by FOR-2026-06-05-1019. Taken from [lovdata.no](https://lovdata.no/dokument/SF/forskrift/2011-12-06-1358) on 29 October 2026, published by Lovdata under the Norwegian Licence for Open Government Data (NLOD 2.0). It lists 525 substances by CAS number and about 100 groups. A limit value (*grenseverdi*) is the highest allowed average concentration in a worker's breathing zone over 8 hours. A short-term value is averaged over 15 minutes unless stated, and a ceiling value must never be exceeded. Offshore petroleum work applies these limits with the safety factors in *aktivitetsforskriften* § 36, and onshore plants are designed with a safety factor (*rammeforskriften* § 6 e). For lead and mercury compounds the sheet also gives the regulation's biological limits (§ 5-2): lead in blood 45 µg Pb/L for women of childbearing age and 150 µg Pb/L for other workers, and mercury in urine 30 µg Hg/g creatinine.
- **Ontario**: the Ontario Ministry of Labour's occupational exposure limits (O. Reg. 833), as bundled in the *chemicals* library. Where several forms of a compound are listed, the lowest value is used. They often differ from Norway's: acetone 500 ppm against Norway's 125 ppm, benzene 0.5 ppm against 0.1 ppm.

The two sets are legal limits for their own jurisdictions; show the one that applies where you work. The app's copy of the Norwegian list is dated, so check Lovdata for amendments after that date.

Temperatures are shown in your temperature unit. Each field is looked up on its own, and an entry with no data is left out, as is a group with nothing in it; if nothing at all is known, the sheet says "No hazard data is on record for this substance." Water and most inorganics have little of this data. **A missing entry means no data is available, not that the hazard is absent.** Carcinogen classifications can refer to a broader exposure context than industrial vapour, such as consumption. Always check the supplier's safety data sheet before handling.

For a mixture the sheet gives each component's own pure-substance values under that component's name, and for an aqueous solution each solute's. These are never the mixture's: a mixture's flash point is not the lowest of its components', and mixing rules for flammability limits (Le Chatelier's rule) are not implemented. Air, the refrigerant blends, minerals, plastics and NASA-only species have no hazard data.

## Data source ⓘ
Every value names where it came from rather than showing a number that is really an extrapolation or a phase it was never measured in. Tap the ⓘ beside a value to open its **Where this value comes from** sheet. It gives:

- **Substance**: the name and state the value is for, such as "Ethanol, liquid at 20.0 °C"
- **Method**: the correlation or model behind the number
- **Library**: the package or database it comes from
- **Valid range**: the temperature range the method was fitted over, or "not recorded for this method", and whether your temperature is inside it. Outside it, the value is extrapolated.

A note closes the sheet. It is blue when the value comes from a model fitted to measured data for this chemical. An amber ⚠ replaces the ⓘ, and the note turns amber, when the value is low-confidence: predicted from other properties because nothing measured exists for that chemical, or extrapolated beyond where it was fitted.

Where other methods exist for a value, the sheet also lists them under **Change method**, each with its library and range, those that cover your temperature first. Tap one and the properties are calculated again with it; **Use the app's default** goes back to the app's own choice. A method you pick applies to that substance only, and a new substance starts from the app's own ranking. [Methods and sources](Methods-and-Sources) describes the methods and libraries.

Not every value has an ⓘ. Boils at, the freezing and dew points and the compressibility factor have none. A value that is not available has no row, and so no ⓘ: it is named in the "Not available" line instead. The molar mass carries an ⓘ where the figure needs explaining, as it does for a plastic.

Phase itself is decided by rule, from comparisons against the melting, boiling and critical points and the vapor pressure, and its ⓘ says when that vapor pressure is itself low-confidence.

## What can be looked up
**Ordinary chemicals** are the bulk of it: tens of thousands of compounds, with properties from the `thermo` and `chemicals` packages. Some are refused rather than answered wrongly: where the only critical point available is an estimate at or below absolute zero, phase and density cannot be derived, and the app says so.

**Air and refrigerant blends** (Air, R404A, R407C, R410A, R507A, SES36) are treated as a single pseudo-pure fluid. Density, phase, specific heat, viscosity, thermal conductivity and surface tension come from CoolProp where it supplies them. The boiling-point tile gives the bubble point, because a blend boils across a temperature range, and vapor pressure is not available. There is no hazard, freezing-point, vaporization or formation data.

**Cement clinker minerals** (alite, belite, tricalcium aluminate, lime, portlandite and C4AF, by name, formula or cement shorthand such as C3S) come from a curated table, not the general databases. They are always solid at 1 bar, so the pressure you enter is ignored. Formation enthalpy and Gibbs energy are from Barin (1997), and from Hanein, Glasser and Bannerman (2020) for C4AF. Specific heat is only verified over each mineral's tabulated range, which begins at 25 °C, so at the default 20 °C it is listed as not available. Density, viscosity and everything else fluid-related is not available.

**Common plastics** (HDPE, LDPE, polypropylene, PET, PVC) are also curated and always solid. Real resin varies by grade, so density and specific heat are single representative estimates, not a material specification. The g/mol figure beside the formula is the **repeat-unit mass**, and its ⓘ says so: a polymer is a distribution of chain lengths rather than one molecule, and the figure is the mass of its repeating unit. There is no verified melt-phase model, so nothing is offered above the melting point. PVC decomposes rather than melting and shows **Decomposes at** instead of a freezing point.

**NASA-only species** are substances the general databases do not carry but the NASA Glenn (CEA) database does. That source gives heat capacity, enthalpy and entropy only, so the results show specific heat and formation enthalpy and Gibbs energy, and list the rest as not available. It is consulted only when nothing else can identify the name.

## Mixtures
Choose **Mixture** in the **What** card and the mixture is edited in place, one row per component: a name on the left and its share on the right. Names get the same suggestions as the single-substance field, and a **Recent** chip fills the first empty name (or adds a row for it). **+ Add component** adds a row, up to 6 components, and the × at the end of a row removes it while there are more than two.

**Give each component as**, a switch at the top of the mixture, chooses whether the shares are **Mol %** or **Mass %**. Switching between the two converts the shares you typed, once every component is named. Type every share except the last: the last is the balance, worked out as 100% minus the rest and shown greyed out. The line under the rows reads "Total 100 % ✓" once the mixture is complete, and otherwise says what is missing: a name, a share, or shares that already total 100% or more. Switching between **Single substance** and **Mixture** keeps both what you typed and the mixture you built.

Where a calculation also has an amount (Phase Equilibrium, and the Heater, also with a sealed vessel, and Heat Exchanger cases), the switch also offers **Amounts**: each component's own amount, in a unit you choose, with their sum as the total. The Property tab has no amount, so here a mixture is always given as shares.

Air or a refrigerant blend can be one of the components (SES36 excepted): it is split into its own constituents, so air becomes nitrogen, oxygen and argon, and merged with any of those you entered separately.

How a mixture is modelled depends on what is in it:

- **Water plus dissolved salts** that all have fitted Laliberté (2009) data are treated as an **aqueous solution**: always liquid, with density, specific heat and viscosity taken from that fit rather than an equation of state. Vapor pressure, bubble and dew point and critical properties are not available, and the app warns if the temperature is outside the fit's range.
- **A liquid that hydrogen bonds** (water, alcohols, acids, amines), where every component condenses at ordinary conditions, uses an **activity-coefficient model** for the liquid: **NRTL** where ChemSep has fitted data for every pair, otherwise **UNIFAC**, which estimates the interactions from the chemical groups and is marked **Estimated**. Ethanol/water, for example, boils within about 1 °C of measured data, azeotrope included. The phase always comes from this model; while the mixture is all liquid, density, specific heat and viscosity still come from the Laliberté fit where it covers the mixture, since it includes the measured volume change on mixing.
- **Any other mixture** (hydrocarbons, gases, or a liquid with a dissolved gas) uses Peng-Robinson with fitted ChemSep interaction parameters where they exist and ideal mixing where they do not. Peng-Robinson cannot describe hydrogen bonding, so a polar mixture that ends up here carries a **Not reliable** warning. Liquids known to mix in all proportions (ethanol and water, for instance) are never shown as two liquids, even where Peng-Robinson predicts a split.

Every mixture reports phase, density, specific heat, viscosity, and the bubble and dew points at your pressure; the gap between them is the temperature glide. Vapor pressure is not available, since a mixture has no single one.

A **Composition** table lists every component with its share and its amount in 1 mol of the mixture. When the mixture is part gas and part liquid (or two liquids), **What each phase holds** gives each component's share and amount in each phase, and the line under it gives the split by moles and by mass. **Share** switches between mol % and mass %, and **Amount** sets the unit.

A note under the results says which model was used and lists anything that weakens the result, such as a missing interaction parameter, a liquid-liquid split the model may have invented, or a temperature beyond where the data reaches.

## Saving your inputs
The **⋯** menu in the header saves and opens your inputs. **Save…** stores the chemical or mixture, the temperature and the pressure under a name of up to 40 characters, up to 25 sets, either **In the app** or in **Files / iCloud** as a file you can share or back up; saving under an existing name replaces it. Sets saved in the app are listed under **Recent** at the top of the menu, and **Open a saved set…** lists them all. The set you last saved or opened comes back when the app starts. **Reset to defaults** returns the original inputs (Ethanol, 20.0 °C, 1.0 bara) and leaves your saved sets untouched. Sets saved in the app are deleted with it, so keep a file of anything you want to keep; see [Saving and opening](Saving-and-Opening).


## References
- **Reference equations of state (CoolProp), used for the 100-plus fluids it covers, and for air and the refrigerant blends:** Bell, I. H.; Wronski, J.; Quoilin, S.; Lemort, V. Pure and Pseudo-pure Fluid Thermophysical Property Evaluation and the Open-Source Thermophysical Property Library CoolProp. *Ind. Eng. Chem. Res.* 2014, 53, 2498-2508.
- **Peng-Robinson cubic equation of state, used for other fluids and for mixtures:** Peng, D.-Y.; Robinson, D. B. A New Two-Constant Equation of State. *Ind. Eng. Chem. Fundam.* 1976, 15, 59-64.
- **Fitted interaction parameters (Peng-Robinson kij) and NRTL pair data:** the ChemSep database (Kooijman, H. A.; Taylor, R.), as supplied with the `thermo` library, www.chemsep.org.
- **NRTL activity-coefficient model:** Renon, H.; Prausnitz, J. M. Local Compositions in Thermodynamic Excess Functions for Liquid Mixtures. *AIChE J.* 1968, 14, 135-144.
- **UNIFAC group contribution, for liquids with no fitted NRTL pair:** Fredenslund, A.; Jones, R. L.; Prausnitz, J. M. Group-Contribution Estimation of Activity Coefficients in Nonideal Liquid Mixtures. *AIChE J.* 1975, 21, 1086-1099. Group assignments from the DDBST table, as described in Gmehling, J.; Kolbe, B.; Kleiber, M.; Rarey, J. *Chemical Thermodynamics for Process Simulation*; Wiley-VCH: Weinheim, 2012.
- **Aqueous solutions (density, specific heat capacity, viscosity), Laliberté model:** Laliberté, M. A Model for Calculating the Heat Capacity of Aqueous Solutions, with Updated Density and Viscosity Data. *J. Chem. Eng. Data* 2009, 54, 1725-1760.
- **Property correlations (vapor pressure, specific heat capacity, density, viscosity, thermal conductivity, surface tension, enthalpy of vaporization, formation data, melting and boiling points, hazard and exposure data):** the `chemicals` and `thermo` libraries by Caleb Bell, https://github.com/CalebBell/chemicals and https://github.com/CalebBell/thermo. The method behind each value is named on its ⓘ sheet. Poling, B. E.; Prausnitz, J. M.; O'Connell, J. P. *The Properties of Gases and Liquids*, 5th ed.; McGraw-Hill: New York, 2001, is the general reference for correlations of this kind.
- **Compressibility factor Z, bubble point, dew point and the phase rule used for the Phase tile:** Smith, J. M.; Van Ness, H. C.; Abbott, M. M.; Swihart, M. T. *Introduction to Chemical Engineering Thermodynamics*, 8th ed.; McGraw-Hill: New York, 2018.
- **Cement clinker minerals (formation enthalpy, Gibbs energy, specific heat):** Barin, I. *Thermochemical Data of Pure Substances* (1997 edition, as named in the app). C4AF: Hanein, T.; Glasser, F. P.; Bannerman, M. N. Thermodynamic data for cement clinkering. *Cem. Concr. Res.* 2020, 132.
- **NASA-only species (heat capacity, enthalpy, entropy):** NASA Glenn CEA thermodynamic database, in the format of NASA Reference Publication 1311 (McBride, B. J.; Gordon, S. *Computer Program for Calculation of Complex Chemical Equilibrium Compositions and Applications. II. Users Manual and Program Description*, NASA RP-1311, 1996).
- **Exposure limits:** Norway and Ontario, with their legal sources, are given under [Where the exposure limits come from](#where-the-exposure-limits-come-from).
- Plastics and the repeat-unit mass are curated representative values, with no single literature source.
