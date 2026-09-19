# Property Tab

## About
Here you can look up properties of either a single or multicomponent mixture of chemicals at your desired temperature and pressure.

The ![Open documentation icon](images/open-in-new.svg) icon beside the tab heading opens this page in your browser.

Type a name or formula, set the pressure and temperature, and tap Calculate Properties. The result is a grid of property cards, a line of phase-change temperatures, and a button for safety and hazard data.

## Inputs
**Component** chooses between a Single Component and a Multi Component mixture (see [Mixtures](#mixtures)).

**Name or Formula** takes a common name, a formula, a CAS number or a synonym. As you type, a list of matching chemicals appears under the field; tap one to fill it in. The list matches each compound's primary name and its formula, so a synonym such as "caustic soda" suggests nothing, though typing it in full and calculating still finds it.

**Pressure** and **Temperature** start at 1.0 bar and 20.0 °C, in whichever units you have chosen on the [Units](Units-Tab) tab. The fields accept only numbers: any other character is removed and the field says "Only numbers are allowed". An empty or unreadable field is reported by name, so you know which of the two is wrong.

Changing the chemical clears the results. Editing the pressure or temperature (once you leave the field) or changing a unit replaces them with a prompt to calculate again, so a result is never left on screen under inputs that no longer match it.

## Properties
The tool returns density and phase, heat capacity, viscosity, thermal and electrical conductivity, enthalpy of vaporisation, compressibility factor, surface tension, and the enthalpy and Gibbs energy of formation. Each value sits on its own card. Whether it moves with the pressure and temperature you entered depends on what it is.

| Card | What it shows | Reads N/A when |
| --- | --- | --- |
| Formula | The chemical formula. Reads "mixture" or "aqueous solution" for those. | — |
| Molecular weight | Molar mass in g/mol. | — |
| Phase | Solid, liquid or gas at your conditions, or supercritical above both the critical temperature and pressure. | — |
| Density | At your conditions. | The source has no volumetric data (see [What can be looked up](#what-can-be-looked-up)). |
| Specific heat capacity | At your temperature. | A mineral or NASA-only species is outside its verified range. |
| Vapor pressure | At your temperature. | Above the critical temperature, where none exists. Also for mixtures, blends, minerals and plastics. |
| Viscosity | At your conditions. | The chemical is a solid, which has no viscosity model. |
| Thermal conductivity | At your conditions. | No data exists; common for solids. |
| Enthalpy of vaporization | At your temperature. | The chemical is not a liquid. |
| Surface tension | At your temperature. | The chemical is not a liquid. |
| Enthalpy of formation | At the standard reference state (298.15 K, 1 bar). | No formation data exists. |
| Compressibility factor (Z) | How far a gas departs from ideal behaviour. | The chemical is not a gas. |
| Gibbs energy of formation | At the same reference state. | Always, for an ordinary chemical: only cement minerals and NASA-only species carry it. |
| Electrical conductivity | Of the pure substance, at the temperature it was measured. | No measurement exists, which is the usual case. |

A few values do not follow your conditions. Enthalpy and Gibbs energy of formation are reference-state quantities and never change with the temperature or pressure entered. Electrical conductivity comes from a table of single measurements rather than a correlation, so it belongs to the temperature its ⓘ names, and it is not the conductivity of a solution, which depends strongly on concentration.

## Phase-change temperatures
Under the grid, a blue banner gives the phase-change temperatures:

- **Boiling Point** at the pressure you entered. Below the triple-point pressure there is no liquid, so it reads **Sublimation Point** instead, and above the critical pressure there is no boiling point to give. A mixture shows its **Bubble Point** and **Dew Point**.
- **Freezing Point**, always at 1 atm: it does not move with the pressure you enter.
- **Decomposes** replaces the freezing point for a solid that breaks down before it could melt, such as calcium carbonate. Its ⓘ explains why the figure is not a melting point.

## Health and safety data ![Health and safety icon](images/health-and-safety.svg)
Tool also includes Hazard and safety data of the chemical which you can access by clicking ![Health and safety icon](images/health-and-safety.svg) icon, beside the results heading. Clicking this icon returns:

- flash point and autoignition temperature
- lower and upper flammability limits, and the NFPA 30 class
- exposure limits: 8-hour TWA, short-term STEL and ceiling
- whether the chemical can be absorbed through the skin
- carcinogen classification from IARC and from the US National Toxicology Program
- global warming potential (100-year) and ozone depletion potential

Each field is looked up on its own, and many read N/A: water and most inorganics have little of this data. **N/A means no data is available, not that the hazard is absent.** Carcinogen classifications can refer to a broader exposure context than industrial vapour, such as consumption.

For a mixture the dialog gives each component's own pure-substance values, and for an aqueous solution each solute's. These are never the mixture's: a mixture's flash point is not the lowest of its components', and mixing rules for flammability limits are not implemented. Air, the refrigerant blends, minerals, plastics and NASA-only species have no hazard data, so their dialog reads N/A throughout.

## Data source ⓘ
Every value names where it came from and says when it does not apply, rather than showing a number that is really an extrapolation or a phase it was never measured in. Tap the ⓘ beside any value to see its source.

Tap a card, or the icon beside its label, to open the dialog. A grey ⓘ names the correlation or model behind the number. An amber ⚠ replaces it when the value is low-confidence: predicted from other properties because nothing measured exists for that chemical, or extrapolated beyond where it was fitted. The dialog says which, and ends with the method used.

Not every card has an icon. Formula and compressibility factor have none, and a card that reads N/A usually has none either, since there is no number to trace. Where N/A itself needs explaining, such as vapor pressure above the critical temperature or a mineral outside its verified range, the icon stays and gives the reason.

Phase itself is decided by rule, from comparisons against the melting, boiling and critical points and the vapor pressure, and its ⓘ says when that vapor pressure is itself low-confidence.

## What can be looked up
**Ordinary chemicals** are the bulk of it: tens of thousands of compounds, with properties from the `thermo` and `chemicals` packages. Some are refused rather than answered wrongly: where the only critical point available is an estimate at or below absolute zero, phase and density cannot be derived, and the app says so.

**Air and refrigerant blends** (Air, R404A, R407C, R410A, R507A, SES36) are treated as a single pseudo-pure fluid. Density, phase, specific heat, viscosity, thermal conductivity and surface tension come from CoolProp where it supplies them. There is a bubble point in place of a vapor pressure, because a blend boils across a temperature range. There is no hazard, freezing-point, vaporization or formation data.

**Cement clinker minerals** (alite, belite, tricalcium aluminate, lime, portlandite and C4AF, by name, formula or cement shorthand such as C3S) come from a curated table, not the general databases. They are always solid at 1 bar, so the pressure you enter is ignored. Formation enthalpy and Gibbs energy are from Barin (1997), and from Hanein, Glasser and Bannerman (2020) for C4AF. Specific heat is only verified over each mineral's tabulated range, which begins at 25 °C, so the default 20 °C reads N/A with the range given as the reason. Density, viscosity and everything else fluid-related reads N/A.

**Common plastics** (HDPE, LDPE, polypropylene, PET, PVC) are also curated and always solid. Real resin varies by grade, so density and specific heat are single representative estimates, not a material specification. The molecular weight card is relabelled **Repeat-unit mass**: a polymer is a distribution of chain lengths rather than one molecule, and the figure is the mass of its repeating unit. There is no verified melt-phase model, so nothing is offered above the melting point. PVC decomposes rather than melting and shows **Decomposes** instead of a freezing point.

**NASA-only species** are substances the general databases do not carry but the NASA Glenn (CEA) database does. That source gives heat capacity, enthalpy and entropy only, so the card shows specific heat and formation enthalpy and Gibbs energy, and reads N/A for the rest. It is consulted only when nothing else can identify the name.

## Mixtures
Choose **Multi Component**, then **Choose Components**. Pick 2 to 6 components and a basis of Mole % or Mass %, and name each one. Type every percentage except the last: the last is the balance, worked out as 100% minus the rest and shown live. **Use mixture** stays disabled while the shares are invalid (negative, or already totalling 100% or more), and blank or duplicate names are refused. The button then reads "N components". Switching between Single and Multi keeps both what you typed and the mixture you built.

How a mixture is modelled depends on what is in it:

- **Water plus solutes** that all have fitted Laliberté and Cooper (2009) data are treated as an **aqueous solution**: always liquid, with density, specific heat and viscosity taken from that fit rather than an equation of state. Vapor pressure, bubble and dew point and critical properties read N/A, and the app warns if the temperature is outside the fit's range.
- **Any other mixture** uses NRTL where fitted interaction data exists (ChemSep) and Peng-Robinson with ideal mixing where it does not. It reports phase, density, specific heat, viscosity, and the bubble and dew points at your pressure; the gap between them is the temperature glide. Vapor pressure reads N/A, since a mixture has no single one.

A note under the grid says which model was used and lists anything that weakens the result, such as a missing interaction parameter, a liquid-liquid split the model may have invented, or a temperature beyond where the data reaches.

## Saving your inputs
The **Open**, **Save** and **Reset** buttons sit under the tab heading. Save stores the chemical or mixture, the pressure and the temperature under a name of up to 40 characters, up to 25 sets; saving under an existing name replaces it. Open lists them, and lets you load, rename or delete each one. The set you last saved or opened comes back when the app starts. Reset returns the original inputs (Ethanol, 1.0 bar, 20.0 °C) and leaves your saved sets untouched. Saved sets are kept inside the app and are deleted with it, so to keep a copy safe, use **Save to a file…** in the Save dialog and **Open from a file…** in the Open list; see [Saving and opening](Saving-and-Opening).
