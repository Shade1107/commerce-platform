# Business Requirements

## 1. Document Purpose

This document describes the business requirements and agreed operational rules for the Commerce and Inventory Management System.

It is the source of truth for confirmed business requirements. Database structures and technical implementation must support these requirements without silently changing business behavior.

Requirements are classified as:

- **Confirmed:** Agreed business behavior or scope.
- **Proposed:** A suggested approach that has not been finalized.
- **Unresolved:** A question requiring further discussion or clarification.

---

## 2. Business Overview

The system is being developed for a single Myanmar-based online retail business.

The business currently sells products through Facebook advertisements and Messenger conversations. Staff manually communicate with customers, record orders, manage purchases, track inventory and arrange deliveries.

The initial system will replace these manual management processes with an internal administration interface.

### 2.1 Business Characteristics

- The business primarily operates in Myanmar.
- Products are purchased from Chinese shopping platforms.
- Supplier payments are made in CNY through WeChat Pay, funded through AYA Bank.
- Products are transported from China to Yangon through a logistics provider.
- Customers place orders through Facebook and Messenger.
- Deliveries are handled by third-party courier services, including Royal Express.
- Customers may pay in advance or through Cash on Delivery (COD).
- The business currently operates with one physical inventory location in Yangon.

---

## 3. MVP Scope

### 3.1 Included

The MVP will support:

- Product categories and product management.
- Product options and variants.
- Inventory management and stock adjustments.
- Inventory valuation using perpetual Weighted Average Cost (WAC).
- Purchase batch recording.
- Purchase discount and additional purchase expense allocation.
- Shipment management and transportation cost allocation.
- Partial shipment receiving.
- Customer records.
- Sales and sales items.
- Prepaid and COD payment tracking.
- Delivery information and delivery status.
- Basic operating expense records.
- Inventory history and daily stock snapshots.

###

###

###

### 3.2 Excluded from the MVP

The following features are outside the initial scope unless explicitly approved:

- Customer accounts and customer authentication.
- Public customer-facing storefront.
- Online shopping cart and customer checkout.
- Full accounting system.
- Complex courier COD remittance reconciliation.
- Multiple packages or multiple delivery records per sale.
- Automated supplier integrations.
- Automated logistics-provider integrations.
- Multi-warehouse operational workflows.
- Features that have no current business requirement.

The database design may accommodate future expansion where doing so does not introduce unnecessary complexity into the MVP.

---

## 4. Product Catalog

### 4.1 Product Categories

**Confirmed**

- Each product belongs to one category.
- Categories are used to organize products.
- Nested categories and multiple categories per product are not required for the MVP.

### 4.2 Product Options and Variants

**Confirmed**

Products may have different characteristics, such as:

- Size
- Color
- Model
- Design
- Material

The available options depend on the product.

For example, a watch may have Color and Model options, while a shirt may have Size and Color options.

Business rules:

- Categories can suggest commonly used options.
- Staff can choose which options apply to an individual product.
- Option values belong to individual products rather than being globally shared values.
- A product variant represents one combination of selected option values.
- Duplicate combinations of option values must not be created for the same product.
- SKU is optional.
- A product has a default selling price.
- A variant may override the product's default selling price.
- The effective selling price is the variant override when available; otherwise, it is the product default.
- The actual selling price must be recorded when a sale is made.

### 4.3 Product Weight

**Confirmed**

- Products have an estimated unit weight.
- The default weight is shared by all variants of a product in the MVP.
- Staff can weigh multiple identical products together and enter the quantity weighed and total weight.
- The system can calculate estimated unit weight from those values.

Example:

20 watches weigh 10 kg.

Estimated unit weight:

10 kg / 20 = 0.5 kg per watch.

Product weight is used for transportation cost allocation. It is not the same as the logistics provider's shipment chargeable weight.

Historical purchase and shipment cost allocations must not silently change when a product's default weight is updated.

**Unresolved**

- Whether product weight should include individual packaging.

---

## 5. Purchasing

### 5.1 Purchase Batches

**Confirmed**

A purchase batch represents one supplier checkout or purchasing transaction.

- One purchase batch can contain multiple purchase items.
- Each purchase item identifies a product variant, quantity and purchase price.
- A purchase batch can be received separately from other batches, even if they arrive on the same day.
- A purchase batch may be received partially.
- The system must distinguish purchased quantities from received quantities.

### 5.2 Purchase Currency and Payment

**Confirmed**

Supplier purchases are made in CNY.

The business funds WeChat Pay through AYA Bank using MMK.

The system should preserve:

- Original CNY purchase amounts.
- Actual MMK amount debited for the goods payment.
- Bank quoted exchange rate when available.
- Additional purchase expenses recorded separately from the goods payment.

The actual MMK payment and original CNY amount represent two sides of the same goods payment. They must not be added together as separate costs.

The effective exchange rate can be calculated from the actual MMK goods payment and the corresponding net CNY goods amount.

### 5.3 Purchase Discounts

**Confirmed**

Two discount scopes are supported:

1. Item-specific discount.
2. Purchase-batch-wide discount.

Item discounts are recorded against individual purchase items.

Batch-wide discounts are recorded once against the purchase batch and allocated across eligible purchase items.

The agreed allocation approach is proportional allocation based on each item's value after item-specific discounts.

The system must preserve the actual discount amounts and allocated results.

The MVP does not require a configurable coupon engine.

### 5.4 Additional Purchase Expenses

**Confirmed**

Additional purchase-related expenses may include:

- Bank service fees.
- Purchase-related taxes.
- Other additional charges associated with the purchase.

The business wants to record one combined additional purchase expense amount in MMK for each purchase batch.

The system should:

- Keep this amount separate from the goods payment.
- Allocate it across purchase items proportionally to their net CNY purchase costs.
- Include allocated expenses in acquisition cost calculations.

Do not create unnecessary expense categories or separate expense records for individual purchase fees in the MVP.

### 5.5 Purchase Cost Calculation

The acquisition cost of a purchase item includes:

1. Its net goods cost after applicable discounts, converted to MMK using the actual goods payment.
2. Its allocated additional purchase expenses.

The total allocated purchase costs must reconcile with the original purchase totals.

Rounding differences must be handled deterministically so that allocated amounts reconcile exactly to the source amounts.

---

## 6. Shipment and Transportation

### 6.1 Shipment Concept

**Confirmed**

A shipment represents a group of goods transported from China toward Yangon.

The shipment represents the overall transportation process, not an individual transportation leg.

The typical route is:

China → Muse → Mandalay → Yangon.

However, the route must not be hardcoded.

Business rules:

- One shipment can contain goods from multiple purchase batches.
- One purchase item can be divided across multiple shipments.
- Shipment items record the quantity assigned to each shipment.
- Total quantities assigned to shipments must not exceed the purchased quantity.

### 6.2 Shipment Weight

**Confirmed**

The logistics provider reports a total shipment weight.

The business uses the provider's chargeable weight and may negotiate it when the reported weight differs significantly from expectations.

The system should preserve:

- Provider-reported weight.
- Final agreed weight.

Product estimated weight and provider-reported shipment weight serve different purposes and must remain separate.

### 6.3 Shipment Transportation Expense

**Confirmed**

The business records one combined transportation expense amount in MMK for the entire shipment.

The MVP does not need:

- Separate transportation expenses for each route leg.
- Separate shipment expense records.
- Different currencies or exchange rates for shipment transportation expenses.

Transportation expenses are allocated to shipment items based on estimated product weight multiplied by shipped quantity.

Conceptually:

Item transportation allocation =

(Item estimated total weight / Total estimated shipment item weight) × Total shipment transportation expense.

Example:

| Product   | Quantity | Unit Weight | Total Weight |
| --------- | -------: | ----------: | -----------: |
| Watches   |       20 |      0.5 kg |        10 kg |
| Bags      |        5 |        1 kg |         5 kg |
| Shoes     |       10 |      0.8 kg |         8 kg |
| **Total** |          |             |    **23 kg** |

If the shipment transportation expense is 46,000 MMK:

- Watches: 20,000 MMK.
- Bags: 10,000 MMK.
- Shoes: 16,000 MMK.

The allocated amounts must reconcile with the shipment's total transportation expense.

### 6.4 Shipment Cost Confirmation

**Confirmed**

The provider supplies the transportation cost and final agreed weight at the beginning of the delivery process.

The business does not normally receive goods before these details are finalized.

Therefore:

- A shipment begins in a draft state.
- Its transportation cost and agreed weight must be confirmed before goods can be received.
- Only confirmed shipments can contribute goods to inventory.

Unexpected additional charges after confirmation may be recorded as operating expenses under the current MVP approach.

---

## 7. Receiving and Inventory

### 7.1 Receiving Goods

**Confirmed**

Goods in transit are not considered available inventory.

Only goods physically received in Yangon become inventory.

Business rules:

- A stock receipt belongs to one purchase batch.
- Different purchase batches are received independently.
- A purchase batch may have multiple receiving events.
- Partial receiving is supported.
- A receipt must reference goods assigned to a shipment.
- The total received quantity must not exceed the shipped quantity.
- Goods that have not arrived remain in transit and must not be included in available stock.

### 7.2 Landed Acquisition Cost

The inventory value of received goods includes:

- Allocated purchase cost.
- Allocated shipment transportation cost.

Example:

A purchase item contains 20 units.

- Total purchase cost: 100,000 MMK.
- Purchase cost per unit: 5,000 MMK.
- Shipment allocation for those 20 units: 12,000 MMK.
- Shipment cost per unit: 600 MMK.

The landed acquisition cost per unit is 5,600 MMK.

If only five units are received:

5 × 5,600 = 28,000 MMK inventory value.

Only the five physically received units enter inventory. The remaining quantity stays in transit.

Historical allocations must remain stable when receiving happens in multiple stages.

### 7.3 Inventory Locations

**Confirmed**

- The business currently operates one inventory location: the Yangon shop.
- The system should support multiple locations in its underlying design.
- Full multi-location operational workflows are not required for the MVP.

### 7.4 Inventory Movements

The system must maintain a history of stock changes.

Supported movement reasons include:

- Purchase receipt.
- Sale.
- Damage or loss.
- Resalable customer return.
- Positive stock adjustment.
- Negative stock adjustment.

Business rules:

- Every inventory change must be recorded.
- Stock movement history must not be silently overwritten.
- Corrections must be made through compensating movements.
- Normal sales must not produce negative inventory.
- Inventory changes and current stock balances must be updated atomically.
- Stock adjustments require a reason.
- Inactive locations must not accept new stock movements, while historical records remain available.

### 7.5 Stock Actions

**Confirmed**

A unified stock action model supports:

- Adjustment increase.
- Adjustment decrease.
- Stock transfer.

Each action can contain multiple affected product variants.

For an adjustment, the action identifies the affected location.

For a transfer, the action identifies both the source and destination locations.

Transfers must preserve total inventory value. They are supported as a future capability, not an MVP operational requirement.

### 7.6 Inventory Valuation

**Confirmed**

The business uses perpetual Weighted Average Cost (WAC).

The average cost is maintained per product variant and inventory location.

When new goods are received:

New average unit cost =

(Existing inventory value + Received inventory value) / (Existing quantity + Received quantity).

When goods are sold:

- The current average unit cost is used to value the outgoing stock.
- The unit cost is recorded on the sale item.
- Future purchases must not change the historical cost of an existing sale.

For damaged or lost goods:

- Use the current average unit cost at the time of adjustment.
- Record the unit cost used for the adjustment.

For resalable customer returns:

- Restore inventory using the original cost recorded on the original sale item.
- Recalculate WAC after adding the returned inventory value.

Damaged or unsellable returned goods must not increase sellable inventory.

### 7.7 Current Stock and Reorder Levels

**Confirmed**

The system maintains current stock balances for efficient inventory queries.

Reorder levels are configured per product variant and location.

The current stock balance is maintained through inventory movements rather than manually overwritten.

### 7.8 Daily Stock Snapshots

**Confirmed**

The system records daily closing inventory snapshots.

Each snapshot preserves:

- Snapshot date.
- Product variant.
- Inventory location.
- Closing quantity.
- Closing inventory value.
- Average unit cost.

The intended snapshot time is approximately 11:59 PM in the Asia/Yangon business timezone.

Snapshot generation must be retry-safe and must preserve a consistent closing point even when stock movements occur around midnight.

Daily snapshots are for historical reporting, not live stock availability.

---

## 8. Customers

**Confirmed**

Customer records are maintained internally by staff.

The MVP does not provide customer accounts or customer login.

Customer information may include:

- Customer name.
- Phone number.
- Delivery address.
- Notes.

Business rules:

- Phone numbers are useful for identifying and contacting customers.
- Phone numbers are not guaranteed to be unique.
- A customer may place multiple orders.
- Customer information is managed by staff through the administration interface.

---

## 9. Sales

### 9.1 Creating and Confirming Sales

**Confirmed**

A sale represents a customer order.

Staff create sales manually based on customer conversations.

Creating a sale does not automatically deduct inventory.

Inventory is deducted when staff confirm the order.

On confirmation:

- Stock availability must be checked.
- The required inventory must be deducted.
- The stock movement and sale confirmation must be handled consistently.
- The sale records the selling price and unit cost used at the time of the transaction.

Normal sales must not produce negative inventory, including when multiple users attempt to sell the same stock concurrently.

### 9.2 Sale Items

Each sale item records:

- Product variant.
- Quantity.
- Actual selling price.
- Applicable discount.
- Historical unit acquisition cost.

The historical cost snapshot is necessary for calculating profit and must not change when future purchases alter WAC.

### 9.3 Sale Cancellation

A sale that has already been confirmed may need to be cancelled.

Cancellation must restore inventory through a compensating stock movement rather than deleting or silently editing the original sale movement.

The exact cancellation and return workflows should be defined during detailed sales design.

---

## 10. Payments

### 10.1 Payment Types

**Confirmed**

The business supports:

- Prepaid payments.
- Cash on Delivery (COD).

A customer may make multiple payment events for one sale, including partial payments.

A separate payment record is maintained for each payment event.

### 10.2 COD Collection

COD collection is treated as a payment event associated with the sale.

The MVP should track:

- Expected COD amount.
- Actual amount collected when known.
- Payment date.
- Payment status.

The business currently uses Royal Express, but its detailed remittance process has not been fully established.

The MVP will track pending COD collections and actual amounts received by the business.

Complex courier remittance batch reconciliation is deferred.

### 10.3 Delivery Fee and Product Revenue

Customer delivery fees must remain distinguishable from product revenue.

The courier may collect both product payment and delivery fees from the customer.

The business should not treat customer delivery fees as product sales revenue.

---

## 11. Delivery

**Confirmed**

The MVP supports one delivery record per sale.

Delivery information may include:

- Courier name.
- Tracking number.
- Delivery status.
- Actual courier fee.
- Customer delivery fee.
- Shipping date.
- Delivery date.
- Notes.

Delivery statuses may include:

- Pending.
- Shipped.
- Delivered.
- Failed.
- Returned.

Sale status and delivery status are separate concepts.

The delivery process does not determine whether a sale exists or whether its stock has already been deducted.

### 11.1 Delivery Expenses

Customer delivery fees are normally paid by the customer and are not shop revenue.

If a failed delivery creates an expense paid by the shop, that expense should be recorded as an operating expense.

Returned products must follow the inventory return process.

Multiple delivery attempts and multiple packages per sale are outside the MVP scope.

---

## 12. Operating Expenses

**Confirmed**

The business has relatively small operating expenses.

Examples include:

- Packaging materials.
- Tape and other packing supplies.
- Shop supplies.
- Shop-paid failed delivery expenses.

The system should provide basic operating expense recording.

Operating expenses are separate from purchase acquisition costs.

The MVP is not intended to become a full accounting system.

---

## 13. Business Timezone and Currency

### 13.1 Timezone

**Confirmed**

- Business timezone: Asia/Yangon.
- Event timestamps are stored consistently in UTC.
- Business-facing dates and times are interpreted and displayed using Asia/Yangon.
- Date-only business records, such as daily stock snapshot dates, are not treated as timestamps.

### 13.2 Currency

The main business currency is MMK.

CNY is used for supplier purchases.

The system must preserve original CNY amounts and actual MMK payment amounts where applicable.

Financial calculations must use decimal arithmetic rather than floating-point arithmetic.

---

## 14. Unresolved Business Questions

These questions must not be treated as confirmed requirements until discussed.

| Topic                 | Unresolved question                                                                    |
| --------------------- | -------------------------------------------------------------------------------------- |
| Product weight        | Does estimated unit weight include packaging?                                          |
| Supplier replacements | How should free supplier replacements affect purchase cost and inventory?              |
| Damaged returns       | What is the complete workflow for returned products that cannot be resold?             |
| COD remittance        | What is the exact Royal Express remittance and reconciliation process?                 |
| Staff authentication  | How should staff authenticate and what permissions are needed?                         |
| Delivery fees         | At what stage are actual courier fees known and recorded?                              |
| Sale cancellation     | What statuses and rules should apply before and after order confirmation?              |
| Purchase payment      | Are there cases where a single purchase batch has multiple goods-payment transactions? |

These questions should be resolved when their corresponding features are designed. They should not block unrelated development work.

---

## 15. General Business Integrity Rules

The following rules apply throughout the system:

1. Historical purchase, sale and inventory values must be preserved.
2. Goods in transit must not be treated as available inventory.
3. Only physically received goods increase inventory.
4. Stock changes must have traceable movement records.
5. Normal sales must not create negative inventory.
6. Purchase and shipment cost allocations must reconcile to their original totals.
7. CNY goods payments and their MMK equivalents must not be double-counted.
8. Additional purchase expenses must be distinguishable from goods payments.
9. Product revenue must be distinguishable from customer delivery fees.
10. Historical sale costs must not change when future inventory purchases occur.
11. Business rules must not be silently changed for technical convenience.

---

## 16. Document Maintenance

This document should be updated whenever a business requirement is discussed and approved.

When changing a requirement:

- Explain the reason for the change.
- Identify affected workflows and data.
- Update the relevant documentation.
- Preserve unresolved questions until explicitly decided.

Do not treat a proposed technical implementation as an approved business requirement.
