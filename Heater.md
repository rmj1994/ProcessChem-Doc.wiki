# Heater

## About
Heats or cools a batch or a stream at constant pressure. Give a final temperature and it finds the duty, or give a duty and it finds the temperature reached — melting and boiling included.

## What This Models

A heater or cooler at constant pressure: an exchanger, a steam coil, a trim cooler. The fluid is free to expand as it warms, so the energy that matters is its enthalpy.

That is what separates this from the [Vessel Heater](Vessel-Heater) case. A sealed rigid vessel cannot expand, so heating it raises its pressure and the energy that matters is internal energy instead. Use this one for anything flowing through equipment or held at atmospheric pressure; use Vessel Heater for a closed cylinder or drum.

## Inputs
The form is grouped Fluid, Amount, Inlet and Duty.

**Chemical name or formula** takes a substance or a mixture, built the same way as on the [Property](Property-Tab#mixtures) tab. It opens on Water. Air and the refrigerant blends have no heat-capacity data on record here, and are refused.

**Amount as** offers seven bases: Mass, Moles and Volume for a batch, and Mass flow, Molar flow, Volumetric flow and Normal Volumetric Flow for a stream. Its ⓘ says the same thing: a quantity heats a batch and reports an energy, a rate heats a stream and reports a power. It opens on a mass flow of 1000 kg/h. A volume or volumetric flow needs a density at the inlet conditions, and if none is available it says so and asks for a mass or moles instead.

**Initial temperature** (20 °C) and **Pressure** (1.01325 bar). The pressure is held constant throughout; the ⓘ reminds you that a heater lets the fluid expand rather than building pressure as a sealed vessel does. It is also used to place the boiling point, so water heated at 20 bara is not refused for "boiling at 100 °C" when its real boiling point at that pressure is about 212 °C.

**Specify** chooses the direction. "Final temperature — find the duty" shows a **Final temperature** field, 120 °C by default. "Duty — find the final temperature" shows a duty field instead: **Heat added (negative to cool)** in an energy unit for a batch, or **Heat duty (negative to cool)** in a power unit for a stream. Only the field that applies is shown. The duty direction is solved by root-finding the temperature whose enthalpy change matches the duty you gave.

Press **Calculate**. Editing any input, or changing a unit, clears the answer.

## What comes back
The results are grouped:

- **Duty:** Heat required (a batch) or Heat duty (a stream). When the range crosses a phase change it is split into *of which sensible* and *of which latent*. **Mean heat capacity (sensible)** is shown for checking a duty by hand.
- **Conditions:** the initial and final temperature, the initial and final phase, and a **Melting point** or **Boiling point** line for each transition crossed.
- **Amount:** the same amount every way, whichever basis you entered: mass, moles, and the volume at inlet conditions where a density exists. On a stream they read per hour.

A grey note says the duty is the change in enthalpy at constant pressure, and, when the phase changes, that the latent heat is included and shown separately. The last line names the heat-capacity correlations used, and the tabulated latent heats where they applied.

## Duty Runs Out Mid-Transition
If you specify a duty and it runs out part-way through melting or boiling, the temperature simply stops at the transition, because enthalpy jumps there. The result says so in amber, adds a line such as **Fraction vaporised at 100.0 °C** giving how much of the material changed phase, and warns that both phases are present at the end. That matters when you sized for one phase.

A duty larger than the substance can absorb over the range its heat-capacity data covers, or one that runs past a phase change it has no latent heat for, is refused with a message suggesting a smaller duty or a specified final temperature.

## Mixtures
A mixture is accepted as long as **no component melts or boils inside the range asked for**. Its duty is then the mole-weighted sum of each component's sensible heat, which is exact for an ideal mixture. A composition entered by mass is converted to moles first, because the duty is per mole of mixture. If any component does change phase in the range, the calculation is refused by name, for example "water boils at 100 °C, inside the range asked for", and suggests keeping the range on one side of it or heating that component on its own, since a mixture changes phase across a range rather than at one point.

## Phase Changes Are Included

Unlike the [Thermo](Thermo-Tab) tab, which refuses a range that crosses a melting or boiling point, this case walks the range in segments — integrating the solid, liquid or gas heat capacity as appropriate — and adds the latent heat at each boundary it crosses.

## Key Relations

```
Q = n·Δh                  duty is the enthalpy change, constant P
Δh = ∫Cp dT + Σ L_tr       sensible part plus each latent heat crossed
```

n is the amount (or flow); Cp is the heat capacity of whichever phase the range is in at that point; L_tr is the latent heat added at each melting or boiling point the range crosses. Given a duty instead of a final temperature, the same relation is root-found for the T whose Δh matches it. Heating water from -20 °C to 150 °C gives about 3.13 MJ/kg, of which roughly five sixths is L_tr — melting the ice and boiling the water — rather than the ∫Cp dT term. The duty is reported split into its sensible and latent parts for exactly that reason, and the transition temperatures are shown.

The enthalpy of vaporisation is read at the boiling point rather than at the starting temperature, which matters: water reads 2257 kJ/kg at 100 °C against 2442 kJ/kg at 25 °C.

## Mean Heat Capacity

Cp_mean = (∫Cp dT)/(T₂ − T₁) — reported for checking a duty by hand, and it is the sensible heat divided by the temperature span only. Folding L_tr into it would give a number that looks like a heat capacity, is not one, and is wrong by however much of the duty went into the phase change.

## Limitations

A mixture that stays in one phase across the range is fine (see [Mixtures](#mixtures)), but one whose components melt or boil in it is refused: a mixture boils across a range rather than at a point, so its latent heat cannot be placed at a single boundary. A solid that decomposes rather than melting is refused by name — calcium carbonate calcines to CaO and CO2 rather than turning into a liquid, and the enthalpy of fusion listed against it does not describe anything that happens. Heat capacity correlations extrapolate silently outside their fitted range, so treat a duty far outside ordinary process conditions as indicative.

A handful of common plastics (HDPE, LDPE, polypropylene, PET, PVC) can be entered by name here too, heated over their solid range. None of them has a verified melt-phase model behind it, so a range reaching into or through the melt is refused rather than guessed — real resin properties also vary by grade, which the [Property](Property-Tab) tab's entry for each one says more about.
