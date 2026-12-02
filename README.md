# n8n Shopify Order Notification Workflow (Quantity-Based Routing)

An automated n8n workflow that routes order notifications based on item quantity (`quantity > 1` vs. standard single-item orders) and sends formatted email alerts via Gmail.

> **Note:** This repository currently uses a **`Mock Order Data`** node (`order_id`, `customer_name`, `customer_email`, `product_name`, `quantity`, `total`) for safe, repeatable testing and portfolio demonstration. You can replace or connect a live Shopify trigger/webhook when deploying to production.

---

## Background & Business Value

Online merchants and fulfillment teams often want order notifications tailored to order size—for example, highlighting multi-item orders (`quantity > 1`) that may need extra picking attention separately from standard single-item orders (`quantity = 1`).

- **Automated message formatting:** Builds a consistent plain-text `notification_message` and dynamic subject (`New Shopify Order #<order_id>`) without manual copy-pasting.
- **Clear quantity routing:** Splits execution paths using an `If` node on `quantity` so multi-item and standard orders are labeled distinctly (`Multi-item order` vs. `Standard order`).
- **Modular & easy to extend:** Ready to connect to live Shopify events, Slack alerts, or spreadsheet logging.

---

## Workflow Canvas

![n8n Shopify Order Notification Workflow Canvas](assets/workflow-canvas.png)

---

## Workflow Logic & Routing Rules

1. **Manual Trigger (`When clicking ‘Execute workflow’`):** Initiates a manual test run.
2. **Mock Order Data (`Mock Order Data`):** Supplies sample order fields for local testing:
   - `order_id`: `1001`
   - `customer_name`: `Alex Demo`
   - `customer_email`: `demo@example.com`
   - `product_name`: `Sample Product`
   - `quantity`: `2`
   - `total`: `49.98`
3. **Quantity Routing (`If`):** Evaluates whether `{{ $json.quantity }}` is greater than `1`:
   - **True (`quantity > 1`) → `Format Multi-Item Order`:** Sets `order_type` to `"Multi-item order"` and formats `notification_message` with `Type: Multi-item order`.
   - **False (`quantity <= 1`, e.g., `1`) → `Format Standard Order`:** Sets `order_type` to `"Standard order"` and formats `notification_message` with `Type: Standard order`.
4. **Email Delivery (`Send a message` - Gmail):** Sends the email using `{{ "New Shopify Order #" + $json.order_id }}` as the subject and `{{ $json.notification_message }}` as the message body.

---

## How to Import & Configure in n8n

1. **Open n8n:** Log in to your self-hosted or cloud n8n instance.
2. **Import the workflow:** Open the workflow editor menu, select **Import from File**, and choose `workflow.json` from this repository.
3. **Configure Gmail credentials & recipient:**
   - Open the **`Send a message`** node.
   - Connect or select your **Gmail (OAuth 2.0)** credential and replace `recipient@example.com` with your target recipient email address.
4. **Test both branches:**
   - Run the workflow with `quantity: 2` in **`Mock Order Data`** to verify the **`Format Multi-Item Order`** branch.
   - Update `quantity` to `1` and run again to verify the **`Format Standard Order`** branch.

---

## Switching from Mock Data to Real Shopify Orders

This version uses **`Mock Order Data`** so anyone can import and run both routing branches immediately without needing a live store:

1. Replace or feed data from a **Shopify Trigger** node or **Webhook** node listening for new order events.
2. Map live order fields (`order_id`, `customer_name`, `customer_email`, `product_name`, `quantity`, `total`) into the expected fields—ensuring `quantity` reflects the item count used for routing.
3. Test with sample order payloads before activating the workflow in production.

---

## Repository Structure

```text
.
├── README.md
├── workflow.json
└── assets/
    └── workflow-canvas.png
```