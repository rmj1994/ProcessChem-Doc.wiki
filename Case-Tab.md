# Case Tab

## About
Real-world scenarios, each with its own inputs and its own answer, instead of one general form.

![Cases](images/screens/case-list.jpg) ![Inputs](images/screens/heater-inputs.jpg)

Pick a case from the **All cases** list and the form becomes that case's: a vessel being heated asks for its geometry and contents, a fluidized bed asks for the solid and the gas fluidizing it. The **Docs ↗** pill in the header opens the page for the case you are in, or this page from the list.

These are engineering calculations with hazards attached, so each one flags what it is really for — the liquid-full vessel that gains 2.6 bar per °C, the auto-refrigeration that can embrittle a cylinder wall — rather than only returning a number.

## Cases
- [Heater](Heater): "Heat or cool a stream, a batch or a sealed vessel: duty, outlet temperature, pressure rise"
- [Fluidized Bed](Fluidized-Bed): "Fluidization window, pressure drop, freeboard and reaction"
- [Heat Exchanger](Heat-Exchanger): "Two streams, one duty: outlet temperatures and approach"
- [Reactor](Reactor): "Plug flow, mixed flow or batch: size or conversion from the kinetics"

The tab opens on this list, one card per case. Once you have calculated a case, a **Continue** card above the list takes you straight back to it, with a line summing up the inputs and the answer. Tap a case and its inputs open, with the case's name in the header and a **‹** back arrow that returns to the list. Tapping the **Case** tab again also steps back one screen at a time: from a result to its inputs, and from the inputs to the list.

## How a case form works
Nothing on this tab is a fixed form. Each case declares the inputs it needs, and the tab draws them.

- **A Set-up picture comes first.** It shows the equipment labelled with your own numbers, such as the Heater's inlet and outlet temperatures or the bed height, distributor and gas of a fluidized bed.
- **Inputs are grouped in cards**, under headings such as Fluid, Amount, Inlet and Find. The Heat Exchanger's two streams are marked **HOT** and **COLD**. Groups you rarely need, such as the Fluidized Bed's **Bed density**, **Distributor** and **Freeboard**, open folded, with a line saying what they are set to; tap one to open it.
- **Choices reshape the form.** A choice is a switch or a row of chips rather than a dropdown. Picking **Outlet temperature** under the Heater's **Find** asks for a duty instead of an outlet temperature, and choosing a **Round** or **Rectangular** bed changes which dimensions are asked for. Only the fields that apply are shown.
- **Each number field has its own unit menu.** The unit starts on the one chosen on the [Units](Units-Tab) tab and follows that tab until you pick another in the field itself; from then on that field keeps its own unit, and the choice is saved with the case. Changing a field's unit converts what is already typed.
- **Chemicals work as they do elsewhere.** A chemical field takes a name, formula, CAS number or synonym and offers matching suggestions as you type. Where a case accepts a mixture, the **Single substance** / **Mixture** switch and the mixture rows work as on the [Property](Property-Tab#mixtures) tab. In the Heater (also with a sealed vessel) and the Heat Exchanger a mixture can also be given as each component's own amount.
- **Some fields explain themselves.** A field with a note carries a ⓘ beside its label; tap it for the reasoning behind the input.
- **Lists are summary rows.** The Fluidized Bed takes up to 6 solids and up to 6 fluidizing gases. Each is shown as one row, such as "Calcium carbonate · 200 µm · sphericity 0.86 · 100 % of the bed"; tap it to edit that solid or gas in a sheet, which also has **Remove this solid** (or gas) while more than one is left. **+ Add solid** and **+ Add fluidizing gas** add a row and open it, until the limit is reached.

**Calculate** is pinned at the bottom of the screen.

## Results
The answer opens on its own results screen:

- An **Inputs** strip repeats what was calculated, such as "Water · 1000 kg/h · 20 °C → 120 °C". **Edit** goes back to the inputs.
- A headline card gives the answer first, such as the heat duty, with a sentence saying what happened: "Liquid in, gas out: 86 % of it goes into boiling".
- A picture of the result follows where the case has one, then tiles for the next most important values and, where the case has them, charts such as the Heater's heating curve, the Heat Exchanger's temperature profiles or the Fluidized Bed's operating window.
- The rest of the values are rows in cards, grouped the way the inputs were. The Fluidized Bed gathers its groups under **All results**, each folded until you open it.
- Grey notes say how the answer was reached, and amber banners carry the warnings. The last line, "Solved with", names the method or data behind the answer.
- In the Heater and the Heat Exchanger, **Methods used** at the foot opens a sheet listing the methods behind the result (the heat-capacity correlations, or, for a sealed vessel, the equation of state) and lets you pick another where there is a choice; the case is then calculated again. See [Methods and sources](Methods-and-Sources).

A value shown in amber is one the case wants you to look at twice: a bed that is not fluidizing, a vessel that has gone liquid-full, a distributor that will not distribute. Every value shows its unit beside it; tap the unit to see that value in another unit. The change applies to that one value while the app is open, never to the Units tab.

Editing any input clears the answer, and changing a unit on the Units tab sends the case back to its inputs, so a result is never left on screen under inputs that no longer match it. A wrong or unreadable input is reported in a red "Error:" banner on the inputs screen.

## Saving your inputs
The **⋯** menu in the header acts on the case you are in. **Save…** stores that case's inputs under a name of up to 40 characters, up to 25 sets per case, either **In the app** or in **Files / iCloud** as a file; saving under an existing name replaces it. The case's sets saved in the app are listed under **Recent** at the top of the menu, and **Open a saved set…** lists them all. **Reset this case to defaults** puts only that case back to its original inputs, and leaves the other cases and your saved sets untouched. A file holds one case's inputs and opens in that case from anywhere in the app; see [Saving and opening](Saving-and-Opening).

What you typed in each case is kept while you switch between cases, and comes back when the app starts, but the tab always opens on the case list rather than inside the last one you used. On the list there is no case to save, so **Save…** asks you to choose a calculation first; **Open a saved set…** lists the saved cases and takes you to the case of the one you open; while **Reset this case to defaults** puts every case back to its original inputs.
