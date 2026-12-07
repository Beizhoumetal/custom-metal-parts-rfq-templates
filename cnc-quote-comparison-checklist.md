# Custom CNC Machining Quote Comparison Worksheet

A practical, non-confidential buyer worksheet for comparing custom CNC machining quotations side by side across revision precedence, finishing, masking, inspection evidence, and delivery scope before issuing a purchase order.

> **Start non-confidential:** Share a non-confidential summary first (part family, material alloy/grade, quantity tiers, surface treatment, and destination country). Agree NDA terms, named manufacturing partner recipients, and an appropriate file-transfer channel before sending proprietary CAD models or 2D drawings.

## 1. Six-Row Comparable Quotation Matrix

Put every prospective bidder into the same six rows—record `"excluded"` or `"open question"` explicitly rather than treating silence as included:

| Comparison Row | Confirm Across Every Bidder | Common Hidden Gap |
| :--- | :--- | :--- |
| **1. Drawing & Model Baseline** | Governing drawing revision, units (`mm` / `inch`), and precedence if 2D PDF and 3D STEP differ | Quoting `"latest drawing"` without naming the revision |
| **2. Material & Condition** | Exact alloy/grade, temper or heat-treat condition, stock form, and [required material record](https://beizhoumetal.com/guides/metal-parts-quality-documents/) | Generic labels such as `"aluminum"` or `"stainless steel"` with unapproved substitutions |
| **3. Machining & Secondary Scope** | Deburring, edge-break, thread chasing, hardware insertion, and heat treatment | Assuming secondary operations are included in baseline milling/turning |
| **4. Surface Finish & Masking** | Coating/anodizing spec, cosmetic faces, masking zones, and pre- vs. post-finish inspection of tight bores/threads | Finish build-up shifting critical fit dimensions after inspection |
| **5. Inspection & Sample Evidence** | Critical-to-function features, measurement method (hand gauge vs. CMM), and first-sample vs. batch report format | Requesting `"CMM report"` without naming datums, tolerances, or reporting scope |
| **6. One-Time & Commercial Terms** | Separate setup/fixture charges, unit-price quantity tiers, protective export packing, delivery point, and Incoterms® rule | Comparing a bare blank price against a finished, packed, and inspected offer |

## 2. Clean Total-Cost Comparison Check

[Download the offline two-quote workbook (.xlsx)](https://raw.githubusercontent.com/Beizhoumetal/custom-metal-parts-rfq-templates/main/cnc-quote-comparison.xlsx) and enter the quoted quantity and three-letter currency code for each offer. If the quantity tiers or currencies differ, ask for quotes on the same basis before comparing the totals. Select Yes in the workbook only after both offers match on drawing revision, material grade and condition, machining and secondary operations, finish, inspection, and delivery terms. If one offer omits deburring or proposes a material substitution, ask the supplier to quote the agreed scope before comparing totals.

Enter extra charges as amounts for the whole order. For a minimum invoice charge, confirm what counts toward the minimum and enter only the shortfall in **Other agreed order costs**. Use 0 for an included charge and leave an unknown amount blank. If a charge is quoted as a percentage, confirm the amount in the quote currency before entering it. If a source quote uses a checkbox or TRUE/FALSE field, verify the actual charge before entering a number.

Separate one-time preparation charges from recurring per-part economics:

```text
Comparable project scope = agreed one-time setup or fixture charges
                         + (unit price x quoted accepted quantity)
                         + separately quoted finishing, inspection, packing, and delivery costs
```

*Treat any unquoted line item as **"unknown / to be confirmed"** rather than zero, and keep prototype or annual forecast figures separate from committed purchase quantities.*

## 3. Pre-Finish & Tolerance Alignment Checks

- Reserve tight geometric or dimensional limits for functional interfaces (bearing bores, alignment datums, sealing faces) rather than applying a blanket general tolerance everywhere.
- On coated or anodized aluminum parts, explicitly note on the drawing whether critical bores, shafts, and threads are measured before or after surface treatment and whether masking is required.
- Verify first-article sample acceptance criteria and repeat-order change-notification triggers (revision updates, subcontractor changes, or alloy batch changes) in writing.

## 4. Copy-Ready Non-Confidential CNC Quote Alignment Snippet

For a first inquiry, describe the part and share the details you know. You can leave the other fields blank and agree the quote scope later.

```text
Process: CNC machining (milling / turning)
Part summary: [NON-CONFIDENTIAL PART TYPE / FUNCTION]
Drawing or model, if known: [REVISION AND UNITS]. If the drawing and model differ, use [AGREED DOCUMENT OR TO BE CONFIRMED].
Material & condition: [EXACT ALLOY / TEMPER OR GRADE]
Quantities: [PROTOTYPE QTY / INITIAL BATCH / REPEAT ESTIMATE]
Critical tolerances: [KEY BORES / DATUMS / THREADS]
Finish & masking: [FINISH SPECIFICATION / FEATURES AND MASKING BOUNDARIES, IF REQUIRED]
Measurement stage: [FEATURES CHECKED BEFORE FINISH, AFTER FINISH, OR BOTH]
Surface roughness, if specified: [FUNCTIONAL SURFACE / PARAMETER, VALUE AND UNITS FROM THE DRAWING / BEFORE OR AFTER TREATMENT, IF APPLICABLE]
Inspection scope: [FIRST-SAMPLE REPORT SCOPE VS. PRODUCTION LOT CHECKS]
Destination & timing: [COUNTRY / TARGET DELIVERY WINDOW / INCOTERMS]

Please quote one-time setup or fixture charges separately from unit prices, list all included finishing, inspection, and protective packing, and flag any exclusions or proposed substitutions before we compare offers.
Non-confidential outline only; confirm confidentiality and transfer channel before drawings are sent.
```

## Detailed Buyer Guides & Related References

- [How to Compare Custom CNC Machining Quotes](https://beizhoumetal.com/guides/compare-custom-cnc-machining-quotes/)
- [How Do Tolerance Requirements Affect CNC Machining Cost?](https://beizhoumetal.com/guides/cnc-tolerances-cost/)
- [CNC Machined Parts: How to Agree Inspection and Acceptance](https://beizhoumetal.com/guides/cnc-parts-inspection-acceptance/)
- [Custom Aluminum CNC Machining Parts](https://beizhoumetal.com/materials/aluminum-cnc-machining/)
- [CNC Machining Sourcing Overview](https://beizhoumetal.com/services/cnc-machining/)
- [Plain-Text First-Contact Project Brief](./first-contact-rfq-brief.txt)

## Maintained By

**Beizhou Metal** (operated for 重庆北舟商贸有限公司 in Chongqing, China) — trading and supply-chain coordination helping overseas buyers align drawing-led sourcing, partner review, and quotation scope in China.

- Contact & RFQ Brief: [https://beizhoumetal.com/contact/](https://beizhoumetal.com/contact/)
- Email: [sales@beizhoumetal.com](mailto:sales@beizhoumetal.com) | WhatsApp: [+86 156 8379 1002](https://wa.me/8615683791002)

> *Note: This worksheet is a general procurement planning aid. Feasibility, supplier routing, inspection methods, and commercial terms require project-specific confirmation.*
