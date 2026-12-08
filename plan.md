# Grab It — implementation plan

## Product approach
Grab It is a polished college-canteen ordering experience that helps students avoid the billing queue and reduces paper use. The initial deliverable is a working client experience with local persistence so it runs immediately in Preview: students can browse live availability, add items, complete a cashless demo checkout, view a digital invoice and pickup QR, and review order history. Owners can sign in to update prices and availability, add menu items, and manage order status. The code is structured so the persistence layer can be replaced by the managed API without changing the visual product surface.

## Pages and behavior
- Home: clear value proposition, quick actions, canteen link, live menu preview, how-it-works steps, About and Contact sections.
- Customer ordering: menu cards with item descriptions, prices, available quantities and unavailable states; cart drawer/panel with quantity controls.
- Checkout: customer details, payment method selector, immediate paid invoice, order ID and QR pickup code.
- Account: customer order history and invoice reopening.
- Owner dashboard: menu editing, availability toggle, price edits, add item, order queue, order status updates and invoice detail.
- Login: role switcher for Student and Canteen owner, with demo credentials surfaced for the prototype.

## Design
- **Design movement:** editorial campus service design — warm paper, dark ink, and green utility accents; 0.07 probability.
- **Core principles:** calm over crowded; make availability and next action obvious; favor compact operational surfaces; keep proof of payment one tap away.
- **Color philosophy:** deep forest green signals trust and a canteen counter; warm oat backgrounds make the service feel human and paper-aware; coral is reserved for exceptions such as sold-out states.
- **Layout paradigm:** an editorial landing page flows into a split ordering workspace, with the cart acting as a sticky “order rail” rather than a floating shopping widget.
- **Signature elements:** a rounded G ticket-mark, a “queue saved” metric strip, and receipt-like invoice cards with dashed rules.
- **Interaction philosophy:** each action returns visible confirmation; unavailable food stays in the menu for transparency; owner controls use direct inline edits instead of hidden settings.
- **Animation:** subtle upward entrance for sections, gentle card lift on hover, and no distracting motion during checkout.
- **Typography system:** Plus Jakarta Sans for clear UI text and Fraunces for occasional editorial headings; strong numeric hierarchy for prices, order IDs and queue metrics.
- **Brand essence:** a calmer campus break for students and a cleaner order book for canteen teams. Personality: practical, fresh, reassuring.
- **Brand voice:** “Skip the queue. Keep your break.” and “Paid, packed, ready to collect.”
- **Wordmark & logo:** compact rounded ticket-mark with a cut corner and bold G, paired with a friendly wordmark.
- **Signature brand color:** forest #1d6b4d.
