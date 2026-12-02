# Train Load Stack Planner

A one-page web app that plans how to load pallets onto a train.

Enter each product's code (last 4 digits of the item code), the order quantity in boxes, and the full pallet size. The planner works out:

- how many stacks each product needs (default 44 stacks per load)
- the bottom pallet and the top (cut layers of 9) for every stack
- full pallets to put down and extra boxes
- what doesn't fit, loaded by priority, with the left-over boxes for the next load

Settings you can change: stacks in load (44), boxes per layer (9), and max boxes per stack (117, also per product).

Click **Download PDF** to save the loading plan.

## Use it

Open `index.html` in any browser, or turn on GitHub Pages for this repository (Settings → Pages → Deploy from branch → `main`, folder `/`).

Everything runs in the browser. Products you enter are kept in that browser only.
