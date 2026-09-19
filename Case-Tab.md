# Case Tab

## About
Real-world scenarios, each with its own inputs and its own answer, instead of one general form.

Pick a case from the **Select a case** dropdown and the form becomes that case's: a vessel being heated asks for its geometry and contents, a fluidized bed asks for the solid and the gas fluidizing it. The ![Open documentation icon](images/open-in-new.svg) icon beside the dropdown opens the selected case's page in your browser, or this page if no case is chosen yet.

These are engineering calculations with hazards attached, so each one flags what it is really for — the liquid-full vessel that gains 2.6 bar per °C, the auto-refrigeration that can embrittle a cylinder wall — rather than only returning a number.

## Cases
- [Heater](Heater) — heats or cools a batch or stream at constant pressure
- [Vessel Heater](Vessel-Heater) — a sealed rigid vessel heated or cooled
- [Fluidized Bed](Fluidized-Bed) — sizes a fluidized bed
- [Heat Exchanger](Heat-Exchanger) — two streams exchanging heat

## How a case form works
Nothing on this tab is a fixed form. Each case declares the inputs it needs, and the tab draws them, grouped under headings such as Fluid, Amount, Inlet and Duty.

- **Choices reshape the form.** Picking "Specify: Duty" shows a duty field and hides the final-temperature one, and choosing a cylindrical or rectangular bed changes which dimensions are asked for. Only the fields that apply are shown.
- **Units follow the [Units](Units-Tab) tab.** Each number field names its unit in its label, and changing a unit converts what is already typed. A few fields carry their own small unit list instead, such as particle size in µm, mm or cm, because a particle size typed in metres invites a lost zero.
- **Chemicals work as they do elsewhere.** A chemical field takes a name, formula, CAS number or synonym and offers matching suggestions as you type. Where a case accepts a mixture, it is built the same way as on the [Property](Property-Tab#mixtures) tab.
- **Some fields explain themselves.** A field with a note beside it carries a ⓘ; tap it for the reasoning behind the input.
- **Lists of rows.** The Fluidized Bed takes up to 6 solids and up to 6 gases, each row with its own inputs. A **+ Add** button under the list adds a row (until the limit is reached) and a remove icon on each row deletes it.

## Results
Tap Calculate and the answer appears under the form, grouped the way the inputs were. A value shown in amber is one the case wants you to look at twice: a bed that is not fluidizing, a vessel that has gone liquid-full, a distributor that will not distribute. Warnings sit below the values, and grey notes under them say how the answer was reached. The last line, "Solved with", names the method or data behind it.

Editing any input, or changing a unit, clears the answer, so a result is never left on screen under inputs that no longer match it.

## Saving your inputs
The **Open**, **Save** and **Reset** buttons sit under the tab heading, and they act on the case you have selected. Save stores that case's inputs under a name of up to 40 characters, up to 25 sets per case; saving under an existing name replaces it. Open lists them, and lets you load, rename or delete each one. Reset puts only the selected case back to its original inputs, and leaves the other cases and your saved sets untouched. Saved sets are kept inside the app and are deleted with it, so to keep a copy safe, use **Save to a file…** in the Save dialog and **Open from a file…** in the Open list. A file holds one case's inputs and opens only when that case is selected; see [Saving and opening](Saving-and-Opening).

What you typed in each case is kept while you switch between cases, and comes back when the app starts, but the tab always opens on the case list rather than inside the last one you used. With no case chosen, the buttons ask you to choose one first.
