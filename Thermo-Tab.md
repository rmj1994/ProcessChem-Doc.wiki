# Thermo Tab

## About
Four ways of asking what happens to a substance, chosen from the **Select a mode** dropdown. The ![Open documentation icon](images/open-in-new.svg) icon beside it opens the selected mode's page in your browser, or this page if no mode is chosen yet.

**[Phase Equilibrium](Phase-Equilibrium) / Flash** — one chemical changing state: heated, cooled, compressed, expanded or throttled. Give the amount as a quantity for a sealed vessel or as a rate for a flowing stream, and the basis decides which. Finds the final state with the heat and work.

**[Chemical Equilibrium](Chemical-Equilibrium) / Minimize Gibbs** — a feed left to find its own minimum. You name the components; the app lists every compound their elements could form, you tick which may take part, and it finds the composition with the lowest total Gibbs energy. This is the mode for calcination, combustion products or ore reduction, where you do not already know what forms.

**[Reaction](Reaction)** — a reaction you already know. Name the reactants and products and the app balances the equation itself, applies your excess and conversion, and reports the full material balance with ΔH, ΔG and K.

**[Electrochemical Reaction](Electrochemical-Reaction)** — the same reaction, driven by electricity or driving it. Adds the electrons transferred, the cell voltage, the electrical energy, the heat and, for a flow, the current of a monopolar or bipolar stack.

The difference between Chemical Equilibrium and Reaction is who decides the products: Chemical Equilibrium works them out, Reaction takes them from you.

## Choosing a mode
The tab opens on the overview with no mode selected. Pick one from the dropdown and its form appears below. Every mode is built once and kept, so switching between them never loses what you typed in another.

Changing a unit on the [Units](Units-Tab) tab converts the values in every mode, including the ones not on screen, so a mode you return to is already in the right units.

## Results
Every mode shows its answer under a Calculate button. Editing any input clears the answer, so a result is never left on screen under inputs that no longer match it. A wrong or unreadable input is reported in a red "Error:" banner naming the field, and amber banners under a result are caveats worth reading: a phase-change warning, an extrapolated correlation, a mixture model's limits.

## Mixtures and chemical names
Wherever a mode asks for a chemical, it takes what the Property tab takes: a name, formula, CAS number or synonym, with matching suggestions as you type. Where a mode accepts a mixture, it is built the same way as on the [Property](Property-Tab#mixtures) tab.

## Saving your inputs
The **Open**, **Save** and **Reset** buttons sit under the tab heading, and they act on the mode you have selected, not on the whole tab. Save stores that mode's inputs under a name of up to 40 characters, up to 25 sets per mode; saving under an existing name replaces it. Open lists that mode's sets, and lets you load, rename or delete each one. Reset returns only the selected mode to its original inputs, so resetting Reaction leaves Phase Equilibrium as you left it, and it leaves your saved sets untouched. Saved sets are kept inside the app and are deleted with it, so to keep a copy safe, use **Save to a file…** in the Save dialog and **Open from a file…** in the Open list. A file holds one mode's inputs and opens only when that mode is selected; see [Saving and opening](Saving-and-Opening).

The values in each mode come back when the app starts, but the tab itself always opens on the overview. Choosing a mode reveals a form with your saved values already in it. With no mode chosen, the buttons ask you to choose a calculation first.
