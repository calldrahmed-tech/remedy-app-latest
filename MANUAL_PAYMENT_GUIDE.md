# Manual payments — simple guide

## 1. Put your payment details in the app
Open `plans.json`. Find the `"manual"` part. Fill in:
- Under each method (Bank transfer, Easypaisa, JazzCash) write your lines, for example
  `"lines": ["Bank: HBL", "Account title: Your Name", "IBAN: PK00..."]`
- `"whatsapp"`: your number with country code, digits only, e.g. `923001234567`
- `"email"`: your support email
A method with empty `lines` is hidden. Then re-deploy hosting.

## 2. When a customer pays
1. They send you a receipt with their login email and **ID** (the app puts it in the message).
2. Check the money arrived in your account.
3. Open `pro-helper.html` on your computer. Choose the plan, click **Make numbers**.
4. Firebase → Firestore → **subscriptions** collection → **Add document**.
   Document ID = the customer's ID. Add the 5 fields shown by the helper.
5. Tell the customer Pro is active. They may need to refresh the app.

## 3. Renewals / stopping Pro
- Renewal: edit the same document, change `expiresAtMs` with a new number from the helper.
- Stop Pro: change `status` to `cancelled`, or delete the document.

Keep every receipt. Refund rules are in `refund.html`.
