# n8n Shopify Order Notification Workflow (Quantity-Based Routing)

An n8n workflow that routes order notifications based on item quantity (`quantity > 1` vs. standard orders) and sends a formatted email notification via the Gmail node.

> **Note:** This workflow currently uses a **`Mock Order Data`** node (`order_id`, `customer_name`, `customer_email`, `product_name`, `quantity`, `total`) for repeatable testing and portfolio demonstration. Replace or connect live Shopify order data when moving to production.

---

## Background & Business Value

Merchants and fulfillment teams often want order notifications distinguished by order size—for example, flagging multi-item orders (`quantity > 1`) separately from standard single-item orders (`quantity = 1`).

- **Automated message formatting:** Builds a consistent plain-text `notification_message` and dynamic subject (`New Shopify Order #<order_id>`) without manual copy-pasting.
- **Clear quantity routing:** Splits execution paths using an `If` node on `quantity` so multi-item and standard orders are labeled distinctly (`Multi-item order` vs. `Standard order`).
- **Ready to extend:** Can be adapted later to accept real Shopify order events or add additional notification/logging steps.

---

## Workflow Logic & Routing Rules

1. **Manual Trigger (`When clicking ‘Execute workflow’`):** Starts a manual test run.
2. **Mock Order Data (`Mock Order Data`):** Sets sample order fields:
   - `order_id` (`1001`)
   - `customer_name` (`Alex Demo`)
   - `customer_email` (`demo@example.com`)
   - `product_name` (`Sample Product`)
   - `quantity` (`2`)
   - `total` (`49.98`)
3. **Quantity Routing (`If`):** Checks whether `{{ $json.quantity }}` is greater than `1`:
   - **True (`quantity > 1`) → `Format Multi-Item Order`:** Sets `order_type` to `"Multi-item order"` and formats `notification_message` with `Type: Multi-item order`.
   - **False (`quantity <= 1`, e.g. `1`) → `Format Standard Order`:** Sets `order_type` to `"Standard order"` and formats `notification_message` with `Type: Standard order`.
4. **Email Delivery (`Send a message` - Gmail):** Sends the email using `{{ "New Shopify Order #" + $json.order_id }}` as the subject and `{{ $json.notification_message }}` as the message body.

---

## Workflow Canvas

![n8n Shopify Order Notification Workflow Canvas](workflow-canvas.png)

---

## How to Import & Configure in n8n

1. **Open n8n:** Log in to your n8n instance.
2. **Import the workflow:** Open the editor menu and select **Import from File**, then pick `workflow.json`.
3. **Configure Gmail credentials & recipient:**
   - Open the **`Send a message`** node.
   - Attach your **Gmail (OAuth 2.0)** credential and replace `recipient@example.com` with your target recipient address.
4. **Test both branches:**
   - Run once with `quantity: 2` in `Mock Order Data` to verify the **`Format Multi-Item Order`** branch.
   - Change `quantity` to `1` and run again to verify the **`Format Standard Order`** branch.

---

## Switching from Mock Data to Real Shopify Orders

This version uses **`Mock Order Data`** so you can run and inspect both branches right away without a live store:

1. Connect a live Shopify trigger/event or webhook source upstream of the routing/formatting logic.
2. Map real order fields (`order_id`, `customer_name`, `customer_email`, `product_name`, `quantity`, `total`) into the expected structure—making sure `quantity` reflects the total item count you want to route on.
3. Test with sample payloads before turning on active execution.

---

## Repository Structure

```text
.
├── README.md
├── workflow.json
└── workflow-canvas.png