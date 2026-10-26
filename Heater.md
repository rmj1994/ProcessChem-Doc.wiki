# Heater

## About
Heats or cools a batch or a stream at constant pressure. Give an outlet temperature and it finds the duty, or give a duty and it finds the temperature reached, with melting and boiling included.

![Inputs](images/screens/heater-inputs.jpg) ![Results](images/screens/heater-results.jpg)

## What This Models

A heater or cooler at constant pressure: an exchanger, a steam coil, a trim cooler. The fluid is free to expand as it warms, so the energy that matters is its enthalpy.

That is what separates this from the [Vessel Heater](Vessel-Heater) case. A sealed rigid vessel cannot expand, so heating it raises its pressure and the energy that matters is internal energy instead. Use this one for anything flowing through equipment or held at atmospheric pressure; use Vessel Heater for a closed cylinder or drum.

## Inputs
The form opens with a **Set-up** picture: the fluid entering at the inlet temperature, the heater, and the fluid leaving. It fills in as you type, with a **?** on whatever the calculation will find: the heat when you give the outlet temperature, the outlet temperature when you give the duty. Below it the form is grouped **Fluid**, **Amount**, **Inlet** and **Find**. Every number has its own unit menu inside its field.

**Fluid** is a **Single substance** / **Mixture** switch. A single substance goes in **Substance**, which opens on Water. A mixture is built the same way as on the [Property](Property-Tab) tab, with its shares given as **Mole %** or **Mass %**, or as **Amounts**: each component's own amount, in any of the units the Amount field offers. With amounts, the separate Amount field steps aside and the total is their sum. A component given as a volume is taken as that pure component at the inlet temperature and pressure. Air and the refrigerant blends have no heat-capacity data of their own, so on their own they are refused. As one component of a mixture they are accepted and split into their constituents (air into nitrogen, oxygen and argon).

**Amount** is one field, opening on a **Mass flow** of 1000 kg/h. As the note under it says, "Mass, moles or volume: pick any unit". The unit menu groups every unit under its kind: Mass flow, Molar flow, Volumetric flow and Normal Volumetric Flow for a stream, and Mass, Moles and Volume for a batch. Picking a unit of another kind switches the basis, and the field's label changes to match. Each kind keeps its own number, so nothing is converted across kinds. A rate heats a stream and reports a power; a quantity heats a batch and reports an energy. A volume or volumetric flow needs a density at the inlet conditions, and if none is available it says so and asks for a mass or moles instead.

**Inlet** has **Temperature** (20 °C) and **Pressure** (1.01325 bara) side by side. The pressure is held constant throughout; its ⓘ reminds you that a heater lets the fluid expand rather than building pressure as a sealed vessel does. It is also used to place the boiling point, so water heated at 20 bara is not refused for "boiling at 100 °C" when its real boiling point at that pressure is about 212 °C.

**Find** is a switch. **The duty** shows an **Outlet temperature** field, 120 °C by default, and finds the heat needed to get there. **Outlet temperature** shows a **Duty** field instead and finds the temperature reached. The duty is a power when the amount is a rate and an energy when it is a batch quantity. Enter a negative duty to cool. The duty direction is solved by root-finding the temperature whose enthalpy change matches the duty you gave.

Press **Calculate**, pinned at the bottom of the screen. Editing any input, or changing a unit, clears the answer, and you are back at the inputs.

## What comes back
The results open on their own screen. At the top an **Inputs** strip sums up what was calculated ("Water · 1000 kg/h · 20 °C → 120 °C"), and **Edit** takes you back to the form.

The answer comes first, in a dark card: **Heat duty** for a stream, **Heat required** for a batch, or **Heat removed** when cooling, with a sentence saying what happened to the phase. For example, "Liquid in, gas out: 86 % of it goes into boiling", or "Stays liquid the whole way". Tap the unit beside the number to change it.

Under it the set-up picture comes back, now filled in with the inlet and outlet temperatures, each labelled with its phase, and the duty.

A **Heating curve** (or **Cooling curve**) card plots temperature against the heat added or removed. Flat steps on it are phase changes, and the card says so. When the range crosses a phase change, a bar under the chart splits the duty into its sensible and latent parts, with each part's share in per cent.

Then the values, grouped:

- **Duty:** Heat duty (a stream) or Heat required (a batch). When the range crosses a phase change it is split into *of which sensible* and *of which latent*. **Mean heat capacity (sensible)** is shown for checking a duty by hand.
- **Conditions:** **Initial → final temperature** and **Initial → final phase** on one row each, and a **Melting point** or **Boiling point** line for each transition crossed.
- **Amount:** the same amount every way, whichever basis you entered: mass, moles, and the volume at inlet conditions where a density exists. On a stream they are flows.

Every value with a unit has its own unit menu; changing one changes only that row.

A grey note says the duty is the change in enthalpy at constant pressure, and that a sealed rigid vessel behaves differently. When the phase changes, a second note says the latent heat is included and shown separately. **Solved with:** names the heat-capacity correlations used, and the tabulated latent heats where they applied. **Methods used** at the foot opens a sheet where you can see, and for a single substance change, the heat-capacity method used for each phase; picking another one calculates again. See [Methods and Sources](Methods-and-Sources).

## Duty Runs Out Mid-Transition
If you specify a duty and it runs out part-way through melting or boiling, the temperature simply stops at the transition, because enthalpy jumps there. The result says so in amber, adds a line such as **Fraction vaporised at 100.0 °C** giving how much of the material changed phase, and warns that both phases are present at the end. The heating curve ends part-way along its flat step, at the duty you entered. That matters when you sized for one phase.

A duty larger than the substance can absorb over the range its heat-capacity data covers, or one that runs past a phase change it has no latent heat for, is refused with a message suggesting a smaller duty or a specified outlet temperature.

## Mixtures
A mixture is accepted as long as **no component melts or boils inside the range asked for**. Its duty is then the mole-weighted sum of each component's sensible heat, which is exact for an ideal mixture. A composition entered by mass is converted to moles first, because the duty is per mole of mixture. If any component does change phase in the range, the calculation is refused by name, for example "water boils at 100 °C, inside the range asked for", and suggests keeping the range on one side of it or heating that component on its own, since a mixture changes phase across a range rather than at one point.

## Phase Changes Are Included

Unlike the [Thermo](Thermo-Tab) tab, which refuses a range that crosses a melting or boiling point, this case walks the range in segments — integrating the solid, liquid or gas heat capacity as appropriate — and adds the latent heat at each boundary it crosses.

## Key Relations

```
Q = n·Δh                  duty is the enthalpy change, constant P
Δh = ∫Cp dT + Σ L_tr       sensible part plus each latent heat crossed
```

n is the amount (or flow); Cp is the heat capacity of whichever phase the range is in at that point; L_tr is the latent heat added at each melting or boiling point the range crosses. Given a duty instead of an outlet temperature, the same relation is root-found for the T whose Δh matches it. Heating water from -20 °C to 150 °C gives about 3.13 MJ/kg, of which roughly five sixths is L_tr — melting the ice and boiling the water — rather than the ∫Cp dT term. The duty is reported split into its sensible and latent parts for exactly that reason, and the transition temperatures are shown.

The enthalpy of vaporisation is read at the boiling point rather than at the starting temperature, which matters: water reads 2257 kJ/kg at 100 °C against 2442 kJ/kg at 25 °C.

## Mean Heat Capacity

Cp_mean = (∫Cp dT)/(T₂ − T₁) — reported for checking a duty by hand, and it is the sensible heat divided by the temperature span only. Folding L_tr into it would give a number that looks like a heat capacity, is not one, and is wrong by however much of the duty went into the phase change.

## Limitations

A mixture that stays in one phase across the range is fine (see [Mixtures](#mixtures)), but one whose components melt or boil in it is refused: a mixture boils across a range rather than at a point, so its latent heat cannot be placed at a single boundary. A solid that decomposes rather than melting is refused by name — calcium carbonate calcines to CaO and CO2 rather than turning into a liquid, and the enthalpy of fusion listed against it does not describe anything that happens. Heat capacity correlations extrapolate silently outside their fitted range, so treat a duty far outside ordinary process conditions as indicative.

A handful of common plastics (HDPE, LDPE, polypropylene, PET, PVC) can be entered by name here too, heated over their solid range. None of them has a verified melt-phase model behind it, so a range reaching into or through the melt is refused rather than guessed — real resin properties also vary by grade, which the [Property](Property-Tab) tab's entry for each one says more about.
