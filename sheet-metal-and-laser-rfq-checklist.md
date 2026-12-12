# Sheet Metal Fabrication & Standalone Laser Cutting RFQ Checklist

Use this non-confidential checklist before issuing an RFQ so every bidder separates **standalone flat-blank laser cutting** from **formed, hardware-inserted, welded, and coated sheet metal assemblies**. Comparing those two scopes on the same unit-price spreadsheet leads to hidden secondary-operation add-ons after award.

> **Start Non-Confidentially:** Share a non-confidential summary first (process route, material grade and thickness, prototype vs. repeat lot size, finishing expectation, and destination country). Confirm NDA coverage, named manufacturing partner recipients, and controlled transfer arrangements before transmitting proprietary 2D drawings or 3D CAD models.

---

## 1. Scope Split: Standalone Laser Cutting vs. Formed Sheet Metal Fabrication

| Alignment Dimension | Standalone Laser Cutting (Flat Blanks) | Sheet Metal Fabrication (Formed Assemblies) | Target Reference Guide |
| :--- | :--- | :--- | :--- |
| **Governing Drawing & Files** | State exact DXF/DWG flat profile revision, units (mm/inch), and whether kerf compensation is supplier-handled | Agree which file defines the finished geometry if the drawing, model and flat pattern differ. Identify who supplies the bend table and which folded datums matter. | [Laser-Cut Part RFQ Checklist](https://beizhoumetal.com/guides/laser-cutting-rfq-checklist/) |
| **Sheet Grade, Condition & Grain** | Confirm alloy/grade, nominal thickness, protective film if cosmetic, and rolling-grain restriction if nested | State exact temper, bend-direction grain orientation, and mill certificate expectations where required | [Sheet Metal Fabrication Quote Checklist](https://beizhoumetal.com/guides/sheet-metal-quotation/) |
| **Cut-Edge & Deburring Scope** | Clarify oxide removal, dross limits, pierced-hole edge condition, and tumbled vs. manual deburring; flag any self-clinching fastener mounting holes that must stay as specified rather than under a general deburring note | Define sharp-edge breaking on folded enclosures and internal cutouts prior to powder coat or plating | [Sheet Metal Bracket Design Guide](https://beizhoumetal.com/guides/sheet-metal-bracket-design/) |
| **Bending, Hardware & Welding** | Confirm explicitly that bending, countersinking, tapping, and PEM insertion are **excluded**; if another shop installs self-clinching hardware, have that shop confirm fastener and mounting-hole specs before cutting | Itemize bend count, inner bend radius, PEM/rivet nut specs, weld bead dress-up, and fixture needs | [CNC Machining vs. Sheet Metal Fabrication](https://beizhoumetal.com/guides/cnc-vs-sheet-metal/) |
| **Surface Finish & Masking** | Quote raw laser blank vs. primer/passivation separately | Specify powder coat, anodizing, zinc plating, masking zones, threaded ground studs, and color match basis | [Sheet Metal Fabrication Overview](https://beizhoumetal.com/services/sheet-metal-fabrication/) |
| **Inspection & Transit Protection** | Confirm sample flat-profile check vs. material identity documentation | Agree first-article formed-datum checks, weld visual scope, scratch-free interleaving, and pallet packing | [Quality Control & Inspection Coordination](https://beizhoumetal.com/quality-control/) |

---

## 2. Quick Comparison Rule: Normalize Setup Charges Separately

Keep one-time programming, laser nesting setup, press-brake tooling checks, and finishing fixture fees separate from recurring per-piece rates at each quantity break. When a quote skips deburring, hardware installation, or protective interleaving, treat that line as **"to be confirmed"** rather than zero cost.

- Standalone laser cutting service overview: [https://beizhoumetal.com/services/laser-cutting/](https://beizhoumetal.com/services/laser-cutting/)
- Sheet metal fabrication service overview: [https://beizhoumetal.com/services/sheet-metal-fabrication/](https://beizhoumetal.com/services/sheet-metal-fabrication/)

### What should arrive with each enclosure?

If the quote says “hardware included,” will you have to hang the door yourself? Pick the delivery condition you need and ask each bidder to price it on the same basis.

| Delivery condition | What to specify in the RFQ | What to check on receipt |
| --- | --- | --- |
| Shell only | List the holes and cutouts you need for your own hardware. | Check the mounting pattern against the agreed drawing revision. |
| Loose hardware kit | List the parts per enclosure. Ask for one labeled bag per unit or a single kit for the lot. | Count the parts against the packing list before the kits reach assembly. |
| Hardware fitted | Name who supplies each item and who fits it. Agree who checks the finished door after coating. | Check that the door closes and latches as agreed. Count any loose spares separately. |

**Example order**

For 12 enclosures with two hinges and one latch each, the order needs 24 hinges and 12 latches. If all 12 doors arrive fully fitted, those parts are already on the doors. A spare set would be an extra line on the order.

**Sample inquiry**

“Could you quote 12 coated enclosures for delivery to Canada? We’ll supply the latches. Please quote the hinges separately. What would you charge to fit the hinges and latches, then check that each door closes after coating? How would you protect the fitted hardware in transit?”

---

## 3. Copy-Ready Non-Confidential Sheet Metal / Laser RFQ Brief

For a first inquiry, describe the part and share the details you know. You can leave the other fields blank and agree the quote scope later.

```text
Process Route: [Standalone Laser Cutting ONLY / Formed Sheet Metal Fabrication]
Part Description: [BRACKET / ENCLOSURE PANEL / CHASSIS COVER / FLAT BLANK]
File basis, if known: [REVISION AND UNITS]. For the flat profile or finished part, specify which file controls: [FILE AND SCOPE OR TO BE AGREED].
Material & Thickness: [ALLOY / GRADE / CONDITION] — [NOMINAL THICKNESS]
Quantities: Prototype/Sample [QTY] | Initial Lot [QTY] | Annual Estimate [QTY]
Operations Included: [Laser cut only / Bending (bends) / Tapping / Hardware insertion / Welding / Grinding]
Cut edges & hole exceptions, if any: [DEBURRING SCOPE / SELF-CLINCHING OR CRITICAL HOLE EXCEPTIONS]
Downstream owner, if split: [WHO BENDS / INSTALLS HARDWARE / CHECKS FIT, IF HANDED OFF]
Surface finish: [As-cut / Powder coat / Plating / Brushed / Other]. Appearance-critical face, if any: [___].
For coated parts, fill in what applies: appearance reference [___] | specified masking boundary [___] | required check after coating [___].
Inspection Scope: [First-sample dimensional report on key datums / Material record / Edge-break check]
Destination, if known: [CITY / COUNTRY]. Target window: [DATE OR WEEK] for [DISPATCH / ARRIVAL AT DESTINATION].
Freight basis, if using Incoterms®: [RULE] [NAMED PLACE OR PORT], [EDITION]. Please state which transport costs your price includes.

Please itemize one-time programming/tooling setup charges separately from recurring piece prices, and list all excluded secondary steps or minimum coating lot charges before quoting.
Non-confidential summary only; confirm confidential file-transfer arrangements prior to drawing release.
```

Example for a fictional coated cover: “Match the outside face to sample A. Mask the mating strip to the boundary on the drawing. Does the quoted price include checking the thread after coating?”

---

## Maintained By

**Beizhou Metal** (operated for 重庆北舟商贸有限公司 in Chongqing, China) — trading and supply-chain coordination connecting overseas buyers with manufacturing partners across CNC machining, sheet metal fabrication, standalone laser cutting, and metal stamping.

- Non-Confidential Contact & Starter Brief: [https://beizhoumetal.com/contact/](https://beizhoumetal.com/contact/)
- Buyer Guides Hub (25 Checklists): [https://beizhoumetal.com/resources/](https://beizhoumetal.com/resources/)
- Email: [sales@beizhoumetal.com](mailto:sales@beizhoumetal.com) | WhatsApp: [+86 156 8379 1002](https://wa.me/8615683791002)

> *Note: This checklist is a general procurement alignment tool. Material availability, partner routing, inspection plans, and commercial terms require project-specific confirmation.*
