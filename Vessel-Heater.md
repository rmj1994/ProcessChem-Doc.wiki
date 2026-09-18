# Vessel Heater

## About
A sealed rigid vessel is heated or cooled. Finds the resulting pressure, phase and liquid level, and flags the liquid-full overpressure hazard.

## What This Models

A rigid, sealed vessel whose contents are heated or cooled — fire exposure, solar gain, steam-out, loss of cooling, or an ambient swing. The vessel does not vent and does not change volume, so both the total volume and the mass inside are constant and the molar volume is fixed.

## Inputs
The form is grouped Fluid, Vessel, Contents and Heating / cooling.

**Chemical name or formula** takes a substance or a mixture, built the same way as on the [Property](Property-Tab#mixtures) tab. It opens on Propane.

**Vessel volume from** is Direct volume or Dimensions. Direct volume asks for one **Vessel volume**, 1000 L by default. Dimensions asks for:

- **Inside diameter** (1 m) and **Length (tangent to tangent)** (2 m), the straight shell only, excluding the heads.
- **Head type:** 2:1 elliptical, hemispherical or flat. Each head adds π·D³/24, π·D³/12 or nothing to the shell's π·D²·L/4.
- **Orientation:** vertical or horizontal. It is recorded and does not change the volume or pressure here, but it sets how liquid level, wetted area and fill relate, which matters for relief and fire calculations.

A flat-headed vessel needs a non-zero length, or its volume would be zero.

**Contents given as** is Mass or Initial pressure. Give a **Mass in vessel** (100 kg) and the app solves the initial state from it, or give an **Initial pressure** (10 bar) and the mass is back-calculated from the equation of state. **Initial temperature** is 20 °C.

**Specify** chooses the driver: **Final temperature** (80 °C), or **Heat added / removed**, where a positive value adds heat to the contents and a negative one removes it.

Press **Calculate**. Editing any input, or changing a unit, clears the answer.

## What comes back
The results are grouped:

- **Vessel:** the total volume, and for a vessel given by dimensions the shell and the two heads separately. Then the contents' mass and moles.
- **Initial state** and **Final state**, each with Temperature, Pressure, Phase and Vapour fraction ("single phase" if there is only one), and the Liquid volume, Vapour volume and Liquid fill as a percentage of the vessel. Liquid fill turns amber at 99.5 % or more.
- **Energy:** Heat added or Heat removed, and the Pressure rise between the two states.

Amber warnings appear under the values. **LIQUID-FULL** fires when heating removes the vapour space that was there at the start; see [The Liquid-Full Warning](#the-liquid-full-warning). A final pressure above 1000 bara is flagged as far beyond ordinary equipment, with a reminder that the equation of state is being extrapolated. For a mixture, a warning says the liquid and vapour volume split uses bubble- and dew-point molar volumes that sit at different pressures (the temperature glide), so treat it as an approximation. An estimated or extrapolated density is called out too, because the mass in the vessel comes straight from it.

The last line names the equation of state that produced the states.

## Method

Constant volume and constant mass fix the molar volume; the final state then follows from the first law with no work term, in either direction.

## Key Relations

```
V_m = V/n                    fixed, from the constant volume and mass
Q = n·(U₂ − U₁)               final temperature given -> duty found
U₂ = U₁ + Q/n                 duty given -> target U, then T solved
```

V_m is the molar volume, fixed for the whole calculation. Given a final temperature, the final state is a T,V_m flash and the duty follows directly. Given a duty instead, the target internal energy U₂ is known and the final temperature is found by root-finding on that same T,V_m flash.

The two-phase region is handled explicitly rather than left to the equation of state: a plain T,V_m flash inside the saturation dome puts the liquid under tension and returns a negative pressure, so the saturation envelope is checked first and a two-phase state is solved at the vapour fraction x satisfying x·V_m,g + (1−x)·V_m,l = V_m — the fraction that reproduces the vessel's own molar volume.

## The Liquid-Full Warning

When heating drives the vapour fraction to zero, the vessel is liquid-full. Past that point there is no compressible vapour space left, and pressure rises almost vertically with temperature — a few degrees more can mean hundreds of bara. The calculation still reports a number, but it is extremely sensitive to both the temperature and the accuracy of the liquid density, so treat it as an indication that relief is required, not as a design pressure.

## Limitations

The vessel is rigid (no elastic expansion of the shell, which in reality relieves a little of the hydraulic pressure rise), perfectly sealed, and uniform in temperature. Vessel wall heat capacity is not included, so a given duty heats the contents faster than it would in reality. There is no relief device — this is the unrelieved case, which is exactly what you size relief against.
